# CT-VB-21 - Análise de Valor de Borda - Pedido médico

| Campo | Conteúdo |
|---|---|
| Identificador | CT-VB-21 |
| Tipo | Aceite |
| Técnica | Análise de Valor de Borda |
| Entrada foco | description |
| Regra avaliada | Borda inferior entre vazio e preenchido. |
| Responsável | Eduardo Mendes Aragão |

## Modelagem

A técnica foi aplicada nos valores imediatamente abaixo, no limite e acima do limite da entrada analisada.

| Borda | Classe | Valor usado no teste | Resultado esperado |
|---|---|---|---|
| VB1 | 0 caracteres | (vazio) | 400 |
| VB2 | 1 caractere | a | 201 |
| VB3 | Descrição completa | Idoso caiu e sente dor | 201 |

## Passos do teste

1. Preparar o estado inicial informado na modelagem.
2. Informar exatamente o valor indicado na tabela.
3. Executar a ação principal do endpoint ou da tela.
4. Conferir status, mensagem ou elemento visível esperado.

## Evidência esperada

A evidência deve aparecer no relatório Postman ou Robot relacionado, contendo o caso executado, o resultado esperado, o resultado obtido e o status aprovado/reprovado.
