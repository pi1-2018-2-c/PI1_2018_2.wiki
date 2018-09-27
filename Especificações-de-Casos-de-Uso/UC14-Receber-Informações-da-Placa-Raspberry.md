Data | Versão | Descrição | Responsáveis
-- | -- | -- | --
26/09/2018 | 0.1 | Adição das especificações | Vinícius Cantuária
27/09/2018 | 0.2 | Correção das especificações | Vinícius Cantuária
27/09/2018 | 0.3 | Correção do fluxo principal | Vinícius Cantuária

### 1 Descrição
  - O sistema deverá receber informações da placa raspberry.

### 2 Atores
  - Não se aplica.

### 3 Pré Condições
  - Placa raspberry deve está sincronizada com o usuário.

### 4 Fluxo Principal
  4.1 FP14 - Receber Informações da Placa Raspberry

  - O caso de uso começa quando o usuário retirar algum medicamento.

  1. Sistema confirma sincronização com a placa raspberry.
  2. Sistema recebe as atualizações dos medicamentos.
  3. O caso de uso se encerra.

### 5 Fluxo Alternativos
  - Não se aplica.

### 6 Fluxo de Excessão
  6.1 FE07 - Falha na Comunicação com a Placa Raspberry

  - Se no passo 1, do fluxo principal, o sistema não conseguir se comunicar com a placa raspberry, então

  1. Sistema informa que houve um erro na comunicação com a placa raspberry.
  2. O caso de uso se encerra.

[retornar a tabela de casos de uso](Especificações-de-Casos-de-Uso#tabela-de-casos-de-uso)
