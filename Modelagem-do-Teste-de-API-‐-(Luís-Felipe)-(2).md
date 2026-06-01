# Modelagem — Teste de API 2

## Técnica: Particionamento de Equivalência

**Endpoint:** POST /api/auth/login

### Partições de Equivalência — Credenciais de Login

 Índice / Partição / Descrição / Resultado Esperado 
====================================================
 P1 / Credenciais válidas / Email e senha corretos e cadastrados / 200 — Token e dados do usuário 
 P2 / Email não cadastrado / Email que não existe no banco / 401 — Credenciais inválidas 
 P3 / Senha incorreta / Email existente mas senha errada / 401 — Credenciais inválidas

### Casos de Teste

**CT01 — Partição P1: Credenciais válidas**
```json
{
  "email": "idoso@teste.com",
  "password": "123456"
}
```
Resultado esperado: 200 — token JWT e objeto user com name, email, role

**CT02 — Partição P2: Email não cadastrado**
```json
{
  "email": "naoexiste@teste.com",
  "password": "123456"
}
```
Resultado esperado: 401 — `{ "msg": "Credenciais inválidas" }`

**CT03 — Partição P3: Senha incorreta**
```json
{
  "email": "idoso@teste.com",
  "password": "senhaerrada"
}
```
Resultado esperado: 401 — `{ "msg": "Credenciais inválidas" }`