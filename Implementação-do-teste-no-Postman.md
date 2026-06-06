
---

### Pergunta 3 – Implementação do teste no Postman (primeiro API)
**Link da página:**  
`https://github.com/seu-usuario/daily-checkin-senior/wiki/03-Implementacao-POST-Checkin`

**Conteúdo para a página:**
```markdown
# Implementação no Postman – `POST /api/checkin`

## Configuração padrão
- **URL:** `http://localhost:3333/api/checkin`
- **Método:** POST
- **Headers:** `Content-Type: application/json`, `Authorization: Bearer {{token}}`

## Autenticação
Obter token via `POST /api/auth/login` com `{ "email": "idoso@teste.com", "password": "123456" }` e armazenar em `{{token}}`.

## Script da aba Tests

```javascript
// CT01 - Token válido (primeiro check-in)
pm.test("Status code deve ser 201", function () {
    pm.response.to.have.status(201);
});
pm.test("Mensagem de sucesso", function () {
    var json = pm.response.json();
    pm.expect(json.msg).to.eql("Obrigado! Tenha um ótimo dia.");
});

// CT02 - Token inválido (403)
if (pm.request.headers.get("Authorization") === "Bearer token_invalido") {
    pm.test("Status code 403", function () {
        pm.response.to.have.status(403);
    });
    pm.test("Mensagem de token inválido", function () {
        pm.expect(pm.response.json().msg).to.eql("Token inválido");
    });
}

// Token ausente (401) – remover header Authorization
pm.test("Status code 401 para token ausente", function () {
    if (!pm.request.headers.has("Authorization")) {
        pm.response.to.have.status(401);
        pm.expect(pm.response.json().msg).to.eql("Token não fornecido");
    }
});