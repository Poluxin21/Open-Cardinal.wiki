# Sentinel gRPC – Especificação Técnica

Este documento descreve o serviço Sentinel, suas mensagens, o contrato gRPC, a autenticação dos agentes e o
processo de geração de clientes para múltiplas linguagens.

O arquivo `.proto` oficial está em [`proto/cardinal.proto`](https://github.com/Poluxin21/Open-Cardinal/blob/HEAD/proto/cardinal.proto)
(pacote `cardinal.core`). **O contrato não mudou:** agentes escritos para a versão anterior continuam funcionando.
O que mudou é que, quando a autenticação está ligada, eles precisam enviar uma chave de API
([Conexão e autenticação](Conexão)).

---

## Visão geral do serviço

O Sentinel é um serviço gRPC responsável por supervisionar agentes distribuídos. Ele opera como **RPC unário**:
o agente envia o estado atual (telemetria) e recebe a decisão do Cardinal (ação).

```proto
service Sentinel {
  // Sync troca o estado atual do agente por uma decisão do controlador.
  rpc Sync (Pulse) returns (Reaction);
}
```

> A versão anterior desta página mencionava *streaming bidirecional*; o `.proto` sempre definiu apenas o RPC
> unário acima, que é o que o servidor implementa.

---

## Contratos de mensagens

### `Pulse` (entrada)

Mensagem enviada pelo agente ao Cardinal, representando um snapshot do estado atual do sistema.

| Campo | Tipo | Tag | Obrigatório | Descrição |
|---|---|---|---|---|
| `agent_id` | string | 1 | Sim | Identificador único do agente. Resolve as regras (`rules/<agent_id>/`) e o contexto de execução. 1–256 bytes, sem caracteres de controle |
| `timestamp` | int64 | 2 | Recomendado | Unix timestamp (UTC) do momento da coleta. Vai para a regra (`pulse.timestamp`) e para a auditoria; o servidor não o valida |
| `telemetry` | map<string,string> | 3 | Não | Conjunto extensível de métricas e estados. Valores numéricos devem ser serializados como **string** |

**Limites** (padrões; configuráveis por tenant em `limits`): até **256** entradas e **64 KiB** de telemetria;
chaves de 1 a 128 bytes sem caracteres de controle. Um pulse fora dos limites é recusado com `INVALID_ARGUMENT`
(e **não é processado**).

### `Reaction` (saída)

A decisão do Cardinal para aquele pulse.

| Campo | Tipo | Tag | Descrição |
|---|---|---|---|
| `trace_id` | string | 1 | Identificador **único por pulse**. Propague-o para logs e tracing distribuído: é o mesmo `trace_id` que aparece na [auditoria](Auditoria) |
| `type` | `ActionType` | 2 | Ação decidida |
| `command_name` | string | 3 | Se `CUSTOM`: nome da ação; nas demais, o `cmd_name` da regra (ou `NO_ACTION`/`DIR_NOT_FOUND` quando nenhuma regra decidiu) |
| `parameters` | map<string,string> | 4 | Parâmetros da ação. Ex.: `command_name = "GIVE_ITEM"`, `parameters = {"item_id": "sword", "qtd": "1"}` |

`ActionType`:

| Valor | Nome | Significado |
|---|---|---|
| 0 | `IDLE` | Nenhuma ação necessária |
| 1 | `SHUTDOWN` | Desligar o agente |
| 2 | `RESTART` | Reiniciar o processo |
| 3 | `CUSTOM` | Ação específica do domínio (`command_name`) |

> **Mudou:** `trace_id` era `"idle"`, `"multi-script"` ou o próprio `agent_id`. Agora é único por pulse. Se algum
> cliente comparava `trace_id == "idle"`, use `type == IDLE`.

---

## Autenticação, TLS e erros

* **Chave de API:** metadado gRPC `authorization: Bearer ck_…`. Emita com
  `open-cardinal tenant issue-key <tenant>`; veja [Multi-tenant](Multi-tenant). Em modo `auto`, a autenticação só
  liga depois da primeira chave (em containers ou com o serviço exposto, ela é obrigatória desde o início).
* **TLS / mTLS:** com `security.tls` configurado, o canal é TLS; com `client_ca_file`, o agente também precisa
  apresentar certificado. Veja [Conexão e autenticação](Conexão#tls-e-mtls).

| Código gRPC | Quando |
|---|---|
| `UNAUTHENTICATED` | Chave ausente, inválida, revogada ou de tenant desabilitado |
| `PERMISSION_DENIED` | A chave não pode agir como esse `agent_id` (escopo `agent_prefix`) |
| `INVALID_ARGUMENT` | Pulse inválido (id vazio/longo/com controle, telemetria acima dos limites) |
| `RESOURCE_EXHAUSTED` | *Rate limit* do tenant ou daemon saturado: **tente de novo com backoff** |
| `INTERNAL` | Falha interna (o detalhe fica no log do daemon, nunca na resposta) |

Uma regra com erro **não** gera erro para o agente: ela simplesmente não opina, e a decisão vem das demais (ou
`IDLE`). Os detalhes ficam na auditoria.

---

## Geração de clientes gRPC

A geração é feita a partir do compilador `protoc` (≥ 3.20) e do `cardinal.proto`. Para **rodar** o Cardinal você
**não** precisa do `protoc` (ele vem embutido no build); só para gerar clientes em outras linguagens.

### Python

```bash
python -m grpc_tools.protoc \
  -I./proto \
  --python_out=. \
  --grpc_python_out=. \
  ./proto/cardinal.proto
```

Arquivos gerados: `cardinal_pb2.py` e `cardinal_pb2_grpc.py`.

```python
import grpc
import cardinal_pb2, cardinal_pb2_grpc

channel = grpc.insecure_channel("localhost:50051")      # ou grpc.secure_channel(...) com TLS
stub = cardinal_pb2_grpc.SentinelStub(channel)

reaction = stub.Sync(
    cardinal_pb2.Pulse(agent_id="Rocket_01", telemetry={"fuel": "12"}),
    metadata=[("authorization", "Bearer ck_...")],       # só se a autenticação estiver ligada
)
print(reaction.type, reaction.command_name, reaction.trace_id)
```

### Java

```bash
protoc \
  -I=./proto \
  --java_out=./generated \
  --grpc-java_out=./generated \
  ./proto/cardinal.proto
```

Arquivos gerados: classes de mensagem (`Pulse`, `Reaction`) e o stub `SentinelGrpc`.

Dependências comuns (Gradle): `io.grpc:grpc-netty-shaded`, `io.grpc:grpc-protobuf`, `io.grpc:grpc-stub`.

### C# (.NET)

```bash
protoc \
  -I=./proto \
  --csharp_out=./generated \
  --grpc_out=./generated \
  --plugin=protoc-gen-grpc=grpc_csharp_plugin \
  ./proto/cardinal.proto
```

Arquivos gerados: classes de mensagem e o cliente `Sentinel.SentinelClient`.
Pacotes NuGet: `Grpc.Net.Client`, `Google.Protobuf`, `Grpc.Tools`.

### Node.js

```bash
npm install @grpc/grpc-js @grpc/proto-loader
```

Carregamento dinâmico do `.proto` (prática recomendada em Node.js):

```js
const grpc = require('@grpc/grpc-js');
const protoLoader = require('@grpc/proto-loader');

const packageDef = protoLoader.loadSync('proto/cardinal.proto');
const proto = grpc.loadPackageDefinition(packageDef);

// o serviço fica sob o pacote `cardinal.core`
const client = new proto.cardinal.core.Sentinel('localhost:50051', grpc.credentials.createInsecure());

const md = new grpc.Metadata();
md.set('authorization', 'Bearer ck_...');   // só se a autenticação estiver ligada
client.Sync({ agent_id: 'Rocket_01', telemetry: { fuel: '12' } }, md, (err, reaction) => {
  console.log(err || reaction);
});
```

### Cliente de teste incluído

O repositório traz um cliente (`client`) para testar sem escrever código:

```bash
client ping --id Rocket_01 -t fuel=53 -t altitude=120
client simulate --id Rocket_01 --interval 500
client bench -c 16 -r 20000 --connection-per-worker
client --api-key ck_... --ca certs/ca.pem --addr https://host:50051 ping --id Rocket_01
```

---

## Considerações de versionamento

* Mudanças devem preservar compatibilidade *backward* sempre que possível.
* Novos campos devem ser adicionados com tags inéditas.
* Campos não reconhecidos são ignorados automaticamente pelos clientes.

## Segurança e observabilidade

* Use **mTLS** entre agentes e o Cardinal em qualquer exposição além do host.
* Propague o `trace_id` para logs, métricas e sistemas de tracing distribuído (ex.: OpenTelemetry): ele liga o que
  aconteceu no agente à decisão registrada na [auditoria](Auditoria).
