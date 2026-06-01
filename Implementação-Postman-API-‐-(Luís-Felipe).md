## Endpoint
POST http://localhost:3333/api/auth/register

## Configuração dos Headers
 Key / Value 
================
 Content-Type / application/json 

## Caso de Teste 01 — Role RESPONDENTE
**Body**
```json
{
  "name": "Idoso Teste",
  "email": "idoso2@teste.com",
  "password": "123456",
  "role": "RESPONDENTE"
}
```
**Resultado obtido:** 201 Created — token e dados do usuário retornados

## Caso de Teste 02 — Role CUIDADOR
**Body**
```json
{
  "name": "Cuidador Teste",
  "email": "cuidador@teste.com",
  "password": "123456",
  "role": "CUIDADOR"
}
```
**Resultado obtido:** 201 Created — token e dados do usuário retornados

## Caso de Teste 03 — Role ausente
**Body**
```json
{
  "name": "Sem Role",
  "email": "semrole2@teste.com",
  "password": "123456"
}
```
**Resultado obtido:** 201 Created — role padrão RESPONDENTE

## Scripts de Teste (Postman — Tests)
```javascript
pm.test("Status code deve ser 201", function () {
    pm.response.to.have.status(201);
});

pm.test("Deve retornar token", function () {
    var json = pm.response.json();
    pm.expect(json).to.have.property("token");
});

pm.test("Role padrao deve ser RESPONDENTE", function () {
    var json = pm.response.json();
    pm.expect(json.user.role).to.eql("RESPONDENTE");
});
```