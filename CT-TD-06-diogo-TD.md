# CT-TD-06 - Tabela de Decisão - Cadastro

| Campo | Conteúdo |
|---|---|
| Identificador | CT-TD-06 |
| Tipo | Controle de falha |
| Técnica | Tabela de Decisão |
| Entrada foco | nome + email + senha válida |
| Regra avaliada | Conta só é criada quando as três condições são verdadeiras. |
| Responsável | Diogo de Sousa Sanção |

## Modelagem

A técnica foi aplicada quando o resultado depende da combinação de condições.

| Regra | Combinação de condições | Valor usado no teste | Resultado esperado |
|---|---|---|---|
| R1 | S/S/S | nome, email e senha 123456 | 201 - conta criada |
| R2 | N/S/S | nome vazio | 400/bloqueio |
| R3 | S/S/N | senha 12345 | 400/bloqueio |

## Passos do teste

1. Preparar o estado inicial informado na modelagem.
2. Informar exatamente o valor indicado na tabela.
3. Executar a ação principal do endpoint ou da tela.
4. Conferir status, mensagem ou elemento visível esperado.

## Evidência esperada

A evidência deve aparecer no relatório Postman ou Robot relacionado, contendo o caso executado, o resultado esperado, o resultado obtido e o status aprovado/reprovado.
