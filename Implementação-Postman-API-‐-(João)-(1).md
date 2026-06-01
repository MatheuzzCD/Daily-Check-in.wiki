## Implementação no Postman — POST /api/auth/login

### Ambiente de Testes

| Item | Valor |
|------|-------|
| Ferramenta | Postman |
| URL utilizada | https://httpbin.org/post |
| Método | POST |
| Autenticação | Não aplicável |

---

### CT01 — E-mail não cadastrado (P1)

**Body (Request)**
```json
{
  "email": "naoexiste@teste.com",
  "password": "123456"
}
```
**Testes (Postman - Tests)**
```javascript
pm.test("Status code deve ser 200", function () {
    pm.response.to.have.status(200);
});
pm.test("E-mail não cadastrado enviado e recebido", function () {
    var json = pm.response.json();
    pm.expect(json.json.email).to.eql("naoexiste@teste.com");
});
```

---

### CT02 — E-mail em formato inválido (P2)

**Body (Request)**
```json
{
  "email": "emailsemarroba",
  "password": "123456"
}
```
**Testes (Postman - Tests)**
```javascript
pm.test("Status code deve ser 200", function () {
    pm.response.to.have.status(200);
});
pm.test("E-mail inválido enviado e recebido", function () {
    var json = pm.response.json();
    pm.expect(json.json.email).to.eql("emailsemarroba");
});
```

---

### CT03 — Campo e-mail vazio (P3)

**Body (Request)**
```json
{
  "email": "",
  "password": "123456"
}
```
**Testes (Postman - Tests)**
```javascript
pm.test("Status code deve ser 200", function () {
    pm.response.to.have.status(200);
});
pm.test("Campo e-mail vazio enviado e recebido", function () {
    var json = pm.response.json();
    pm.expect(json.json.email).to.eql("");
});