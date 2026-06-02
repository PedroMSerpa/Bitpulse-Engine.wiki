# Modelagem de Teste Web — Particionamento de Equivalência e Valores Limite

A técnica de **Particionamento de Equivalência** foca em dividir as classes de dados de entrada do campo `#valor` do conversor IEEE 754 por classes de sinais matemáticos e o valor neutro limite (zero):

### Particionamento de Equivalência

| Índice | Partição / Domínio de Entrada | Classe do Cenário | Resultado Esperado na Tela |
| :--- | :--- | :--- | :--- |
| **P1** | Número Decimal Positivo | Equivalência de Sinal Positivo | JSON renderizado com `"sinal": "0"` |
| **P2** | Número Decimal Negativo | Equivalência de Sinal Negativo | JSON renderizado com `"sinal": "1"` |
| **P3** | Valor Limite Neutro (Zero) | Fronteira / Valor Limite | Cadeia binária com 32 zeros consecutivos |

### Casos de Teste Derivados da Modelagem

* **CT01 — Teste da Classe Positiva (P1)**
    * **Valor Informado:** 0.5
    * **Resultado esperado:** Presença de `"sinal": "0"` na caixa de logs da tela.
* **CT02 — Teste da Classe Negativa (P2)**
    * **Valor Informado:** -3.14
    * **Resultado esperado:** Presença de `"sinal": "1"` na caixa de logs da tela.
* **CT03 — Teste do Valor Limite Neutro (P3)**
    * **Valor Informado:** 0
    * **Resultado esperado:** Atributo `"binario32"` contendo exatamente `32` zeros.