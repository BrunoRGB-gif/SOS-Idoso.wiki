# CT-PE-14 - Partição de Equivalência - Triagem pública

| Campo | Conteúdo |
|---|---|
| Identificador | CT-PE-14 |
| Tipo | Controle de falha |
| Técnica | Partição de Equivalência |
| Entrada foco | relato |
| Regra avaliada | Relato deve direcionar para um tipo de problema. |
| Responsável | Bruno Ryan Gomes Barbosa |

## Modelagem

A técnica foi aplicada em uma entrada específica. Cada partição representa um grupo bem definido de valores possíveis.

| Partição | Grupo de valores | Valor usado no teste | Resultado esperado |
|---|---|---|---|
| P1 | Relato de queda | minha avó caiu | tela Queda |
| P2 | Relato de falta de ar | meu avô está sem ar | tela Falta de ar |
| P3 | Relato vazio | (vazio) | mensagem para descrever |

## Passos do teste

1. Preparar o estado inicial informado na modelagem.
2. Informar exatamente o valor indicado na tabela.
3. Executar a ação principal do endpoint ou da tela.
4. Conferir status, mensagem ou elemento visível esperado.

## Evidência esperada

A evidência deve aparecer no relatório Postman ou Robot relacionado, contendo o caso executado, o resultado esperado, o resultado obtido e o status aprovado/reprovado.
