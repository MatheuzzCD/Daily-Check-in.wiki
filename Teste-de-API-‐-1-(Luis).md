## Técnica: Particionamento de Equivalência

Endpoint: POST /api/auth/register

### Partições de Equivalência — Campo role

| Índice / Partição / Descrição / Resultado Esperado 

======================================================
 P1 / Role válida RESPONDENTE | Cadastro com role RESPONDENTE | 201 — Cadastrado com sucesso |
 P2 / Role válida CUIDADOR | Cadastro com role CUIDADOR | 201 — Cadastrado com sucesso |
 P3 / Role ausente | Cadastro sem enviar o campo role | 201 — role padrão RESPONDENTE |

### Casos de Teste

**CT01 — Partição P1: Role RESPONDENTE**
```json
{
  "name": "Idoso Teste",
  "email": "idoso@teste.com",
  "password": "123456",
  "role": "RESPONDENTE"
}
```
Resultado esperado: 201 — token e dados do usuário retornados

**CT02 — Partição P2: Role CUIDADOR**
```json
{
  "name": "Cuidador Teste",
  "email": "cuidador@teste.com",
  "password": "123456",
  "role": "CUIDADOR"
}
```
Resultado esperado: 201 — token e dados do usuário retornados

**CT03 — Partição P3: Role ausente**
```json
{
  "name": "Sem Role",
  "email": "semrole@teste.com",
  "password": "123456"
}
```
Resultado esperado: 201 — role padrão RESPONDENTE