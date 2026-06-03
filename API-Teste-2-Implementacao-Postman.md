# Implementação no Postman

## URL

http://localhost:3333/api/checkin/today

## Método

GET

## Configuração

Não enviar o header Authorization.

## Script de Teste

```javascript
pm.test("Status code deve ser 401", function () {
    pm.response.to.have.status(401);
});

pm.test("Mensagem de erro deve indicar token não fornecido", function () {
    var jsonData = pm.response.json();
    pm.expect(jsonData.msg).to.eql("Token não fornecido");
});
```
