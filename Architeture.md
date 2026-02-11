# Arquitetura do Sistema

O **Open Cardinal** foi desenhado seguindo a tríade **Kernel–Engine–Network**.  
O objetivo central é garantir que o **supervisor nunca falhe antes do sistema supervisionado**.

---

## 1. Kernel (Rust + Tokio)

O **coração do sistema**. O Rust foi escolhido pela **segurança de memória (Memory Safety)** sem as pausas imprevisíveis de um *Garbage Collector*.

**Responsabilidades**:
- Gerenciamento de I/O assíncrono
- Orquestração de threads
- Controle de recursos do sistema

**Performance**:
- Utiliza **Tokio** para lidar com milhares de conexões simultâneas
- Overhead mínimo de memória (< 10 MB de RAM)

---

## 2. Engine (LuaJIT + mlua)

O **“cérebro”** do sistema. A lógica de decisão é desacoplada do binário principal para permitir **Hot-Swapping** (atualização de regras sem reiniciar o daemon).

**Isolamento**:
- Cada execução de script roda em uma **sandbox**
- Loops infinitos ou falhas são capturados pelo Kernel
- O daemon permanece vivo mesmo com scripts defeituosos

**Estratégia de Prioridade**:
- Múltiplos scripts podem responder ao mesmo evento
- Apenas a reação com maior **peso (priority)** é executada

---

## 3. Network (gRPC + Protobuf)

A **“boca e os ouvidos”** do sistema.

**Contratos Estritos**:
- Uso de **Protobuf** para garantir esquemas rígidos de telemetria

**Agnóstico de Linguagem**:
- Qualquer linguagem com suporte a **gRPC** pode atuar como Agente
- Exemplos: Python, C++, Go, Node.js, .NET

---

## Decisões de Design (Trade-offs)

| Decisão        | Motivo                                                   | Trade-off                                                                 |
|---------------|----------------------------------------------------------|---------------------------------------------------------------------------|
| Lógica em Lua | Alterar regras em produção sem recompilar o Rust         | Mais lento que Rust nativo (irrelevante para lógica de decisão)           |
| Sidecar       | Isolamento de falhas entre Cardinal e aplicação principal| Maior complexidade de deploy (múltiplos processos/containers)             |
| gRPC Streams  | Menor latência e menor uso de banda que HTTP/JSON        | Debug mais difícil (exige ferramentas como `grpcurl`)                     |
