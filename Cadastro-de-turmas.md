### NOME
{CDU_001 Cadastro de Curso}

### DESCRIÇÃO
Efetuar cadastro de cursos no sistema

### ATORES
1. Secretário

### PRÉ-CONDIÇÕES

1. Ter executado CDU [Cadastrar Cursos](Cadastrar-Curso)
2. Ter executado CDU [Cadastrar Disciplina](Cadastrar-Disciplina)

### FLUXO PRINCIPAL
1. Usuário clica sobre o item de menu "Cadastros"
2. Sistema exibe opções do item de menu "Cadastros" 
3. Usuário clica sobre a opção "Cadastro de cursos"
4. Sistema carrega tela com cursos cadastrados.
5. Usuário clica sobre o ícone "Novo".
6. Sistema abre Modal com formulário de cadastro de cursos.
7. Usuário preenche as informações referentes ao curso.
8. Usuário clica sobre botão salvar.
9. Sistema valida os dados.
10. Sistema salva as informações no banco de dados.
11. Sistema notifica usuário de que o cadastro de curso foi realizado com sucesso.

### FLUXO ALTERNATIVO
**Alternativa ao passo 3 - {Passo 1}**
1. {Usuário clica sobre outra opção de Cadastro}
2. {Sistema carrega tela referente a opção selecionada}

**Alternativa ao passo 3 {Passo 2}**
1. {Usuário clica em outro local diferente das opções de Cadastro}
2. {Sistema esconde opções de cadastro}

**Alternativa ao passo 5 {Passo 1}**
1. Usuário clica sobre o ícone de edição referente a um registro de Curso.
2. Sistema abre modal com as informações já cadastradas do Curso que está sendo editado.
3. Usuário altera as informações desejadas
4. Usuário clica sobre botão salvar.
5. Sistema valida os dados.
6. Sistema salva as informações no banco de dados.
7. Sistema notifica usuário de que o cadastro de curso foi realizado com sucesso.

**Alternativa ao passo 5 {Passo 2}**
1. Usuário clica sobre o ícone de exclusão referente a um registro de Curso.
2. Sistema solicita confirmação de exclusão.
3. Usuário clica sobre a opção "Confirmar".
4. Sistema exclui registro do curso do banco de dados.
5. Sistema notifica exclusão ao usuário.

**Alternativa ao passo 7 {Passo 1}**
1. Usuário clica sobre o botão de fechar.
2. Sistema fecha modal.

### ESTRUTURA DE DADOS
**{Curso}**
1. {IdCurso}
2. {NomeCurso}
3. {DescricaoCurso}
4. {Turno}
5. {Duração}

### REGRAS DE NEGÓCIO
1. {Campo obrigatórios: Nome do curso; Descrição do Curso, Turno; Duração (meses)}
2. {Cadastro só poderá ser concluído se todos os campos obrigatórios tiverem sido informados}
2. {Duração só deve permitir valores numéricos}