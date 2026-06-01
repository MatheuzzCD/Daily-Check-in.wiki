# Implementação no Postman — Teste de API 2

## Endpoint
POST http://localhost:3333/api/auth/login

## Configuração dos Headers
 Key / Value 
=============
 Content-Type / application/json 

## Caso de Teste 01 — Credenciais válidas
**Body**
```json
{
  "email": "idoso@teste.com",
  "password": "123456"
}
```
**Scripts de Teste**
```javascript
pm.test("Status code deve ser 200", function () {
    pm.response.to.have.status(200);
});
pm.test("Deve retornar token", function () {
    var json = pm.response.json();
    pm.expect(json).to.have.property("token");
});
pm.test("Deve retornar nome do usuario", function () {
    var json = pm.response.json();
    pm.expect(json.user.name).to.eql("Idoso Teste");
});
```
**Resultado obtido:** 200 OK — token e nome do usuário retornados

## Caso de Teste 02 — Email não cadastrado
**Body**
```json
{
  "email": "naoexiste@teste.com",
  "password": "123456"
}
```
**Scripts de Teste**
```javascript
pm.test("Status code deve ser 401", function () {
    pm.response.to.have.status(401);
});
pm.test("Mensagem de credenciais invalidas", function () {
    var json = pm.response.json();
    pm.expect(json.msg).to.eql("Credenciais inválidas");
});
```
**Resultado obtido:** 401 Unauthorized — Credenciais inválidas

## Caso de Teste 03 — Senha incorreta
**Body**
```json
{
  "email": "idoso@teste.com",
  "password": "senhaerrada"
}
```
**Scripts de Teste**
```javascript
pm.test("Status code deve ser 401", function () {
    pm.response.to.have.status(401);
});
pm.test("Mensagem de credenciais invalidas", function () {
    var json = pm.response.json();
    pm.expect(json.msg).to.eql("Credenciais inválidas");
});
```
**Resultado obtido:** 401 Unauthorized — Credenciais inválidas