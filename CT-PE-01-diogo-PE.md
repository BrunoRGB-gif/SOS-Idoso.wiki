# CT-PE-01 - Partição de Equivalência - Cadastro de conta

| Campo | Conteúdo |
|---|---|
| Identificador | CT-PE-01 |
| Tipo | Aceite |
| Técnica | Partição de Equivalência |
| Entrada foco | password |
| Regra avaliada | Senha deve ter no mínimo 6 caracteres. |
| Responsável | Diogo de Sousa Sanção |

## Modelagem

A técnica foi aplicada em uma entrada específica. Cada partição representa um grupo bem definido de valores possíveis.

| Partição | Grupo de valores | Valor usado no teste | Resultado esperado |
|---|---|---|---|
| P1 | Senha válida | 123456 | 201 - conta criada |
| P2 | Senha curta | 12345 | 400 - senha inválida |
| P3 | Senha vazia | (vazio) | 400 - senha inválida |

## Passos do teste

1. Preparar o estado inicial informado na modelagem.
2. Informar exatamente o valor indicado na tabela.
3. Executar a ação principal do endpoint ou da tela.
4. Conferir status, mensagem ou elemento visível esperado.

## Evidência esperada

A evidência deve aparecer no relatório Postman ou Robot relacionado, contendo o caso executado, o resultado esperado, o resultado obtido e o status aprovado/reprovado.
