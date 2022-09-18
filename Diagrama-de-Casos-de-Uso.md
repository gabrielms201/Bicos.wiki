[Diagrama de casos de uso](https://i.imgur.com/PfWl0wd.png)
* [Cenário de negócio](https://github.com/gabrielms201/Bicos/wiki/Cen%C3%A1rio-de-Neg%C3%B3cio)

![](https://i.imgur.com/PfWl0wd.png)


**Atores identificados:**

► Contratante: Usuário cadastrado na bicos que deseja procurar um empregado para realizar o bico que foi solicitado
► Empregado: Usuário cadastrado na bicos que deseja oferecer sua mão de obra a um contratante
► Profissional Bicos: Monitora os cadastros e registros de bicos, também cuida dos pagamentos

**Dicionário:**

|Ator                              |  Caso de uso     | Descrição do caso de uso                                                    |
|----------------------------------|------------------|---------------------------------------------------------------------------- |
| Contratante                      |  Registrar       | Cadastro do usuário na bicos                                                | 
| Contratante                      | Propor um bico   | Registro do bico que o contratante deseja que seja realizado por um empregado, com descrições do serviço | 
| Contratante                      | Enviar pagamento | Pagamento do serviço realizado                                              |
| Contratante                      | <Extend> Avalia a bicos | Pode avaliar a bicos (sistema)                                       |
| Contratante                      | <Extend> Avalia o serviço | Pode avaliar o serviço prestado e seu empregado                    |
| Profissional Bicos               | Registrar                 | Regulamenta quem pode ou não se registrar na bicos                 | 
| Profissional Bicos               | Propor um bico            | Regulamenta se o bico pode ou não ser cadastrado                   |
| Profissional Bicos               | Enviar pagamento          | Realiza o pagamento do serviço ao empregado, pago pelo contratante |
| Profissional Bicos               | Coleta dados              | Armazena os dados do serviço prestado                              |
| Empregado                        | Registrar                 | Cadastro do usuário na bicos                                       |
| Empregado                        | Realiza bico              | Realiza o serviço pedido pelo contratante                          |
| Empregado                        | <Extend> Avalia a Bicos   | Pode avaliar a bicos (sistema)                                     |
| Empregado                        | <Extend> Avalia o serviço | Pode avaliar o seu contratante                                     |
