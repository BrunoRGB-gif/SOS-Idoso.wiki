# CT-PE-31 - Partição de Equivalência - Status do pedido

| Campo | Conteúdo |
|---|---|
| Identificador | CT-PE-31 |
| Tipo | Aceite |
| Técnica | Partição de Equivalência |
| Entrada foco | status |
| Regra avaliada | Valores válidos: open, in_progress, closed. |
| Responsável | Eduardo Heler de Oliveira Roriz |

## Modelagem

A técnica foi aplicada em uma entrada específica. Cada partição representa um grupo bem definido de valores possíveis.

| Partição | Grupo de valores | Valor usado no teste | Resultado esperado |
|---|---|---|---|
| P1 | Aberto | open | 200 |
| P2 | Em atendimento | in_progress | 200 |
| P3 | Fechado | closed | 200 |
| P4 | Inválido | cancelado | 400 |

## Passos do teste

1. Preparar o estado inicial informado na modelagem.
2. Informar exatamente o valor indicado na tabela.
3. Executar a ação principal do endpoint ou da tela.
4. Conferir status, mensagem ou elemento visível esperado.

## Evidência esperada

A evidência deve aparecer no relatório Postman ou Robot relacionado, contendo o caso executado, o resultado esperado, o resultado obtido e o status aprovado/reprovado.
