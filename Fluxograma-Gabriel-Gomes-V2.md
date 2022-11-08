Aluno: Gabriel Augusto Ribeiro Gomes
TIA: 32134762

# Caso de Uso: Denúncia de usuário

### Fluxo Principal(denúncia é realizada com sucesso) 
#### ⇨ Pré-condição: Fornece a opção para solicitar uma denúncia


|Ator                                         |Sistema                                                                            |
|---------------------------------------------|-----------------------------------------------------------------------------------|
|1. O usuário solicita a denúncia de um perfil|                                                                                   |
|                                             |2. Mostra página de denúncia para o usuário                                        |
|3. O usuário preenche os campos da página com as informações da denúncia|                                                        |
|                                             |4. Armazena os dados e analisa a denúncia                                          |
|                                             |5. Aprova a denúncia                                                               | 
|                                             |6. Notifica o usuário que denunciou sobre o feedback                               |               


#### ⇨ Pós condição: Encerra o processo

---

### Fluxo alternativo I (cenários descrevem formas alternativas de comportamento do sistema, ou pode descrever falhas ou casos de exceção)

#### ⇨ Pré-condição: Fornece a página para o preenchimento de dados

|Ator                                      |     Sistema                                                                       |
|------------------------------------------|-----------------------------------------------------------------------------------|
|1. O usuário insere os dados pedidos pelo sistema                  |                                          |
|                                                                                   |2. Guarda as informações        |
|3. Um funcionário da bicos analisa os dados e reprova a existência do usuário no sistema|                                          |
|                                                                                   |4. Armazena os dados  |
|                               |                                          |5. Pós condição: Encerra o processo|                  

#### ⇨ Pós condição: Encerra o processo                                     