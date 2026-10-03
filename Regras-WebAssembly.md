# WebAssembly

Interpretador [wasmi](https://github.com/wasmi-labs/wasmi): sem WASI (sem arquivos, rede, relógio ou
aleatoriedade), **cada instrução custa *fuel*** (`wasm_fuel`), memória limitada (`wasm_memory_bytes`), sem função
`start`, e o resultado só depende da entrada — o que combina com "supervisor determinístico".

## ABI

O módulo **exporta**:

| Símbolo | Assinatura | |
|---|---|---|
| `memory` | memória linear | |
| `cardinal_alloc` | `(size: i32) -> i32` | ponteiro para `size` bytes graváveis |
| `cardinal_evaluate` | `(ptr: i32, len: i32) -> i64` | recebe o JSON do pulse; devolve `(out_ptr << 32) \| out_len` apontando para o JSON da decisão, ou `0` = sem opinião |

E pode **importar** (módulo `cardinal`; qualquer outro import é recusado ao carregar):

| Função | |
|---|---|
| `kv_get(key_ptr, key_len, out_ptr) -> i32` | grava o `u64` (LE) em `out_ptr`; 1 = achou, 0 = ausente |
| `kv_set(key_ptr, key_len, value: i64) -> i32` | 0 = ok |
| `kv_add(key_ptr, key_len, delta: i64, out_ptr) -> i32` | soma atômica; grava o novo valor |
| `kv_del(key_ptr, key_len) -> i32` | 1 = removeu, 0 = ausente |
| `log(ptr, len)` | linha de diagnóstico (até 16 por avaliação) |

Códigos negativos: `-1` ponteiro inválido, `-2` orçamento/cota, `-3` erro de armazenamento, `-4` chave inválida.

Um exemplo completo em WAT (o gêmeo WASM da regra padrão) está em
[`examples/rules/wasm/low_fuel.wat`](https://github.com/Poluxin21/Open-Cardinal/blob/HEAD/examples/rules/wasm/low_fuel.wat). Para montar:
`wat2wasm low_fuel.wat -o low_fuel.wasm` e salve como `rules/<agente>/low_fuel.wasm`.

> Autores em Rust: compile com `--target wasm32-unknown-unknown`, exporte `cardinal_alloc`/`cardinal_evaluate`
> e use `serde_json` para ler/escrever o JSON. Ainda não há um SDK pronto para isso.

---

O contrato de entrada/saída, o leilão de prioridade e a memória compartilhada são os mesmos das regras Lua: veja [Como escrever regras](Como-escrever-regras).
