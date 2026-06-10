# CT-PE-02 - Partição de Equivalência - Login

| Campo | Conteúdo |
|---|---|
| Identificador | CT-PE-02 |
| Tipo | Controle de falha |
| Técnica | Partição de Equivalência |
| Entrada foco | par email + senha |
| Regra avaliada | Login só aceita combinação existente. |
| Responsável | Diogo de Sousa Sanção |

## Modelagem

A técnica foi aplicada em uma entrada específica. Cada partição representa um grupo bem definido de valores possíveis.

| Partição | Grupo de valores | Valor usado no teste | Resultado esperado |
|---|---|---|---|
| P1 | Credenciais válidas | cuidado@sosidoso.app / 123456 | 200 - login |
| P2 | Senha errada | cuidado@sosidoso.app / senhaerrada | 401 - inválido |
| P3 | E-mail inexistente | naoexiste@sosidoso.app / 123456 | 401 - inválido |

## Passos do teste

1. Preparar o estado inicial informado na modelagem.
2. Informar exatamente o valor indicado na tabela.
3. Executar a ação principal do endpoint ou da tela.
4. Conferir status, mensagem ou elemento visível esperado.

## Evidência esperada

A evidência deve aparecer no relatório Postman ou Robot relacionado, contendo o caso executado, o resultado esperado, o resultado obtido e o status aprovado/reprovado.
