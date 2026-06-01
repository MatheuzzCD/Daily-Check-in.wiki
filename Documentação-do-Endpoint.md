```markdown
# Documentação da API — Autenticação de Usuário

## Endpoint

`POST /api/auth/login`

## Descrição

Responsável por autenticar um usuário (respondente ou cuidador) no sistema e retornar um token JWT para acesso às demais rotas protegidas.

## Requisição

### Headers

| Key               | Value               |
|-------------------|---------------------|
| Content-Type      | application/json    |

### Body (formato JSON)

| Campo      | Tipo   | Obrigatório | Descrição                          |
|------------|--------|-------------|------------------------------------|
| email      | string | sim         | E-mail do usuário cadastrado       |
| password   | string | sim         | Senha do usuário                   |

**Exemplo:**
```json
{
  "email": "idoso@teste.com",
  "password": "123456"
}
200 — Autenticado com sucesso
json
{
  "token": "eyJhbGciOiJIUzI1NiIs...",
  "user": {
    "id": "ckm1x2y3z",
    "name": "Idoso Teste",
    "email": "idoso@teste.com",
    "role": "RESPONDENTE"
  }
}
401 — Credenciais inválidas
json
{
  "msg": "Credenciais inválidas"
}
500 — Erro interno do servidor
json
{
  "error": "mensagem do erro"
}
Exemplo de uso com cURL
bash
curl -X POST http://localhost:3333/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"idoso@teste.com","password":"123456"}'

contribuição - gustavo