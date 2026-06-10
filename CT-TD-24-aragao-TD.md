# CT-TD-24 - Tabela de Decisão - Pedir ajuda médica

| Campo | Conteúdo |
|---|---|
| Identificador | CT-TD-24 |
| Tipo | Controle de falha |
| Técnica | Tabela de Decisão |
| Entrada foco | sessão + idoso + triagem + ajuda |
| Regra avaliada | Pedido médico só deve abrir no contexto correto. |
| Responsável | Eduardo Mendes Aragão |

## Modelagem

A técnica foi aplicada quando o resultado depende da combinação de condições.

| Regra | Combinação de condições | Valor usado no teste | Resultado esperado |
|---|---|---|---|
| R1 | S/S/S/nao | contexto completo | pedido criado |
| R2 | S/S/S/sim | ajuda conseguida | não abre pedido |
| R3 | N/-/-/- | sem sessão | login exigido |

## Passos do teste

1. Preparar o estado inicial informado na modelagem.
2. Informar exatamente o valor indicado na tabela.
3. Executar a ação principal do endpoint ou da tela.
4. Conferir status, mensagem ou elemento visível esperado.

## Evidência esperada

A evidência deve aparecer no relatório Postman ou Robot relacionado, contendo o caso executado, o resultado esperado, o resultado obtido e o status aprovado/reprovado.
