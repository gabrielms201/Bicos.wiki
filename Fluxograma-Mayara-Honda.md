# Caso de Uso: Envia Pagamento


## Fluxo Principal do Envia Pagamento
* Aluna: Mayara Meneghetti Honda       ||     TIA: 32152280

#### ⇨ Pré condição: Confirma que o bico solicitado pelo contratante esteja de acordo com as normas da empresa. Inicialmente, o contratante faz um cadastro no aplicativo. Logo em seguida, ele entra na aplicação e solicita o bico desejado. Após a solicitação ser aceita pelo sistema (esteja de acordo com as normas da empresa), ele pode efetuar o pagamento.
#### ⇨ Pós condição: Finaliza a operação. Após a finalização do pagamento e a conclusão do bico, o aplicativo da baixa no sistema e finaliza a opração.


Fluxo Principal (caminho feliz) - Sequência de passos do cenário que leva o Ator(es) atingir a meta

|Ator                                      |     Sistema                                                                       |
|------------------------------------------|-----------------------------------------------------------------------------------|
| 1.O contratante envia o pagamento referente ao serviço a ser realizado pelo profissional escolhido|                                          |
|                                                                                   | 2.Confirma o pagamento      |
|                                                                                   | 3.Notifica que o pagamento foi efetuado  |
| 4.Contratado avisa a plataforma que finalizou o serviço                           |   |
|                                |5.Confirma finalização                                          |
| 6.O contratante confirma finalização e pode ou não avaliar o serviço do empregado e o serviço da Bicos|                                          |
| 7.Profissional da Bicos verifica se foi realizada alguma avaliação e as analisa |                                          |
|                                                                                   | 8.Armazena as possíveis avaliações   | 
|                                                                                   | 9.Envia pagamento para o contratado   | 
| 10.Contratado recebe o pagamento                                                                                  |    | 
| 11.Contratado pode ou não avaliar o serviço realizado e o serviço da Bicos        |    | 
| 12.Profissional da Bicos verifica se foi realizada alguma avaliação e as analisa        |    | 
|                                                                                       |13.Armazena as possíveis avaliações    | 


Fluxo Alternativo - cenários descrevem formas alternativas de comportamento do sistema, ou pode descrever falhas ou casos de exceção

|Ator                                      |     Sistema                                                                       |
|------------------------------------------|-----------------------------------------------------------------------------------|
| 1.O contratante envia o pagamento referente ao serviço a ser realizado pelo profissional escolhido|                                          |
|                                                                                   | 2.Confirma o pagamento      |
|                                                                                   | 3.Notifica que o pagamento foi efetuado  |
| 4.Contratante avisa que contratado não apareceu                           |   |
|                                |5.Contrata outro profissional com as mesmas qualificações e valor do contratado anterior                                          |
| 6.Contratado finaliza o pedido e avisa na plataforma|                                          |
|  |7.Confirma finalização                                          |
|8.O contratante pode ou não avaliar o serviço do empregado e o serviço da Bicos           |  | 
|9.Profissional da Bicos verifica se foi realizada alguma avaliação e as analisa          |    | 
|                                                       |10.Armazena as possíveis avaliações    | 
|         |11.Envia pagamento para o contratado    | 
|12.Contratado recebe o pagamento        |    | 
|13.Contratado pode ou não avaliar o serviço realizado e o serviço da Bicos        |   |
|14.Profissional da Bicos verifica se foi realizada alguma avaliação e as analisa        |   |
|        |15.Armazena as possíveis avaliações   |
|        |16.Armazena as possíveis avaliações   | 


Fluxo Alternativo II - cenários descrevem formas alternativas de comportamento do sistema, ou pode descrever falhas ou casos de exceção

|Ator                                      |     Sistema                                                                       |
|------------------------------------------|-----------------------------------------------------------------------------------|
| 1.O contratante envia o pagamento referente ao serviço a ser realizado pelo profissional escolhido|                                          |
|                                                                                   | 2.Confirma o pagamento      |
|                                                                                   | 3.Notifica que o pagamento foi efetuado  |
| 4.Contratante avisa que contratado não apareceu e quer cancelar o pedido                           |   |
|                                |5.Cancela o pedido                                          |
|       |6.Estorna o valor pago pelo contratante                                         |


                                   

No fluxo Envia Pagamento (caminho feliz), os atores são o sistema, o contratante, o contratado e o profissional da Bicos. Ocorre da seguinte maneira:
O contratante efetua o pagamento referente ao trabalho que ele anuncia e espera a confirmação de pagamento do sistema. A pré-condição do sistema é que o trabalho anunciado pelo contratante esteja dentro das normas da empresa. Assim que for confirmado o pagamento, o contratante aguarda a finalização do trabalho que foi incubido ao contratado. Após a confirmação da finalização, o contratante pode avaliar o trabalho e a plataforma Bicos. O profissional da Bicos, por sua vez, analisa as avaliações (caso tenham feito ) e o sistema as armazena. Em seguida, o sistema efetua o pagamento do contratado, que também tem a oportunidade de avaliar o trabalho e a plataforma Bicos. O profissional da Bicos avalia se teve ou não alguma avaliação e faz a análise. O sistema armazena as avaliações e tem como pós-condição a finalização da operação.
