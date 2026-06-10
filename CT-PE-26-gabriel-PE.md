# CT-PE-26 - Partição de Equivalência - Mensagem médica

| Campo | Conteúdo |
|---|---|
| Identificador | CT-PE-26 |
| Tipo | Controle de falha |
| Técnica | Partição de Equivalência |
| Entrada foco | requestId |
| Regra avaliada | Mensagem deve ser vinculada a pedido acessível. |
| Responsável | Gabriel Mendonça da Costa |

## Modelagem

A técnica foi aplicada em uma entrada específica. Cada partição representa um grupo bem definido de valores possíveis.

| Partição | Grupo de valores | Valor usado no teste | Resultado esperado |
|---|---|---|---|
| P1 | Pedido acessível | requestId válido | 201 |
| P2 | Pedido sem acesso | requestId de outro usuário | 403 |
| P3 | Pedido inexistente | requestId 99999 | 404/403 |

## Passos do teste

1. Preparar o estado inicial informado na modelagem.
2. Informar exatamente o valor indicado na tabela.
3. Executar a ação principal do endpoint ou da tela.
4. Conferir status, mensagem ou elemento visível esperado.

## Evidência esperada

A evidência deve aparecer no relatório Postman ou Robot relacionado, contendo o caso executado, o resultado esperado, o resultado obtido e o status aprovado/reprovado.
