# CT-PE-19 - Partição de Equivalência - Ocorrência autenticada

| Campo | Conteúdo |
|---|---|
| Identificador | CT-PE-19 |
| Tipo | Aceite |
| Técnica | Partição de Equivalência |
| Entrada foco | symptoms |
| Regra avaliada | Sintomas são obrigatórios. |
| Responsável | Eduardo Mendes Aragão |

## Modelagem

A técnica foi aplicada em uma entrada específica. Cada partição representa um grupo bem definido de valores possíveis.

| Partição | Grupo de valores | Valor usado no teste | Resultado esperado |
|---|---|---|---|
| P1 | Sintomas preenchidos | idoso caiu | 201 - salvo |
| P2 | Sintomas vazios | (vazio) | 400 |

## Passos do teste

1. Preparar o estado inicial informado na modelagem.
2. Informar exatamente o valor indicado na tabela.
3. Executar a ação principal do endpoint ou da tela.
4. Conferir status, mensagem ou elemento visível esperado.

## Evidência esperada

A evidência deve aparecer no relatório Postman ou Robot relacionado, contendo o caso executado, o resultado esperado, o resultado obtido e o status aprovado/reprovado.
