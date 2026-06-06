*** Settings ***
Library    SeleniumLibrary
Suite Setup    Logar E Ir Para Home
Suite Teardown    Close Browser

*** Variables ***
${URL}    http://localhost:5173
${EMAIL}    idoso@teste.com
${SENHA}    123456

*** Keywords ***
Logar E Ir Para Home
    Open Browser    ${URL}/login    chrome
    Input Text    //input[@placeholder='E-mail']    ${EMAIL}
    Input Text    //input[@placeholder='Senha']    ${SENHA}
    Click Button    //button[contains(text(),'Entrar')]
    Wait Until Page Contains    Estou bem    timeout=5

*** Test Cases ***
CT01 - Primeiro check-in do dia
    Click Button    //button[contains(text(),'Estou bem')]
    Wait Until Element Contains    //div[contains(@class,'bg-white')]    Obrigado! Tenha um ótimo dia.    timeout=5
    Element Should Be Disabled    //button[contains(text(),'Estou bem')]

CT02 - Segundo check-in no mesmo dia
    # O botão já está desabilitado do CT01
    Page Should Contain    Você já confirmou hoje. Obrigado!
    Element Should Be Disabled    //button[contains(text(),'Estou bem')]

CT03 - Simular offline
    Execute JavaScript    Object.defineProperty(navigator, 'onLine', { get: function() { return false; } });
    Click Button    //button[contains(text(),'Estou bem')]
    Wait Until Element Contains    //div[contains(@class,'bg-white')]    Sem internet. Seu check-in será enviado quando a conexão voltar.    timeout=5
    Execute JavaScript    Object.defineProperty(navigator, 'onLine', { get: function() { return true; } });