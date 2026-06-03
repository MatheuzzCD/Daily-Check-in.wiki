# Implementação Postman API – (Seu Nome) (1)

## Endpoint

GET /api/checkin

## URL

http://localhost:3333/api/checkin

## Método

GET

## Configuração dos Headers

| Key | Value |
|------|------|
| Authorization | Bearer {{token}} |

## Configuração

O token JWT deve ser obtido previamente através do endpoint de login e armazenado em uma variável de ambiente do Postman chamada **token**.

## Caso de Teste 01 — Token válido

### Objetivo

Verificar se um usuário autenticado consegue consultar corretamente os dados de check-in.

### Requisição

Método: GET

URL: http://localhost:3333/api/checkin

Headers:

| Key | Value |
|------|------|
| Authorization | Bearer {{token}} |

### Resultado Esperado

Status Code: 200 OK

Exemplo de resposta:

```json
{
  "confirmed": true
}
```

## Script de Teste (Postman — Tests)

```javascript
pm.test("Status code deve ser 200", function () {
    pm.response.to.have.status(200);
});

pm.test("Resposta deve conter campo confirmed", function () {
    var jsonData = pm.response.json();
    pm.expect(jsonData).to.have.property("confirmed");
});
```