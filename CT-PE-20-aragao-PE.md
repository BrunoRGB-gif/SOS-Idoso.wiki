# CT-PE-20 - Partição de Equivalência - Pedido médico

| Campo | Conteúdo |
|---|---|
| Identificador | CT-PE-20 |
| Tipo | Controle de falha |
| Técnica | Partição de Equivalência |
| Entrada foco | description |
| Regra avaliada | Descrição do pedido é obrigatória. |
| Responsável | Eduardo Mendes Aragão |

## Modelagem

A técnica foi aplicada em uma entrada específica. Cada partição representa um grupo bem definido de valores possíveis.

| Partição | Grupo de valores | Valor usado no teste | Resultado esperado |
|---|---|---|---|
| P1 | Descrição preenchida | idoso caiu | 201 - pedido |
| P2 | Descrição vazia | (vazio) | 400 |

## Passos do teste

1. Preparar o estado inicial informado na modelagem.
2. Informar exatamente o valor indicado na tabela.
3. Executar a ação principal do endpoint ou da tela.
4. Conferir status, mensagem ou elemento visível esperado.

## Evidência esperada

A evidência deve aparecer no relatório Postman ou Robot relacionado, contendo o caso executado, o resultado esperado, o resultado obtido e o status aprovado/reprovado.
