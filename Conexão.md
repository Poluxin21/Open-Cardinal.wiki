# Sentinel gRPC – Documentação

Você pode encontrar o arquivo `.proto` oficial em `proto/cardinal.proto` no repositório.

---

## Definição do Serviço

```proto
service Sentinel {
  // Sync é um RPC bidirecional ou unário que troca estado por comandos.
  rpc Sync (Pulse) returns (Reaction);
}
```

---

## Mensagens

### Pulse (Entrada)

Representa o **"batimento cardíaco"** do sistema supervisionado.

| Campo     | Tipo                | Tag | Descrição                                                                                   |
| --------- | ------------------- | --- | ------------------------------------------------------------------------------------------- |
| agent_id  | string              | 1   | Identificador único do agente. O Cardinal usa isso para carregar a pasta de regras correta. |
| timestamp | int64               | 2   | Unix Timestamp do momento da coleta (para auditoria).                                       |
| telemetry | map<string, string> | 3   | Dados flexíveis. Recomenda-se enviar números como strings e converter no Lua.               |

---

### Reaction (Saída)

A **ordem decisiva** do Cardinal.

| Campo        | Tipo                | Tag | Descrição                                                       |
| ------------ | ------------------- | --- | --------------------------------------------------------------- |
| trace_id     | string              | 1   | UUID para rastreamento distribuído (Tracing).                   |
| type         | ActionType (Enum)   | 2   | O tipo macro da ação (0=IDLE, 1=SHUTDOWN, 2=RESTART, 3=CUSTOM). |
| command_name | string              | 3   | Nome legível da ação (ex: `BAN_PLAYER`).                        |
| parameters   | map<string, string> | 4   | Argumentos para a execução da ação no cliente.                  |

---