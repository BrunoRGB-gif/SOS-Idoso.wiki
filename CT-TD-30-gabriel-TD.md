# CT-TD-30 - Tabela de Decisão - Resposta médica

| Campo | Conteúdo |
|---|---|
| Identificador | CT-TD-30 |
| Tipo | Controle de falha |
| Técnica | Tabela de Decisão |
| Entrada foco | pedido + mensagem |
| Regra avaliada | Mensagem só é enviada com pedido selecionado e texto preenchido. |
| Responsável | Gabriel Mendonça da Costa |

## Modelagem

A técnica foi aplicada quando o resultado depende da combinação de condições.

| Regra | Combinação de condições | Valor usado no teste | Resultado esperado |
|---|---|---|---|
| R1 | S/S | pedido selecionado e texto | mensagem enviada |
| R2 | S/N | texto vazio | bloqueio |
| R3 | N/S | sem pedido | selecionar pedido |

## Passos do teste

1. Preparar o estado inicial informado na modelagem.
2. Informar exatamente o valor indicado na tabela.
3. Executar a ação principal do endpoint ou da tela.
4. Conferir status, mensagem ou elemento visível esperado.

## Evidência esperada

A evidência deve aparecer no relatório Postman ou Robot relacionado, contendo o caso executado, o resultado esperado, o resultado obtido e o status aprovado/reprovado.
