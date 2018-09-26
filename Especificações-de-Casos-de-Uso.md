Data | Versão | Descrição | Responsáveis
-- | -- | -- | --
25/09/2018 | 0.1 | Adição da tabela do casos de uso | Vinícius Cantuária
25/09/2018 | 0.2 | Adição novo caso de uso, UC07 - Criar Nova Senha | Vinícius Cantuária
25/09/2018 | 0.3 | Adição especificação do UC01 - Criar Usuário | Vinícius Cantuária
25/09/2018 | 0.4 | Correção do fluxo principal do UC01 - Criar Usuário | Vinícius Cantuária
25/09/2018 | 0.5 | Adição especificação do UC02 - Deletar Usuário | Vinícius Cantuária
25/09/2018 | 0.6 | Correção da pré condição e fluxo principal do UC02 - Deletar Usuário | Vinícius Cantuária
25/09/2018 | 0.7 | Adição especificação do UC03, UC04, UC05 e UC06| Vinícius Cantuária
25/09/2018 | 0.8 | Correção do fluxo principal do UC05 - Fazer Login | Vinícius Cantuária
25/09/2018 | 0.9 | Adição especificação do UC07 e UC08 | Vinícius Cantuária
25/09/2018 | 0.10 | Adição fluxos de excessões no UC01 e UC05 | Vinícius Cantuária
25/09/2018 | 0.11 | Adição novos casos de uso na tabela | Vinícius Cantuária
26/09/2018 | 0.12 | Adição especificação do UC09 - Visualizar Medicamentos | Vinícius Cantuária

# Tabela dos Casos de Uso

