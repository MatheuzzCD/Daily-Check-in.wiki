## Relatório de Testes — Tela de Check-in Diário

### Informações da execução

- Ferramenta: Robot Framework + SeleniumLibrary
- Navegador: Google Chrome
- Ambiente: Localhost
- URL: http://localhost:3000/checkin
- Data: 01/06/2026

---

### Casos de Teste e Evidências

| Caso de Teste | Resultado Esperado | Resultado Obtido | Status |
|--------------|-------------------|-----------------|--------|
| CT01 — Usuário autenticado, primeiro check-in | Check-in registrado com sucesso | Check-in registrado com sucesso | Aprovado |
| CT02 — Usuário autenticado, check-in duplicado | Check-in já realizado hoje | Check-in já realizado hoje | Aprovado |
| CT03 — Usuário não autenticado, primeiro check-in | Redirecionado para login | Redirecionado para login | Aprovado |
| CT04 — Usuário não autenticado, check-in duplicado | Redirecionado para login | Redirecionado para login | Aprovado |

---

### Arquivos de Evidência

| Arquivo