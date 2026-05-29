# Controle de Risco

Este documento detalha as ações de controle baseadas em testes automatizados e manuais, projetadas especificamente para mitigar os riscos de produto mapeados na análise FMEA.

---

## 🛠️ Ação de Controle: TF1

> 💡 **Objetivo:** Garantir a resiliência do aplicativo cliente contra falhas abruptas de infraestrutura de rede, impedindo quedas no sistema (*crashes*) e perda de dados críticos de saúde.

### Especificações do Teste

| Propriedade | Detalhes |
| :--- | :--- |
| **ID do Teste de Controle** | `TF1` |
| **Modo de Falha Controlado** | **F1** (Perda de conectividade local do aplicativo / Timeout da requisição) |
| **Tipo de Abordagem** | Teste de Caixa-Preta com simulação de falha de hardware/infraestrutura |

### Descrição Sucinta do Procedimento

O teste consiste em simular a ausência total de internet no dispositivo do **Respondente** (Idoso) no momento exato da interação principal. 

1. **Simulação da Falha:** O corte de tráfego de rede será induzido alternando o dispositivo para o *Modo Avião* ou aplicando um bloqueio de requisições (*Network Throttling/Disconnect*) via console de desenvolvedor.
2. **Ação:** Acionar o clique no botão **"Estou bem"**.
3. **Validação de Controle:** O sistema deve reter os dados do check-in localmente (cache/banco embarcado), disparar o tratamento de erro amigável na interface gráfica e impedir o fechamento inesperado (*crash*) da aplicação.