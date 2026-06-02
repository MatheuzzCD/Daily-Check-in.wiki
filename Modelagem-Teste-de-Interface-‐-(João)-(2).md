## Modelagem de Teste de Interface — Tabela de Decisão

**Tela testada:** Tela de Check-in Diário

### Descrição

Teste do comportamento da tela de check-in considerando duas condições:
se o usuário está autenticado e se já realizou check-in no dia atual.

### Tabela de Decisão

| Condição / Regra | CT01 | CT02 | CT03 | CT04 |
|-----------------|------|------|------|------|
| R1 — Usuário autenticado | S | S | N | N |
| R2 — Check-in já realizado hoje | N | S | N | S |
| Resultado esperado | Check-in registrado | Check-in já realizado hoje | Redirecionado para login | Redirecionado para login |

### Casos de Teste

**CT01 — Usuário autenticado, primeiro check-in do dia**

| Campo | Valor |
|-------|-------|
| Token | válido |
| Check-in anterior | não realizado |

Resultado esperado: Mensagem — Check-in registrado com sucesso.

---

**CT02 — Usuário autenticado, check-in duplicado**

| Campo | Valor |
|-------|-------|
| Token | válido |
| Check-in anterior | já realizado hoje |

Resultado esperado: Mensagem — Check-in já realizado hoje.

---

**CT03 — Usuário não autenticado, primeiro check-in**

| Campo | Valor |
|-------|-------|
| Token | ausente |
| Check-in anterior | não realizado |

Resultado esperado: Sistema redireciona para a tela de login.

---

**CT04 — Usuário não autenticado, check-in duplicado**

| Campo | Valor |
|-------|-------|
| Token | ausente |
| Check-in anterior | já realizado hoje |

Resultado esperado: Sistema redireciona para a tela de login.