# Metas do Projeto: Objetivos Específicos

Este documento detalha os objetivos técnicos e funcionais necessários para a viabilização do sistema, divididos entre a experiência do usuário e a inteligência dos serviços em segundo plano.

---

### 📱 Experiência do Usuário (Front-End)
* **Interface Simplificada:** Disponibilizar uma interface extremamente minimalista e de alta acessibilidade (focada em um único botão principal) para o usuário Respondente (Idoso).
* **Interação Ativa do Cuidador:** Permitir que o Cuidador solicite manualmente até 2 checagens de status extras por dia, sem restrição de horário, direto pelo aplicativo.

---

### ⚙️ Automação e Inteligência (Back-End)
* **Monitoramento Automatizado:** Implementar um serviço agendado (*job agendado / cron*) responsável por checar o banco de dados e validar o status do check-in nos horários predefinidos.
* **Comunicação em Tempo Real:** Disparar notificações push ou alertas instantâneos para os contatos de emergência (Cuidadores) caso o protocolo final de ausência de resposta seja acionado.

---

### 🛡️ Resiliência e Confiabilidade
* **Sistema Progressivo de Alertas:** Reduzir drasticamente a ocorrência de alarmes falsos criando uma rotina progressiva de tentativas, disparando obrigatoriamente uma segunda chamada ao Respondente antes de notificar formalmente o Cuidador.