# CT-VB-03 - Análise de Valor de Borda - Cadastro de conta

| Campo | Conteúdo |
|---|---|
| Identificador | CT-VB-03 |
| Tipo | Aceite |
| Técnica | Análise de Valor de Borda |
| Entrada foco | password |
| Regra avaliada | Limite mínimo de senha = 6 caracteres. |
| Responsável | Diogo de Sousa Sanção |

## Modelagem

A técnica foi aplicada nos valores imediatamente abaixo, no limite e acima do limite da entrada analisada.

| Borda | Classe | Valor usado no teste | Resultado esperado |
|---|---|---|---|
| VB1 | Abaixo do limite | 5 caracteres: 12345 | 400 - senha inválida |
| VB2 | No limite | 6 caracteres: 123456 | 201 - conta criada |
| VB3 | Acima do limite | 7 caracteres: 1234567 | 201 - conta criada |

## Passos do teste

1. Preparar o estado inicial informado na modelagem.
2. Informar exatamente o valor indicado na tabela.
3. Executar a ação principal do endpoint ou da tela.
4. Conferir status, mensagem ou elemento visível esperado.

## Evidência esperada

A evidência deve aparecer no relatório Postman ou Robot relacionado, contendo o caso executado, o resultado esperado, o resultado obtido e o status aprovado/reprovado.
