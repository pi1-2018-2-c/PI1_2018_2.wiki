Data | Versão | Descrição | Responsáveis
-- | -- | -- | --
25/09/2018 | 0.1 | Adição das especificações | Vinícius Cantuária
25/09/2018 | 0.2 | Correção do fluxo principal | Vinícius Cantuária
25/09/2018 | 0.3 | Adição fluxos de excessões | Vinícius Cantuária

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

[retornar a tabela dos casos de uso](Especificações-de-Casos-de-Uso#tabela-dos-casos-de-uso)
