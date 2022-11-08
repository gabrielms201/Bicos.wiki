Aluno: Gabriel Augusto Ribeiro Gomes
TIA: 32134762

# Caso de Uso: Denúncia de usuário

### Fluxo Principal(denúncia é aprovada) 
#### ⇨ Pré-condição: Fornece a opção para solicitar uma denúncia


|Ator                                         |Sistema                                                                            |
|---------------------------------------------|-----------------------------------------------------------------------------------|
|1. O usuário solicita a denúncia de um perfil|                                                                                   |
|                                             |2. Mostra página de denúncia para o usuário                                        |
|3. O usuário preenche os campos da página com as informações da denúncia|                                                        |
|                                             |4. Armazena os dados e analisa a denúncia                                          |
|                                             |5. Aprova a denúncia                                                               | 
|                                             |6. Envia uma notificação para o usuário confirmando a punição do perfil            |               


#### ⇨ Pós condição: Encerra o processo

---

### Fluxo alternativo I (Denúncia não é aprovada)

#### ⇨ Pré-condição: Fornece a opção para solicitar uma denúncia

|Ator                                         |Sistema                                                                            |
|---------------------------------------------|-----------------------------------------------------------------------------------|
|1. O usuário solicita a denúncia de um perfil|                                                                                   |
|                                             |2. Mostra página de denúncia para o usuário                                        |
|3. O usuário preenche os campos da página com as informações da denúncia|                                                        |
|                                             |4. Armazena os dados e analisa a denúncia                                          |
|                                             |5. Reprova a denúncia                                                              | 
|                                             |6. Envia uma notificação para o usuário dizendo que sua denúncia não foi aprovada  |                 

#### ⇨ Pós condição: Encerra o processo                                     