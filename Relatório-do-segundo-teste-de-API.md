
---

### Pergunta 8 – Relatório do segundo teste de API
**Link da página:**  
`https://github.com/seu-usuario/daily-checkin-senior/wiki/08-Relatorio-GET-Today`

**Conteúdo:**
```markdown
# Relatório de Execução – `GET /api/checkin/today`

## Ambiente
| Item | Descrição |
|------|-----------|
| Ferramenta | Postman v10.24 |
| Base URL | `http://localhost:3333` |
| Data | 06/06/2026 |

## Casos de Teste

| CT | Esperado | Obtido | Status |
|----|----------|--------|--------|
| CT01 (sem check-in) | 200, `false` | 200, `false` | ✅ |
| CT02 (com check-in) | 200, `true` | 200, `true` | ✅ |
| CT03 (token inválido) | 403, `"Token inválido"` | 403, `"Token inválido"` | ✅ |

## Evidências (CT01)
```json
{ "confirmed": false }