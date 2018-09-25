Data | Versão | Descrição | Responsáveis
-- | -- | -- | --
25/09/2018 | 0.1 | Adição da tabela do casos de uso | Vinícius Cantuária
25/09/2018 | 0.2 | Adição novo caso de uso, US07 - Criar Nova Senha | Vinícius Cantuária
25/09/2018 | 0.3 | Adição especificação do UC01 - Criar Usuário | Vinícius Cantuária
25/09/2018 | 0.4 | Correção do fluxo principal do UC01 - Criar Usuário | Vinícius Cantuária

# Tabela dos Casos de Uso

Identificador | Título
-- | --
[UC01](#uc01---criar-usuário) | Criar Usuário
UC02 | Deletar Usuário
UC03 | Visualizar Perfil
US04 | Editar Perfil
US05 | Fazer Login
US06 | Fazer Logout
US07 | Criar Nova Senha
US08 | Cadastrar Medicamento
US09 | Restringir Horário da Medicação
US10 | Enviar Informações a Placa Raspberry
US11 | Receber Informações da Placa Raspberry
US12 | Contar Horário do Medicamento
US13 | Contar Quantidade de Medicamentos
US14 | Informar Status do Medicamento

# Especificação

## UC01 - Criar Usuário

### 1 Descrição
  - O sistema deverá permitir a criação de novos usuários para pessoas poderem utilizar a aplicação.

### 2 Atores
  - Usuário

### 3 Pré Condições
  - Usuário não está cadastrado no sistema.

### 4 Fluxo Principal
  4.1 FP01 - Criar Usuário

  - O caso de uso começa quando uma pessoa deseja se registrar no sistema.

  1. Usuário acessa a opção de login.
  2. Usuário clica na opção registrar-se.
  3. Sistema mostra quais informações o novo usuário deve colocar.
  4. Usuário coloca suas informações.
  5. Usuário clica em confirmar cadastro.
  6. Sistema informa que o usuário foi cadastrado com sucesso.
  7. O caso de uso se encerra.

### 5 Fluxo Alternativos
  - Não se aplica.

### 6 Fluxo de Excessão
  6.1 FE01 - Usuário já cadastrado

  - Se no passo 3, do fluxo principal, o usuário colocar informações de um usuário já cadastrado, então

  1. Sistema informa que usuário já é cadastrado.
  2. O caso de uso retorna para o passo 3.

[retornar a tabela dos casos de uso](#tabela-dos-casos-de-uso)
