# CT-TD-17 - Tabela de Decisão - Triagem pública

| Campo | Conteúdo |
|---|---|
| Identificador | CT-TD-17 |
| Tipo | Aceite |
| Técnica | Tabela de Decisão |
| Entrada foco | relato + respostas |
| Regra avaliada | Orientação depende do problema e das respostas. |
| Responsável | Bruno Ryan Gomes Barbosa |

## Modelagem

A técnica foi aplicada quando o resultado depende da combinação de condições.

| Regra | Combinação de condições | Valor usado no teste | Resultado esperado |
|---|---|---|---|
| R1 | queda + respostas não críticas | queda / todos Não | orientação de observação |
| R2 | falta de ar + crítico | falta de ar / Sim crítico | chamar ajuda |
| R3 | relato vazio | sem relato | bloqueio |

## Passos do teste

1. Preparar o estado inicial informado na modelagem.
2. Informar exatamente o valor indicado na tabela.
3. Executar a ação principal do endpoint ou da tela.
4. Conferir status, mensagem ou elemento visível esperado.

## Evidência esperada

A evidência deve aparecer no relatório Postman ou Robot relacionado, contendo o caso executado, o resultado esperado, o resultado obtido e o status aprovado/reprovado.
