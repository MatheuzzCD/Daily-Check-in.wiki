# Modelagem de Teste de Interface — Particionamento de Equivalência

## Interface: Botão "Estou bem"

### Partições de Equivalência

| Índice | Partição | Descrição | Resultado Esperado |
|--------|----------|-----------|---------------------|
| P1 | Check-in permitido | Usuário logado, nenhum check-in hoje | Botão clicável, mensagem de sucesso |
| P2 | Check-in já realizado | Usuário já fez check-in hoje | Botão desabilitado, mensagem de agradecimento |
| P3 | Offline | Dispositivo sem internet | Mensagem de espera e armazenamento local |

## Casos de Teste

**CT01 – Primeiro check-in do dia**  
- Ação: Clicar no botão "Estou bem"  
- Resultado: Mensagem `"Obrigado! Tenha um ótimo dia."` e botão desabilitado.

**CT02 – Tentativa de segundo check-in**  
- Ação: Tentar clicar novamente após CT01  
- Resultado: Mensagem `"Você já confirmou hoje. Obrigado!"` e botão permanece desabilitado.

**CT03 – Check-in offline**  
- Pré-condição: Simular offline (via DevTools)  
- Ação: Clicar no botão  
- Resultado: Mensagem `"Sem internet. Seu check-in será enviado quando a conexão voltar."`