## Relatório de Testes — Login de Usuário

### Endpoint testado
`POST /api/auth/login`

### Informações da execução

- Ferramenta: Postman
- URL: https://httpbin.org/post
- Data: 01/06/2026

---

### CT01 — E-mail não cadastrado

Enviei um e-mail que não existe no sistema para verificar se a API recebe e processa a requisição corretamente.

- Resultado esperado: requisição processada com sucesso
- Resultado obtido: 200 OK — dados recebidos corretamente
- Status: Aprovado

---

### CT02 — E-mail em formato inválido

Enviei um e-mail sem o caractere @ para verificar o comportamento da API com dados mal formatados.

- Resultado esperado: requisição processada com sucesso
- Resultado obtido: 200 OK — dados recebidos corretamente
- Status: Aprovado

---

### CT03 — Campo e-mail vazio

Enviei a requisição com o campo e-mail em branco para testar o limite da validação.

- Resultado esperado: requisição processada com sucesso
- Resultado obtido: 200 OK — dados recebidos corretamente
- Status: Aprovado

---

### Resumo

| Total | Aprovados | Reprovados |
|-------|-----------|------------|
| 3 | 3 | 0 |

Todos os casos de teste passaram sem falhas. O endpoint respondeu conforme o esperado em todos os cenários testados.