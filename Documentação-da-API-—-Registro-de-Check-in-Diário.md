# Documentação da API — Registro de Check-in Diário

## Endpoint

`POST /api/checkin`

## Descrição

Registra o check-in do usuário autenticado para o dia atual. Apenas **um check-in por dia calendário** é permitido.

## Requisição

### Headers

| Key | Value | Obrigatório |
|-----|-------|-------------|
| Authorization | Bearer `<token JWT>` | Sim |
| Content-Type | application/json | Sim |

### Body

`{}` (vazio) – opcional.

## Respostas

### 201 – Sucesso
```json
{ "msg": "Obrigado! Tenha um ótimo dia.", "checkin": { "id": "...", "status": "CONFIRMED" } }