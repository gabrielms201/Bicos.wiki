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
|                                             |4. Mostra que a denúncia feita com sucesso                                         |
|                                             |5. Armazena os dados                                                               |
|                                             |6. Envia para um funcionário da Bicos para analisar                                | 
|                                             |7. Envia uma notificação para o usuário com o feedback da denúncia                 |               


#### ⇨ Pós condição: Encerra o processo

---

### Fluxo alternativo I (Denúncia é cancelada)

#### ⇨ Pré-condição: Fornece a opção para solicitar uma denúncia

|Ator                                         |Sistema                                                                            |
|---------------------------------------------|-----------------------------------------------------------------------------------|
|1. O usuário solicita a denúncia de um perfil|                                                                                   |
|                                             |2. Mostra página de denúncia para o usuário                                        |
|3. O usuário preenche os campos da página com as informações da denúncia|                                                        |
|                                             |4. Mostra que a denúncia feita com sucesso                                         |
|                                             |5. Armazena os dados                                                               |
|                                             |6. Envia para um funcionário da Bicos para analisar                                | 
|7. O usuário cancela a denúncia              |                                                                                   |   
|                                             |8. Sistema mostra que a denúncia foi canelada com sucesso                          |              

#### ⇨ Pós condição: Encerra o processo                                     