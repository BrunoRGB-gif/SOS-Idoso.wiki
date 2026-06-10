# CT-VB-33 - Análise de Valor de Borda - Histórico

| Campo | Conteúdo |
|---|---|
| Identificador | CT-VB-33 |
| Tipo | Aceite |
| Técnica | Análise de Valor de Borda |
| Entrada foco | quantidade de ocorrências |
| Regra avaliada | Tela deve tratar 0 e 1 ocorrência. |
| Responsável | Eduardo Heler de Oliveira Roriz |

## Modelagem

A técnica foi aplicada nos valores imediatamente abaixo, no limite e acima do limite da entrada analisada.

| Borda | Classe | Valor usado no teste | Resultado esperado |
|---|---|---|---|
| VB1 | Sem ocorrência | 0 registros | mensagem Nenhuma |
| VB2 | Uma ocorrência | 1 registro | botão Ver detalhes |
| VB3 | Mais de uma | 2+ registros | lista registros |

## Passos do teste

1. Preparar o estado inicial informado na modelagem.
2. Informar exatamente o valor indicado na tabela.
3. Executar a ação principal do endpoint ou da tela.
4. Conferir status, mensagem ou elemento visível esperado.

## Evidência esperada

A evidência deve aparecer no relatório Postman ou Robot relacionado, contendo o caso executado, o resultado esperado, o resultado obtido e o status aprovado/reprovado.
