# A Interferência Humana no Sistema Autônomo

---

## O que é o Heathcliff?

**Heathcliff** é o módulo responsável pela **interferência humana** dentro do **Open Cardinal**.

Ele permite que operadores **sobreponham as regras definidas no sistema autônomo**, possibilitando o envio de
respostas ou comandos forçados diretamente para um agente.

Com o Heathcliff, é possível **intervir manualmente na decisão do sistema**, mesmo quando já existem regras
definidas no mecanismo de execução. Isso garante que operadores tenham a capacidade de **forçar uma reação
específica**, ignorando temporariamente as regras previamente configuradas.

Esse mecanismo existe para garantir **controle operacional, resposta a emergências e capacidade de intervenção
manual**, assegurando que o sistema permaneça controlável mesmo em cenários de execução totalmente autônoma.

Um override **vence todas as regras** (Lua, WebAssembly e IA) e **vale para o tenant e o agente informados**.

## Como usar

> O CLI conversa com o daemon pelo plano de controle local e precisa do **token de admin**
> (`config/admin.token`). Rode no diretório do daemon, ou passe `--home <dir>` / `--token <t>`
> (também `CARDINAL_HOME` e `CARDINAL_TOKEN`).

#### Forçar um estado

```bash
open-cardinal heathcliff force --agent "NomeAgente" --force <NUMBER>
```

A sintaxe original da wiki (`heathcliff force -- --agent … --force …`) continua válida.

Valores aceitos para `<NUMBER>`:

* `0` → Idle (Ocioso)
* `1` → Shutdown (Desligar)
* `2` → Restart (Reiniciar)
* `3` → Custom (exige `--cmd <nome>`)

Opções:

| Opção | Efeito |
|---|---|
| `--agent <id>` | **Obrigatória.** Agente alvo |
| `--force <0-3>` | **Obrigatória.** Tipo da reação |
| `--cmd <nome>` | Nome do comando (obrigatório com `--force 3`) |
| `--param k=v` | Parâmetro enviado ao agente (pode repetir) |
| `--ttl <segundos>` | O override expira sozinho depois desse tempo |
| `--tenant <id>` | Tenant do agente (padrão: `default`) |

Exemplos:

```bash
# desligar agora
open-cardinal heathcliff force --agent Rocket_01 --force 1

# ação customizada com parâmetros, por 10 minutos
open-cardinal heathcliff force --agent Pump_7 --force 3 --cmd CLOSE_VALVE --param valve=A2 --ttl 600

# no tenant "acme"
open-cardinal heathcliff force --tenant acme --agent eu-pump-7 --force 2
```

> **Mudou:** o comando agora **falha com mensagem clara** se `--agent` ou `--force` faltarem ou forem inválidos.
> Antes ele respondia "ok" sem fazer nada — e um override de segurança nunca pode falhar em silêncio.

#### Listar overrides ativos

```bash
open-cardinal heathcliff list
```

#### Revogar um estado forçado

Para cancelar a intervenção e devolver o controle ao fluxo normal:

```bash
open-cardinal heathcliff revoke_force --agent "NomeAgente"
```

## Em cluster

Com [Raft](Cluster-Raft), o override é **replicado** para todos os hosts: um agente que troca de nó continua
sob o mesmo override. O comando passa pelo líder e só responde depois de confirmado pela maioria. Um override já
confirmado chega aos seguidores em cerca de um RTT; um nó **isolado** do líder usa o último estado conhecido.
**Sem quórum**, o `force` retorna um erro claro (`could not apply override`) em vez de fingir que funcionou.

## Auditoria

Todo `force`/`revoke_force` é registrado na [trilha de auditoria](Auditoria) (evento `control`; os argumentos
não são gravados, pois podem conter segredos), e cada pulse respondido por um override aparece como decisão com
`source: "forced"` e entra na métrica `cardinal_forced_reactions_total`.
