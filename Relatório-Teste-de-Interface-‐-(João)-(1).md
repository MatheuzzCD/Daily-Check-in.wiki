 Relatório de Testes — Tela de Login

Informações da execução

- Ferramenta: Robot Framework + SeleniumLibrary
- Navegador: Google Chrome
- Ambiente: Localhost
- URL: http://localhost:3000/login
- Data: 01/06/2026

---

 Casos de Teste e Evidências

| Caso de Teste | Resultado Esperado | Resultado Obtido | Status |
|--------------|-------------------|-----------------|--------|
| CT01 — Credenciais válidas | Acesso permitido | Acesso permitido | Aprovado |
| CT02 — E-mail não cadastrado | Credenciais inválidas | Credenciais inválidas | Aprovado |
| CT03 — Senha incorreta | Credenciais inválidas | Credenciais inválidas | Aprovado |
| CT04 — Campos vazios | Preencha todos os campos | Preencha todos os campos | Aprovado |



 Arquivos de Evidência

| Arquivo | Descrição | Link |
|---------|-----------|------|
| report.html | Resumo executivo da execução | [Abrir report.html](https://github.com/MatheuzzCD/Daily-Check-in/blob/main/tests/report.html) |
| log.html | Log detalhado da execução | [Abrir log.html](https://github.com/MatheuzzCD/Daily-Check-in/blob/main/tests/log.html) |
| output.xml | Resultado bruto da execução | [Abrir output.xml](https://github.com/MatheuzzCD/Daily-Check-in/blob/main/tests/output.xml) |

 Comando de execução utilizado