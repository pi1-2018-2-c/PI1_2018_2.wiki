Data | Versão | Descrição | Responsáveis
-- | -- | -- | --
26/09/2018 | 0.1 | Adição das especificações | Vinícius Cantuária

### 1 Descrição
  - O sistema deverá permitir a exclusão de medicamentos de um usuários.

### 2 Atores
  - Usuário

### 3 Pré Condições
  - Usuário deve está logado no sistema.
  - Usuário deve ter medicamentos cadastrados.

### 4 Fluxo Principal
  4.1 FP11 - Deletar Medicamento

  - O caso de uso começa quando um usuário deseja deletar algum medicamento do sistema.

  1. Usuário clica na opção medicamentos.
  2. Sistema mostra os medicamentos do usuário.
  3. Usuário clica no medicamento que quer deletar.
  4. Sistema mostra informações do medicamento.
  5. Usuário clica na opção deletar.
  6. Usuário confirma atualização do perfil. [FA06]
  7. O caso de uso se encerra.

### 5 Fluxo Alternativos
  5.1 FA06 - Cancelar Exclusão do Medicamento

  - Se no passo 6, do fluxo principal, o usuário cancelar a exclusão, então

  1. Sistema mostra informações do medicamento.
  2. O caso de uso se encerra.

### 6 Fluxo de Excessão
  - Não se aplica.

[retornar a tabela de casos de uso](Especificações-de-Casos-de-Uso#tabela-de-casos-de-uso)
