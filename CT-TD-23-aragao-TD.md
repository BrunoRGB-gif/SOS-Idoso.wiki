# CT-TD-23 - Tabela de Decisão - Salvar ocorrência

| Campo | Conteúdo |
|---|---|
| Identificador | CT-TD-23 |
| Tipo | Aceite |
| Técnica | Tabela de Decisão |
| Entrada foco | idoso + triagem + ajuda |
| Regra avaliada | Salvar só fica disponível com condições necessárias. |
| Responsável | Eduardo Mendes Aragão |

## Modelagem

A técnica foi aplicada quando o resultado depende da combinação de condições.

| Regra | Combinação de condições | Valor usado no teste | Resultado esperado |
|---|---|---|---|
| R1 | S/S/nao | idoso, triagem, Ainda não | salva histórico |
| R2 | S/S/- | sem resposta ajuda | não mostra salvar |
| R3 | N/S/nao | sem idoso | bloqueia |

## Passos do teste

1. Preparar o estado inicial informado na modelagem.
2. Informar exatamente o valor indicado na tabela.
3. Executar a ação principal do endpoint ou da tela.
4. Conferir status, mensagem ou elemento visível esperado.

## Evidência esperada

A evidência deve aparecer no relatório Postman ou Robot relacionado, contendo o caso executado, o resultado esperado, o resultado obtido e o status aprovado/reprovado.
