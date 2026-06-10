# CT-VB-16 - Análise de Valor de Borda - Ocorrência anônima

| Campo | Conteúdo |
|---|---|
| Identificador | CT-VB-16 |
| Tipo | Controle de falha |
| Técnica | Análise de Valor de Borda |
| Entrada foco | severity |
| Regra avaliada | Severity não pode ficar vazia. |
| Responsável | Bruno Ryan Gomes Barbosa |

## Modelagem

A técnica foi aplicada nos valores imediatamente abaixo, no limite e acima do limite da entrada analisada.

| Borda | Classe | Valor usado no teste | Resultado esperado |
|---|---|---|---|
| VB1 | Vazio | 0 caracteres | 400 |
| VB2 | Valor curto válido | alta | 201 |
| VB3 | Valor crítico válido | critica | 201 |

## Passos do teste

1. Preparar o estado inicial informado na modelagem.
2. Informar exatamente o valor indicado na tabela.
3. Executar a ação principal do endpoint ou da tela.
4. Conferir status, mensagem ou elemento visível esperado.

## Evidência esperada

A evidência deve aparecer no relatório Postman ou Robot relacionado, contendo o caso executado, o resultado esperado, o resultado obtido e o status aprovado/reprovado.
