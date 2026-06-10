# CT-VB-10 - Análise de Valor de Borda - Cadastro de idoso

| Campo | Conteúdo |
|---|---|
| Identificador | CT-VB-10 |
| Tipo | Controle de falha |
| Técnica | Análise de Valor de Borda |
| Entrada foco | age |
| Regra avaliada | Limite superior do campo HTML = 130. |
| Responsável | Arthur Eduardo Ferreira de Souza |

## Modelagem

A técnica foi aplicada nos valores imediatamente abaixo, no limite e acima do limite da entrada analisada.

| Borda | Classe | Valor usado no teste | Resultado esperado |
|---|---|---|---|
| VB1 | No limite superior | age = 130 | aceito pela tela |
| VB2 | Acima do limite | age = 131 | bloqueio de validação HTML |
| VB3 | Valor extremo inválido | age = 0 | 400/bloqueio |

## Passos do teste

1. Preparar o estado inicial informado na modelagem.
2. Informar exatamente o valor indicado na tabela.
3. Executar a ação principal do endpoint ou da tela.
4. Conferir status, mensagem ou elemento visível esperado.

## Evidência esperada

A evidência deve aparecer no relatório Postman ou Robot relacionado, contendo o caso executado, o resultado esperado, o resultado obtido e o status aprovado/reprovado.
