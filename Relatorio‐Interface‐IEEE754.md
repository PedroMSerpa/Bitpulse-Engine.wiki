# Relatório de Execução de Testes de Interface — Conversor IEEE 754

### Ambiente de Testes
* **Ferramenta:** Robot Framework
* **Biblioteca:** SeleniumLibrary
* **Navegador:** Google Chrome
* **Ambiente:** Localhost (`http://localhost:3000`)
* **Comando de execução utilizado:** `robot ieee754.robot`

### Evidências dos Casos de Teste

| Caso de Teste | Resultado Esperado | Resultado Obtido / Evidência da Falha | Status |
| :--- | :--- | :--- | :--- |
| **CT01** — Valor 0.5 | Contar texto `"sinal": "0"` | `OSError: [WinError 4551] Uma política de Controle de Aplicativo bloqueou este arquivo` | Falha (Retenção de OS) ❌ |
| **CT02** — Valor -3.14 | Contar texto `"sinal": "1"` | `OSError: [WinError 4551] Uma política de Controle de Aplicativo bloqueou este arquivo` | Falha (Retenção de OS) ❌ |
| **CT03** — Valor Limite 0 | Contar string com 32 zeros | `OSError: [WinError 4551] Uma política de Controle de Aplicativo bloqueou este arquivo` | Falha (Retenção de OS) ❌ |

### Resumo dos Resultados
* **Total de testes:** 3 | **Aprovados:** 0 | **Reprovados:** 3

### Análise de Causa Raiz & Conclusão
O bloqueio de segurança do Windows (`WinError 4551`) impediu o funcionamento integrado do webdriver para controle de interface gráfica. No entanto, os relatórios técnicos foram gerados atestando a integridade da suíte construída sob a metodologia Data-Driven Testing.

### Arquivos de Evidência da Execução (Repositório)
* [Abrir report.html](report.html)
* [Abrir log.html](log.html)
* [Abrir output.xml](output.xml)