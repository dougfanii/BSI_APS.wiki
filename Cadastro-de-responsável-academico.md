### NOME
{CDU_006 Cadastro de responsável acadêmico}

### DESCRIÇÃO
Efetuar cadastro de responsável acadêmico no sistema

### ATORES
1. Secretário

### PRÉ-CONDIÇÕES

Não há pré-condições para este caso de uso

### FLUXO PRINCIPAL
1. Usuário clica sobre o item de menu "Cadastros"
2. Sistema exibe opções do item de menu "Cadastros" 
3. Usuário clica sobre a opção "Cadastro de Responsável Acadêmico"
4. Sistema carrega tela com visualização dos Responsáveis acadêmicos cadastrados.
5. Usuário clica sobre o ícone "Novo".
6. Sistema abre Modal com formulário de cadastro de Responsáveis acadêmicos.
7. Usuário preenche as informações referentes a Responsável acadêmico.
8. Usuário clica sobre botão salvar.
9. Sistema valida os dados.
10. Sistema salva as informações no banco de dados.
11. Sistema notifica usuário de que o cadastro de Responsável acadêmico foi realizado com sucesso.

### FLUXO ALTERNATIVO
**Alternativa ao passo 3 - {Passo 1}**
1. {Usuário clica sobre outra opção de Cadastro}
2. {Sistema carrega tela referente a opção selecionada}

**Alternativa ao passo 3 {Passo 2}**
1. {Usuário clica em outro local diferente das opções de Cadastro}
2. {Sistema esconde opções de cadastro}

**Alternativa ao passo 5 {Passo 1}**
1. Usuário clica sobre o ícone de edição referente a um registro de Responsável acadêmico.
2. Sistema abre modal com as informações já cadastradas do Responsável acadêmico que está sendo editado.
3. Usuário altera as informações desejadas
4. Usuário clica sobre botão salvar.
5. Sistema valida os dados.
6. Sistema salva as informações no banco de dados.
7. Sistema notifica usuário de que a edição de Responsável acadêmico foi realizado com sucesso.

**Alternativa ao passo 5 {Passo 2}**
1. Usuário clica sobre o ícone de exclusão referente a um registro de Responsável acadêmico.
2. Sistema solicita confirmação de exclusão.
3. Usuário clica sobre a opção "Confirmar".
4. Sistema exclui registro do Responsável acadêmico do banco de dados.
5. Sistema notifica usuário que a exclusão do Responsável acadêmico foi realizada com sucesso.

**Alternativa ao passo 7 {Passo 1}**
1. Usuário clica sobre o botão de fechar.
2. Sistema fecha modal.

### ESTRUTURA DE DADOS
**Responsável acadêmico**
1. IdRespAcad
2. NomeRespAcad
3. CpfRespAcad
4. CodigoContrato
5. DataNasc
6. DataContrato
7. EmailRespAcad
8. TelefoneRespAcad
9. Fk_IdCurso

### REGRAS DE NEGÓCIO
1. Campo obrigatórios: Nome do Responsável acadêmico; CPF, Data de nascimento; Data de contratação; E-mail do Responsável acadêmico; Telefone do Responsável acadêmico.
2. Cadastro só poderá ser concluído se todos os campos obrigatórios tiverem sido informados
3. Data de nascimento não pode ser maior que a data atual e menor que 01/01/1900.
4. Data de matrícula não pode ser maior que a data atual.
5. Telefone do Responsável acadêmico só pode ser preenchido com valores numéricos.
6. E-mail do Responsável acadêmico deve possuir validação do tipo E-mail.