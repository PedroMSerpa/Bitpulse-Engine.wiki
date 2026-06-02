# Modelagem de Teste de API — Tabela Verdade / Particionamento

* **Endpoint:** `POST /gate`

Para testar a lógica do simulador de circuitos diretamente na API, mapeamos as partições válidas e inválidas para os tipos de portas e bits aceitos pelo backend do BitPulse Engine.

### Partições e Entradas

| Índice | Campo / Contexto | Descrição do Cenário | Resultado Esperado |
| :--- | :--- | :--- | :--- |
| **P1** | `gate` inválido | Envio de um nome de porta não cadastrado (Ex: "NAND") | Erro 400 (Porta lógica inválida) |
| **P2** | `a` inválido | Entrada A com valor fora do domínio binário (Ex: 5) | Erro 400 (Entrada A inválida) |
| **P3** | Lógica AND (Válida) | Operação lógica AND com entradas binárias válidas (1, 1) | Sucesso 200 (Saída = 1) |
| **P4** | Lógica AND (Válida) | Operação lógica AND com entradas binárias válidas (1, 0) | Sucesso 200 (Saída = 0) |

### Casos de Teste Estruturados

* **CT01 — Partição P3: Porta AND com entradas válidas (1,1)**
```json
{
  "gate": "AND",
  "a": 1,
  "b": 1
}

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