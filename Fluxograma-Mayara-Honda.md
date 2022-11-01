# Caso de Uso: Envia Pagamento


## Fluxo Principal do Envia Pagamento
* Aluna: Mayara Meneghetti Honda       ||     TIA: 32152280

#### ⇨ Pré condição: O sistema deve ter a confirmação de um contratado que realizará o bico 
#### ⇨ Pós condição: O sistema confirma o pagamento efetuado (tracking)


Fluxo Principal (caminho feliz) - Sequência de passos do cenário que leva o Ator(es) atingir a meta

|Ator                                      |     Sistema                                                                       |
|------------------------------------------|-----------------------------------------------------------------------------------|
|1. O contratante abre a página de pagamento||
||2. O sistema apresenta as formas de pagamento|
|3. O contratante escolhe a forma de pagamento||
||4. O sistema retorna a página de pagamento escolhida pelo contratante solicitando as informações necessárias|
|5. O contratante preenche as informações e finaliza o pagamento||
||6. O sistema valida as informações e notifica que a operação foi bem sucedida|




Fluxo Alternativo - cenários descrevem formas alternativas de comportamento do sistema, ou pode descrever falhas ou casos de exceção

|Ator                                      |     Sistema                                                                       |
|------------------------------------------|-----------------------------------------------------------------------------------|
|1. O contratante abre a página de pagamento||
||2. O sistema apresenta as formas de pagamento|
|3. O contratante escolhe a forma de pagamento||
||4. O sistema retorna a página de pagamento escolhida pelo contratante solicitando as informações necessárias|
|5. O contratante preenche as informações e finaliza o pagamento||
||6. O sistema valida as informações e retorna uma notificação de erro na operação|
||7. O sistema retorna a página de pagamento indicando os campos com erro|
|8. Retornar ao passo 5 do fluxo principal||

                                   
-----------------------------------------------------------------------------------------------------------------------------------------------------

No fluxo Envia Pagamento (Caminho Feliz), os atores são o sistema e o contratante. Ocorre da seguinte maneira:
O contratante abre a página de pagamento e escolhe a forma que realizará o pagamento. O sistema pede as informações necessárias para pagar o serviço. O contratante preenche as informações e finaliza o pagamento. Após isso, o sistema valida as informações e notifica que a operação foi bem sucedida.

No fluxo Envia Pagamento (Fluxo Alternativo), os atores são o sistema e o contratante. Ocorre da seguinte maneira:
O contratante abre a página de pagamento e escolhe a forma que realizará o pagamento. O sistema pede as informações necessárias para pagar o serviço. O contratante preenche as informações e finaliza o pagamento. O sistema valida as informações e retorna uma notificação de erro na operação, voltando para a página de pagamento indicando os campos com erro. O contratante preenche novamente os campos com erro e finaliza o pagamento.Por último, o sistema valida as informações e notifica que a operação foi bem sucedida.


