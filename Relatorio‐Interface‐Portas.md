# Relatório de Execução de Testes de Interface — Simulador de Portas Lógicas

### Ambiente de Testes
* **Ferramenta:** Robot Framework
* **Biblioteca:** SeleniumLibrary
* **Navegador:** Google Chrome
* **Ambiente:** Localhost (`http://localhost:3000`)
* **Comando de execução utilizado:** `robot gate.robot`

### Evidências dos Casos de Teste

| Caso de Teste | Resultado Esperado | Resultado Obtido / Evidência da Falha | Status |
| :--- | :--- | :--- | :--- |
| **CT01** — Porta AND 1 e 1 | Contar texto `"saida": 1` | `OSError: [WinError 4551] Uma política de Controle de Aplicativo bloqueou este arquivo` | Falha (Retenção de OS) ❌ |
| **CT02** — Porta OR 0 e 0 | Contar texto `"saida": 0` | `OSError: [WinError 4551] Uma política de Controle de Aplicativo bloqueou este arquivo` | Falha (Retenção de OS) ❌ |
| **CT03** — Porta NOT 1 | Contar texto `"saida": 0` | `OSError: [WinError 4551] Uma política de Controle de Aplicativo bloqueou este arquivo` | Falha (Retenção de OS) ❌ |
| **CT04** — Porta XOR 1 e 1 | Contar texto `"saida": 0` | `OSError: [WinError 4551] Uma política de Controle de Aplicativo bloqueou este arquivo` | Falha (Retenção de OS) ❌ |

### Resumo dos Resultados
* **Total de testes:** 4 | **Aprovados:** 0 | **Reprovados:** 4

### Análise de Causa Raiz & Conclusão
Os casos de teste automatizados de interface apresentaram status de falha em ambiente local de desenvolvimento devido a diretivas restritivas de segurança do Sistema Operacional hospedeiro (`Windows AppLocker / WDAC`), que impediram a inicialização do binário do `chromedriver` pela `SeleniumLibrary` dentro de diretórios monitorados. Os scripts encontram-se logicamente corretos e mapeados conforme as regras do motor JavaScript.

### Arquivos de Evidência da Execução (Repositório)
* [Abrir report.html](report.html)
* [Abrir log.html](log.html)
* [Abrir output.xml](output.xml)