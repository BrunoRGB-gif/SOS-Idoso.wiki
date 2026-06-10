# CT-PE-13 - Partição de Equivalência - Ocorrência anônima

| Campo | Conteúdo |
|---|---|
| Identificador | CT-PE-13 |
| Tipo | Aceite |
| Técnica | Partição de Equivalência |
| Entrada foco | gotHelp |
| Regra avaliada | Resposta final aceita sim ou nao. |
| Responsável | Bruno Ryan Gomes Barbosa |

## Modelagem

A técnica foi aplicada em uma entrada específica. Cada partição representa um grupo bem definido de valores possíveis.

| Partição | Grupo de valores | Valor usado no teste | Resultado esperado |
|---|---|---|---|
| P1 | Ajuda conseguida | sim | 201 - registro |
| P2 | Ajuda não conseguida | nao | 201 - registro |
| P3 | Sem resposta | (vazio) | 400 |

## Passos do teste

1. Preparar o estado inicial informado na modelagem.
2. Informar exatamente o valor indicado na tabela.
3. Executar a ação principal do endpoint ou da tela.
4. Conferir status, mensagem ou elemento visível esperado.

## Evidência esperada

A evidência deve aparecer no relatório Postman ou Robot relacionado, contendo o caso executado, o resultado esperado, o resultado obtido e o status aprovado/reprovado.
