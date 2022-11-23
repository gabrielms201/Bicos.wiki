# Caso de Uso: Candidatar ao bico - 1º Cadastro

#### ⇨ Pré-condição: Coletar dados do sistema

|Ator                                      |     Sistema                                                                            |
|------------------------------------------|----------------------------------------------------------------------------------------|
|                                                                                   |1. Associa vagas disponíveis semelhantes ao seu perfil|                                               | 2.Se candidata na vaga de interesse                                               |                                               |
|                                                                                   |3. Informa que a candidatura está em análise do contratante|                                                                                   
|                                                                                   |4. O sistema informa que o candidato foi aprovado|                                               
|                                                                                   |5.Fecha a vaga para o público e informa aos demais candidatos a reprovação|


#### ⇨ Pós-condição: Encerra o procedimento

---


Fluxo alternativo I (cenários descrevem formas alternativas de comportamento do sistema, ou pode descrever falhas ou casos de exceção). 

|Ator                                      |     Sistema                                                                            |
|------------------------------------------|----------------------------------------------------------------------------------------|
|                                                                                   |1. Associa vagas disponíveis semelhantes ao seu perfil| 
| 2.Se candidata na vaga de interesse                                               |                                               |
|                                                                                   |3. Informa que a candidatura está em análise do contratante|                                                                               
|                                                                                   |4. O sistema informa que o candidato foi reprovado|                                               
|                                                                                   |6. Fecha a vaga para o candidato recusado| 


#### ⇨ Pós-condição: Encerra o procedimento

---

Fluxo alternativo II (cenários descrevem formas alternativas de comportamento do sistema, ou pode descrever falhas ou casos de exceção). 

|Ator                                      |     Sistema                                                                            |
|------------------------------------------|----------------------------------------------------------------------------------------|
|                                                                                   |1. Associa vagas disponíveis semelhantes ao seu perfil| 
| 2.Se candidata na vaga de interesse                                               |                                               |
|                                                                                   |3. Informa que a candidatura está em análise do contratante|                                        
| 4. O usuário pede o cancelamento da candidatura                                   |                                               |
| 5. O usuário confirma que quer o cancelamento da candidatura                      |                                               |
|                                                                       |6. O sistema retira a candidatura do usuário para a vaga da qual ele se candidatou|
|                                                                       |7. O sistema transfere o usuário para as vaga disponíveis|

#### ⇨ Pós-condição: Encerra o procedimento

---