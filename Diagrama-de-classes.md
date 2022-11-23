# Diagrama de Classes
## Feito com base nos seguintes itens
* [Diagrama de casos de uso](https://github.com/gabrielms201/Bicos/wiki/Diagrama-de-Casos-de-Uso)

* [Fluxo](https://github.com/gabrielms201/Bicos/wiki/Fluxograma)

* [Protótipos de Telas](https://github.com/gabrielms201/Bicos/wiki/Prototipos-de-telas-do-sistema)

# Diagrama
![image](https://i.imgur.com/caQwSXl.png)

# Dicionário
## Conta(Usuário)
| Atributos                                | Descrição            |
|------------------------------------------|----------------------|
| Nome                                     | Nome do usuário      |
| Email                                    | Email do usuário     |
| Telefone                                 | Telefone do usuário  |
| CPF                                      | CPF do usuário       |
| DataNascimento                           | Data de nascimento do usuário|
|Imagem                                    | Imagem do usuário|
|Cidade                                    |Cidade do usuário|
| StatusDaConta                            | Se a conta está ativa ou inativa|

## Currículo (do candidato)
| Atributos                                | Descrição            |
|------------------------------------------|----------------------|
| Nome                                     | Nome do usuário      |
| CPF                                      | CPF do usuário    |
| Email                                    | Email do usuário  |
| Habilidades profissionais                | Habilidades Profissionais do usuário       |
| Formação Acadêmica                       | Formação acadêmica do usuário|
|Experiência profissional                  | Experiência profissional do usuário|
|Idiomas                                   |Idiomas que o usuário possui conhecimento|

## Serviço(Bico)
| Atributos                                | Descrição            |
|------------------------------------------|----------------------|
| Título                                   | Nome do serviço     |
| Categoria                                | Categoria que o serviço faz parte|
| Descrição                                | Descrição sobre o serviço  |
| Anexos                                   | Anexos relacionados ao serviço      |
| Valor                                    | Valor que o contratado irá receber|
| Data de Realização                        | Data que o serviço foi realizado|

## Pagamento
| Atributos                                | Descrição            |
|------------------------------------------|----------------------|
| FormaPgto                                | Forma de pagamento: ex: cartão, boleto...   |
| DataPgto                                 | Data que o pagamento foi feito|
| Valor                                    | Valor do serviço |
| ValorCalculado                           | Valor calculado após escolha do pagamento, exemplo: parcelas possuem juros acima do valor|
| Detalhes                                 | Detalhes do pagamento|

## Avaliação
| Atributos                                | Descrição            |
|------------------------------------------|----------------------|
| Nota                                     | Nota que o usuário atribui ao serviço |
| Motivo                                   | Motivo da nota que foi atribuída|

## Funcionário
| Atributos                                | Descrição            |
|------------------------------------------|----------------------|
| CodigoDeRegistro                         | Código do funcionário na empresa |

## Denúncia
| Atributos                                | Descrição            |
|------------------------------------------|----------------------|
| Usuário                                  | Nome do usuário denunciado     |
| Data                                     | Data que a denúncia foi criada|
| Motivo                                   | Motivo da denúncia |
| Descrição                                | Descrição mais detalhada do motivo |
| Status                                   | Denúncia aprovada ou reprovada|






