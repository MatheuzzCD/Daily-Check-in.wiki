## Endpoint
POST /api/auth/register

## Descrição
Responsável pelo cadastro de novos usuários no sistema. Cria o perfil correspondente (Respondente ou Cuidador) e retorna um token JWT válido por 7 dias.

## Requisição

**Headers**
 Key / Value 
===============
 Content-Type / application/json /

**Body**
```json
{
  "name": "string",
  "email": "string",
  "password": "string",
  "role": "RESPONDENTE" ou "CUIDADOR",
  "phone": "string (opcional)"
}
```

## Respostas

**201 — Cadastrado com sucesso**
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

**400 — E-mail já cadastrado**
```json
{ "msg": "E-mail já cadastrado" }
```

**500 — Erro interno**
```json
{ "error": "mensagem do erro" }
```