# Diagrama de Classes
![image](https://i.imgur.com/RmfRnH6.png)

# Dicionário
## Conta(Usuário)[Pai] & Candidato[Filho] & Contratante[Filho]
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


