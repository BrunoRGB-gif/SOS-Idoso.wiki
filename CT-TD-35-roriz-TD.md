# CT-TD-35 - Tabela de Decisão - Logout

| Campo | Conteúdo |
|---|---|
| Identificador | CT-TD-35 |
| Tipo | Aceite |
| Técnica | Tabela de Decisão |
| Entrada foco | autenticado + confirma saída |
| Regra avaliada | Logout depende de sessão e confirmação. |
| Responsável | Eduardo Heler de Oliveira Roriz |

## Modelagem

A técnica foi aplicada quando o resultado depende da combinação de condições.

| Regra | Combinação de condições | Valor usado no teste | Resultado esperado |
|---|---|---|---|
| R1 | S/S | logado e confirma | tela pública |
| R2 | S/N | logado e cancela | permanece logado |
| R3 | N/- | sem sessão | botão login |

## Passos do teste

1. Preparar o estado inicial informado na modelagem.
2. Informar exatamente o valor indicado na tabela.
3. Executar a ação principal do endpoint ou da tela.
4. Conferir status, mensagem ou elemento visível esperado.

## Evidência esperada

A evidência deve aparecer no relatório Postman ou Robot relacionado, contendo o caso executado, o resultado esperado, o resultado obtido e o status aprovado/reprovado.
