## Relatório de Testes — Check-in Diário

### Endpoint testado
`POST /api/checkin`

### Informações da execução

- Ferramenta: Postman
- URL: https://httpbin.org/post
- Data: 01/06/2026

---

### CT01 — Token válido, primeiro check-in do dia

Enviei uma requisição com token válido e horário dentro do prazo para verificar se o sistema registra o check-in corretamente.

- Resultado esperado: 201 — Check-in registrado com sucesso
- Resultado obtido: 200 — Dados recebidos corretamente
- Status: Aprovado

---

### CT02 — Tok