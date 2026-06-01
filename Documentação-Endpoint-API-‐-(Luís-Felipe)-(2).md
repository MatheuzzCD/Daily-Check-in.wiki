# Documentação do Endpoint — Teste de API 2

## Endpoint
POST /api/auth/login

## Descrição
Autentica um usuário existente no sistema. Verifica o email e a senha (hash bcrypt) e retorna um token JWT válido por 7 dias junto com os dados básicos do usuário.

## Requisição

**Headers**
 Key / Value 
===============
 Content-Type / application/json 

**Body**
```json
{
  "email": "string",
  "password": "string"
}
```

## Respostas

**200 — Login com sucesso**
```json
{
  "token": "eyJ...",
  "user": {
    "id": "cmpun...",
    "name": "Idoso Teste",
    "email": "idoso@teste.com",
    "role": "RESPONDENTE"
  }
}
```

**401 — Credenciais inválidas**
```json
{ "msg": "Credenciais inválidas" }
```

**500 — Erro interno**
```json
{ "error": "mensagem do erro" }
```