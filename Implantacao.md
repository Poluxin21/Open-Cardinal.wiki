# Implantação: daemon, Docker, Swarm e Kubernetes

O Cardinal roda do mesmo jeito em qualquer lugar: o **runtime** (daemon, Docker, Swarm, Kubernetes) é detectado
sozinho e só muda *padrões* — endereço de escuta, destino dos logs e exigência de autenticação. O protocolo do
cluster é o mesmo. Força o runtime com `CARDINAL_RUNTIME=daemon|docker|swarm|kubernetes`.

> **Status de validação.** O protocolo, a descoberta e as implantações por **processos** (3 hosts em
> `127.0.0.1-3` com a mesma porta) são cobertos por testes automatizados. O `Dockerfile`, os manifestos de
> Docker/Swarm/Kubernetes e os comandos `docker` desta página foram escritos para esse comportamento e têm a
> sintaxe validada, mas **ainda não foram executados em um daemon Docker ou cluster real**. Rode-os em
> homologação antes de produção.

| | daemon | Docker / Swarm / Kubernetes |
|---|---|---|
| Escuta (`bind`) | loopback (`::1` e `127.0.0.1`) | `0.0.0.0` |
| Autenticação | aberta até a 1ª chave de API | **obrigatória** desde o início |
| Logs | `logs/cardinal_log.<data>` | stdout |
| Parada | SIGINT/SIGTERM/Ctrl-C ou `open-cardinal stop` | SIGTERM (o líder repassa a liderança antes de sair) |

## Imagem Docker

```bash
docker build -t open-cardinal .                                   # distroless, usuário não-root
docker build -t open-cardinal:ai --build-arg FEATURES=prompt .    # com ONNX Runtime embarcado
```

* Todo o estado fica em `/var/lib/cardinal` (`CARDINAL_HOME`): **monte um volume ali**.
* Portas: `50051` (agentes, gRPC), `8080` (HTTP: saúde, métricas, auditoria) e `50052` (cluster Raft).
* `HEALTHCHECK` embutido: `open-cardinal health` (consulta o `/readyz` local; código 0 = pronto).
* Segredos pelo padrão `*_FILE` (`CARDINAL_ADMIN_TOKEN_FILE`, `CARDINAL_CLUSTER_SECRET_FILE`), compatível com
  `docker secret` e `Secret` do Kubernetes.
* Em container, a autenticação é obrigatória: emita uma chave com
  `docker exec <container> open-cardinal tenant issue-key default`.

## Um nó só (sem cluster)

```bash
docker run -d --name cardinal -p 50051:50051 -p 8080:8080 \
  -v cardinal-data:/var/lib/cardinal open-cardinal
docker exec cardinal open-cardinal tenant issue-key default      # chave dos agentes
```

## Cluster

O nó é identificado pelo **IP** pelo qual os outros o alcançam, então esse IP precisa ser *estável*:

| Runtime | Receita | Manifesto |
|---|---|---|
| **Daemon** (hosts) | `raft.json` com os IPs dos hosts; um processo por host | — |
| **Docker** | Rede definida pelo usuário com IPs fixos; `CARDINAL_RAFT_PEERS=172.28.0.11,…` | [`deploy/docker/docker-compose.yml`](https://github.com/Poluxin21/Open-Cardinal/blob/HEAD/deploy/docker/docker-compose.yml) |
| **Docker Swarm** | `mode: global` em hosts rotulados, **rede `host`** (IP do host é estável; IPs de tasks em overlay não são) | [`deploy/swarm/stack.yml`](https://github.com/Poluxin21/Open-Cardinal/blob/HEAD/deploy/swarm/stack.yml) |
| **Kubernetes** | `StatefulSet` com `hostNetwork: true`, um pod por nó (IP do nó), PVC, readiness em `/readyz`, PDB `maxUnavailable: 1`, `SIGTERM` → líder repassa a liderança | [`deploy/kubernetes/cardinal.yaml`](https://github.com/Poluxin21/Open-Cardinal/blob/HEAD/deploy/kubernetes/cardinal.yaml) |

* Em Docker, o `self` é achado pelas interfaces do container; atrás de porta publicada use `self_ip` ou deixe o
  *handshake* resolver.
* Em Kubernetes com rede de pods, use um CNI com IPs fixos (Calico `ipAddrs`, Cilium IPAM): IPs efêmeros não servem
  como identidade Raft.
* Atualizações em sequência: `readinessProbe` em `/readyz` só fica verde quando o nó é membro **e** conhece o
  líder, então um *rolling update* espera o cluster ficar saudável entre um pod e outro.
* Segredos como `Secret`/`docker secret` via `*_FILE`.

## Variáveis de ambiente do cluster

| Variável | Efeito |
|---|---|
| `CARDINAL_RAFT_PEERS` | IPs do cluster separados por vírgula (alternativa ao `config/raft.json`) |
| `CARDINAL_RAFT_PORT` | Porta do cluster (padrão `50052`, a mesma em todos os hosts) |
| `CARDINAL_RAFT_SELF_IP` | Força qual IP da lista é este nó |
| `CARDINAL_RAFT_CLUSTER_ID` | Identificador do cluster (nós de clusters diferentes se recusam) |
| `CARDINAL_CLUSTER_SECRET` / `_FILE` | Segredo compartilhado (`open-cardinal raft keygen` gera um) |

Mais detalhes sobre eleição, consistência e segurança: [Cluster (Raft)](Cluster-Raft). Todas as variáveis:
[Configuração](Configuracao#variáveis-de-ambiente).
