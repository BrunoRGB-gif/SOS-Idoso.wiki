# CT-TD-29 - Tabela de Decisão - Painel médico

| Campo | Conteúdo |
|---|---|
| Identificador | CT-TD-29 |
| Tipo | Aceite |
| Técnica | Tabela de Decisão |
| Entrada foco | perfil + pedido aberto |
| Regra avaliada | Painel mostra ações conforme perfil e existência de pedido. |
| Responsável | Gabriel Mendonça da Costa |

## Modelagem

A técnica foi aplicada quando o resultado depende da combinação de condições.

| Regra | Combinação de condições | Valor usado no teste | Resultado esperado |
|---|---|---|---|
| R1 | médico/pedido aberto | doctor + open | Assumir caso |
| R2 | médico/sem pedido | doctor + nenhum | Nenhum pedido |
| R3 | cuidador/pedido | caregiver | sem painel médico |

## Passos do teste

1. Preparar o estado inicial informado na modelagem.
2. Informar exatamente o valor indicado na tabela.
3. Executar a ação principal do endpoint ou da tela.
4. Conferir status, mensagem ou elemento visível esperado.

## Evidência esperada

A evidência deve aparecer no relatório Postman ou Robot relacionado, contendo o caso executado, o resultado esperado, o resultado obtido e o status aprovado/reprovado.
