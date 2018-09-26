Data | Versão | Descrição | Responsáveis
-- | -- | -- | --
25/09/2018 | 0.1 | Adição da tabela do casos de uso | Vinícius Cantuária
25/09/2018 | 0.2 | Adição novo caso de uso, US07 - Criar Nova Senha | Vinícius Cantuária
25/09/2018 | 0.3 | Adição especificação do UC01 - Criar Usuário | Vinícius Cantuária
25/09/2018 | 0.4 | Correção do fluxo principal do UC01 - Criar Usuário | Vinícius Cantuária
25/09/2018 | 0.5 | Adição especificação do UC02 - Deletar Usuário | Vinícius Cantuária
25/09/2018 | 0.6 | Correção da pré condição e fluxo principal do UC02 - Deletar Usuário | Vinícius Cantuária
25/09/2018 | 0.7 | Adição especificação do UC03 - Visualizar Perfil | Vinícius Cantuária
25/09/2018 | 0.8 | Adição especificação do UC04 - Editar Perfil | Vinícius Cantuária

# Tabela dos Casos de Uso

Identificador | Título
-- | --
[UC01](#uc01---criar-usuário) | Criar Usuário
[UC02](#uc02---deletar-usuário) | Deletar Usuário
[UC03](#uc03---visualizar-perfil) | Visualizar Perfil
[US04](#uc04---editar-perfil) | Editar Perfil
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

## UC02 - Deletar Usuário

### 1 Descrição
  - O sistema deverá permitir a exclusão de um usuários existente caso o usuário não queira mais utilizar a aplicação.

### 2 Atores
  - Usuário

### 3 Pré Condições
  - Usuário deve está logado no sistema.

### 4 Fluxo Principal
  4.1 FP02 - Deletar Usuário

  - O caso de uso começa quando um usuário deseja deletar o seu perfil do sistema.

  1. Usuário clica na opção perfil.
  2. Sistema mostra o perfil do usuário.
  3. Usuário clica na opção de deletar perfil.
  4. Usuário confirma exclusão do perfil. [FA01]
  5. O caso de uso se encerra.

### 5 Fluxo Alternativos
  5.1 FA01 - Cancelar Exclusão do Perfil

  - Se no passo 4, do fluxo principal, o usuário cancelar a exclusão, então

  1. Sistema mostra o perfil do usuário.
  2. O caso de uso se encerra.

### 6 Fluxo de Excessão
  - Não se aplica.

[retornar a tabela dos casos de uso](#tabela-dos-casos-de-uso)

# UC03 - Visualizar Perfil

### 1 Descrição
  - O sistema deverá permitir que o usuário visualize seu perfil.

### 2 Atores
  - Usuário

### 3 Pré Condições
  - Usuário deve está logado no sistema.

### 4 Fluxo Principal
  4.1 FP03 - Visualizar Perfil

  - O caso de uso começa quando um usuário deseja visualizar seu perfil no sistema.

  1. Usuário clica na opção perfil.
  2. Sistema mostra o perfil do usuário.
  3. O caso de uso se encerra.

### 5 Fluxo Alternativos
  - Não se aplica.

### 6 Fluxo de Excessão
  - Não se aplica.

[retornar a tabela dos casos de uso](#tabela-dos-casos-de-uso)

# US04 - Editar Perfil

### 1 Descrição
  - O caso de uso começa quando um usuário deseja editar seu perfil no sistema.

### 2 Atores
  - Usuário

### 3 Pré Condições
  - Usuário deve está logado no sistema.

### 4 Fluxo Principal
  4.1 FP04 - Editar Perfil

  - O caso de uso começa quando um usuário deseja editar seu perfil no sistema.

  1. Usuário clica na opção perfil.
  2. Sistema mostra o perfil do usuário.
  3. Usuário clica na opção de editar perfil.
  4. Sistema mostra campos do perfil para edição.
  5. Usuário altera o que desejar.
  6. Usuário confirma atualização do perfil. [FA02]
  7. O caso de uso se encerra.

### 5 Fluxo Alternativos
  5.1 FA02 - Cancelar Atualização do Perfil

  - Se no passo 6, do fluxo principal, o usuário cancelar a alteração, então

  1. Sistema mostra o perfil do usuário.
  2. O caso de uso se encerra.

### 6 Fluxo de Excessão
  - Não se aplica.

[retornar a tabela dos casos de uso](#tabela-dos-casos-de-uso)
