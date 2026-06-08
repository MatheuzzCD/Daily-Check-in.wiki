# Análise e Controle de Risco de Produto

Este documento apresenta a análise de riscos técnicos do produto utilizando a metodologia FMEA (*Failure Mode and Effects Analysis*), focando estritamente em falhas de comportamento do sistema.

---

## 1. Tabela FMEA

O cálculo do **RPN** (*Risk Priority Number* ou Número de Prioridade de Risco) é obtido através da multiplicação dos fatores de escala (de 1 a 10): 
$$\text{RPN} = \text{Severidade (S)} \times \text{Ocorrência (O)} \times \text{Detecção (D)}$$

| Função do Produto | ID | Modo de Falha (Produto) | Efeito Potencial da Falha | S | Causa Potencial | O | Controle Atual / Teste | D | RPN | Ações Recomendadas |
| :--- | :---: | :--- | :--- | :---: | :--- | :---: | :--- | :---: | :---: | :--- |
| Enviar status de bem-estar ao clicar no botão. | **F1** | Perda de conectividade local do app (Timeout da requisição). | O check-in não chega ao servidor; falso alarme é gerado para o Cuidador. | **8** | Falha na oscilação da rede móvel/Wi-Fi do idoso. | **6** | Notificação local de erro de rede na interface. | **3** | **144** | Implementar mecanismo de *retry* automático e cache local. Além disso o mecanismo de Heartbeat |

---

## 2. Matriz FMEA (Representação Gráfica)

A matriz abaixo posiciona os riscos identificados cruzando a sua **Severidade** com a sua **Ocorrência**. O modo de falha **F1** encontra-se na zona crítica (Severidade 8 e Ocorrência 6).

| Severidade \ Ocorrência | 1-2 (Remota) | 3-4 (Pouca) | 5-6 (Moderada) | 7-8 (Alta) | 9-10 (Quase Certa) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **9-10 (Catastrófica)** | | | | | |
| **7-8 (Crítica)** | | | **[F1]** | | |
| **5-6 (Moderada)** | | | | | |
| **3-4 (Pequena)** | | | | | |
| **1-2 (Insignificante)** | | | | | |

> ⚠️ **Nota de Atenção:** Riscos localizados nos quadrantes superiores direitos exigem ações imediatas de controle e mitigação através de testes automatizados e melhorias na arquitetura do software.