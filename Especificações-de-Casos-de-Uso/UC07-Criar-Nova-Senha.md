Data | Versão | Descrição | Responsáveis
-- | -- | -- | --
25/09/2018 | 0.1 | Adição das especificações | Vinícius Cantuária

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

[retornar a tabela dos casos de uso](Especificações-de-Casos-de-Uso#tabela-dos-casos-de-uso)