Identificador | Título
-- | --
[UC01](#uc01---criar-usuário) | Criar Usuário
[UC02](#uc02---deletar-usuário) | Deletar Usuário
[UC03](#uc03---visualizar-perfil) | Visualizar Perfil
[UC04](#uc04---editar-perfil) | Editar Perfil
[UC05](#uc05---fazer-login) | Fazer Login
[UC06](#uc06---fazer-logout) | Fazer Logout
[UC07](#uc07---criar-nova-senha) | Criar Nova Senha
[UC08](#uc08---cadastrar-medicamento) | Cadastrar Novo Medicamento
[UC09](#uc09---visualizar-medicamentos) | Visualizar Medicamentos
UC10 | Editar Medicamentos
UC11 | Deletar Medicamentos
UC12 | Restringir Horário da Medicação
UC13 | Enviar Informações a Placa Raspberry
UC14 | Receber Informações da Placa Raspberry
UC15 | Contar Horário do Medicamento
UC16 | Contar Quantidade de Medicamentos
UC17 | Informar Status do Medicamento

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

  6.2 FE02 - Falta informação de Cadastro

  - Se no passo 5, do fluxo principal, o usuário não colocar alguma informação de cadastro, então

  1. Sistema informa qual informação de cadastro está faltando.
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

## UC03 - Visualizar Perfil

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

## UC04 - Editar Perfil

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

## UC05 - Fazer Login

### 1 Descrição
  - O sistema deverá permitir que um usuário existente faça login na aplicação.

### 2 Atores
  - Usuário

### 3 Pré Condições
  - Usuário está cadastrado no sistema.

### 4 Fluxo Principal
  4.1 FP05 - Fazer Login

  - O caso de uso começa quando um usuário deseja entrar no sistema.

  1. Usuário acessa a opção de login.
  2. Sistema pede dados de autenticação.
  3. Usuário coloca seu e-mail e sua senha.
  4. Usuário clica em fazer login.
  5. O caso de uso se encerra.

### 5 Fluxo Alternativos
  - Não se aplica.

### 6 Fluxo de Excessão
  6.1 FE03 - Usuário não está cadastrado

  - Se no passo 3, do fluxo principal, o usuário colocar informações de um usuário não cadastrado, então

  1. Sistema informa que usuário não está cadastrado.
  2. O caso de uso retorna para o passo 2.

  6.2 FE04 - Falta informação de Autenticação

  - Se no passo 4, do fluxo principal, o usuário não colocar alguma informação de autenticação, então

  1. Sistema informa qual informação de autenticação está faltando.
  2. O caso de uso retorna para o passo 2.

[retornar a tabela dos casos de uso](#tabela-dos-casos-de-uso)

## UC06 - Fazer Logout

### 1 Descrição
  - O sistema deverá permitir que um usuário existente faça logout na aplicação.

### 2 Atores
  - Usuário

### 3 Pré Condições
  - Usuário deve está logado no sistema.

### 4 Fluxo Principal
  4.1 FP06 - Fazer Logout

  - O caso de uso começa quando um usuário deseja sair do sistema.

  1. Usuário clica na opção logout.
  2. O caso de uso se encerra.

### 5 Fluxo Alternativos
  - Não se aplica.

### 6 Fluxo de Excessão
  - Não se aplica.

[retornar a tabela dos casos de uso](#tabela-dos-casos-de-uso)

## UC07 - Criar Nova Senha

### 1 Descrição
  - O sistema deverá permitir a criação de uma nova senha para usuários para cadastrados que tenham esquecido sua senha antiga.

### 2 Atores
  - Usuário

### 3 Pré Condições
  - Usuário está cadastrado no sistema.

### 4 Fluxo Principal
  4.1 FP07 - Criar Nova Senha

  - O caso de uso começa quando uma pessoa esqueceu a senha cadastrada no sistema.

  1. Usuário acessa a opção de login.
  2. Sistema pede dados de autenticação.
  3. Usuário clica na opção esqueceu senha?.
  4. Sistema pede e-mail cadastrado do usuário.
  5. Usuário coloca seu e-mail cadastrado.
  6. Usuário clica em confirmar.
  7. Sistema informa que o e-mail foi enviado com sucesso.
  8. O caso de uso se encerra.

### 5 Fluxo Alternativos
  5.1 FA03 - Cancelar Criação de Nova Senha

  - Se no passo 6, do fluxo principal, o usuário cancelar a criação, então

  1. O caso de uso retorna para o passo 2.

### 6 Fluxo de Excessão
  6.1 FE05 - Usuário não está cadastrado

  - Se no passo 5, do fluxo principal, o usuário colocar um e-mail de um usuário não cadastrado, então

  1. Sistema informa que o e-mail não está cadastrado.
  2. O caso de uso retorna para o passo 2.

[retornar a tabela dos casos de uso](#tabela-dos-casos-de-uso)

## UC08 - Cadastrar Novo Medicamento

### 1 Descrição
  - O sistema deverá permitir que o usuário cadastre um novo medicamento.

### 2 Atores
  - Usuário

### 3 Pré Condições
  - Usuário deve está logado no sistema.

### 4 Fluxo Principal
  4.1 FP08 - Editar Perfil

  - O caso de uso começa quando um usuário deseja adicionar um novo medicamento no sistema.

  1. Usuário clica na opção medicamentos.
  2. Sistema mostra os medicamentos cadastrados.
  3. Usuário clica na opção de adicionar medicamentos.
  4. Sistema mostra campos que devem ser preenchidos com as informações do medicamento.
  5. Usuário insere informações do medicamento.
  6. Usuário confirma adição do medicamento.
  7. O caso de uso se encerra.

### 5 Fluxo Alternativos
  5.1 FA04 - Cancelar Adição de Novo Medicamento

  - Se no passo 6, do fluxo principal, o usuário cancelar a adição, então

  1. O caso de uso retorna para o passo 2.

### 6 Fluxo de Excessão
  6.1 FE06 - Falta de Informações do Medicamento

  - Se no passo 6, do fluxo principal, o usuário não colocar alguma informação do medicamento, então

  1. Sistema informa que o medicamento não pode ser cadastro por falta de informação.
  2. O caso de uso retorna para o passo 5.

[retornar a tabela dos casos de uso](#tabela-dos-casos-de-uso)

## UC09 | Visualizar Medicamentos

### 1 Descrição
  - O sistema deverá permitir que o usuário visualize todos os medicamentos cadastrados.

### 2 Atores
  - Usuário

### 3 Pré Condições
  - Usuário deve está logado no sistema.

### 4 Fluxo Principal
  4.1 FP09 - Visualizar Medicamentos

  - O caso de uso começa quando um usuário deseja visualizar seu medicamentos no sistema.

  1. Usuário clica na opção medicamentos.
  2. Sistema mostra os medicamentos do usuário.
  3. O caso de uso se encerra.

### 5 Fluxo Alternativos
  - Não se aplica.

### 6 Fluxo de Excessão
  - Não se aplica.

[retornar a tabela dos casos de uso](#tabela-dos-casos-de-uso)
