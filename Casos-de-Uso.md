## Diagrama
![](https://raw.githubusercontent.com/unifgabsantos/Sistema-de-Judocas/master/Documents/Diagrama%20de%20Casos%20de%20Uso.PNG)

## Especificações

| Caso de Uso                          |                             |
| ------------------------------------ | --------------------------- |
| Identificador                        | UC001                       |
| Descrição                            | Registra um aluno no sistema |
| Ator(es)                             | Primário: Secretário.       |
|                                      | Secundário: Aluno, Professor |
| Prioridade                           | Alta                        |
| Risco                                | Baixo                       |
| Pré-condições / Suposições           | 1. A máquina do secretário está operável.  |
|                                      | 2. O secretário entrou no sistema com seu login e está na tela principal. |
|                                      | 3. O aluno aceitou as condições de filiação e a taxa já foi paga. |
| Trigger                              | O Aluno ou Professor solicita ao secretário filiação de Aluno na Federação. |
| Fluxo de Eventos                     | 1. O Aluno ou Professor solicita filiação de um aluno; |
|                                      | 2. O Secretário seleciona a opção “Cadastrar Aluno” no sistema; |
|                                      | 3. O Sistema exibe a tela de cadastro de alunos; |
|                                      | 4. O Aluno ou Professor fornece os dados do aluno a ser cadastrado; |
|                                      | 5. O Secretário insere os dados do Aluno no sistema; |
|                                      | 6. O Secretário seleciona a opção “Confirmar Cadastro”; |
|                                      | 7. O Sistema confirma a filiação do Aluno e emite a carteira de filiado; |
| Fluxo Alternativo                    | 6.a Dados inválidos foram fornecidos. |
|                                      | 6.a.1 O Sistema informa que dados inválidos foram fornecidos e solicita que os mesmos sejam corrigidos; |
|                                      | 6.a.2 Retorna para o passo 3. |
|                                      | 6.b Dados obrigatórios não foram fornecidos. |
|                                      | 6.b.1 O Sistema informa que dados obrigatórios não foram fornecidos e solicita que os mesmos sejam fornecidos; |
|                                      | 6.b.2 Retorna para o passo 3. |
| Pós-condições                        | 1. O Sistema armazena os dados do Aluno e emite carteira de filiado |
| Requisitos não-funcionais relacionados | Usabilidade                 |
|                                      | Confiabilidade              |
|                                      | Performance                 |
|                                      | Integridade                 |

