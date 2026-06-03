# Implementação Postman API – 
## Endpoint

GET /api/checkin

## URL

http://localhost:3333/api/checkin

## Método

GET

## Configuração

Não enviar o header Authorization.

## Caso de Teste 01 — Token ausente

### Objetivo

Verificar se a API bloqueia requisições que não possuem token JWT de autenticação.

### Requisição

Método: GET

URL: http://localhost:3333/api/checkin

Headers:

Nenhum header de autenticação deve ser enviado.

### Resultado Esperado

Status Code: 401 Unauthorized

Exemplo de resposta:

```json
{
  "msg": "Token não fornecido"
}
```

## Script de Teste (Postman — Tests)

```javascript
pm.test("Status code deve ser 401", function () {
    pm.response.to.have.status(401);
});

pm.test("Mensagem de erro deve indicar token não fornecido", function () {
    var jsonData = pm.response.json();
    pm.expect(jsonData.msg).to.eql("Token não fornecido");
});
```
