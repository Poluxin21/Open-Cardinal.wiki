# A Interferência Humana no Sistema Autônomo

---

## O que é o Heathcliff?

**Heathcliff** é o módulo responsável pela **interferência humana** dentro do **Open Cardinal**.

Ele permite que operadores **sobreponham as regras definidas no sistema autônomo**, possibilitando o envio de respostas ou comandos forçados diretamente para um agente.

Com o Heathcliff, é possível **intervir manualmente na decisão do sistema**, mesmo quando já existem regras definidas no mecanismo de execução. Isso garante que operadores tenham a capacidade de **forçar uma reação específica**, ignorando temporariamente as regras previamente configuradas.

Esse mecanismo existe para garantir **controle operacional, resposta a emergências e capacidade de intervenção manual**, assegurando que o sistema permaneça controlável mesmo em cenários de execução totalmente autônoma.

## Como usar

#### Forçar um estado

Utilize o comando abaixo para aplicar um estado forçado a um agente.

```bash
open-cardinal heathcliff force -- --agent "NomeAgente" --force <NUMBER>
```

Valores aceitos para `<NUMBER>`:

* `0` → Idle (Ocioso)
* `1` → Shutdown (Desligar)
* `2` → Restart (Reiniciar)

#### Revogar um estado forçado

Para cancelar a intervenção e devolver o controle ao fluxo normal, utilize:

```bash
open-cardinal heathcliff revoke_force -- --agent "NomeAgente"
```
