# Diagrama
![](https://raw.githubusercontent.com/unifgabsantos/Sistema-de-Judocas/master/Documents/Diagrama%20de%20Casos%20de%20Uso.PNG)

# Especificações

## UC001 - Adicionar Aluno

| | Caso de Uso |
| --- | --- |
| Identificador | UC001 |
| Descrição | Registra um aluno no sistema |
| Ator(es) | Primário: Secretário. <br/> Secundário: Aluno, Professor. |
| Prioridade | Alta |
| Risco | Baixo |
| Pré-condições / Suposições | 1. A máquina do secretário está operável. <br/> 2. O secretário entrou no sistema com seu login e está na tela principal. <br/> 3. O aluno aceitou as condições de filiação e a taxa já foi paga. <br/> |
| Trigger | O Aluno ou Professor solicita ao secretário filiação de Aluno na Federação. |
| Fluxo de Eventos | 1. O Aluno ou Professor solicita filiação de um aluno; <br/> 2. O Secretário seleciona a opção “Cadastrar Aluno” no sistema; <br/> 3. O Sistema exibe a tela de cadastro de alunos; <br/> 4. O Aluno ou Professor fornece os dados do aluno a ser cadastrado; <br> 5. O Secretário insere os dados do Aluno no sistema; <br> 6. O Secretário seleciona a opção “Confirmar Cadastro”; <br> 7. O Sistema confirma a filiação do Aluno e emite a carteira de filiado; |
| Fluxo Alternativo | <u>6.a Dados inválidos foram fornecidos.</u> <br> 6.a.1 O Sistema informa que dados inválidos foram fornecidos e solicita que os mesmos sejam corrigidos; <br> 6.a.2 Retorna para o passo 3. <br><br> <u>6.b Dados obrigatórios não foram fornecidos.</u> <br> 6.b.1 O Sistema informa que dados obrigatórios não foram fornecidos e solicita que os mesmos sejam fornecidos; <br> 6.b.2 Retorna para o passo 3. |
| Pós-condições | 1. O Sistema armazena os dados do Aluno e emite carteira de filiado |
| Requisitos não-funcionais relacionados | Usabilidade <br> Confiabilidade <br> Performance <br> Integridade |

## UC002 - Adicionar Professor

| | Caso de Uso |
| --- | --- |
| Identificador | UC002 |
| Descrição | Registra um professor no sistema |
| Ator(es) | Primário: Secretário. <br/> Secundário: Professor. |
| Prioridade | Alta |
| Risco | Baixo |
| Pré-condições / Suposições | 1. A máquina do secretário está operável. <br/> 2. O secretário entrou no sistema com seu login e está na tela principal. <br/> 3. O Professor foi autorizado pela Federação para ministrar aulas de judô. <br/> |
| Trigger | O Professor solicita ao secretário sua filiação. |
| Fluxo de Eventos | 1. O Professor solicita seu cadastro; <br/> 2. O Secretário seleciona a opção “Cadastrar Professor” no sistema; <br/> 3. O Sistema exibe a tela de cadastro de professores; <br/> 4. Se o Professor já tem registro no Sistema como Aluno; <br> &nbsp; 4.1 O Secretário seleciona a opção “Buscar Filiado”; <br> &nbsp; 4.2 O Sistema mostra a tela de busca de filiados, com a opção de buscar por 'Nº Filiado', 'Nome', 'RG' ou 'CPF'; <br> &nbsp; 4.3 O Secretário informa os dados que sabe sobre o Professor; <br> &nbsp; 4.4 O Secretário seleciona a opção “Buscar” <br> &nbsp; 4.5 O Sistema mostra uma lista de possíveis Professores; <br> &nbsp; 4.6 O Secretário seleciona o professor que está procurando; <br> 5. Senão <br> &nbsp; 5.1 O Secretário insere os dados do Professor ao Sistema; <br> 6. O Secretário insere as Entidades em que o professor ministra aulas; <br> 7. O Secretário seleciona a opção “Confirmar Cadastro”; <br> 8. O Sistema confirma o cadastro do Professor e informa o número de filiado do mesmo. |
| Fluxo Alternativo | <u>4.4.a O Sistema não encontrou nenhum Professor com os dados informados.</u> <br> 4.4.a.1 O Sistema informa que nenhum professor foi encontrado com os dados fornecidos; <br> 4.4.a.2 Retorna para o passo 4.2. <br><br> <u>4.4.b Dados inválidos foram fornecidos.</u> <br> 4.4.b.1 O Sistema informa que dados inválidos foram fornecidos e solicita que os mesmos sejam corrigidos; <br> 4.4.b.2 Retorna para o passo 4.2. <br><br> <u>4.4.c Nenhum dado foi fornecido.</u> <br> 4.4.c.1 O Sistema informa que nenhum dado foi fornecido e solicita que o secretário digite ao menos um campo para pesquisa; <br> 4.4.c.2 Retorna para o passo 4.2. <br><br> <u>7.a Dados inválidos foram fornecidos.</u> <br> 7.a.1 O Sistema informa que dados inválidos foram fornecidos e solicita que os mesmos sejam corrigidos; <br> 7.a.2 Retorna para o passo 3. <br><br> <u>7.b Dados obrigatórios não foram fornecidos.</u> <br> 7.b.1 O Sistema informa que dados obrigatórios não foram fornecidos e solicita que os mesmos sejam fornecidos; <br> 7.b.2 Retorna para o passo 3. |
| Pós-condições | 1. O Sistema armazena os dados do Professor e emite carteira de filiado |
| Requisitos não-funcionais relacionados | Usabilidade <br> Confiabilidade <br> Performance <br> Integridade |


***

## UC003 - Emitir Carteira de Filiado

| | Caso de Uso |
| --- | --- |
| Identificador | UC003 |
| Descrição | Gera e imprime a carteira de filiado do Aluno ou Professor |
| Ator(es) | Primário: Secretário. <br/> Secundário: Aluno, Professor. |
| Prioridade | Alta |
| Risco | Baixo |
| Pré-condições / Suposições | 1. A máquina do secretário está operável. <br/> 2. Aluno/Professor foi adicionado no sistema. <br/> |
| Trigger | Cadastro do Aluno/Professor foi realizado no sistema |
| Fluxo de Eventos | 1. Sistema exibe os dados do Aluno/Professor que foi cadastrado; <br> 2. Sistema gera e imprime a carteira de filiado para o Aluno/Professor cadastrado. |
| Fluxo Alternativo | |
| Pós-condições | 1. O Sistema imprime a carteira de filiado para o Aluno/Professor correspondente |
| Requisitos não-funcionais relacionados | Usabilidade <br> Confiabilidade <br> Performance <br> Integridade |


***

## UC004 - Apagar Aluno

| | Caso de Uso |
| --- | --- |
| Identificador | UC004 |
| Descrição | Deleta o registro de um aluno cadastrado no sistema |
| Ator(es) | Primário: Secretário. <br/> Secundário: Aluno, Professor. |
| Prioridade | Alta |
| Risco | Alto |
| Pré-condições / Suposições | 1. A máquina do secretário está operável. <br/> 2. O secretário entrou no sistema com seu login e está na tela principal. <br/> 3. O aluno já deve estar cadastrado no sistema. <br/> 4. O Secretário sabe o número de registro do Aluno na Federação, ou sabe outras informações para que possa localizá-lo no sistema. <br/> |
| Trigger | Desfiliação ou problemas com o cadastro do Aluno no sistema é notificado ao Secretário pelo Professor ou Aluno. |
| Fluxo de Eventos | 1. O Secretário seleciona a opção "Deletar Aluno” no sistema; <br/> 2. O Sistema exibe a tela de exclusão de alunos, com a opção de buscar o aluno a ser deletado por 'Nº Filiado', 'Nome', 'RG' ou 'CPF'; <br/> 3. O Secretário fornece ao sistema algum dado que possa localizar o Aluno a ser deletado; <br/> 4. O Sistema exibe os dados do Aluno a ser deletado; <br> 5. O Secretário digita o motivo e seleciona a opção 'Confirmar exclusão do Aluno'; <br> 6. O Sistema confirma a exclusão do Aluno. |
| Fluxo Alternativo | <u>3.a O Sistema não encontrou nenhum Aluno com os dados informados.</u> <br> 3.a.1 O Sistema informa que nenhum aluno foi encontrado com os dados fornecidos; <br> 3.a.2 Retorna para o passo 2. <br><br> <u>3.b Dados inválidos foram fornecidos.</u> <br> 3.b.1 O Sistema informa que dados inválidos foram fornecidos e solicita que os mesmos sejam corrigidos; <br> 3.b.2 Retorna para o passo 2. <br><br> <u>3.c Nenhum dado foi fornecido.</u> <br> 3.c.1 O Sistema informa que nenhum dado foi fornecido e solicita que o secretário digite ao menos um campo para pesquisa; <br> 3.c.2 Retorna para o passo 2. <br><br> <u>5.a Motivo não foi preenchido.</u> <br> 5.a.1 O sistema informa que não foi digitado o motivo da exclusão; <br> 5.a.2 Retorna para o passo 4. |
| Pós-condições | O sistema mantém registrado o histórico da exclusão, armazenando o 'nome' do secretário que deletou, 'motivo' e o 'registro de aluno' excluído |
| Requisitos não-funcionais relacionados | Usabilidade <br> Confiabilidade <br> Performance <br> Integridade |


***

## UC005 - Atualizar Aluno

| | Caso de Uso |
| --- | --- |
| Identificador | UC005 |
| Descrição | Atualiza os dados pessoais de um aluno previamente cadastrado no sistema |
| Ator(es) | Primário: Secretário. <br/> Secundário: Aluno, Professor. |
| Prioridade | Alta |
| Risco | Médio |
| Pré-condições / Suposições | 1. A máquina do secretário está operável. <br/> 2. O secretário entrou no sistema com seu login e está na tela principal. <br/> 3. O aluno já deve estar cadastrado no sistema. <br/> 4. O Secretário sabe o número de registro do Aluno na Federação, ou sabe outras informações para que possa localizá-lo no sistema. <br/> |
| Trigger | Mudanças nos dados pessoais do Aluno são notificados ao Secretário por Professor ou Aluno. |
| Fluxo de Eventos | 1. O Secretário seleciona a opção “Atualizar Aluno” no sistema; <br/> 2. O Sistema exibe a tela de atualização de alunos, com a opção de buscar o aluno a ser atualizado por 'Nº Filiado', 'Nome', 'RG' ou 'CPF'; <br/> 3. O Secretário fornece ao sistema algum dado que possa localizar o Aluno a ser atualizado; <br/> 4. O Sistema exibe os dados do Aluno a ser atualizado; <br> 5. O Secretário fornece os novos dados do Aluno; <br> 6. O Secretário seleciona a opção “Atualizar Dados”; <br> 7. O Sistema confirma a atualização dos dados do Aluno. |
| Fluxo Alternativo | <u>3.a O Sistema não encontrou nenhum Aluno com os dados informados.</u> <br> 3.a.1 O Sistema informa que nenhum aluno foi encontrado com os dados fornecidos; <br> 3.a.2 Retorna para o passo 2. <br><br> <u>3.b Dados inválidos foram fornecidos.</u> <br> 3.b.1 O Sistema informa que dados inválidos foram fornecidos e solicita que os mesmos sejam corrigidos; <br> 3.b.2 Retorna para o passo 2. <br><br> <u>3.c Nenhum dado foi fornecido.</u> <br> 3.c.1 O Sistema informa que nenhum dado foi fornecido e solicita que o secretário digite ao menos um campo para pesquisa; <br> 3.c.2 Retorna para o passo 2. <br><br> <u>6.a Dados inválidos foram fornecidos.</u> <br> 6.a.1 O Sistema informa que dados inválidos foram fornecidos e solicita que os mesmos sejam corrigidos; <br> 6.a.2 Retorna para o passo 5. <br><br> <u>6.b Dados obrigatórios não foram fornecidos.</u> <br> 6.b.1 O Sistema informa que dados obrigatórios não foram fornecidos e solicita que os mesmos sejam fornecidos; <br> 6.b.2 Retorna para o passo 5. |
| Pós-condições | O sistema armazena o histórico de modificações, com as informações do 'nome do aluno atualizado', 'nome do secretário' e 'campos modificados' |
| Requisitos não-funcionais relacionados | Usabilidade <br> Confiabilidade <br> Performance <br> Integridade |


***

## UC006 - Buscar Aluno

| | Caso de Uso |
| --- | --- |
| Identificador | UC006 |
| Descrição | Pesquisa por alunos cadastrados no sistema |
| Ator(es) | Primário: Secretário. <br/> Secundário: Aluno, Professor. |
| Prioridade | Alta |
| Risco | Baixo |
| Pré-condições / Suposições | 1. A máquina do secretário está operável. <br/> 2. O secretário entrou no sistema com seu login e está na tela principal. <br/> 3. Já existem alunos cadastrados no sistema. <br/> 4. O secretário já sabe qual aluno vai buscar e alguns dados sobre ele. <br/> |
| Trigger | O Secretário necessita dos dados de um aluno; <br> Atualizar aluno; <br> Deletar aluno. |
| Fluxo de Eventos | 1. O Secretário seleciona a opção “Pesquisar Aluno” no sistema; <br/> 2. O Sistema exibe a tela de busca de alunos, com a opção de buscar por 'Nº Filiado', 'Nome', 'RG' ou 'CPF'; <br/> 3. O Secretário fornece ao sistema um dos dados que ele sabe sobre o aluno; <br/> 4. O Secretário seleciona a opção “Buscar”; <br> 5. De acordo com os dados fornecidos pelo Secretário, o sistema retorna uma lista de possíveis alunos que o Secretário estava procurando. |
| Fluxo Alternativo | <u>4.a O Sistema não encontrou nenhum Aluno com os dados informados.</u> <br> 4.a.1 O Sistema informa que nenhum aluno foi encontrado com os dados fornecidos; <br> 4.a.2 Retorna para o passo 2. <br><br> <u>4.b Dados inválidos foram fornecidos.</u> <br> 4.b.1 O Sistema informa que dados inválidos foram fornecidos e solicita que os mesmos sejam corrigidos; <br> 4.b.2 Retorna para o passo 2. <br><br> <u>4.c Nenhum dado foi fornecido.</u> <br> 4.c.1 O Sistema informa que nenhum dado foi fornecido e solicita que o secretário digite ao menos um campo para pesquisa; <br> 4.c.2 Retorna para o passo 2. |
| Pós-condições | |
| Requisitos não-funcionais relacionados | Usabilidade <br> Confiabilidade <br> Performance <br> Integridade |


***

## UC007 - Emitir 2° via da Carteira de Filiado

| | Caso de Uso |
| --- | --- |
| Identificador | UC007 |
| Descrição | Imprime a 2° via da carteira de filiado do Aluno ou Professor |
| Ator(es) | Primário: Secretário. <br/> Secundário: Aluno, Professor. |
| Prioridade | Alta |
| Risco | Baixo |
| Pré-condições / Suposições | 1. A máquina do secretário está operável. <br/> 2. O secretário entrou no sistema com seu login e está na tela principal. <br> 3. O aluno/professor já deve estar cadastrado no sistema. <br/> 4. O Secretário sabe alguma informação para que possa localizá-lo no sistema. |
| Trigger |Aluno ou professor solicita a emissão da 2° via da carteira de filiado |
| Fluxo de Eventos | 1.  O Secretário seleciona a opção “Emitir 2° via da Carteira de Filiado” no sistema; <br/> 2. O Sistema exibe a tela de emissão 2° via da carteira de filiado, com a opção de buscar o Aluno/Professor que será gerado a carteira; <br/> 3. O Secretário fornece ao sistema algum dado que possa localizar o Aluno/Professor; <br/> 4. O Sistema exibe os dados do Aluno/Professor; <br> 5. O Secretário seleciona a opção 'Confirmar 2° via da carteira de filiado'; <br> 6. O Sistema gera a carteira de filiado e realiza a impressão. |
| Fluxo Alternativo | <u>3.a O Sistema não encontrou nenhum Aluno/Professor com os dados informados.</u> <br> 3.a.1 O Sistema informa que nenhum aluno e nenhum professor foi encontrado com os dados fornecidos; <br> 3.a.2 Retorna para o passo 2. <br><br> <u>3.b Dados inválidos foram fornecidos.</u> <br> 3.b.1 O Sistema informa que dados inválidos foram fornecidos e solicita que os mesmos sejam corrigidos; <br> 3.b.2 Retorna para o passo 2. <br><br> <u>3.c Nenhum dado foi fornecido.</u> <br> 3.c.1 O Sistema informa que nenhum dado foi fornecido e solicita que o secretário digite ao menos um campo para pesquisa; <br> 3.c.2 Retorna para o passo 2. |
| Pós-condições | 1. O Sistema imprime a 2° via da carteira de filiado para o Aluno/Professor selecionado |
| Requisitos não-funcionais relacionados | Usabilidade <br> Confiabilidade <br> Performance <br> Integridade |


***

## UC008 - Apagar Professor

| | Caso de Uso |
| --- | --- |
| Identificador | UC008 |
| Descrição | Deleta o registro de um professor cadastrado no sistema |
| Ator(es) | Primário: Secretário. <br/> Secundário: Professor. |
| Prioridade | Alta |
| Risco | Alto |
| Pré-condições / Suposições | 1. A máquina do secretário está operável. <br/> 2. O secretário entrou no sistema com seu login e está na tela principal. <br/> 3. O professor já deve estar cadastrado no sistema. <br/> 4. O Secretário sabe o número de registro do Professor na Federação, ou sabe outras informações para que possa localizá-lo no sistema. <br/> |
| Trigger | Desfiliação ou problemas com o cadastro do Professor no sistema é notificado ao Secretário pelo Professor. |
| Fluxo de Eventos | 1. O Secretário seleciona a opção "Deletar Professor” no sistema; <br/> 2. O Sistema exibe a tela de exclusão de professores, com a opção de buscar o professor a ser deletado por 'Nº Filiado', 'Nome', 'RG' ou 'CPF'; <br/> 3. O Secretário fornece ao sistema algum dado que possa localizar o Professor a ser deletado; <br/> 4. O Sistema exibe os dados do Professor a ser deletado; <br> 5. O Secretário digita o motivo e seleciona a opção 'Confirmar exclusão do Professor'; <br> 6. O Sistema confirma a exclusão do Professor. |
| Fluxo Alternativo | <u>3.a O Sistema não encontrou nenhum Professor com os dados informados.</u> <br> 3.a.1 O Sistema informa que nenhum professor foi encontrado com os dados fornecidos; <br> 3.a.2 Retorna para o passo 2. <br><br> <u>3.b Dados inválidos foram fornecidos.</u> <br> 3.b.1 O Sistema informa que dados inválidos foram fornecidos e solicita que os mesmos sejam corrigidos; <br> 3.b.2 Retorna para o passo 2. <br><br> <u>3.c Nenhum dado foi fornecido.</u> <br> 3.c.1 O Sistema informa que nenhum dado foi fornecido e solicita que o secretário digite ao menos um campo para pesquisa; <br> 3.c.2 Retorna para o passo 2. <br><br> <u>5.a Motivo não foi preenchido.</u> <br> 5.a.1 O sistema informa que não foi digitado o motivo da exclusão; <br> 5.a.2 Retorna para o passo 4. |
| Pós-condições | O sistema mantém registrado o histórico da exclusão, armazenando o 'nome' do secretário que deletou, 'motivo' e o 'registro de professor' excluído |
| Requisitos não-funcionais relacionados | Usabilidade <br> Confiabilidade <br> Performance <br> Integridade |


***

## UC009 - Atualizar Professor
| | Caso de Uso |
| --- | --- |
| Identificador | UC009 |
| Descrição | Atualiza os dados pessoais de um professor previamente cadastrado no sistema |
| Ator(es) | Primário: Secretário. <br/> Secundário: Professor. |
| Prioridade | Alta |
| Risco | Médio |
| Pré-condições / Suposições | 1. A máquina do secretário está operável. <br/> 2. O secretário entrou no sistema com seu login e está na tela principal. <br/> 3. O professor já deve estar cadastrado no sistema. <br/> 4. O Secretário sabe o número de registro do Professor na Federação, ou sabe outras informações para que possa localizá-lo no sistema. <br/> |
| Trigger | Mudanças nos dados pessoais do Professor são notificados ao Secretário pelo mesmo. |
| Fluxo de Eventos | 1. O Secretário seleciona a opção “Atualizar Professor” no sistema; <br/> 2. O Sistema exibe a tela de atualização de professores, com a opção de buscar o professor a ser atualizado por 'Nº Filiado', 'Nome', 'RG' ou 'CPF'; <br/> 3. O Secretário fornece ao sistema algum dado que possa localizar o Professor a ser atualizado; <br/> 4. O Sistema exibe os dados do Professor a ser atualizado; <br> 5. O Secretário fornece os novos dados do Professor; <br> 6. O Secretário seleciona a opção “Atualizar Dados”; <br> 7. O Sistema confirma a atualização dos dados do Professor. |
| Fluxo Alternativo | <u>3.a O Sistema não encontrou nenhum Professor com os dados informados.</u> <br> 3.a.1 O Sistema informa que nenhum professor foi encontrado com os dados fornecidos; <br> 3.a.2 Retorna para o passo 2. <br><br> <u>3.b Dados inválidos foram fornecidos.</u> <br> 3.b.1 O Sistema informa que dados inválidos foram fornecidos e solicita que os mesmos sejam corrigidos; <br> 3.b.2 Retorna para o passo 2. <br><br> <u>3.c Nenhum dado foi fornecido.</u> <br> 3.c.1 O Sistema informa que nenhum dado foi fornecido e solicita que o secretário digite ao menos um campo para pesquisa; <br> 3.c.2 Retorna para o passo 2. <br><br> <u>6.a Dados inválidos foram fornecidos.</u> <br> 6.a.1 O Sistema informa que dados inválidos foram fornecidos e solicita que os mesmos sejam corrigidos; <br> 6.a.2 Retorna para o passo 5. <br><br> <u>6.b Dados obrigatórios não foram fornecidos.</u> <br> 6.b.1 O Sistema informa que dados obrigatórios não foram fornecidos e solicita que os mesmos sejam fornecidos; <br> 6.b.2 Retorna para o passo 5. |
| Pós-condições | O sistema armazena o histórico de modificações, com as informações do 'nome do professor atualizado', 'nome do secretário' e 'campos modificados' |
| Requisitos não-funcionais relacionados | Usabilidade <br> Confiabilidade <br> Performance <br> Integridade |


***

## UC010 - Buscar Professor

| | Caso de Uso |
| --- | --- |
| Identificador | UC010 |
| Descrição | Pesquisa por professores cadastrados no sistema |
| Ator(es) | Primário: Secretário. <br/> Secundário: Professor. |
| Prioridade | Alta |
| Risco | Baixo |
| Pré-condições / Suposições | 1. A máquina do secretário está operável. <br/> 2. O secretário entrou no sistema com seu login e está na tela principal. <br/> 3. Já existem professores cadastrados no sistema. <br/> 4. O secretário já sabe qual professor vai buscar e alguns dados sobre ele. <br/> |
| Trigger | O Secretário necessita dos dados de um professor; <br> Atualizar professor; <br> Deletar professor. |
| Fluxo de Eventos | 1. O Secretário seleciona a opção “Pesquisar Professor” no sistema; <br/> 2. O Sistema exibe a tela de busca de professores, com a opção de buscar por 'Nº Filiado', 'Nome', 'RG' ou 'CPF'; <br/> 3. O Secretário fornece ao sistema um dos dados que ele sabe sobre o professor; <br/> 4. O Secretário seleciona a opção “Buscar”; <br> 5. De acordo com os dados fornecidos pelo Secretário, o sistema retorna uma lista de possíveis professores que o Secretário estava procurando. |
| Fluxo Alternativo | <u>4.a O Sistema não encontrou nenhum Professor com os dados informados.</u> <br> 4.a.1 O Sistema informa que nenhum professor foi encontrado com os dados fornecidos; <br> 4.a.2 Retorna para o passo 2. <br><br> <u>4.b Dados inválidos foram fornecidos.</u> <br> 4.b.1 O Sistema informa que dados inválidos foram fornecidos e solicita que os mesmos sejam corrigidos; <br> 4.b.2 Retorna para o passo 2. <br><br> <u>4.c Nenhum dado foi fornecido.</u> <br> 4.c.1 O Sistema informa que nenhum dado foi fornecido e solicita que o secretário digite ao menos um campo para pesquisa; <br> 4.c.2 Retorna para o passo 2. |
| Pós-condições | |
| Requisitos não-funcionais relacionados | Usabilidade <br> Confiabilidade <br> Performance <br> Integridade |


***

## UC011 - Gerar relatório

| | Caso de Uso |
| --- | --- |
| Identificador | UC011 |
| Descrição | Gera relatórios no sistema |
| Ator(es) | Primário: Secretário. <br/> Secundário: Aluno, Professor. |
| Prioridade | Baixa |
| Risco | Baixo |
| Pré-condições / Suposições | 1. A máquina do secretário está operável. <br/> 2. O secretário entrou no sistema com seu login e está na tela principal. |
| Trigger | É solicitado ao secretário algum relatório no sistema. |
| Fluxo de Eventos | 1. Alguma pessoa autorizada solicita ao secretário a impressão de um relatório; <br/> 2. O Secretário seleciona a opção “Emitir Relatório” no sistema; <br/> 3. O Sistema exibe a tela de emissão de relatórios, mostrando todas as opções de impressão; <br/> 4. Se o relatório a ser impresso é uma lista de alunos; <br> &nbsp; 4.1 O Secretário seleciona a opção “Relatório Alunos”; <br> 5. Se o relatório a ser impresso é uma lista de professores <br> &nbsp; 5.1 O Secretário seleciona a opção “Relatório Professores”; <br> 6. Se o relatório a ser impresso é uma lista de entidades <br> &nbsp; 6.1 O Secretário seleciona a opção “Relatório Entidades”; <br> 7. Se o relatório a ser impresso é uma lista de aniversariantes <br> &nbsp; 7.1 O Secretário seleciona a opção “Relatório Aniversariantes”; <br> 8. O secretário confirma a impressão |
| Fluxo Alternativo | <u>8.a O secretário cancela a operação </u> <br> 8.a.1 O sistema informa que a operação foi cancelada <br> 8.a.1 Volta ao passo 2. |
| Pós-condições | 1. O Sistema imprime o relatório escolhido |
| Requisitos não-funcionais relacionados | Usabilidade <br> Confiabilidade <br> Performance <br> Integridade |

## UC012 - Adicionar Entidade/Academias

| | Caso de Uso |
| --- | --- |
| Identificador | UC012 |
| Descrição | Registra um entidade no sistema |
| Ator(es) | Primário: Secretário. <br/> Secundário: Professor. |
| Prioridade | Alta |
| Risco | Baixo |
| Pré-condições / Suposições | 1. A máquina do secretário está operável. <br/> 2. O secretário entrou no sistema com seu login e está na tela principal. <br/> 3. Uma nova entidade precisa ser associada a um professor <br/> |
| Trigger | Uma nova entidade oferece prática de Judô |
| Fluxo de Eventos | 1. O Professor informa que ministra aulas em uma entidade que ainda não está cadastrada no sistema e fornece-lhe os dados sobre a Entidade; <br/> 2. O Secretário seleciona a opção “Cadastrar Entidade” no sistema; <br/> 3. O Sistema exibe a tela de cadastro de entidades; <br> 4. O Secretário insere os dados da Entidade no sistema; <br> 5. O Secretário seleciona a opção “Confirmar Cadastro”; <br> 6. O Sistema confirma o cadastro da entidade. |
| Fluxo Alternativo | <u>5.a Dados inválidos foram fornecidos.</u> <br> 5.a.1 O Sistema informa que dados inválidos foram fornecidos e solicita que os mesmos sejam corrigidos; <br> 5.a.2 Retorna para o passo 3. <br><br> <u>5.b Dados obrigatórios não foram fornecidos.</u> <br> 5.b.1 O Sistema informa que dados obrigatórios não foram fornecidos e solicita que os mesmos sejam fornecidos; <br> 5.b.2 Retorna para o passo 3. |
| Pós-condições | 1. O Sistema armazena os dados da Entidade cadastrada |
| Requisitos não-funcionais relacionados | Usabilidade <br> Confiabilidade <br> Performance <br> Integridade |


***

## UC013 - Atualizar Entidade/Academias

| | Caso de Uso |
| --- | --- |
| Identificador | UC013 |
| Descrição | Atualiza os dados de uma entidade previamente cadastrada no sistema |
| Ator(es) | Primário: Secretário. |
| Prioridade | Alta |
| Risco | Médio |
| Pré-condições / Suposições | 1. A máquina do secretário está operável. <br/> 2. O secretário entrou no sistema com seu login e está na tela principal. <br/> 3. A entidade já deve estar cadastrada no sistema. <br/> 4. O Secretário sabe alguma informação para que possa localizá-la no sistema. <br/> |
| Trigger | Mudanças nos dados da entidade são notificados ao Secretário. |
| Fluxo de Eventos | 1. O Secretário seleciona a opção “Atualizar Entidade” no sistema; <br/> 2. O Sistema exibe a tela de atualização de entidades, com a opção de buscar a entidade a ser atualizada por 'Nome' ou 'CNPJ'; <br/> 3. O Secretário fornece ao sistema algum dado que possa localizar a Entidade a ser atualizada; <br/> 4. O Sistema exibe os dados da Entidade a ser atualizada; <br> 5. O Secretário fornece os novos dados da Entidade; <br> 6. O Secretário seleciona a opção “Atualizar Dados”; <br> 7. O Sistema confirma a atualização dos dados da Entidade. |
| Fluxo Alternativo | <u>3.a O Sistema não encontrou nenhuma Entidade com os dados informados.</u> <br> 3.a.1 O Sistema informa que nenhuma entidade foi encontrada com os dados fornecidos; <br> 3.a.2 Retorna para o passo 2. <br><br> <u>3.b Dados inválidos foram fornecidos.</u> <br> 3.b.1 O Sistema informa que dados inválidos foram fornecidos e solicita que os mesmos sejam corrigidos; <br> 3.b.2 Retorna para o passo 2. <br><br> <u>3.c Nenhum dado foi fornecido.</u> <br> 3.c.1 O Sistema informa que nenhum dado foi fornecido e solicita que o secretário digite ao menos um campo para pesquisa; <br> 3.c.2 Retorna para o passo 2. <br><br> <u>6.a Dados inválidos foram fornecidos.</u> <br> 6.a.1 O Sistema informa que dados inválidos foram fornecidos e solicita que os mesmos sejam corrigidos; <br> 6.a.2 Retorna para o passo 5. <br><br> <u>6.b Dados obrigatórios não foram fornecidos.</u> <br> 6.b.1 O Sistema informa que dados obrigatórios não foram fornecidos e solicita que os mesmos sejam fornecidos; <br> 6.b.2 Retorna para o passo 5. |
| Pós-condições | O sistema armazena o histórico de modificações, com as informações do 'nome da entidade atualizada', 'nome do secretário' e 'campos modificados' |
| Requisitos não-funcionais relacionados | Usabilidade <br> Confiabilidade <br> Performance <br> Integridade |


***

## UC014 - Apagar Entidade/Academias

| | Caso de Uso |
| --- | --- |
| Identificador | UC014 |
| Descrição | Deleta o registro de uma entidade cadastrada no sistema |
| Ator(es) | Primário: Secretário. |
| Prioridade | Alta |
| Risco | Alto |
| Pré-condições / Suposições | 1. A máquina do secretário está operável. <br/> 2. O secretário entrou no sistema com seu login e está na tela principal. <br/> 3. A entidade já deve estar cadastrada no sistema. <br/> 4. O Secretário sabe alguma informação para que possa localizá-la no sistema. <br/> |
| Trigger | Entidade não oferece mais a prática de Judô |
| Fluxo de Eventos | 1. O Secretário seleciona a opção "Deletar Entidade” no sistema; <br/> 2. O Sistema exibe a tela de exclusão de entidades, com a opção de buscar a entidade a ser deletada por 'Nome' ou 'CNPJ'; <br/> 3. O Secretário fornece ao sistema algum dado que possa localizar a Entidade a ser deletada; <br/> 4. O Sistema exibe os dados da Entidade a ser deletada; <br> 5. O Secretário digita o motivo e seleciona a opção 'Confirmar exclusão da Entidade'; <br> 6. O Sistema confirma a exclusão da Entidade. |
| Fluxo Alternativo | <u>3.a O Sistema não encontrou nenhuma Entidade com os dados informados.</u> <br> 3.a.1 O Sistema informa que nenhuma entidade foi encontrada com os dados fornecidos; <br> 3.a.2 Retorna para o passo 2. <br><br> <u>3.b Dados inválidos foram fornecidos.</u> <br> 3.b.1 O Sistema informa que dados inválidos foram fornecidos e solicita que os mesmos sejam corrigidos; <br> 3.b.2 Retorna para o passo 2. <br><br> <u>3.c Nenhum dado foi fornecido.</u> <br> 3.c.1 O Sistema informa que nenhum dado foi fornecido e solicita que o secretário digite ao menos um campo para pesquisa; <br> 3.c.2 Retorna para o passo 2. <br><br> <u>5.a Motivo não foi preenchido.</u> <br> 5.a.1 O sistema informa que não foi digitado o motivo da exclusão; <br> 5.a.2 Retorna para o passo 4. |
| Pós-condições | O sistema mantém registrado o histórico da exclusão, armazenando o 'nome' do secretário que deletou, 'motivo' e o 'registro de entidade' excluído |
| Requisitos não-funcionais relacionados | Usabilidade <br> Confiabilidade <br> Performance <br> Integridade |


***

## UC015 - Buscar Entidade/Academias

| | Caso de Uso |
| --- | --- |
| Identificador | UC015 |
| Descrição | Pesquisa por entidades cadastrados no sistema |
| Ator(es) | Primário: Secretário. |
| Prioridade | Alta |
| Risco | Baixo |
| Pré-condições / Suposições | 1. A máquina do secretário está operável. <br/> 2. O secretário entrou no sistema com seu login e está na tela principal. <br/> 3. Já existem entidades cadastrados no sistema. <br/> 4. O secretário já sabe qual entidade vai buscar e alguns dados sobre ele. <br/> |
| Trigger | O Secretário necessita dos dados de uma entidade; <br> Atualizar entidade; <br> Deletar entidade. |
| Fluxo de Eventos | 1. O Secretário seleciona a opção “Pesquisar Entidades” no sistema; <br/> 2. O Sistema exibe a tela de busca de entidades, com a opção de buscar por 'Nome' ou 'CNPJ'; <br/> 3. O Secretário fornece ao sistema um dos dados que ele sabe sobre a entidade; <br/> 4. O Secretário seleciona a opção “Buscar”; <br> 5. De acordo com os dados fornecidos pelo Secretário, o sistema retorna uma lista de possíveis entidades que o Secretário estava procurando. |
| Fluxo Alternativo | <u>4.a O Sistema não encontrou nenhuma Entidade com os dados informados.</u> <br> 4.a.1 O Sistema informa que nenhuma entidade foi encontrada com os dados fornecidos; <br> 4.a.2 Retorna para o passo 2. <br><br> <u>4.b Dados inválidos foram fornecidos.</u> <br> 4.b.1 O Sistema informa que dados inválidos foram fornecidos e solicita que os mesmos sejam corrigidos; <br> 4.b.2 Retorna para o passo 2. <br><br> <u>4.c Nenhum dado foi fornecido.</u> <br> 4.c.1 O Sistema informa que nenhum dado foi fornecido e solicita que o secretário digite ao menos um campo para pesquisa; <br> 4.c.2 Retorna para o passo 2. |
| Pós-condições | |
| Requisitos não-funcionais relacionados | Usabilidade <br> Confiabilidade <br> Performance <br> Integridade |


***
