# CT-VB-28 - Análise de Valor de Borda - Assumir pedido

| Campo | Conteúdo |
|---|---|
| Identificador | CT-VB-28 |
| Tipo | Controle de falha |
| Técnica | Análise de Valor de Borda |
| Entrada foco | requestId |
| Regra avaliada | ID do pedido deve existir. |
| Responsável | Gabriel Mendonça da Costa |

## Modelagem

A técnica foi aplicada nos valores imediatamente abaixo, no limite e acima do limite da entrada analisada.

| Borda | Classe | Valor usado no teste | Resultado esperado |
|---|---|---|---|
| VB1 | ID inválido | 0 | não altera pedido |
| VB2 | ID existente | 1 | 200 |
| VB3 | ID inexistente | 99999 | não deve criar pedido |

## Passos do teste

1. Preparar o estado inicial informado na modelagem.
2. Informar exatamente o valor indicado na tabela.
3. Executar a ação principal do endpoint ou da tela.
4. Conferir status, mensagem ou elemento visível esperado.

## Evidência esperada

A evidência deve aparecer no relatório Postman ou Robot relacionado, contendo o caso executado, o resultado esperado, o resultado obtido e o status aprovado/reprovado.
