# Caso de Uso: Envia Pagamento


## Fluxo Principal do Envia Pagamento
* Aluna: Mayara Meneghetti Honda       ||     TIA: 32152280

#### ⇨ Pré condição: O sistema deve ter a confirmação de um contratado que realizará o bico 
#### ⇨ Pós condição: O sistema confirma o pagamento efetuado (tracking)


Fluxo Principal (caminho feliz) [Informações preenchidas corretamente e pagamento aceito] - Sequência de passos do cenário que leva o Ator(es) atingir a meta

|Ator                                      |     Sistema                                                                       |
|------------------------------------------|-----------------------------------------------------------------------------------|
|1.O contratante seleciona o serviço que deseja pagar||
||2.O sistema solicita a confirmação para pagar o serviço|
|3.O contratante solicita o pagamento||
||4.O sistema solicita a forma de pagamento|
|5. O contratante escolhe a forma de pagamento ||
||6. O sistema apresenta o preço total e solicita as informações pessoais|
|7. O contratante fornece as informações pessoais||
||8. O sistema valida as informações fornecidas com o processador de pagamentos e a operadora da conta e confirma o pagamento|
||9. O sistema envia um e-mail confirmando o pagamento|




Fluxo Alternativo [Informações preenchidas incorretamente]- cenários descrevem formas alternativas de comportamento do sistema, ou pode descrever falhas ou casos de exceção

|Ator                                      |     Sistema                                                                       |
|------------------------------------------|-----------------------------------------------------------------------------------|
|1.O contratante seleciona o serviço que deseja pagar||
||2.O sistema solicita a confirmação para pagar o serviço|
|3.O contratante solicita o pagamento||
||4.O sistema solicita a forma de pagamento|
|5. O contratante escolhe a forma de pagamento ||
||6. O sistema apresenta o preço total e solicita as informações pessoais|
|7. O contratante fornece as informações pessoais||
||8. O sistema retorna os campos preenchidos das informações fornecidas com erro|
|9. O contratante corrige os campos com erro||
||10. O sistema valida as informações fornecidas com o processador de pagamentos e a operadora da conta e confirma o pagamento|
||11. O sistema envia um e-mail confirmando o pagamento|

Fluxo Alternativo [Pagamento recusado]- cenários descrevem formas alternativas de comportamento do sistema, ou pode descrever falhas ou casos de exceção

|Ator                                      |     Sistema                                                                       |
|------------------------------------------|-----------------------------------------------------------------------------------|
|1.O contratante seleciona o serviço que deseja pagar||
||2.O sistema solicita a confirmação para pagar o serviço|
|3.O contratante solicita o pagamento||
||4.O sistema solicita a forma de pagamento|
|5. O contratante escolhe a forma de pagamento ||
||6. O sistema apresenta o preço total e solicita as informações pessoais|
|7. O contratante fornece as informações pessoais||
||8. O sistema valida as informações fornecidas com o processador de pagamentos e a operadora da conta não aprova o pagamento|
||9. O sistema apresenta na tela que o pagamento não foi efetuado|

                                   
-----------------------------------------------------------------------------------------------------------------------------------------------------

No fluxo Envia Pagamento (Caminho Feliz), os atores são o sistema e o contratante. Ocorre da seguinte maneira:
O contratante abre a página de pagamento e escolhe a forma que realizará o pagamento. O sistema pede as informações necessárias para pagar o serviço. O contratante preenche as informações e finaliza o pagamento. Após isso, o sistema valida as informações e notifica que a operação foi bem sucedida.

No fluxo Envia Pagamento (Fluxo Alternativo), os atores são o sistema e o contratante. Ocorre da seguinte maneira:
O contratante abre a página de pagamento e escolhe a forma que realizará o pagamento. O sistema pede as informações necessárias para pagar o serviço. O contratante preenche as informações e finaliza o pagamento. O sistema valida as informações e retorna uma notificação de erro na operação, voltando para a página de pagamento indicando os campos com erro. O contratante preenche novamente os campos com erro e finaliza o pagamento.Por último, o sistema valida as informações e notifica que a operação foi bem sucedida.


