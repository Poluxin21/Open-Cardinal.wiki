# Guia de Scripting Lua

O **Open Cardinal** injeta automaticamente dados no contexto de execução do **Lua**.
Você **não precisa importar bibliotecas externas** para acessar a telemetria do agente.

---

## O Objeto `pulse`

Todo script recebe uma variável global chamada `pulse`.

### Campos Disponíveis

| Campo              | Tipo   | Descrição                                         |
|--------------------|--------|---------------------------------------------------|
| `pulse.agent_id`   | String | ID único do agente (ex: "Rocket_01")              |
| `pulse.telemetry`  | Table  | Mapa chave-valor com os dados enviados pelo agente |

### Exemplo de Acesso

```lua
local combustivel = tonumber(pulse.telemetry["fuel"]) or 0
local status = pulse.telemetry["status"] -- Retorna string ou nil
```

### Estrutura de Retorno (Reaction)
Todo script deve retornar uma tabela Lua com a seguinte estrutura:

```lua
return {
    action   = "STRING",      -- "IDLE", "SHUTDOWN", "RESTART", "CUSTOM"
    cmd_name = "STRING",      -- Nome do comando (logs ou execução customizada)
    priority = INT,           -- Peso da decisão (maior vence)
    params   = { key = "val"} -- Parâmetros extras para o agente
}
```

### Tipos de Ação (action)
- IDLE
  - Nenhuma ação necessária.
- SHUTDOWN
  - Ordena o desligamento do agente.
- RESTART
  - Ordena o reinício do processo.
- CUSTOM
  - Ação específica do domínio
  - (ex: "Tocar Som", "Abrir Válvula")

### Sistema de Prioridades
Como múltiplos scripts podem rodar para o mesmo agente, o Cardinal utiliza um sistema de Leilão de Prioridade.
Sendo 0 a prioridade minima e 1000 a prioridade máxima.

### Exemplo Completo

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

### Escrevendo regras com memoria de persistencia

```lua
-- Regra: Desligar servidor apenas se a temperatura passar de 90ºC por 3 vezes seguidas.

local temp = tonumber(pulse.telemetry["cpu_temp"]) or 0
local agente_id = pulse.agent_id

-- 1. Lemos a memória persistente do banco (Await automático por baixo dos panos)
local key = agente_id .. "_overheat_strikes"
local strikes = tonumber(redb_api.get(key)) or 0

if temp > 90 then
    strikes = strikes + 1
    -- 2. Salvamos o novo estado no disco
    redb_api.set(key, strikes)

    print("[ALERTA] Strike " .. strikes .. "/3 para o agente " .. agente_id)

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