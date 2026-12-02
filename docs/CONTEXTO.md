# Como o FleetTrack pensa

O [README](../README.md) mostra **como rodar e o que cada serviço faz**. Esta página explica **por que o sistema é desenhado assim**: as decisões que mais pesam, em ordem de importância, o que cada uma custa e onde ela vive no código.

Cada afirmação foi conferida no código-fonte, e os pontos em que o código e a intuição divergem estão na seção [Limites reais](#limites-reais).

---

## O problema

Uma frota de veículos envia telemetria (posição, velocidade, combustível, estado do motor) a cada segundo. O sistema precisa:

1. **aceitar** os pacotes sem travar quando a frota cresce;
2. **avaliar regras** em tempo quase real (excesso de velocidade, combustível crítico, entrada e saída de cercas);
3. **mostrar** onde cada veículo está agora, com uma leitura barata;
4. **guardar o histórico** de forma que consulta de rota e métricas continuem rápidas depois de meses.

Essas quatro exigências puxam em direções diferentes: aceitar rápido pede não esperar o banco, mostrar o agora pede memória, guardar histórico pede um banco de séries temporais. A arquitetura é o que acomoda as quatro ao mesmo tempo.

## As decisões que mais pesam

### 1. Aceitar rápido e gravar depois

O ingestor responde `202 Accepted` assim que o pacote é validado e entregue a um buffer. Ele **não espera** a fila, o processamento nem o banco.

- Um pool de publicadores, cada um com seu **canal AMQP** (canais não são thread-safe), consome de um `chan []byte` com buffer.
- Quando o buffer enche, o ingestor responde `503` com `Retry-After`. É **backpressure explícito**: o sistema avisa o cliente em vez de aceitar e perder.

**O que custa:** o `202` significa "recebi", não "gravei". A garantia de entrega é menor do que a de uma escrita síncrona.

**Onde:** `ingestor-go/internal/handler` e `ingestor-go/internal/publisher`.

### 2. A fila é o amortecedor entre a ingestão e o banco

O RabbitMQ desacopla o pico de entrada da velocidade do banco. A fila é durável, as mensagens são persistentes e cada mensagem tem um destino claro conforme o resultado:

| Resultado do processamento | O que acontece |
|---|---|
| Sucesso | `Ack` |
| Mensagem **inválida** | `Nack` sem requeue, vai para a *dead-letter queue* (`telemetry.dead`) |
| Falha **transitória** | espera 500 ms e `Nack` com requeue |

Uma mensagem ruim nunca trava o consumo. O consumidor usa `prefetch` (por padrão, workers × 8) para limitar as mensagens em voo, e cada mensagem tem um contexto de 10 s **independente do desligamento**, para a que está em andamento terminar.

**O que custa:** uma fila a mais para operar e monitorar. O sinal de saúde é o crescimento de *Ready* em `telemetry.raw`.

**Onde:** `processor-go/internal/worker` e `pkg/mq`.

### 3. Gravar em lote, com `COPY`

O processor não faz um `INSERT` por leitura. O *batch writer* acumula e grava com o protocolo `COPY` do PostgreSQL, que é a forma mais rápida de ingerir. O lote fecha por **tamanho** (500 por padrão) ou por **tempo** (1 s), o que vier primeiro. Assim o banco recebe poucas escritas grandes, e nenhuma leitura espera mais que o intervalo do lote.

**O que custa:** a durabilidade ganha uma janela. Veja os [limites reais](#limites-reais).

**Onde:** `processor-go/internal/storage/batch.go` e `postgres.go`.

### 4. Dois caminhos de leitura, cada um no lugar certo

| Pergunta | Onde mora | Por quê |
|---|---|---|
| "Onde está cada veículo **agora**?" | **Redis**, um hash (`fleet:positions`) | O mapa lê a frota inteira com um único `HGETALL` |
| "Qual foi a rota? Quantos alertas? Qual a velocidade média?" | **TimescaleDB** | Histórico, métricas e alertas |

O banco de séries temporais é configurado para o ciclo de vida do dado: *hypertable* com chunks de 1 dia, índice `(vehicle_id, time DESC)`, **compressão após 7 dias**, **retenção de 90 dias** e um *continuous aggregate* de 5 minutos (`telemetry_5m`) para as estatísticas por veículo.

**O que custa:** o estado atual e o histórico podem divergir por instantes, porque são dois armazenamentos atualizados em momentos diferentes.

**Onde:** `processor-go/internal/cache/redis.go`, `api-gateway/internal/repository` e `infra/sql/001_schema.sql`.

### 5. Regras puras, e alertas que não viram tempestade

As regras de negócio ficam em `rules/`, **sem I/O**: recebem uma leitura e devolvem alertas, e por isso são testáveis em tabela. O serviço que as usa recebe Redis e Postgres por **interfaces** e é testado com *fakes*.

| Regra | Condição |
|---|---|
| `SPEEDING` | velocidade acima do limite (`warning`; `critical` acima do limite crítico) |
| `LOW_FUEL` | combustível igual ou abaixo do nível crítico |
| `GEOFENCE_ENTER` / `GEOFENCE_EXIT` | transição dentro/fora de uma cerca circular, pela distância de Haversine |

Duas escolhas evitam ruído:

- **Cooldown por veículo e regra**, com `SET NX EX` no Redis. Sem ele, um veículo acima do limite geraria um alerta por segundo.
- **A primeira observação de um veículo em relação a uma cerca só registra o estado**, sem alerta. Isso evita um falso "entrou" ou "saiu" quando o sistema acabou de conhecer o veículo, e o cooldown também segura a oscilação do GPS na borda da cerca.

**Onde:** `processor-go/internal/rules` e `processor-go/internal/service`.

### 6. Desligar com elegância

Todos os serviços usam `signal.NotifyContext`. O ingestor para de aceitar requisições e **drena o buffer**. O processor cancela o consumidor, termina as mensagens em voo e faz o **flush final** do lote. Reiniciar o sistema não deveria perder o que já foi aceito.

### 7. Duas bibliotecas HTTP, de propósito

**Fiber** na ingestão (o caminho quente de escrita, onde reduzir alocações importa) e **Gin** na consulta (mais ergonômico, usa `net/http` padrão e facilita middlewares, testes e desligamento). A escolha segue o perfil de cada serviço, e não uma preferência única.

## Limites reais

Conferidos no código, e escritos aqui porque são o que um leitor atento perguntaria:

- **A confirmação acontece antes do `flush`.** O worker faz `Ack` quando a mensagem entra no *batch writer*, antes de o lote chegar ao banco. Um travamento entre os dois pode perder até um lote. A correção é confirmar depois do flush (ack por lote) e usar *publisher confirms* no ingestor.
- **Um lote é descartado depois de 4 falhas.** O `flush` tenta gravar com backoff exponencial (200 ms, dobrando), mas depois da quarta tentativa o lote é descartado e fica só um aviso no log. Em indisponibilidade longa do banco, essas leituras se perdem.
- **Reconexão:** se a conexão com o RabbitMQ cai, o serviço encerra com erro e o Docker o reinicia (`restart: unless-stopped`). Em produção, o ideal é reconexão dentro do processo.
- **Ordenação:** leituras do mesmo veículo podem ser processadas fora de ordem entre workers, e a última escrita no Redis vence. Particionar por veículo resolveria.
- **Segurança:** sem autenticação nos endpoints, com credenciais padrão e CORS aberto. É um projeto de estudo e não está pronto para ser exposto.
- **Dashboard por polling** (2 a 3 s), e as bibliotecas de front vêm por CDN.

## Como a qualidade é verificada

- **Regras puras** testadas em tabela: velocidade, combustível, Haversine e transições de cerca.
- **Serviço do processor** testado com *fakes*: fluxo de cercas e cooldown.
- ***Batch writer***: flush por tamanho, por tempo e no encerramento.
- **Handlers do ingestor** e **validação da telemetria**.
- A **CI** roda `go vet`, os testes com o detector de corrida (`go test -race`) e o build das imagens a cada push e PR.
- O **simulador** gera carga (até milhares de veículos, inclusive em lote) para observar a fila, o backpressure e o throughput.

## Mapa de leitura

| Se você quer entender... | Comece por |
|---|---|
| Como o pacote entra no sistema | `ingestor-go/internal/handler/handler.go` |
| Como a fila e os workers se comportam | `processor-go/internal/worker/pool.go` |
| As regras de negócio | `processor-go/internal/rules/rules.go` |
| Alertas, cooldown e cercas | `processor-go/internal/service/service.go` |
| Por que o banco aguenta o volume | `processor-go/internal/storage/batch.go` e `infra/sql/001_schema.sql` |
| O que o mapa lê | `api-gateway/internal/handler/handler.go` |
| Como gerar carga | `simulator/cmd/simulator/main.go` |
