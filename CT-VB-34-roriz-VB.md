# CT-VB-34 - Análise de Valor de Borda - Status

| Campo | Conteúdo |
|---|---|
| Identificador | CT-VB-34 |
| Tipo | Controle de falha |
| Técnica | Análise de Valor de Borda |
| Entrada foco | status string |
| Regra avaliada | Status vazio ou fora do enum deve falhar. |
| Responsável | Eduardo Heler de Oliveira Roriz |

## Modelagem

A técnica foi aplicada nos valores imediatamente abaixo, no limite e acima do limite da entrada analisada.

| Borda | Classe | Valor usado no teste | Resultado esperado |
|---|---|---|---|
| VB1 | Vazio | (vazio) | 400 |
| VB2 | Menor válido | open | 200 |
| VB3 | Inválido | cancelado | 400 |

## Passos do teste

1. Preparar o estado inicial informado na modelagem.
2. Informar exatamente o valor indicado na tabela.
3. Executar a ação principal do endpoint ou da tela.
4. Conferir status, mensagem ou elemento visível esperado.

## Evidência esperada

A evidência deve aparecer no relatório Postman ou Robot relacionado, contendo o caso executado, o resultado esperado, o resultado obtido e o status aprovado/reprovado.
