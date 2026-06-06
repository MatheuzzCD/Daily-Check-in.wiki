*** Settings ***
Library    SeleniumLibrary
Suite Setup    Open Browser    http://localhost:5173/login    chrome
Suite Teardown    Close Browser

*** Variables ***
${URL_LOGIN}    http://localhost:5173/login
${EMAIL_VALIDO}    idoso@teste.com
${SENHA_VALIDA}    123456
${SENHA_INVALIDA}    senha_errada
${EMAIL_INVALIDO}    naoexiste@teste.com

*** Test Cases ***
CT01 - Login com credenciais válidas
    Go To    ${URL_LOGIN}
    Input Text    //input[@placeholder='E-mail']    ${EMAIL_VALIDO}
    Input Text    //input[@placeholder='Senha']    ${SENHA_VALIDA}
    Click Button    //button[contains(text(),'Entrar')]
    Wait Until Page Contains    Estou bem    timeout=5
    Location Should Be    http://localhost:5173/

CT02 - Login com senha inválida
    Go To    ${URL_LOGIN}
    Input Text    //input[@placeholder='E-mail']    ${EMAIL_VALIDO}
    Input Text    //input[@placeholder='Senha']    ${SENHA_INVALIDA}
    Click Button    //button[contains(text(),'Entrar')]
    Wait Until Element Contains    //div[@role='status']    Falha no login    timeout=5
    Location Should Be    ${URL_LOGIN}

CT03 - Login com e-mail inexistente
    Go To    ${URL_LOGIN}
    Input Text    //input[@placeholder='E-mail']    ${EMAIL_INVALIDO}
    Input Text    //input[@placeholder='Senha']    ${SENHA_VALIDA}
    Click Button    //button[contains(text(),'Entrar')]
    Wait Until Element Contains    //div[@role='status']    Falha no login    timeout=5
    Location Should Be    ${URL_LOGIN}