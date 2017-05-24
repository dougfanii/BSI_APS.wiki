### NOME
{CDU_005 Cadastro de Professores}

### DESCRIÇÃO
Efetuar cadastro de professores no sistema

### ATORES
1. Secretário

### PRÉ-CONDIÇÕES

Não há pré-condições para este caso de uso

### FLUXO PRINCIPAL
1. Usuário clica sobre o item de menu "Cadastros"
2. Sistema exibe opções do item de menu "Cadastros" 
3. Usuário clica sobre a opção "Cadastro de Professores"
4. Sistema carrega tela com visualização dos Professores cadastrados.
5. Usuário clica sobre o ícone "Novo".
6. Sistema abre Modal com formulário de cadastro de Professores.
7. Usuário preenche as informações referentes ao Professor.
8. Usuário clica sobre botão salvar.
9. Sistema valida os dados.
10. Sistema salva as informações no banco de dados.
11. Sistema notifica usuário de que o cadastro de Professor foi realizado com sucesso.

### FLUXO ALTERNATIVO
**Alternativa ao passo 3 - {Passo 1}**
1. {Usuário clica sobre outra opção de Cadastro}
2. {Sistema carrega tela referente a opção selecionada}

**Alternativa ao passo 3 {Passo 2}**
1. {Usuário clica em outro local diferente das opções de Cadastro}
2. {Sistema esconde opções de cadastro}

**Alternativa ao passo 5 {Passo 1}**
1. Usuário clica sobre o ícone de edição referente a um registro de Professor.
2. Sistema abre modal com as informações já cadastradas do Professor que está sendo editado.
3. Usuário altera as informações desejadas
4. Usuário clica sobre botão salvar.
5. Sistema valida os dados.
6. Sistema salva as informações no banco de dados.
7. Sistema notifica usuário de que a edição de Professor foi realizada com sucesso.

**Alternativa ao passo 5 {Passo 2}**
1. Usuário clica sobre o ícone de exclusão referente a um registro de Professor.
2. Sistema solicita confirmação de exclusão.
3. Usuário clica sobre a opção "Confirmar".
4. Sistema exclui registro do Professor do banco de dados.
5. Sistema notifica usuário que a exclusão de Professor foi realizada com sucesso.

**Alternativa ao passo 7 {Passo 1}**
1. Usuário clica sobre o botão de fechar.
2. Sistema fecha modal.

### ESTRUTURA DE DADOS
**Professor**
1. IdProfessor
2. NomeProfessor
3. CpfProfessor
4. Número de contrato
5. DataNasc
6. DataContrato
7. EmailProfessor
8. TelefoneProfessor

### REGRAS DE NEGÓCIO
1. Campo obrigatórios: Nome do professor; CPF, Data de nascimento; Data de contratação; E-mail do professor; Telefone do professor.
2. Cadastro só poderá ser concluído se todos os campos obrigatórios tiverem sido informados
3. Data de nascimento não pode ser maior que a data atual e menor que 01/01/1900.
4. Data de matrícula não pode ser maior que a data atual.
5. Telefone do Professor só pode ser preenchido com valores numéricos.
6. E-mail do professor deve possuir validação do tipo E-mail.