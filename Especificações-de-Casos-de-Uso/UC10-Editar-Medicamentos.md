Data | Versão | Descrição | Responsáveis
-- | -- | -- | --
26/09/2018 | 0.1 | Adição das especificações | Vinícius Cantuária

### 1 Descrição
- O sistema deverá permitir que o usuário edite seus medicamentos.

### 2 Atores
  - Usuário

### 3 Pré Condições
  - Usuário deve está logado no sistema.
  - Usuário deve ter medicamentos cadastrados.

### 4 Fluxo Principal
  4.1 FP10 - Editar Perfil

  - O caso de uso começa quando um usuário deseja editar seus medicamentos no sistema.

  1. Usuário clica na opção medicamentos.
  2. Sistema mostra os medicamentos do usuário.
  3. Usuário clica no medicamento que quer editar.
  4. Sistema mostra informações do medicamento.
  5. Usuário clica na opção editar.
  6. Sistema mostra campos do medicamento para edição.
  7. Usuário altera o que desejar.
  8. Usuário confirma atualização do perfil. [FA05]
  9. O caso de uso se encerra.

### 5 Fluxo Alternativos
  5.1 FA05 - Cancelar Atualização do Medicamento

  - Se no passo 6, do fluxo principal, o usuário cancelar a alteração, então

  1. Sistema mostra informações do medicamento.
  2. O caso de uso se encerra.

### 6 Fluxo de Excessão
  - Não se aplica.

[retornar a tabela de casos de uso](Especificações-de-Casos-de-Uso#tabela-de-casos-de-uso)
