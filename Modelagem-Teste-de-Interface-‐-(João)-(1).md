## Modelagem de Teste de Interface — Partição de Equivalência

**Tela testada:** Tela de Login

### Partições de Equivalência — Campos de Login

| Índice | Partição | Descrição | Resultado Esperado |
|--------|----------|-----------|-------------------|
| P1 | Credenciais válidas | E-mail e senha corretos e cadastrados | Acesso permitido, redireciona para home |
| P2 | E-mail não cadastrado | E-mail em formato válido mas não existe no sistema | Mensagem de erro: Credenciais inválidas |
| P3 | Senha incorreta | E-mail válido mas senha não corresponde | Mensagem de erro: Credenciais inválidas |
| P4 | Campos vazios | Um ou ambos os campos enviados em branco | Mensagem de erro: Preencha todos os campos |

### Casos de Teste

**CT01 — Credenciais válidas (P1)**

| Campo | Valor |
|-------|-------|
| E-mail | idoso@teste.com |
| Senha | 123456 |

Resultado esperado: Acesso permitido, redireciona para a tela inicial.

---

**CT02 — E-mail não cadastrado (P2)**

| Campo | Valor |
|-------|-------|
| E-mail | naoexiste@teste.com |
| Senha | 123456 |

Resultado esperado: Mensagem de erro — Credenciais inválidas.

---

**CT03 — Senha incorreta (P3)**

| Campo | Valor |
|-------|-------|
| E-mail | idoso@teste.com |
| Senha | senhaerrada |

Resultado esperado: Mensagem de erro — Credenciais inválidas.

---

**CT04 — Campos vazios (P4)**

| Campo | Valor |
|-------|-------|
| E-mail | (vazio) |
| Senha | (vazio) |

Resultado esperado: Mensagem de erro — Preencha