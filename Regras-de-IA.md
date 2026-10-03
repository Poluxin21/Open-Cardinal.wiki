# IA (ONNX)

Compile com `--features onnx` (modelos) ou `--features prompt` (também regras em linguagem natural).
O ONNX Runtime é baixado e embarcado no build.

Princípios:

* **Modelos são registrados pelo operador** em `config/models.json` (caminho confinado a `models/`, `sha256`
  opcional para fixar o arquivo). Tenants só *referenciam* um modelo por nome, e só os que a política deles
  permite (`ai.models`). Um tenant nunca consegue fazer o daemon carregar um arquivo qualquer.
* **A IA escolhe de um cardápio que um humano escreveu.** Nunca inventa ações, comandos ou parâmetros.
* **A IA nunca supera regras determinísticas** (`ai.max_priority`).
* **Tudo é auditado**: a decisão carrega evidência (modelo, hash do arquivo, scores, hash do prompt).
* Erro, timeout ou valor inválido → "sem opinião".

```json
// config/models.json
{ "models": [
  { "name": "anomaly-v1", "path": "anomaly-v1.onnx", "sha256": "…", "intra_threads": 1, "pool": 2 },
  { "name": "qwen-small", "path": "qwen/model.onnx", "tokenizer": "qwen/tokenizer.json",
    "chat_template": "chatml", "max_context": 1024 } ] }
```

```json
// tenants.json — política de IA do tenant (desligada por padrão)
{ "id": "acme", "ai": { "enabled": true, "models": ["anomaly-v1"], "max_priority": 500 } }
```

## Modelo como regra (`type: "model"`)

Telemetria → vetor de *features* → modelo (`float32 [1, n]` → `float32`) → reação.

```json
{ "type": "model", "model": "anomaly-v1",
  "features": [ { "key": "cpu_temp", "default": 0 }, { "key": "fuel", "scale": 0.01 } ],
  "decide": { "mode": "threshold", "bands": [
      { "ge": 0.9, "action": "SHUTDOWN", "cmd_name": "AI_ANOMALY", "priority": 400 },
      { "ge": 0.6, "action": "RESTART",  "priority": 200 } ] } }
```

* `features[]`: `key`, `default` (sem ele, chave ausente é erro), `scale`, `offset`. Valores como `"80%"` são aceitos.
* `decide.mode = "threshold"`: `index` da saída + faixas `ge`; `"argmax"`: `classes[]` (uma reação por classe),
  `softmax`, `min_confidence`.
* Valida no carregamento: forma da entrada do modelo × número de features, tipos, ações.

## Regra em linguagem natural (`type: "prompt"`)

```json
{ "type": "prompt", "model": "qwen-small",
  "prompt": "Desligue o agente se a temperatura do motor passar de 90 graus; reinicie se a vibração passar de 7.",
  "include_telemetry": ["engine_temp", "vibration"],
  "choices": [
    { "label": "ok",       "action": "IDLE" },
    { "label": "restart",  "action": "RESTART",  "cmd_name": "AI_RESTART", "priority": 300 },
    { "label": "shutdown", "action": "SHUTDOWN", "cmd_name": "AI_CUTOFF",  "priority": 400 } ],
  "default": "ok", "min_confidence": 0.6 }
```

O modelo de linguagem recebe o prompt + a telemetria e o daemon calcula a **verossimilhança de cada rótulo**
(`choices[].label`) como continuação; o rótulo vencedor aponta para uma reação pré-autorizada. Não há texto livre
para interpretar.

* **Injeção de prompt:** valores de telemetria só entram no prompt se forem *tokens curtos* (números,
  identificadores; sem espaços). Texto livre vindo de um agente é substituído por `<non-numeric>`.
* Formato de modelo suportado: LM causal exportado **sem** `past_key_values`, com `input_ids` (int64) e
  opcionalmente `attention_mask`/`position_ids`, saída `logits` float32. Prefira rótulos de **um token** (uma
  única passada por pulse); com rótulos multi-token há uma passada por escolha.
* `prompt_file` (arquivo na própria pasta da regra) em vez de `prompt` inline.
* Validação: o conjunto é validado com um modelo sintético em CI. **Teste com o seu modelo antes de produção** —
  qualidade e latência dependem do modelo (aumente `ai_timeout_ms` do tenant para modelos maiores).

---

O contrato de saída, o leilão de prioridade e os manifestos (`enabled`, `priority_cap`, `timeout_ms`) são os mesmos das demais regras: veja [Como escrever regras](Como-escrever-regras). A política de IA de cada tenant está em [Multi-tenant](Multi-tenant).
