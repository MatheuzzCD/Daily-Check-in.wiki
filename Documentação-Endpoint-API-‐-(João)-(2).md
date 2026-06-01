## Documentação da API — Registro de Check-in Diário

### Endpoint

`POST /api/checkin`

### Descrição

Registra a confirmação de bem-estar diário do respondente. Verifica se o usuário está autenticado e se já realizou check-in no dia atual.

### Requisição

**Headers**

| Key | Value |
|-----|-------|
| Content-Type | application/json |
| Authorization | Bearer token |

**Body**

| Campo | Tipo | Obrigatório | Descrição |
|-------|------|-------------|-----------|
| respondentId | string | sim | ID do usuário respondente |
| checkinTime | string | sim | Horário do check-in no formato HH:MM |

**Exemplo:**
```json
{
  "respondentId": "ckm1x2y3z",
  "checkinTime": "09:00"
}
```

### Respostas

**201 — Check-in registrado com sucesso**
```json
{
  "status": "sucesso",
  "mensagem": "Obrigado! Tenha um ótimo dia.",
  "dados": {
    "checkinId": "abc123",
    "respondentId": "ckm1x2y3z",
    "registradoEm": "2026-06-01T09:00:00Z"
  }
}
```

**409 — Check-in já realizado hoje**
```json
{
  "status": "erro",
  "mensagem": "Check-in já realizado hoje",
  "codigoErro": "CHECKIN_DUPLICADO"
}
```

**401 — Não autorizado**
```json
{
  "status": "erro",
  "mensagem": "Não autorizado",
  "codigoErro": "NAO_AUTORIZADO"
}
```

**500 — Erro interno**
```json
{
  "error": "mensagem do erro"
}
```