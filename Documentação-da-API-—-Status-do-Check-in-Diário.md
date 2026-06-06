# Documentação da API — Status do Check-in Diário

## Endpoint

`GET /api/checkin/today`

## Descrição

Retorna um booleano indicando se o usuário autenticado já realizou o check-in no dia atual.

## Requisição

### Headers

| Key | Value | Obrigatório |
|-----|-------|-------------|
| Authorization | Bearer `<token JWT>` | Sim |

### Body

Não aplicável.

## Respostas

### 200 – Sucesso
```json
{ "confirmed": true }  // ou false