### NOME
{CDU_004 Cadastro de Alunos}

### DESCRIÇÃO
Efetuar cadastro de Alunos no sistema

### ATORES
1. Secretário

### PRÉ-CONDIÇÕES

1. Ter realizado [CDU_001 Cadastro de Cursos](https://github.com/dougfanii/BSI_APS/wiki/Cadastro-de-Cursos)
2. Ter realizado [CDU_003 Cadastro de Turmas](https://github.com/dougfanii/BSI_APS/wiki/Cadastro-de-Turmas)

### FLUXO PRINCIPAL
1. Usuário clica sobre o item de menu "Cadastros"
2. Sistema exibe opções do item de menu "Cadastros" 
3. Usuário clica sobre a opção "Cadastro de Alunos"
4. Sistema carrega tela com visualização dos Alunos cadastrados.
5. Usuário clica sobre o ícone "Novo".
6. Sistema abre Modal com formulário de cadastro de Alunos.
7. Usuário preenche as informações referentes ao Aluno.
8. Usuário clica sobre botão salvar.
9. Sistema valida os dados.
10. Sistema salva as informações no banco de dados.
11. Sistema notifica usuário de que o cadastro de Aluno foi realizado com sucesso.

### FLUXO ALTERNATIVO
**Alternativa ao passo 3 - {Passo 1}**
1. {Usuário clica sobre outra opção de Cadastro}
2. {Sistema carrega tela referente a opção selecionada}

**Alternativa ao passo 3 {Passo 2}**
1. {Usuário clica em outro local diferente das opções de Cadastro}
2. {Sistema esconde opções de cadastro}

**Alternativa ao passo 5 {Passo 1}**
1. Usuário clica sobre o ícone de edição referente a um registro de Aluno.
2. Sistema abre modal com as informações já cadastradas do Aluno que está sendo editado.
3. Usuário altera as informações desejadas
4. Usuário clica sobre botão salvar.
5. Sistema valida os dados.
6. Sistema salva as informações no banco de dados.
7. Sistema notifica usuário de que a edição de Aluno foi realizada com sucesso.

**Alternativa ao passo 5 {Passo 2}**
1. Usuário clica sobre o ícone de exclusão referente a um registro de Aluno.
2. Sistema solicita confirmação de exclusão.
3. Usuário clica sobre a opção "Confirmar".
4. Sistema exclui registro da Aluno do banco de dados.
5. Sistema notifica usuário que a exclusão de Aluno foi realizada com sucesso.

**Alternativa ao passo 7 {Passo 1}**
1. Usuário clica sobre o botão de fechar.
2. Sistema fecha modal.

### ESTRUTURA DE DADOS
**Aluno**
1. IdAluno
2. NrMatricula
3. Fk_IdCuros
7. Fk_IdTurma
4. NomeAluno
5. DataNasc
6. DataMatricula
7. EmailAluno
8. TelefoneAluno

### REGRAS DE NEGÓCIO
1. Campo obrigatórios: Nome do Aluno; Curso; Turma; Data de nascimento; Data da Matrícula; E-mail do aluno; Telefone do aluno.
2. Cadastro só poderá ser concluído se todos os campos obrigatórios tiverem sido informados.
3. Data de nascimento não pode ser maior que a data atual e menor que 01/01/1900.
4. Data de matrícula não pode ser maior que a data atual.
5. Telefone do aluno só pode ser preenchido com valores numéricos.
6. E-mail do aluno deve possuir validação do tipo E-mail.