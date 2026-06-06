# Implementação no Postman – `GET /api/checkin/today`

## Configuração
- **URL:** `http://localhost:3333/api/checkin/today`
- **Método:** GET
- **Headers:** `Authorization: Bearer {{token}}`

## Script da aba Tests

```javascript
// CT01 e CT02 - Token válido
pm.test("Status code 200", function () {
    pm.response.to.have.status(200);
});
pm.test("Resposta contém confirmed boolean", function () {
    var json = pm.response.json();
    pm.expect(json).to.have.property("confirmed");
    pm.expect(json.confirmed).to.be.a('boolean');
});

// CT03 - Token inválido
if (pm.request.headers.get("Authorization") === "Bearer token_invalido") {
    pm.test("Status code 403", function () {
        pm.response.to.have.status(403);
    });
    pm.test("Mensagem token inválido", function () {
        pm.expect(pm.response.json().msg).to.eql("Token inválido");
    });
}