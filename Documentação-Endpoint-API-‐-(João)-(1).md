## Documentação da API — Autenticação de Usuário

### Endpoint

`POST /api/auth/login`

### Descrição

Responsável por autenticar um usuário (respondente ou cuidador) no sistema e retornar um token JWT para acesso às demais rotas protegidas.

### Requisição

**Headers**

| Key | Value |
|-----|-------|
| Content-Type | application/json |

**Body (formato JSON)**

| Campo | Tipo | Obrigatório | Descrição |
|-------|------|-------------|-----------|
| email | string | sim | E-mail do usuário cadastrado |
| password | string | sim | Senha do usuário |

**Exemplo:**
```json
{
  "email": "idoso@teste.com",
  "password": "123456"
}
```

### Respostas

**200 — Autenticado com sucesso**
```json
{
  "token": "eyJhbGciOiJIUzI1NiIs...",
  "user": {
    "id": "ckm1x2y3z",
    "name": "Idoso Teste",
    "email": "idoso@teste.com",
    "role": "RESPONDENTE"
  }
}
```

**401 — Credenciais inválidas**
```json
{
  "msg": "Credenciais inválidas"
}
```

**400 — Campos obrigatórios ausentes**
```json
{
  "error": "Campos obrigatórios ausentes"
}
```

**500 — Erro interno do servidor**
```json
{
  "error": "mensagem do erro"
}
```