# Modelagem de Teste Web — Tabela de Decisão

A modelagem aplica a técnica de **Tabela de Decisão** para mapear as combinações de entradas binárias e as operações lógicas esperadas do circuito na interface gráfica do BitPulse Engine.

### Tabela de Decisão — Entrada de Dados e Circuitos

| Condição / Regra | CT01 | CT02 | CT03 | CT04 |
| :--- | :---: | :---: | :---: | :---: |
| **R1 — Porta Selecionada** | AND | OR | NOT | XOR |
| **R2 — Entrada A** | 1 | 0 | 1 | 1 |
| **R3 — Entrada B** | 1 | 0 | N/A | 1 |
| **Resultado Esperado (saída)** | 1 | 0 | 0 | 0 |

### Casos de Teste Derivados da Tabela de Decisão

* **CT01 — Validação da Regra R1 (AND)**
    * **Porta:** AND | **Entrada A:** 1 | **Entrada B:** 1
    * **Resultado esperado:** Bloco de resultado renderiza `"saida": 1`
* **CT02 — Validação da Regra R2 (OR)**
    * **Porta:** OR | **Entrada A:** 0 | **Entrada B:** 0
    * **Resultado esperado:** Bloco de resultado renderiza `"saida": 0`
* **CT03 — Validação da Regra R3 (NOT)**
    * **Porta:** NOT | **Entrada A:** 1 | **Entrada B:** (Oculto dinamicamente pela interface)
    * **Resultado esperado:** Bloco de resultado renderiza `"saida": 0`
* **CT04 — Validação da Regra R4 (XOR)**
    * **Porta:** XOR | **Entrada A:** 1 | **Entrada B:** 1
    * **Resultado esperado:** Bloco de resultado renderiza `"saida": 0`