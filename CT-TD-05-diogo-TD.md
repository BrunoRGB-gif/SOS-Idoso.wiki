# CT-TD-05 - Tabela de Decisão - Login

| Campo | Conteúdo |
|---|---|
| Identificador | CT-TD-05 |
| Tipo | Aceite |
| Técnica | Tabela de Decisão |
| Entrada foco | email preenchido + senha preenchida + credencial existente |
| Regra avaliada | Login depende da combinação das três condições. |
| Responsável | Diogo de Sousa Sanção |

## Modelagem

A técnica foi aplicada quando o resultado depende da combinação de condições.

| Regra | Combinação de condições | Valor usado no teste | Resultado esperado |
|---|---|---|---|
| R1 | S/S/S | email e senha corretos | 200 - área da equipe |
| R2 | S/S/N | senha errada | 401 - inválido |
| R3 | N/S/N | email vazio | bloqueio de validação |

## Passos do teste

1. Preparar o estado inicial informado na modelagem.
2. Informar exatamente o valor indicado na tabela.
3. Executar a ação principal do endpoint ou da tela.
4. Conferir status, mensagem ou elemento visível esperado.

## Evidência esperada

A evidência deve aparecer no relatório Postman ou Robot relacionado, contendo o caso executado, o resultado esperado, o resultado obtido e o status aprovado/reprovado.
