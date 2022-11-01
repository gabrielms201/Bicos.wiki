# Caso de Uso: Envia Pagamento


## Fluxo Principal do Envia Pagamento
* Aluna: Mayara Meneghetti Honda       ||     TIA: 32152280

#### ⇨ Pré condição: O sistema deve ter a confirmação de um contratado que realizará o bico 
#### ⇨ Pós condição: O sistema confirma o pagamento efetuado


Fluxo Principal (caminho feliz) - Sequência de passos do cenário que leva o Ator(es) atingir a meta

|Ator                                      |     Sistema                                                                       |
|------------------------------------------|-----------------------------------------------------------------------------------|
|1. O contratante abre a página de pagamento||
||2. O sistema retorna a página de pagamento solicitando as informações necessárias|
|3. O contratante preenche as informações e finaliza o pagamento||
||4. O sistema valida as informações e notifica que a operação foi bem sucedida|



Fluxo Alternativo - cenários descrevem formas alternativas de comportamento do sistema, ou pode descrever falhas ou casos de exceção

|Ator                                      |     Sistema                                                                       |
|------------------------------------------|-----------------------------------------------------------------------------------|
|1. O contratante abre a página de pagamento||
||2. O sistema retorna a página de pagamento solicitando as informações necessárias|
|3. O contratante preenche as informações e finaliza o pagamento||
|                               |4. O sistema valida as informações e retorna uma notificação de erro na operação|
||5. O sistema retorna a página de pagamento indicando os campos com erro|
||6. Retornar ao passo 3 do fluxo principal|

                                   
-----------------------------------------------------------------------------------------------------------------------------------------------------
MUDAR
No fluxo Envia Pagamento (caminho feliz), os atores são o sistema e o contratante. Ocorre da seguinte maneira:
O contratante efetua o pagamento referente ao trabalho que ele anuncia e espera a confirmação de pagamento do sistema. A pré-condição do sistema é que o trabalho anunciado pelo contratante esteja dentro das normas da empresa. Assim que for confirmado o pagamento, o contratante aguarda a finalização do trabalho que foi incubido ao contratado. Após a confirmação da finalização, o contratante pode avaliar o trabalho e a plataforma Bicos. O profissional da Bicos, por sua vez, analisa as avaliações (caso tenham feito ) e o sistema as armazena. Em seguida, o sistema efetua o pagamento do contratado, que também tem a oportunidade de avaliar o trabalho e a plataforma Bicos. O profissional da Bicos avalia se teve ou não alguma avaliação e faz a análise. O sistema armazena as avaliações e tem como pós-condição a finalização da operação.
