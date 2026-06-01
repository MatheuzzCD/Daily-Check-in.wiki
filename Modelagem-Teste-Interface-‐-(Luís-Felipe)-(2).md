# Modelagem — Teste de Interface 2

## Técnica: Particionamento de Equivalência

**Interface testada:** Tela de Login (http://localhost:5173/login)

 Índice / Partição / Descrição / Resultado Esperado 
====================================================
 P1 / Página acessível / Servidor frontend rodando / Página carrega com título e campos visíveis 
 P2 / Página inacessível / Servidor frontend fora do ar / Erro de conexão no navegador 

### CT01 — Página de login carrega corretamente
 Elemento verificado / Resultado esperado 
==========================================
 Título da página (h1) | Texto "Daily Check-in Sênior" visível 
 Campo de e-mail / Input do tipo email presente e visível 
 Campo de senha / Input do tipo password presente e visível 
 Botão Entrar / Botão presente e habilitado 