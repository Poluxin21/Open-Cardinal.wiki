# Conexão e autenticação

Como um agente (jogo, dispositivo IoT, microserviço) se conecta ao Cardinal, e como proteger essa conexão.
O contrato das mensagens está em [gRPC](gRPC).

---

## Endereços e portas

| Serviço | Porta padrão | Para quê |
|---|---|---|
| gRPC | `50051` | Agentes (`Sentinel.Sync`) |
| HTTP | `8080` | `/healthz`, `/readyz`, `/metrics`, `/v1/*` (operadores) |
| Controle | `127.0.0.1:19876` | CLI ⇄ daemon (**só loopback**, exige token) |
| Cluster | `50052` | Entre hosts Raft ([Cluster](Cluster-Raft)) |

**Onde o Cardinal escuta** (`bind`):

* **Daemon:** só em loopback (`::1` e `127.0.0.1`). Para receber agentes de outras máquinas, configure
  `"bind": "all"` ou uma lista de IPs (`["10.0.0.5"]`) em `config/config.json`.
* **Docker / Swarm / Kubernetes:** `0.0.0.0` (loopback dentro de um container não serve a ninguém).

> **Mudou:** antes, o gRPC escutava em `[::1]` e o HTTP em `0.0.0.0`, sem autenticação. Agora, ao expor o serviço,
> a autenticação passa a ser **exigida**: o daemon sobe e avisa (`authentication is required but no API key exists
> yet. Run: open-cardinal tenant issue-key default`), e todo pulse sem chave recebe `UNAUTHENTICATED` até você
> emitir uma. Forçar `security.mode: open` com um endereço exposto é **recusado na inicialização**
> (`security.allow_insecure_remote` existe, com esse nome, só para laboratório).

---

## Chaves de API

Cada agente se identifica com a **chave de API** do seu tenant, em todo pulse:

```bash
open-cardinal tenant issue-key default --label fleet-eu --agent-prefix eu-
# → api_key: ck_...    (mostrada UMA vez; só o SHA-256 é guardado)
```

O agente envia o metadado gRPC `authorization: Bearer ck_...` (exemplos em [gRPC](gRPC)).

* `--agent-prefix eu-`: a chave só pode agir como agentes cujo `agent_id` começa com `eu-`. Duas frotas não
  conseguem se passar uma pela outra.
* **Revogar:** `open-cardinal tenant revoke-key default fleet-eu` (vale imediatamente).
* **Emitir a primeira chave liga a autenticação** (no modo `auto`, daemon em loopback). Até lá o daemon aceita
  chamadas anônimas como o tenant `default`, exatamente como antes.
* `security.mode`: `auto` (padrão), `open` ou `required` — veja [Configuração](Configuracao).

Por que isso importa: sem autenticação, **quem alcança a porta pode forjar o `agent_id` de outro agente, apagar o
estado dele e suprimir um `SHUTDOWN`** (falha F-02, reproduzida e corrigida — veja [Segurança](Seguranca)).

---

## TLS e mTLS

O Cardinal traz um gerador de certificados (não precisa de `openssl`):

```bash
open-cardinal tls init-ca --dir certs                                  # CA privada: ca.pem / ca.key
open-cardinal tls issue --dir certs --name server --ip 10.0.0.5 --dns cardinal.exemplo.com   # server.pem / server.key
open-cardinal tls issue --dir certs --name agent1                      # certificado de cliente (mTLS): agent1.pem / agent1.key
```

Servidor — `config/config.json`:

```json
{
  "security": {
    "tls": {
      "cert_file": "certs/server.pem",
      "key_file": "certs/server.key",
      "client_ca_file": "certs/ca.pem"
    }
  }
}
```

* Com `cert_file` + `key_file`, o gRPC dos agentes **e** o HTTP passam a ser TLS.
* Com `client_ca_file`, vira **mTLS**: o agente também precisa apresentar um certificado assinado por essa CA.
* Certificados são lidos na inicialização (trocá-los exige reiniciar).

Cliente de teste:

```bash
client --addr https://10.0.0.5:50051 --ca certs/ca.pem --cert certs/agent1.pem --key certs/agent1.key \
       --server-name cardinal.exemplo.com --api-key ck_... ping --id Rocket_01
```

Para o TLS **entre os hosts do cluster**, veja [Cluster (Raft)](Cluster-Raft#segurança-do-cluster).

---

## Verificando

```bash
curl localhost:8080/healthz          # vivo?
curl localhost:8080/readyz           # pronto? (regras carregadas, banco ok e, em cluster, líder conhecido)
open-cardinal status                 # estado do daemon (usa o token de admin)
client ping --id Rocket_01 -t fuel=53
```

### Erros comuns

| Sintoma | Causa |
|---|---|
| `UNAUTHENTICATED` (`missing credentials`) | Faltou `authorization: Bearer ck_...`, a chave foi revogada, ou você acabou de expor o serviço e ainda não emitiu nenhuma chave |
| `PERMISSION_DENIED` | O `agent_id` não começa com o `agent_prefix` da chave |
| `INVALID_ARGUMENT` | Pulse fora dos limites (id vazio/longo, telemetria grande demais) |
| `RESOURCE_EXHAUSTED` | *Rate limit* ou daemon saturado: use *backoff* |
| Conexão recusada de outra máquina | O daemon escuta só em loopback: configure `bind` |
| O daemon não inicia: `refusing to listen on a non-loopback address without authentication` | `security.mode: open` com `bind` exposto: use `required` (recomendado) ou `auto` |
| `open-cardinal status` → `authentication failed` | O CLI não usou o token certo: rode no diretório do daemon ou use `--home` / `--token` |
