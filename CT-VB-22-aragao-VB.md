# CT-VB-22 - Análise de Valor de Borda - Ocorrência

| Campo | Conteúdo |
|---|---|
| Identificador | CT-VB-22 |
| Tipo | Controle de falha |
| Técnica | Análise de Valor de Borda |
| Entrada foco | elderId |
| Regra avaliada | Identificador do idoso deve existir e pertencer ao usuário. |
| Responsável | Eduardo Mendes Aragão |

## Modelagem

A técnica foi aplicada nos valores imediatamente abaixo, no limite e acima do limite da entrada analisada.

| Borda | Classe | Valor usado no teste | Resultado esperado |
|---|---|---|---|
| VB1 | Sem idoso | elderId vazio | 403/bloqueio |
| VB2 | Idoso existente | elderId válido | 201 |
| VB3 | Idoso inexistente | elderId 99999 | 403 |

## Passos do teste

1. Preparar o estado inicial informado na modelagem.
2. Informar exatamente o valor indicado na tabela.
3. Executar a ação principal do endpoint ou da tela.
4. Conferir status, mensagem ou elemento visível esperado.

## Evidência esperada

A evidência deve aparecer no relatório Postman ou Robot relacionado, contendo o caso executado, o resultado esperado, o resultado obtido e o status aprovado/reprovado.
