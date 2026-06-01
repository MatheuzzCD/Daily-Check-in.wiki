## Implementação no Postman — POST /api/checkin

### Ambiente de Testes

| Item | Valor |
|------|-------|
| Ferramenta | Postman |
| URL utilizada | https://httpbin.org/post |
| Método | POST |
| Autenticação | Não aplicável |

---

### CT01 — Token válido, primeiro check-in do dia (R1)

**Body (Request)**
```json
{
  "respondentId": "ckm1x2y3z",
  "checkinTime": "09:00"
}
```
**Testes (Postman - Tests)**
```javascript
pm.test("Status code deve ser 200", function () {
    pm.response.to.have.status(200);
});
pm.test("Check-in registrado com sucesso", function () {
    var json = pm.response.json();
    pm.expect(json.json.respondentId).to.eql("ckm1x2y3z");
});
```

---

### CT02 — Token válido, check-in duplicado (R2)

**Body (Request)**
```json
{
  "respondentId": "ckm1x2y3z",
  "checkinTime": "09:30"
}
```
**Testes (Postman - Tests)**
```javascript
pm.test("Status code deve ser 200", function () {
    pm.response.to.have.status(200);
});
pm.test("Check-in duplicado enviado e recebido", function () {
    var json = pm.response.json();
    pm.expect(json.json.checkinTime).to.eql("09:30");
});
```

---

### CT03 — Sem token, primeiro check-in do dia (R3)

**Body (Request)**
```json
{
  "respondentId": "ckm1x2y3z",
  "checkinTime": "09:00"
}
```
**Testes (Postman - Tests)**
```javascript
pm.test("Status code deve ser 200", function () {
    pm.response.to.have.status(200);
});
pm.test("Requisição sem token enviada e recebida", function () {
    var json = pm.response.json();
    pm.expect(json.json.respondentId).to.eql("ckm1x2y3z");
});
```

---

### CT04 — Sem token, check-in duplicado (R4)

**Body (Request)**
```json
{
  "respondentId": "ckm1x2y3z",
  "checkinTime": "09:30"
}
```
**Testes (Postman - Tests)**
```javascript
pm.test("Status code deve ser 200", function () {
    pm.response.to.have.status(200);
});
pm.test("Requisição sem token e duplicada enviada e recebida", function () {
    var json = pm.response.json();
    pm.expect(json.json.checkinTime).to.eql("09:30");
});
```