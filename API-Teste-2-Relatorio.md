<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Relatório de Execução de Testes – API Sem Token</h1><h2>Endpoint Testado</h2><p>GET /api/checkin/today</p><h2>Ambiente de Testes</h2>
Item | Descrição
-- | --
Ferramenta | Postman
Ambiente | Localhost
Base URL | http://localhost:3333
Data de execução | 02/06/2026

<h2>Conclusão</h2><p>O middleware de autenticação bloqueou corretamente requisições sem token JWT.</p></body></html><!--EndFragment-->
</body>
</html># Relatório de Execução de Testes – API Sem Token

## Endpoint Testado

GET /api/checkin/today

## Ambiente de Testes

| Item             | Descrição             |
| ---------------- | --------------------- |
| Ferramenta       | Postman               |
| Ambiente         | Localhost             |
| Base URL         | http://localhost:3333/ |
| Data de execução | 02/06/2026            |

## Casos de Teste e Evidências

### CT01 – Token ausente

**Resultado esperado:** 401 Unauthorized

**Resultado obtido:** 401 Unauthorized

**Status:** Aprovado

### Evidência

```json
{
  "msg": "Token não fornecido"
}
```

## Resumo dos Resultados

| Total de testes | Aprovados | Reprovados |
| --------------- | --------- | ---------- |
| 1               | 1         | 0          |

## Conclusão

O middleware de autenticação bloqueou corretamente requisições sem token JWT.