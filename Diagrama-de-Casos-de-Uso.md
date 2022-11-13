[Diagrama de casos de uso](https://i.imgur.com/gx9zma0.png)
* [Cenário de negócio](https://github.com/gabrielms201/Bicos/wiki/Cen%C3%A1rio-de-Neg%C3%B3cio)

![](https://i.imgur.com/gx9zma0.png)


**Atores identificados:**

► Contratante: Usuário cadastrado na bicos que deseja procurar um empregado para realizar o bico que foi solicitado
► Empregado: Usuário cadastrado na bicos que deseja oferecer sua mão de obra a um contratante
► Profissional Bicos: Monitora os cadastros e registros de bicos, também cuida dos pagamentos

**Dicionário:**

|Ator                              |  Caso de uso     | Descrição do caso de uso                                                    |
|----------------------------------|------------------|---------------------------------------------------------------------------- |
| Usuário                      |  Avaliar o serviço       | O usuário vai avaliar o serviço do empregado                                                | 
| Usuário                      |  Candidatar a um bico << extend >> Cancelar a candidatura  | O usuário vai se candidatar para prestar um serviço     | 
| Usuário                      | Avaliar a Bicos | Irá avaliar o sistema e os atores da bicos                                                         |
| Usuário                      | Enviar um pagamento      | Vai enviar o pagamento para a bicos (que será direcionado após a conclusão do serviço)    |
| Usuário                      | Propor um bico (serviço) | Irá inserir as informações do serviço no site da bicos e cadastrar a vaga no sistema      |
| Usuário                      | Registrar                | Cadastro do usuário na bicos                                                              |
| Usuário                      | Contratar serviço   << extend >> Cancelar serviço   | O usuário contratante vai designar a vaga para o candidato escolhido |
| Usuário                      | Receber pagamento   | Receberá o pagamento pela Bicos após o término do serviço                                      |
| Usuário                      | Denunciar perfil    | Realizará uma denúncia a respeito de algum usuário                                             |
| Administrador               | Analisar denúncias                 | O administrador irá analisar os perfis denunciados                               | 
| Administrador               | Coletar dados dos serviços prestados            | Coletará dados a respeito de todos os serviços prestados            |

---

Descritivo

A descrição do sistema virá a partir de uma interação entre o usuário, o sistema e o contratante.

1. Objetivo do sistema

• O usuário irá abrir o site da bicos para se registrar e inserir as informações requisitadas (Nome, RG, Idade etc).

• Após o pedido do cadastro do usuário os funcionários da bicos irão analisar este pedido, para diminuir a chance de fraude no sistema.

• Caso o usuário seja aprovado no sistema ele terá 2 opções, se cadastrar como um contratante ou como empregado.

• Caso o usuário opte por ser um contratante ele poderá divulgar bicos para serem realizados, com isso ele deverá disponibilizar o que será feito no bico, o local que será realizado, se irá prover os equipamentos necessários, dentre outros.

• Caso o usuário opte por ser um empregado ele deverá primeiramente realizar um tipo de carta de apresentação, para que o contratante saiba mais a respeito do empregado, após a efetuação dessa carta, ele poderá se candidatar livremente para as vagas que escolher.

• Quando o empregado se candidatar a alguma vaga, o sistema irá enviar a carta de apresentação para o contratante ter maior controle e organização sobre os candidatos.

• O contratante poderá entrar em contato direto com o empregado para saber mais a respeito dele e negociar.

• Após o preenchimento de alguma vaga, será dito aos que se candidataram a aquela vaga que eles foram recusados.

• Com a contratação e confirmação do bico, o contratante irá enviar o pagamento para a bicos.

• O dinheiro será liberado pelos funcionários da bicos após a conclusão do serviço.

• Caso os usuários queiram, eles poderão avaliar os serviços disponibilizados pela bicos e avaliarem ambos (contratante e usuário)

2.0. Características do sistema

• Haverão opções de acesso e edição de perfil diferentes para o tipo de usuário (contratante ou empregado).

• Os funcionários da bicos terão acesso livre aos perfis de usuários para manter o controle da segurança.

• Havendo algum tipo de denúncia os funcionários serão aptos para analisar as conversas dos usuários e os dados.

• As avaliações dos usuários serão mantidas no sistema e aberta para o público analisar e tirarem suas conclusões.

2.1. Outros sistemas

• A bicos terá a ajuda de sistemas bancários e softwares para facilitar e garantir a segurança do usuário.

• O sistema poderá ser configurado visualmente para se adequar ao conforto exigido pelo usuário.

2.2. Análise do resultado

• Após todas as análises, a conclusão é de que a bicos gostaria de prover mais liberdade e agilidade nos processos de confirmações e prazos.