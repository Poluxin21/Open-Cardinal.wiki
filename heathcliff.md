# A Interferência humana no sistema autônomo

---

## O que é o Heathcliff?

Heathcliff é como chamamos o modulo de interferencia humana dentro do open cardinal
ele te permite sobrepor regras acima das proprias regras escritas, assim permitindo que você envie uma resposta forçada para o agente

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
