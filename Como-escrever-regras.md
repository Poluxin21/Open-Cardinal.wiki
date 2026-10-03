# Como escrever regras

Uma **regra** recebe o estado de um agente (`pulse`) e devolve uma decisão. Você **não precisa importar
bibliotecas** para acessar a telemetria: ela já chega no contexto de execução. Há três tipos de regra, que convivem
na mesma pasta e participam do **mesmo leilão de prioridade**:

| Tipo | Arquivo | Para quê |
|---|---|---|
| **WebAssembly** | `*.wasm` | Regras em Rust/C/Go/AssemblyScript…, rápidas, determinísticas e isoladas. **Recomendado para autores não confiáveis** → [Regras WebAssembly](Regras-WebAssembly) |
| **Lua** *(legado)* | `*.lua` | Compatível com todas as regras existentes. Para autores confiáveis (esta página) |
| **IA** | `*.rule.json` | Modelos ONNX como regra, ou regras escritas em linguagem natural → [Regras de IA](Regras-de-IA) |

---

## Onde ficam as regras

```
rules/default/*          fallback para todos os agentes                     (tenant "default")
rules/<agent_id>/*       regras de um agente — SUBSTITUEM as de default/ para ele
tenants/<id>/rules/...   o mesmo layout para outros tenants (veja Multi-tenant)
```

Dentro de uma pasta, as regras rodam por **ordem de nome de arquivo** (prefixe `10_guard.lua`, `20_…` se a ordem
importa). Regras são compiladas **uma vez** ao carregar — **hot-reload** automático ao salvar um arquivo, ou
`open-cardinal reload`. Uma regra inválida é reportada (`open-cardinal rules issues`, `GET /v1/rules`) e as demais
continuam funcionando.

---

## O objeto `pulse`

Todo script Lua recebe uma variável global chamada `pulse` (nas regras WASM, o mesmo conteúdo chega como JSON).

| Campo | Tipo | Descrição |
|---|---|---|
| `pulse.agent_id` | String | ID único do agente (ex.: `"Rocket_01"`) |
| `pulse.tenant` | String | Tenant do agente (`"default"` se você não usa multi-tenant) |
| `pulse.timestamp` | Número | Unix timestamp enviado pelo agente |
| `pulse.trace_id` | String | Identificador único deste pulse (o mesmo que o agente recebe em `Reaction.trace_id` e que aparece na [auditoria](Auditoria)) |
| `pulse.telemetry` | Table | Mapa chave-valor com os dados enviados pelo agente (valores são **strings**) |

```lua
local combustivel = tonumber(pulse.telemetry["fuel"]) or 0
local status = pulse.telemetry["status"] -- Retorna string ou nil
```

## Estrutura de retorno (`Reaction`)

Todo script devolve uma tabela Lua com esta estrutura (o mesmo JSON, em WASM e IA):

```lua
return {
    action   = "STRING",      -- "IDLE", "SHUTDOWN", "RESTART", "CUSTOM"
    cmd_name = "STRING",      -- Nome do comando (logs ou execução customizada)
    priority = INT,           -- Peso da decisão (maior vence)
    params   = { key = "val"} -- Parâmetros extras para o agente
}
```

* Retornar `nil` ou `0` significa **"sem opinião"** (a regra não participa do leilão).
* `params` aceita valores numéricos e booleanos (viram string, que é o tipo do protocolo).

### Tipos de ação (`action`)

* `IDLE` — nenhuma ação necessária.
* `SHUTDOWN` — ordena o desligamento do agente.
* `RESTART` — ordena o reinício do processo.
* `CUSTOM` — ação específica do domínio (ex.: "Tocar Som", "Abrir Válvula"), identificada por `cmd_name`.

> **Mudou:** qualquer outro valor (`"SHUTDWN"`) é **erro da regra** e ela é ignorada. Antes virava `IDLE` em
> silêncio — e uma regra com typo e prioridade alta podia "vencer" o leilão com um `IDLE`.

## Leilão de prioridade

Como várias regras podem responder ao mesmo agente, o Cardinal usa um **leilão de prioridade** (`0` é a mínima,
`1000` a máxima):

1. As regras determinísticas (Lua e WASM) rodam primeiro, **por ordem de nome de arquivo**; as de IA, por último.
2. Vence a **maior prioridade**; em empate, a **primeira** na ordem. Prioridade negativa nunca vence.
3. Uma decisão com prioridade **≥ 1000** é final: as regras restantes (inclusive IA) nem rodam.
4. Um manifesto pode limitar a prioridade de uma regra (`priority_cap`). **Regras de IA são limitadas a
   `ai.max_priority` do tenant (padrão 500)**: nenhuma IA supera uma regra determinística de emergência.
5. Se nenhuma regra decide, a resposta é `IDLE` com `command_name = "NO_ACTION"` (`"DIR_NOT_FOUND"` se não há
   pasta de regras para o agente).

Mas um **override do Heathcliff** vence todas elas: veja [Heathcliff](heathcliff).

