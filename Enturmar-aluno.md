### DESCRIÇÃO
Efetua enturmação de alunos em turmas disponíveis.

### ATORES
1. Secretário
2. Coordenador

### PRÉ-CONDIÇÕES
1. Ter realizado [CDU Cadastrar Aluno](Cadastrar_Aluno)
2. Ter realizado [CDU Cadastrar Turma](Cadastrar_Turma)

## foo

### FLUXO PRINCIPAL
1. Usuário acessa a tela de enturmação
2. Sistema exibe a listagem de turmas do ano letivo atual (CODIGO, ENTURMADOS/LIMITE)
3. Usuário seleciona turma
4. Sistema exibe alunos já enturmados na turma selecionada
5. Usuário seleciona pesquisa de alunos
6. Sistema mostra os alunos aptos a fazer parte da turma
7. Usuário seleciona aluno(s) a serem enturmados
8. Usuário clica em "enturmar".
9. Sistema valida casos de uso [Link-name2](#Header2)
9. Sistema atualiza listagem de alunos na turma
10. Usuário seleciona opção "Finalizar" 
11. Sistema atualiza listagem de turmas com contadores

[foo](#foo)

### FLUXO ALTERNATIVO
**Alternativa ao passo 1 - {Passo 1}**
1. {Passo 1}
2. {Passo 2}
3. {Passo 3}

### 4 - CONTRIBUTE
**Alternativa ao passo 2 {Passo 2}**
1. {Passo 1}
2. {Passo 2}
3. {Passo 3}

### ESTRUTURA DE DADOS
**Enturmacao**
1. [ALUNO(Cadastrar_Aluno)]
2. [TURMA](Cadastrar_Turma)
3. DATAHORA
4. Usuario

### REGRAS DE NEGÓCIO
1. RN1 - [CONTRIBUTE](.#4---contribute)Validar máximo de alunos por turma
2. RN2 - Não permitir enturmação de aluno com pendência na biblioteca
3. RN3 - Não permitir enturmação de aluno com pendência financeira