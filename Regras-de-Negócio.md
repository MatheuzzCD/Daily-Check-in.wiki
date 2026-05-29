# Engenharia de Requisitos: Regras de Negócio

Este documento estabelece as premissas, restrições e diretrizes operacionais que governam o comportamento do sistema de Check-in Diário, servindo como base para o desenvolvimento e a modelagem de testes.

---

## 👥 1. Escopo de Usuários e Autenticação

### `RN1` - Perfis de Acesso Permitidos
O sistema deve restringir o cadastro de contas a apenas duas categorias de perfis:
* **Respondente:** Usuário final alvo do monitoramento (Idoso), cuja única atribuição ativa é a execução e confirmação dos check-ins agendados.
* **Cuidador:** Usuário responsável pela supervisão (Familiar/Responsável), habilitado a visualizar o histórico de status, receber alertas de emergência e gerenciar configurações.

### `RN2` - Vinculação e Atrelação de Contas
A conexão de monitoramento entre um Cuidador e um Respondente é realizada estritamente em duas etapas:
1. O **Cuidador** deve inserir o identificador único (ID) gerado pelo perfil do Respondente.
2. O **Respondente** deve fornecer autorização explícita em sua interface para consolidar o vínculo antes que qualquer dado seja compartilhado.

---

## ⏱️ 2. Protocolo de Tempo e Agendamento

### `RN3` - Flexibilidade do Horário de Check-in
O horário limite para a realização do check-in diário regular deve ser configurável de forma individualizada, permitindo adaptação à rotina de cada Respondente.

### `RN4` - Janela de Tolerância Primária
Caso o Respondente não efetue a confirmação até o horário limite estabelecido na `RN3`, o sistema deve reter o disparo de alarmes de emergência por uma janela fixa de **20 minutos**, caracterizando um atraso moderado antes de acionar o próximo nível do protocolo.

### `RN5` - Protocolo de Segunda Chamada (Opcional)
Se a funcionalidade de "2ª Chamada" estiver ativa no painel de configurações do Cuidador, o término da tolerância primária (`RN4`) disparará uma notificação de cobrança secundária ao Respondente. Uma nova janela de **20 minutos** será concedida antes que o sistema decrete a ausência definitiva de resposta e emita o alerta de emergência.

---

## 📡 3. Integração e Comunicação

### `RN6` - Obrigatoriedade de Canais de Comunicação externos
Para ativar o monitoramento ativo, o perfil do Respondente deve possuir obrigatoriamente a vinculação de ao menos um Cuidador que possua um canal de comunicação digital válido e homologado (Ex: e-mail ativo, número de WhatsApp ou SMS integrado) para o recebimento dos alertas automáticos.