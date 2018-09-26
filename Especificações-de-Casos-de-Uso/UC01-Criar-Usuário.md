Data | Versão | Descrição | Responsáveis
-- | -- | -- | --
25/09/2018 | 0.1 | Adição das especificações | Vinícius Cantuária
25/09/2018 | 0.2 | Correção do fluxo principal | Vinícius Cantuária
25/09/2018 | 0.3 | Adição fluxos de excessões | Vinícius Cantuária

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

[retornar a tabela dos casos de uso](Especificações-de-Casos-de-Uso#tabela-dos-casos-de-uso)
