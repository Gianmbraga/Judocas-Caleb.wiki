![Diagram1 0](https://github.com/user-attachments/assets/c0e01d96-71c0-49ac-b136-75695d994dbf)

***

### UC001 - Atualizar Aluno
| Identificador   | UC001                    |
|-----------------|--------------------------|
| Atores          | Principal: Secretaria    |
| Sumário         | Atualizar dados do aluno |
| Complexidade    | Média                    |
| Pré-Condições   | O sistema deve exibir o campo de pesquisa do aluno e o formulário de atualização de dados, e o usuário deve estar logado como secretaria |
| Pós-Condições   | O sistema deve armazenar as informações atualizadas do aluno |
| Ponto de Inclusão | UC002 - Buscar Aluno    |
| Ponto de Extensão | Não há                  |


**Fluxo Principal**
1. A secretaria busca pelo aluno a ser atualizado.
2. O sistema exibe o formulário de atualização de dados do aluno.
3. A secretaria preenche o formulário com as informações necessárias.
4. O sistema armazena as informações atualizadas do aluno.

**Fluxo Alternativo**
* 2a. Aluno inexistente <br>
* 2a1. O sistema informa que o aluno buscado não existe no sistema.
* 2a2. Retorna ao passo 1 do fluxo principal.

***

### UC002 - Buscar Aluno
| Identificador   | UC002                    |
|-----------------|--------------------------|
| Atores          | Principal: Secretaria    |
| Sumário         | Buscar informações do aluno |
| Complexidade    | Baixa                    |
| Pré-Condições   | O usuário deve estar logado como secretaria |
| Pós-Condições   | O sistema deve exibir as informações do aluno encontrado |
| Ponto de Inclusão | Não há                  |
| Ponto de Extensão | Não há                  |


**Fluxo Principal**
1. A secretaria insere o critério de busca do aluno.
2. O sistema exibe os dados do aluno encontrado.

**Fluxo Alternativo**
* 2a. Aluno inexistente
* 2a1. O sistema informa que o aluno buscado não existe no sistema.
* 2a2. Retorna ao passo 1 do fluxo principal.

***

### UC003 - Atualizar Professor
| Identificador   | UC003                    |
|-----------------|--------------------------|
| Atores          | Principal: Secretaria    |
| Sumário         | Atualizar dados do professor |
| Complexidade    | Média                    |
| Pré-Condições   | O sistema deve exibir o campo de pesquisa do professor e o formulário de atualização de dados, e o usuário deve estar logado como secretaria |
| Pós-Condições   | O sistema deve armazenar as informações atualizadas do professor |
| Ponto de Inclusão | UC004 - Buscar Professor |
| Ponto de Extensão | Não há                  |


**Fluxo Principal**
1. A secretaria busca pelo professor a ser atualizado.
2. O sistema exibe o formulário de atualização de dados do professor.
3. A secretaria preenche o formulário com as informações necessárias.
4. O sistema armazena as informações atualizadas do professor.

**Fluxo Alternativo**
* 2a. Professor inexistente
* 2a1. O sistema informa que o professor buscado não existe no sistema.
* 2a2. Retorna ao passo 1 do fluxo principal.

***

### UC004 - Buscar Professor
| Identificador   | UC004                    |
|-----------------|--------------------------|
| Atores          | Principal: Secretaria    |
| Sumário         | Buscar informações do professor |
| Complexidade    | Baixa                    |
| Pré-Condições   | O usuário deve estar logado como secretaria |
| Pós-Condições   | O sistema deve exibir as informações do professor encontrado |
| Ponto de Inclusão | Não há                  |
| Ponto de Extensão | Não há                  |


**Fluxo Principal**
1. A secretaria insere o critério de busca do professor.
2. O sistema exibe os dados do professor encontrado.

**Fluxo Alternativo**
* 2a. Professor inexistente
* 2a1. O sistema informa que o professor buscado não existe no sistema.
* 2a2. Retorna ao passo 1 do fluxo principal.

***

### UC005 - Renovar Carteira de Filiado
| Identificador   | UC005                    |
|-----------------|--------------------------|
| Atores          | Principal: Secretaria    |
| Sumário         | Renovar carteira de filiado |
| Complexidade    | Média                    |
| Pré-Condições   | O sistema deve exibir o formulário de renovação de carteira e o usuário deve estar logado como secretaria |
| Pós-Condições   | O sistema deve armazenar as informações de renovação e atualizar o status da carteira |
| Ponto de Inclusão | Não há                  |
| Ponto de Extensão | Não há                  |


**Fluxo Principal**
1. A secretaria seleciona a opção de renovação de carteira.
2. O sistema exibe o formulário de renovação.
3. A secretaria preenche o formulário com as informações necessárias.
4. O sistema armazena as informações de renovação e atualiza o status da carteira.

**Fluxo Alternativo**
* 2a. Filiado inexistente
* 2a1. O sistema informa que o filiado buscado não existe no sistema.
* 2a2. Retorna ao passo 1 do fluxo principal.

***

### UC006 - Adicionar Professor
| Identificador   | UC006                    |
|-----------------|--------------------------|
| Atores          | Principal: Secretaria    |
| Sumário         | Adicionar novo professor ao sistema |
| Complexidade    | Média                    |
| Pré-Condições   | O sistema deve exibir o formulário de cadastro do professor, e o usuário deve estar logado como secretaria |
| Pós-Condições   | O sistema deve armazenar as informações do novo professor |
| Ponto de Inclusão | UC007 - Emitir Carteira de Filiado |
| Ponto de Extensão | Não há                  |


**Fluxo Principal**
1. A secretaria seleciona a opção de adicionar professor.
2. O sistema exibe o formulário de cadastro do professor.
3. A secretaria preenche o formulário com as informações do professor.
4. O sistema armazena as informações do novo professor.

**Fluxo de Extensão**
* 4a. Carteira de filiado
* 4a1. O sistema solicita a emissão de carteira de filiado para o novo professor.

***

### UC007 - Emitir Carteira de Filiado
| Identificador   | UC007                    |
|-----------------|--------------------------|
| Atores          | Principal: Secretaria    |
| Sumário         | Emitir carteira de filiado para novo professor |
| Complexidade    | Baixa                    |
| Pré-Condições   | O sistema deve exibir o formulário de emissão de carteira e o usuário deve estar logado como secretaria |
| Pós-Condições   | O sistema deve armazenar as informações da nova carteira emitida |
| Ponto de Inclusão | Não há                  |
| Ponto de Extensão | Não há                  |


**Fluxo Principal**
1. A secretaria seleciona a opção de emitir carteira de filiado.
2. O sistema exibe o formulário de emissão de carteira.
3. A secretaria preenche o formulário com as informações do filiado.
4. O sistema armazena as informações da nova carteira emitida.

***

### UC008 - Adicionar Aluno
| Identificador   | UC008                    |
|-----------------|--------------------------|
| Atores          | Principal: Secretaria    |
| Sumário         | Adicionar novo aluno ao sistema |
| Complexidade    | Média                    |
| Pré-Condições   | O sistema deve exibir o formulário de cadastro do aluno e o usuário deve estar logado como secretaria |
| Pós-Condições   | O sistema deve armazenar as informações do novo aluno |
| Ponto de Inclusão | UC007 - Emitir Carteira de Filiado |
| Ponto de Extensão | Não há                  |


**Fluxo Principal**
1. A secretaria seleciona a opção de adicionar aluno.
2. O sistema exibe o formulário de cadastro do aluno.
3. A secretaria preenche o formulário com as informações do aluno.
4. O sistema armazena as informações do novo aluno.

**Fluxo de Extensão**
* 4a. Carteira de filiado
* 4a1. O sistema solicita a emissão de carteira de filiado para o novo aluno.

***

### UC009 - Atualizar Entidades Acadêmicas
| Identificador   | UC009                    |
|-----------------|--------------------------|
| Atores          | Principal: Secretaria    |
| Sumário         | Atualizar informações de entidades acadêmicas |
| Complexidade    | Média                    |
| Pré-Condições   | O sistema deve exibir o formulário de atualização de entidades e o usuário deve estar logado como secretaria |
| Pós-Condições   | O sistema deve armazenar as informações atualizadas da entidade |
| Ponto de Inclusão | UC010 - Buscar Entidades/Academias |
| Ponto de Extensão | Não há                  |


**Fluxo Principal**
1. A secretaria busca a entidade acadêmica a ser atualizada.
2. O sistema exibe o formulário de atualização de dados da entidade.
3. A secretaria preenche o formulário com as novas informações.
4. O sistema armazena as informações atualizadas da entidade.

**Fluxo Alternativo**
* 2a. Entidade inexistente
* 2a1. O sistema informa que a entidade buscada não existe no sistema.
* 2a2. Retorna ao passo 1 do fluxo principal.

***

### UC010 - Buscar Entidades/Academias
| Identificador   | UC010                    |
|-----------------|--------------------------|
| Atores          | Principal: Secretaria    |
| Sumário         | Buscar informações de entidades acadêmicas |
| Complexidade    | Baixa                    |
| Pré-Condições   | O usuário deve estar logado como secretaria |
| Pós-Condições   | O sistema deve exibir as informações da entidade encontrada |
| Ponto de Inclusão | Não há                  |
| Ponto de Extensão | Não há                  |


**Fluxo Principal**
1. A secretaria insere o critério de busca da entidade.
2. O sistema exibe os dados da entidade encontrada.

**Fluxo Alternativo**
* 2a. Entidade inexistente
* 2a1. O sistema informa que a entidade buscada não existe no sistema.
* 2a2. Retorna ao passo 1 do fluxo principal.

***

### UC011 - Adicionar Entidades Acadêmicas
| Identificador   | UC011                    |
|-----------------|--------------------------|
| Atores          | Principal: Secretaria    |
| Sumário         | Adicionar nova entidade acadêmica ao sistema |
| Complexidade    | Média                    |
| Pré-Condições   | O sistema deve exibir o formulário de cadastro da entidade e o usuário deve estar logado como secretaria |
| Pós-Condições   | O sistema deve armazenar as informações da nova entidade |
| Ponto de Inclusão | Não há                  |
| Ponto de Extensão | Não há                  |


**Fluxo Principal**
1. A secretaria seleciona a opção de adicionar entidade acadêmica.
2. O sistema exibe o formulário de cadastro da entidade.
3. A secretaria preenche o formulário com as informações da entidade.
4. O sistema armazena as informações da nova entidade acadêmica.
