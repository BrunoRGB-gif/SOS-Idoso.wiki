# CT-PE-32 - Partição de Equivalência - Sessão

| Campo | Conteúdo |
|---|---|
| Identificador | CT-PE-32 |
| Tipo | Controle de falha |
| Técnica | Partição de Equivalência |
| Entrada foco | cookie sid |
| Regra avaliada | Sessão ausente não pode expor dados privados. |
| Responsável | Eduardo Heler de Oliveira Roriz |

## Modelagem

A técnica foi aplicada em uma entrada específica. Cada partição representa um grupo bem definido de valores possíveis.

| Partição | Grupo de valores | Valor usado no teste | Resultado esperado |
|---|---|---|---|
| P1 | Sessão válida | sid válido | bootstrap com user |
| P2 | Sessão ausente | sem sid | user null |
| P3 | Sessão removida | após logout | user null |

## Passos do teste

1. Preparar o estado inicial informado na modelagem.
2. Informar exatamente o valor indicado na tabela.
3. Executar a ação principal do endpoint ou da tela.
4. Conferir status, mensagem ou elemento visível esperado.

## Evidência esperada

A evidência deve aparecer no relatório Postman ou Robot relacionado, contendo o caso executado, o resultado esperado, o resultado obtido e o status aprovado/reprovado.
