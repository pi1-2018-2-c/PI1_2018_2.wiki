Data | Versão | Descrição | Responsáveis
-- | -- | -- | --
25/09/2018 | 0.1 | Adição das especificações | Vinícius Cantuária
25/09/2018 | 0.2 | Correção da pré condição e fluxo principal | Vinícius Cantuária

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

[retornar a tabela dos casos de uso](Especificações-de-Casos-de-Uso#tabela-dos-casos-de-uso)
