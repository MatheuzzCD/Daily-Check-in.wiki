
---

## 🔹 PRIMEIRO TESTE DE INTERFACE – Tela de Login

### Pergunta 9 – Modelagem do primeiro teste de interface
**Link da página:**  
`https://github.com/seu-usuario/daily-checkin-senior/wiki/09-Modelagem-Login-UI`

**Conteúdo:**
```markdown
# Modelagem de Teste de Interface — Tabela de Decisão

## Interface: Login

### Tabela de Decisão

| Condição / Regra | CT01 | CT02 | CT03 |
|------------------|------|------|------|
| C1 – Email preenchido | S | S | S |
| C2 – Senha preenchida | S | S | S |
| C3 – Credenciais válidas | S | N | S |
| C4 – Campo vazio | N | N | N |
| Resultado esperado | Redireciona p/ home | Mensagem "Falha no login" | Mensagem "Falha no login" |

### Casos de Teste

**CT01 – Login válido**  
- Email: `idoso@teste.com`  
- Senha: `123456`  
- Resultado: Redirecionamento para página principal (botão "Estou bem")

**CT02 – Senha inválida**  
- Email: `idoso@teste.com`  
- Senha: `senha_errada`  
- Resultado: Mensagem de erro "Falha no login"

**CT03 – E-mail inexistente**  
- Email: `naoexiste@teste.com`  
- Senha: `123456`  
- Resultado: Mensagem de erro "Falha no login"