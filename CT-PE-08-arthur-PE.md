# CT-PE-08 - Partição de Equivalência - Cadastro de idoso

| Campo | Conteúdo |
|---|---|
| Identificador | CT-PE-08 |
| Tipo | Controle de falha |
| Técnica | Partição de Equivalência |
| Entrada foco | emergencyContact |
| Regra avaliada | Contato de emergência é obrigatório. |
| Responsável | Arthur Eduardo Ferreira de Souza |

## Modelagem

A técnica foi aplicada em uma entrada específica. Cada partição representa um grupo bem definido de valores possíveis.

| Partição | Grupo de valores | Valor usado no teste | Resultado esperado |
|---|---|---|---|
| P1 | Contato preenchido | Ana - 61999999999 | 201 - idoso cadastrado |
| P2 | Contato vazio | (vazio) | 400/bloqueio |

## Passos do teste

1. Preparar o estado inicial informado na modelagem.
2. Informar exatamente o valor indicado na tabela.
3. Executar a ação principal do endpoint ou da tela.
4. Conferir status, mensagem ou elemento visível esperado.

## Evidência esperada

A evidência deve aparecer no relatório Postman ou Robot relacionado, contendo o caso executado, o resultado esperado, o resultado obtido e o status aprovado/reprovado.
