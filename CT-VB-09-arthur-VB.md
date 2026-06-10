# CT-VB-09 - Análise de Valor de Borda - Cadastro de idoso

| Campo | Conteúdo |
|---|---|
| Identificador | CT-VB-09 |
| Tipo | Aceite |
| Técnica | Análise de Valor de Borda |
| Entrada foco | age |
| Regra avaliada | Limite inferior aceito pela API = 1. |
| Responsável | Arthur Eduardo Ferreira de Souza |

## Modelagem

A técnica foi aplicada nos valores imediatamente abaixo, no limite e acima do limite da entrada analisada.

| Borda | Classe | Valor usado no teste | Resultado esperado |
|---|---|---|---|
| VB1 | Abaixo do limite | age = 0 | 400 - idade inválida |
| VB2 | No limite | age = 1 | 201 - cadastrado |
| VB3 | Acima do limite | age = 2 | 201 - cadastrado |

## Passos do teste

1. Preparar o estado inicial informado na modelagem.
2. Informar exatamente o valor indicado na tabela.
3. Executar a ação principal do endpoint ou da tela.
4. Conferir status, mensagem ou elemento visível esperado.

## Evidência esperada

A evidência deve aparecer no relatório Postman ou Robot relacionado, contendo o caso executado, o resultado esperado, o resultado obtido e o status aprovado/reprovado.
