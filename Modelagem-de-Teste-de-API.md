# Modelagem de Teste de API — Particionamento de Equivalência

## Endpoint

`POST /api/auth/login`

## Partições de Equivalência — Credenciais de Login

| Índice | Partição                | Descrição                                   | Resultado Esperado          |
|--------|-------------------------|---------------------------------------------|-----------------------------|
| P1     | Credenciais válidas     | E-mail e senha corretos                     | 200 OK + token JWT          |
| P2     | Senha inválida          | E-mail correto, senha errada                | 401 Unauthorized            |
| P3     | E-mail inexistente      | E-mail não cadastrado, qualquer senha       | 401 Unauthorized            |

## Casos de Teste

### CT01 — Partição P1: Credenciais válidas

**Request Body:**
```json
{
  "email": "idoso@teste.com",
  "password": "123456"
}

###CT02 — Partição P2: Senha inválida
Request Body:

json
{
  "email": "idoso@teste.com",
  "password": "senha_errada"
}
###CT03 — Partição P3: E-mail inexistente
Request Body:

json
{
  "email": "naoexiste@teste.com",
  "password": "123456"
}
Resultado esperado: 401 Unauthorized com mensagem "Credenciais inválidas".

contribuição - gustavo