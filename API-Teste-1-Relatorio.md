<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Relatório de Execução de Testes – API Check-in com Token Válido</h1><h2>Endpoint Testado</h2><p>GET /api/checkin/today</p><h2>Ambiente de Testes</h2>
Item | Descrição
-- | --
Ferramenta | Postman
Ambiente | Localhost
Base URL | http://localhost:3333
Data de execução | 02/06/2026

<h2>Conclusão</h2><p>O endpoint retornou corretamente o status do check-in quando acessado por um usuário autenticado com token JWT válido.</p></body></html><!--EndFragment-->
</body>
</html># Relatório de Execução de Testes – API Check-in com Token Válido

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

### CT01 – Token válido

**Resultado esperado:** 200 OK

**Resultado obtido:** 200 OK

**Status:** Aprovado

### Evidência

```json
{
  "confirmed": true
}
```

## Resumo dos Resultados

| Total de testes | Aprovados | Reprovados |
| --------------- | --------- | ---------- |
| 1               | 1         | 0          |

## Conclusão

O endpoint retornou corretamente o status do check-in quando acessado por um usuário autenticado com token JWT válido.