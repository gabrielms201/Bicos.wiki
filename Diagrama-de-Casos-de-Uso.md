[Diagrama de casos de uso](https://i.imgur.com/PfWl0wd.png)
* [Cenário de negócio](https://github.com/gabrielms201/Bicos/wiki/Cen%C3%A1rio-de-Neg%C3%B3cio)

![](https://i.imgur.com/UrfR2Ac.png)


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

---

#Descritivo

Registro – Os usuários (contratante e empregado) irão inserir seus dados no site da bicos para que os funcionários avaliem e possibilitem ou não a permanência destes usuários no sistema, se aprovados os users podem utilizar o site normalmente. 

 

Propor um bico – O contratante vai informar quais as atividades a respeito do bico proposto, após isso ele será enviado para uma análise por parte dos funcionários da bicos, se for aprovado a vaga será incluída no sistema para os empregados se candidatarem. 

 

Candidatura – Assim que o empregado analisar a vaga e se candidatar, o contratante vai analisar e aprovar ou não a participação daquele empregado no bico desejado. 

 

Enviar pagamento – O contratante irá enviar o pagamento para a bicos para que seja assegurado de que o empregado receberá o dinheiro após o término do seviço 

 

Realização do bico – O bico será realizado pelo empregado a partir do momento em que a bicos sinalizar que o pagamento foi enviado e será liberado após a realização do serviço 

 

Avaliação - A partir do momento da liberação do dinheiro, a bicos irá pedir para que os usuários enviem avaliações a respeito da participação da bicos e dos participantes do serviço, tudo será coletado e armazenado nos servidores para ser dada um feedback posterior e melhorar a análise dos usuários. 