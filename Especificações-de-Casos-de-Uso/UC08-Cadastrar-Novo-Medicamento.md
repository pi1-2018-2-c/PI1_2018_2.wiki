Data | Versão | Descrição | Responsáveis
-- | -- | -- | --
25/09/2018 | 0.1 | Adição das especificações | Vinícius Cantuária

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

[retornar a tabela dos casos de uso](Especificações-de-Casos-de-Uso#tabela-dos-casos-de-uso)