```lua
-- Verifica telemetria
local temp = tonumber(pulse.telemetry["engine_temp"]) or 0

-- Regra Crítica: Superaquecimento
if temp > 1200 then
    return {
        action = "SHUTDOWN",
        cmd_name = "EMERGENCY_CUTOFF",
        priority = 1000, -- Vence qualquer outra regra
        params = { ["reason"] = "Overheating" }
    }
end

-- Comportamento padrão
return {
    action = "IDLE",
    priority = 0
}
```

---

## Memória compartilhada

Disponível em Lua (`redb_api`) e em WASM (`cardinal.kv_*`). As chaves são **por tenant** (dois tenants podem usar
`"count"` sem se enxergar). Valores são inteiros ≥ 0. Com [Raft](Cluster-Raft), é o **mesmo estado em todos os
hosts**, e as leituras são **linearizáveis** por padrão.

Limites: chave ≤ 256 bytes; no máximo `kv_max_writes_per_eval` (64) escritas por avaliação; `kv_max_entries` chaves
por tenant.

---

## Lua (legado)

Tudo o que esta página documenta continua válido. O que mudou é o **ambiente de execução**:

* Bibliotecas disponíveis: base, `table`, `string`, `math`, `utf8`. **Removidas:** `os`, `io`, `package`, `debug`,
  `coroutine`, `dofile`, `loadfile`, `load`, `require`, `collectgarbage`, `print`. (Antes, qualquer arquivo de regra
  executava `os.execute` — inclusive **ao ser salvo**.)
* Cada avaliação tem **orçamento de instruções** (`lua_instructions`), **limite de memória** (`lua_memory_bytes`) e
  **prazo** (`rule_timeout_ms`). Um `while true do end` termina com erro de orçamento em vez de travar o daemon.
* `math.random` é determinístico por `(agent_id, timestamp)`.
* Tenants novos têm Lua **desligado** por padrão (`rules.lua: true` para habilitar): o ambiente é restrito, mas uma
  única chamada nativa (ex.: casamento de padrões catastrófico) ainda pode superar o gancho de instruções. Autores
  não confiáveis devem usar [WASM](Regras-WebAssembly).

### API disponível

| Função | |
|---|---|
| `redb_api.get(key)` | inteiro ou **`nil`** (antes dava *panic* se a chave não existia) |
| `redb_api.set(key, valor)` | grava um inteiro |
| `redb_api.incr(key [, delta=1])` | devolve o novo valor; **atômico e seguro em cluster** (use no lugar de `get` + `set`) |
| `redb_api.del(key)` | `true` se a chave existia |
| `cardinal.log(msg)` | escreve no log do daemon com o contexto de tenant/agente (**substitui o `print`**) |

### Regras com memória de persistência

```lua
-- Regra: desligar o servidor apenas se a temperatura passar de 90ºC por 3 vezes seguidas.

local temp = tonumber(pulse.telemetry["cpu_temp"]) or 0
local agente_id = pulse.agent_id

-- 1. Lemos a memória persistente do banco
local key = agente_id .. "_overheat_strikes"
local strikes = tonumber(redb_api.get(key)) or 0

if temp > 90 then
    strikes = strikes + 1
    -- 2. Salvamos o novo estado no disco
    redb_api.set(key, strikes)

    cardinal.log("[ALERTA] Strike " .. strikes .. "/3 para o agente " .. agente_id)

    if strikes >= 3 then
        -- 3. Reseta a memória e aplica a punição
        redb_api.set(key, 0)
        return {
            action = "SHUTDOWN",
            cmd_name = "PERSISTENT_OVERHEAT",
            priority = 1000,
            params = { ["msg"] = "Temperatura crítica mantida por muito tempo." }
        }
    end
else
    -- Se a temperatura baixou, o sistema se recuperou. Resetamos o contador.
    if strikes > 0 then
        redb_api.set(key, 0)
    end
end

return { action = "IDLE", priority = 0 }
```

O estado **sobrevive a reinícios** e, com cluster, é o mesmo em todos os hosts: o contador de "3 leituras quentes
seguidas" não zera porque o agente trocou de host. Para contadores, prefira o `incr` (atômico):

```lua
local n = redb_api.incr(pulse.agent_id .. "_strikes")
```

Mais exemplos no repositório: [`examples/rules`](https://github.com/Poluxin21/Open-Cardinal/tree/HEAD/examples/rules).

---

## Manifestos

Um arquivo `<nome>.rule.json` ao lado de `<nome>.lua` ou `<nome>.wasm` é um *manifesto opcional*:

```json
{ "enabled": true, "priority_cap": 600, "timeout_ms": 50 }
```

* `enabled: false` desliga a regra sem apagar o arquivo.
* `priority_cap` limita a prioridade que a regra pode alcançar.
* `timeout_ms` só pode **reduzir** o orçamento de tempo do tenant.

Para regras de IA, o manifesto **é** a regra (campo `type`): veja [Regras de IA](Regras-de-IA).
