# CT-TD-36 - Tabela de Decisão - Bootstrap

| Campo | Conteúdo |
|---|---|
| Identificador | CT-TD-36 |
| Tipo | Controle de falha |
| Técnica | Tabela de Decisão |
| Entrada foco | sessão + logout |
| Regra avaliada | Bootstrap não deve expor dados após logout. |
| Responsável | Eduardo Heler de Oliveira Roriz |

## Modelagem

A técnica foi aplicada quando o resultado depende da combinação de condições.

| Regra | Combinação de condições | Valor usado no teste | Resultado esperado |
|---|---|---|---|
| R1 | sessão válida/não logout | sid ativo | retorna user |
| R2 | sessão válida/logout | logout executado | user null |
| R3 | sem sessão | sem cookie | user null |

## Passos do teste

1. Preparar o estado inicial informado na modelagem.
2. Informar exatamente o valor indicado na tabela.
3. Executar a ação principal do endpoint ou da tela.
4. Conferir status, mensagem ou elemento visível esperado.

## Evidência esperada

A evidência deve aparecer no relatório Postman ou Robot relacionado, contendo o caso executado, o resultado esperado, o resultado obtido e o status aprovado/reprovado.
