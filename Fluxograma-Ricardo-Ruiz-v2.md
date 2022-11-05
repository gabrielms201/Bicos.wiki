# Fluxo

Aluno: Ricardo Gabriel Marques dos Santos Ruiz
TIA: 32134908

# Caso de Uso: Propor um bico

### Fluxo principal (caminho feliz: sequência de passos do cenário que leva o ator(es) atingir a meta)
#### ⇨ Pré condição: Perguntar ao contratante se ele quer abrir um bico
|Ator                                      |     Sistema                                                                       |
|------------------------------------------|-----------------------------------------------------------------------------------|
| 1. O Contratante solicita para a bicos o cadastro de uma nova vaga                |                                          |
|                                                                                   | 2. Exige as informações sobre a vaga     |
| 3. O contratante informa os dados sobre a vaga                                    |                                          |
|                                                                                   | 4. Armazena as informações sobre a vaga  |
| 5. Funcionário da bicos analisa os dados do serviço                               |                                          |
| 6. Funcionário da bicos aprova a abertura do serviço                              |                                          |
| 7. O contratante divulga a vaga no setor que lhe interessa                        |                                          |
|                                                                                   | 8. Anuncia a abertura de uma nova vaga   | 
                                   
#### ⇨ Pós condição: Encerra o procedimento

Esse fluxo representa a realização de uma proposta de bico realizada por um contratante, seguindo o caminho feliz:
Ao passar por todas as etapas do cadastro do bico, o usuário deve ter o seu bico aprovado
---

### Fluxo alternativo I [Recusar abertura de um bico] (cenários que descrevem formas alternativas de comportamento do sistema, ou pode descrever falhas ou casos de exeção)
#### ⇨ Pré condição: Perguntar ao contratante se ele quer abrir um bico
|Ator                                      |     Sistema                                                                       |
|------------------------------------------|-----------------------------------------------------------------------------------|
| 1. O Contratante solicita para a bicos o cadastro de uma nova vaga                |                                          |
|                                                                                   | 2. Exige as informações sobre a vaga     |
| 3. O contratante informa os dados sobre a vaga                                    |                                          |
|                                                                                   | 4. Armazena as informações sobre a vaga  |
| 5. Funcionário da bicos analisa os dados do serviço                               |                                          |
| 6. Funcionário da bicos **recusa** a abertura do serviço                          |                                          |                                   
#### ⇨ Pós condição: Encerra o procedimento

Esse fluxo representa a realização de uma proposta de bico realizada por um contratante, seguindo o caminho alternativo:
Ao passar por todas as etapas do cadastro do bico, o usuário deve ter o seu bico rejeitado/cancelado
