# Bem-vindo ao Open Cardinal Wiki 🛡️

O Open Cardinal é um supervisor determinístico de alta performance projetado para trazer autonomia à sua
infraestrutura.

## O Problema

Em sistemas tradicionais, existe um "gap" perigoso entre a detecção de um problema (Monitoramento) e a sua
resolução (Ação Humana).

- Um servidor trava às 3 da manhã.
- Um jogador usa speedhack e arruína a economia do jogo em minutos.
- Um sensor industrial superaquece e espera um comando da nuvem.

## A Solução Cardinal

O Cardinal atua como um Daemon Sidecar. Ele roda ao lado da sua aplicação, compartilhando o mesmo destino, mas
isolado em processo. Ele implementa o ciclo ODA (Observe-Decide-Act) em tempo real, permitindo correções em
milissegundos, não minutos.

Os agentes (servidores de jogo, IoT, microserviços) enviam telemetria por **gRPC**; um motor de regras
*hot-swappable* decide; a resposta volta no mesmo pulso. As regras podem ser escritas em **WebAssembly**, em **Lua**
(modo legado) ou delegadas a um **modelo de IA** — sempre com limites de execução, isolamento por tenant e trilha de
auditoria à prova de adulteração.

## O que há de novo

| | |
|---|---|
| 🛰️ **Cluster Raft** | Vários hosts compartilham memória; você informa só os IPs → [Cluster (Raft)](Cluster-Raft), [Implantação](Implantacao) |
| 🧩 **WebAssembly** | Regras em qualquer linguagem que compile para WASM → [Regras WebAssembly](Regras-WebAssembly) |
| 🧠 **IA embarcada** | Modelos ONNX como regras, ou regras escritas em linguagem natural → [Regras de IA](Regras-de-IA) |
| 🏢 **Multi-tenant** | Regras, memória, chaves e limites isolados → [Multi-tenant](Multi-tenant) |
| 📜 **Auditoria** | Cadeia de hash, API HTTP, Prometheus → [Auditoria](Auditoria) |
| 🔒 **Segurança** | Autenticação, TLS/mTLS, sandbox de regras → [Segurança](Seguranca) |
| ⚡ **Desempenho** | Até ~37.000 pulses/s, p50 de 0,23 ms |

Vindo da versão anterior? Veja [**Migração**](Migracao): lista tudo que mudou de comportamento.

## Começando em 2 minutos

```bash
git clone https://github.com/Poluxin21/open-cardinal.git && cd open-cardinal
cargo build --release                    # não precisa instalar o protoc

./target/release/open-cardinal           # sobe o daemon (gRPC :50051, HTTP :8080, só em loopback)

# em outro terminal: simula um agente
cargo run --release --bin client -- ping --id Rocket_01 -t fuel=53

open-cardinal status                     # estado do daemon
open-cardinal heathcliff force --agent Rocket_01 --force 1     # override manual (SHUTDOWN)
curl localhost:8080/metrics
```

Na primeira execução ele cria `config/`, `rules/default/`, o banco `open_cardinal.redb` e o token de administração
`config/admin.token` (o CLI o usa automaticamente quando roda no mesmo diretório).

## Por onde continuar?

**Entender**
- Como funciona: [Arquitetura do Sistema](Architeture)

**Escrever regras**
- [Como escrever regras (Lua, legado)](Como-escrever-regras) — o contrato `pulse` → decisão e o leilão de prioridade
- [Regras WebAssembly](Regras-WebAssembly)
- [Regras de IA (ONNX)](Regras-de-IA)

**Integrar seu software**
- [Protocolo gRPC](gRPC) — o contrato `Pulse` / `Reaction` e geração de clientes
- [Conexão e autenticação](Conexão) — chaves de API, TLS/mTLS, portas

**Operar**
- [Configuração](Configuracao) — `config.json`, variáveis de ambiente, CLI e endpoints HTTP
- [Auditoria](Auditoria) · [Multi-tenant](Multi-tenant)

**Produção**
- [Cluster (Raft)](Cluster-Raft) · [Implantação (Docker, Swarm, Kubernetes)](Implantacao) · [Segurança](Seguranca)

## Módulos

- [HeathCliff](heathcliff) — a interferência humana: sobrepõe as regras para um agente.

Este projeto é Open Source sob a licença MIT.
