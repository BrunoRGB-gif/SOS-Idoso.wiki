# CT-TD-11 - Tabela de Decisão - Cadastro de idoso

| Campo | Conteúdo |
|---|---|
| Identificador | CT-TD-11 |
| Tipo | Aceite |
| Técnica | Tabela de Decisão |
| Entrada foco | nome + idade + contato |
| Regra avaliada | Idoso só deve ser salvo com os três campos obrigatórios. |
| Responsável | Arthur Eduardo Ferreira de Souza |

## Modelagem

A técnica foi aplicada quando o resultado depende da combinação de condições.

| Regra | Combinação de condições | Valor usado no teste | Resultado esperado |
|---|---|---|---|
| R1 | S/S/S | nome José, idade 80, contato Ana | 201 - salvo |
| R2 | N/S/S | nome vazio | bloqueio |
| R3 | S/S/N | contato vazio | bloqueio |

## Passos do teste

1. Preparar o estado inicial informado na modelagem.
2. Informar exatamente o valor indicado na tabela.
3. Executar a ação principal do endpoint ou da tela.
4. Conferir status, mensagem ou elemento visível esperado.

## Evidência esperada

A evidência deve aparecer no relatório Postman ou Robot relacionado, contendo o caso executado, o resultado esperado, o resultado obtido e o status aprovado/reprovado.
