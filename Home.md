# Bem-vindo ao Open Cardinal Wiki 🛡️
O Open Cardinal é um supervisor determinístico de alta performance projetado para trazer autonomia à sua infraestrutura.

## O Problema
Em sistemas tradicionais, existe um "gap" perigoso entre a detecção de um problema (Monitoramento) e a sua resolução (Ação Humana).
- Um servidor trava às 3 da manhã.
- Um jogador usa speedhack e arruína a economia do jogo em minutos.
- Um sensor industrial superaquece e espera um comando da nuvem.

## A Solução Cardinal

O Cardinal atua como um Daemon Sidecar. Ele roda ao lado da sua aplicação, compartilhando o mesmo destino, mas isolado em processo.
Ele implementa o ciclo ODA (Observe-Decide-Act) em tempo real, permitindo correções em milissegundos, não minutos.

Por onde começar?

- Entenda como funciona: [Arquitetura do Sistema](https://github.com/Poluxin21/Open-Cardinal/wiki/Architeture)
- Aprenda a escrever regras: [Guia da API Lua](https://github.com/Poluxin21/Open-Cardinal/wiki/Script-Lua)
- Integre seu software: [Protocolo gRPC](https://github.com/Poluxin21/Open-Cardinal/wiki/gRPC)

Modulos:

- [HeathCliff](https://github.com/Poluxin21/Open-Cardinal/wiki/heathcliff)

Este projeto é Open Source sob a licença MIT.