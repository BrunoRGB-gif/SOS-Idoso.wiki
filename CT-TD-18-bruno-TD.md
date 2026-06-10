# CT-TD-18 - Tabela de Decisão - Finalização anônima

| Campo | Conteúdo |
|---|---|
| Identificador | CT-TD-18 |
| Tipo | Controle de falha |
| Técnica | Tabela de Decisão |
| Entrada foco | triagem concluída + gotHelp |
| Regra avaliada | Fluxo só finaliza corretamente após resposta de ajuda. |
| Responsável | Bruno Ryan Gomes Barbosa |

## Modelagem

A técnica foi aplicada quando o resultado depende da combinação de condições.

| Regra | Combinação de condições | Valor usado no teste | Resultado esperado |
|---|---|---|---|
| R1 | S/sim | triagem concluída e Sim | volta à tela inicial |
| R2 | S/nao | triagem concluída e Ainda não | mostra ações de suporte |
| R3 | N/- | triagem não concluída | não finaliza |

## Passos do teste

1. Preparar o estado inicial informado na modelagem.
2. Informar exatamente o valor indicado na tabela.
3. Executar a ação principal do endpoint ou da tela.
4. Conferir status, mensagem ou elemento visível esperado.

## Evidência esperada

A evidência deve aparecer no relatório Postman ou Robot relacionado, contendo o caso executado, o resultado esperado, o resultado obtido e o status aprovado/reprovado.
