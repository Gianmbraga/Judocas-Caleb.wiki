![Diagram1 0](https://github.com/user-attachments/assets/c0e01d96-71c0-49ac-b136-75695d994dbf)

***
| Identificador   | UC001                    |
|-----------------|--------------------------|
| Atores          | Principal: Secretaria    |
| Sumário         | Atualizar dados do aluno |
| Complexidade    | Média                    |
| Pré-Condições   | O sistema deve exibir o campo de pesquisa do aluno e o formulário de atualização de dados, e o usuário deve estar logado como secretaria |
| Pós-Condições   | O sistema deve armazenar as informações atualizadas do aluno |
| Ponto de Inclusão | UC002 - Buscar Aluno    |
| Ponto de Extensão | Não há                  |

| Identificador   | UC002                    |
|-----------------|--------------------------|
| Atores          | Principal: Secretaria    |
| Sumário         | Buscar informações do aluno |
| Complexidade    | Baixa                    |
| Pré-Condições   | O usuário deve estar logado como secretaria |
| Pós-Condições   | O sistema deve exibir as informações do aluno encontrado |
| Ponto de Inclusão | Não há                  |
| Ponto de Extensão | Não há                  |

| Identificador   | UC003                    |
|-----------------|--------------------------|
| Atores          | Principal: Secretaria    |
| Sumário         | Atualizar dados do professor |
| Complexidade    | Média                    |
| Pré-Condições   | O sistema deve exibir o campo de pesquisa do professor e o formulário de atualização de dados, e o usuário deve estar logado como secretaria |
| Pós-Condições   | O sistema deve armazenar as informações atualizadas do professor |
| Ponto de Inclusão | UC004 - Buscar Professor |
| Ponto de Extensão | Não há                  |

| Identificador   | UC004                    |
|-----------------|--------------------------|
| Atores          | Principal: Secretaria    |
| Sumário         | Buscar informações do professor |
| Complexidade    | Baixa                    |
| Pré-Condições   | O usuário deve estar logado como secretaria |
| Pós-Condições   | O sistema deve exibir as informações do professor encontrado |
| Ponto de Inclusão | Não há                  |
| Ponto de Extensão | Não há                  |

| Identificador   | UC005                    |
|-----------------|--------------------------|
| Atores          | Principal: Secretaria    |
| Sumário         | Renovar carteira de filiado |
| Complexidade    | Média                    |
| Pré-Condições   | O sistema deve exibir o formulário de renovação de carteira e o usuário deve estar logado como secretaria |
| Pós-Condições   | O sistema deve armazenar as informações de renovação e atualizar o status da carteira |
| Ponto de Inclusão | Não há                  |
| Ponto de Extensão | Não há                  |

| Identificador   | UC006                    |
|-----------------|--------------------------|
| Atores          | Principal: Secretaria    |
| Sumário         | Adicionar novo professor ao sistema |
| Complexidade    | Média                    |
| Pré-Condições   | O sistema deve exibir o formulário de cadastro do professor, e o usuário deve estar logado como secretaria |
| Pós-Condições   | O sistema deve armazenar as informações do novo professor |
| Ponto de Inclusão | UC007 - Emitir Carteira de Filiado |
| Ponto de Extensão | Não há                  |

| Identificador   | UC007                    |
|-----------------|--------------------------|
| Atores          | Principal: Secretaria    |
| Sumário         | Emitir carteira de filiado para novo professor |
| Complexidade    | Baixa                    |
| Pré-Condições   | O sistema deve exibir o formulário de emissão de carteira e o usuário deve estar logado como secretaria |
| Pós-Condições   | O sistema deve armazenar as informações da nova carteira emitida |
| Ponto de Inclusão | Não há                  |
| Ponto de Extensão | Não há                  |

| Identificador   | UC008                    |
|-----------------|--------------------------|
| Atores          | Principal: Secretaria    |
| Sumário         | Adicionar novo aluno ao sistema |
| Complexidade    | Média                    |
| Pré-Condições   | O sistema deve exibir o formulário de cadastro do aluno e o usuário deve estar logado como secretaria |
| Pós-Condições   | O sistema deve armazenar as informações do novo aluno |
| Ponto de Inclusão | UC007 - Emitir Carteira de Filiado |
| Ponto de Extensão | Não há                  |

| Identificador   | UC009                    |
|-----------------|--------------------------|
| Atores          | Principal: Secretaria    |
| Sumário         | Atualizar informações de entidades acadêmicas |
| Complexidade    | Média                    |
| Pré-Condições   | O sistema deve exibir o formulário de atualização de entidades e o usuário deve estar logado como secretaria |
| Pós-Condições   | O sistema deve armazenar as informações atualizadas da entidade |
| Ponto de Inclusão | UC010 - Buscar Entidades/Academias |
| Ponto de Extensão | Não há                  |

| Identificador   | UC010                    |
|-----------------|--------------------------|
| Atores          | Principal: Secretaria    |
| Sumário         | Buscar informações de entidades acadêmicas |
| Complexidade    | Baixa                    |
| Pré-Condições   | O usuário deve estar logado como secretaria |
| Pós-Condições   | O sistema deve exibir as informações da entidade encontrada |
| Ponto de Inclusão | Não há                  |
| Ponto de Extensão | Não há                  |

| Identificador   | UC011                    |
|-----------------|--------------------------|
| Atores          | Principal: Secretaria    |
| Sumário         | Adicionar nova entidade acadêmica ao sistema |
| Complexidade    | Média                    |
| Pré-Condições   | O sistema deve exibir o formulário de cadastro da entidade e o usuário deve estar logado como secretaria |
| Pós-Condições   | O sistema deve armazenar as informações da nova entidade |
| Ponto de Inclusão | Não há                  |
| Ponto de Extensão | Não há                  |
