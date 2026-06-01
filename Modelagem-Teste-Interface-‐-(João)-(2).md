## Modelagem de Teste de Interface — Partição de Equivalência

**Funcionalidade:** Botão de Check-in Diário

### Descrição

Teste do comportamento da interface ao acionar o botão de check-in, aplicando a técnica de Partição de Equivalência para identificar classes de entrada válidas e inválidas.

### Partições de Equivalência

| Classe | Condição | Tipo |
|--------|----------|------|
| C1 | Usuário autenticado e dentro do horário permitido | Válida |
| C2 | Usuário autenticado fora do horário permitido | Inválida |
| C3 | Usuário não autenticado | Inválida |

### Casos de Teste

**CT01 — Usuário autenticado, dentro do horário (C1)**
- Pré-condição: Usuário logado, horário entre 06:00 e 12:00
- Ação: Clicar no botão de check-in
- Resultado esperado: Mensagem de confirmação exibida na tela

**CT02 — Usuário autenticado, fora do horário (C2)**
- Pré-condição: Usuário logado, horário fora da janela permitida
- Ação: Clicar no botão de check-in
- Resultado esperado: Mensagem de erro "Fora do horário permitido"

**CT03 — Usuário não autenticado (C3)**
- Pré-condição: Usuário não logado
- Ação: Tentar acessar a tela de check-in
- Resultado esperado: Redirecionamento para tela de login