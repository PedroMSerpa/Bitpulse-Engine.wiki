# Relatório de Execução de Testes de API — `POST /gate`
* **Ferramenta:** Postman | **Ambiente:** Localhost | **Data:** 01/06/2026

### Casos de Teste e Evidências
* **CT01 — Sucesso (AND 1,1)**: Retornou Status `200 OK` e `"saida": 1`. [Aprovado ✅]
* **CT02 — Sucesso (AND 1,0)**: Retornou Status `200 OK` e `"saida": 0`. [Aprovado ✅]
* **CT03 — Porta Inválida**: Retornou Status `400 Bad Request` com mensagem `"Porta lógica inválida"`. [Aprovado ✅]
* **CT04 — Bit Inválido**: Retornou Status `400 Bad Request` com mensagem `"Entrada A inválida. Use 0 ou 1."`. [Aprovado ✅]

### Resumo
| Total | Aprovados | Reprovados |
| :--- | :--- | :--- |
| 4 | 4 | 0 |