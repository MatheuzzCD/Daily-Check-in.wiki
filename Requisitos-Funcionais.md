- RF1 - O sistema deve permitir que o idoso registre que está bem através de um único clique em um botão na tela principal. 
Classificação: Funcional
Referências: HUB1
Prioridade: Alta (Essencial).
Critério de Aceitação (Gherkin):
Cenário: Idoso realiza o check-in com sucesso
  Dado que o idoso está na tela principal do aplicativo
  E ele ainda não realizou o check-in no dia atual
  Quando ele clicar no botão "Estou bem"
  Então o sistema deve registrar o check-in com a data e hora atuais
  E exibir uma mensagem de confirmação "Obrigado! Tenha um ótimo dia."