*** Settings ***
Library    SeleniumLibrary

*** Variables ***
${URL}         http://localhost:3000/
${BROWSER}     chrome

*** Test Cases ***
CT01 - Realizar check-in diário
Open Browser    ${URL}    ${BROWSER}
Maximize Browser Window

```
Click Button    Estou bem

Wait Until Page Contains    Obrigado! Tenha um ótimo dia.

Close Browser
```