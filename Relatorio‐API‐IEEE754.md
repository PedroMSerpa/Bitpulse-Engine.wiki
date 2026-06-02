# Relatório de Execução de Testes de API — `POST /ieee754`
* **Ferramenta:** Postman | **Ambiente:** Localhost | **Data:** 01/06/2026

### Resultados Obtidos
* **CT01 — Positivo (0.5)**: Status 200, retornou `"sinal": "0"`. [Aprovado ✅]
* **CT02 — Negativo (-3.14)**: Status 200, retornou `"sinal": "1"`. [Aprovado ✅]
* **CT03 — Valor Ausente**: Status 400, retornou `"Campo valor é obrigatório"`. [Aprovado ✅]
* **CT04 — Tipo Inválido**: Status 400, retornou `"Valor inválido. Informe um número decimal."`. [Aprovado ✅]

### Resumo Métrico
* **Executados:** 4 | **Passaram:** 4 | **Falharam:** 0