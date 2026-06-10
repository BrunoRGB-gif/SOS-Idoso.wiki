# CT-PE-07 - Partição de Equivalência - Rede de cuidado

| Campo | Conteúdo |
|---|---|
| Identificador | CT-PE-07 |
| Tipo | Aceite |
| Técnica | Partição de Equivalência |
| Entrada foco | phone |
| Regra avaliada | Telefone do contato é obrigatório. |
| Responsável | Arthur Eduardo Ferreira de Souza |

## Modelagem

A técnica foi aplicada em uma entrada específica. Cada partição representa um grupo bem definido de valores possíveis.

| Partição | Grupo de valores | Valor usado no teste | Resultado esperado |
|---|---|---|---|
| P1 | Telefone preenchido | 61988887777 | 201 - contato adicionado |
| P2 | Telefone vazio | (vazio) | 400 - telefone obrigatório |

## Passos do teste

1. Preparar o estado inicial informado na modelagem.
2. Informar exatamente o valor indicado na tabela.
3. Executar a ação principal do endpoint ou da tela.
4. Conferir status, mensagem ou elemento visível esperado.

## Evidência esperada

A evidência deve aparecer no relatório Postman ou Robot relacionado, contendo o caso executado, o resultado esperado, o resultado obtido e o status aprovado/reprovado.
