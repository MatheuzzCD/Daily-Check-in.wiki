
---

### Pergunta 4 – Relatório do primeiro teste de API
**Link da página:**  
`https://github.com/seu-usuario/daily-checkin-senior/wiki/04-Relatorio-POST-Checkin`

**Conteúdo para a página:**
```markdown
# Relatório de Execução – `POST /api/checkin`

## Ambiente
| Item | Descrição |
|------|-----------|
| Ferramenta | Postman v10.24 |
| Base URL | `http://localhost:3333` |
| Data | 06/06/2026 |

## Casos de Teste

### CT01 – Token válido
- **Esperado:** 201 + `"Obrigado! Tenha um ótimo dia."`
- **Obtido:** 201 + `"Obrigado! Tenha um ótimo dia."`
- **Status:** ✅ Aprovado

**Evidência:**
```json
{
  "msg": "Obrigado! Tenha um ótimo dia.",
  "checkin": { "id": "cm9def456", "status": "CONFIRMED" }
}