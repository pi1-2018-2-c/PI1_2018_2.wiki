Data | Versão | Descrição | Responsáveis
-- | -- | -- | --
20/11/2018 | 0.1 | Adição das especificações | Vinícius Cantuária

### 1 Descrição
  - O sistema deverá permitir a exclusão de módulos de um usuários.

### 2 Atores
  - Usuário

### 3 Pré Condições
  - Usuário deve está logado no sistema.
  - Usuário deve ter módulos cadastrados.

### 4 Fluxo Principal
  4.1 FP11 - Deletar Módulo

  - O caso de uso começa quando um usuário deseja deletar algum módulo do sistema.

  1. Usuário clica na opção módulos.
  2. Sistema mostra os módulos do usuário.
  3. Usuário clica no módulo que quer deletar.
  4. Sistema mostra informações do módulo.
  5. Usuário clica na opção deletar.
  6. Usuário confirma atualização do perfil. [FA06]
  7. O caso de uso se encerra.

### 5 Fluxo Alternativos
  5.1 FA06 - Cancelar Exclusão do Módulo

  - Se no passo 6, do fluxo principal, o usuário cancelar a exclusão, então

  1. Sistema mostra informações do módulo.
  2. O caso de uso se encerra.

### 6 Fluxo de Exceção
  - Não se aplica.

[retornar a tabela de casos de uso](Especificações-de-Casos-de-Uso#tabela-de-casos-de-uso)
