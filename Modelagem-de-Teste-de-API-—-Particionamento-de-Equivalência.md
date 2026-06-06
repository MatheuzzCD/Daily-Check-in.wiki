# Modelagem de Teste de API — Particionamento de Equivalência

## Endpoint

`POST /api/checkin`

## Partições de Equivalência

| Índice | Partição | Descrição | Resultado Esperado |
|--------|----------|-----------|---------------------|
| P1 | Token válido + primeiro check-in do dia | Usuário autenticado envia token JWT válido e ainda não fez check-in hoje | `201 Created` + `"Obrigado! Tenha um ótimo dia."` |
| P2 | Token inválido | Token JWT ausente, malformado ou expirado | `401 Unauthorized` (token ausente) ou `403 Forbidden` (token inválido) |

## Casos de Teste

### CT01 – Partição P1: Token válido
- **Requisição:** `POST /api/checkin` com header `Authorization: Bearer {{token}}`
- **Body:** `{}`
- **Resultado esperado:** `201 Created`, `{ "msg": "Obrigado! Tenha um ótimo dia.", "checkin": {...} }`

### CT02 – Partição P2: Token inválido
- **Requisição:** `POST /api/checkin` com header `Authorization: Bearer token_invalido` (ou sem header)
- **Body:** `{}`
- **Resultado esperado:** `401 Unauthorized` (token ausente) ou `403 Forbidden` (token inválido), com mensagem adequada.