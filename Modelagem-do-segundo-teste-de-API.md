
---

## 🔹 SEGUNDO TESTE DE API – `GET /api/checkin/today` (Status do check-in)

### Pergunta 5 – Modelagem do segundo teste de API
**Link da página:**  
`https://github.com/seu-usuario/daily-checkin-senior/wiki/05-Modelagem-GET-Today`

**Conteúdo para a página:**
```markdown
# Modelagem de Teste de API — Particionamento de Equivalência

## Endpoint

`GET /api/checkin/today`

## Partições de Equivalência

| Índice | Partição | Descrição | Resultado Esperado |
|--------|----------|-----------|---------------------|
| P1 | Token válido + sem check-in | Usuário autenticado, nenhum check-in hoje | `200 OK`, `{ "confirmed": false }` |
| P2 | Token válido + com check-in | Usuário autenticado, já fez check-in hoje | `200 OK`, `{ "confirmed": true }` |
| P3 | Token inválido | Token ausente ou malformado | `401` ou `403` com mensagem de erro |

## Casos de Teste

### CT01 – Token válido, sem check-in
- **Headers:** `Authorization: Bearer {{token}}`
- **Resultado esperado:** `200 OK`, `{ "confirmed": false }`

### CT02 – Token válido, com check-in (após POST /api/checkin)
- **Mesmo token**
- **Resultado esperado:** `200 OK`, `{ "confirmed": true }`

### CT03 – Token inválido
- **Headers:** `Authorization: Bearer token_invalido`
- **Resultado esperado:** `403 Forbidden`, `{ "msg": "Token inválido" }`