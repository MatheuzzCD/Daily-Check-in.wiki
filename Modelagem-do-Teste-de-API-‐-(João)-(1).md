## Modelagem de Teste de API — Partição de Equivalência

**Endpoint:** POST /api/auth/login

### Partições de Equivalência — Validação de E-mail no Login

| Índice | Partição | Descrição | Resultado Esperado |
|--------|----------|-----------|-------------------|
| P1 | E-mail não cadastrado | E-mail em formato válido mas não existe no sistema | 401 — Credenciais inválidas |
| P2 | E-mail em formato inválido | E-mail sem @ ou domínio incorreto | 400 — Dados inválidos |
| P3 | Campo e-mail vazio | Requisição enviada sem o campo e-mail | 400 — Campos obrigatórios ausentes |

### Casos de Teste

**CT01 — E-mail não cadastrado (P1)**
```json
{
  "email": "naoexiste@teste.com",
  "password": "123456"
}
```
Resultado esperado: 401 — Credenciais inválidas

**CT02 — E-mail em formato inválido (P2)**
```json
{
  "email": "emailsemarroba",
  "password": "123456"
}
```
Resultado esperado: 400 — Dados inválidos

**CT03 — Campo e-mail vazio (P3)**
```json
{
  "email": "",
  "password": "123456"
}
```
Resultado esperado: 400 — Campos obrigatórios ausentes