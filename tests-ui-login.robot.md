*** Settings ***
Library    SeleniumLibrary

*** Variables ***
${URL}         http://localhost:3000/login
${BROWSER}     chrome

*** Test Cases ***
CT01 - Login com credenciais válidas
Open Browser    ${URL}    ${BROWSER}
Maximize Browser Window

```
Input Text        xpath=//input[@type='email']       idoso@teste.com
Input Password    xpath=//input[@type='password']    123456

Click Button      Entrar

Wait Until Location Is    http://localhost:3000/

Close Browser
```
