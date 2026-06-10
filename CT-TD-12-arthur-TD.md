# CT-TD-12 - Tabela de Decisão - Rede de cuidado

| Campo | Conteúdo |
|---|---|
| Identificador | CT-TD-12 |
| Tipo | Controle de falha |
| Técnica | Tabela de Decisão |
| Entrada foco | nome + papel + telefone |
| Regra avaliada | Contato só entra na rede se nome, papel e telefone existirem. |
| Responsável | Arthur Eduardo Ferreira de Souza |

## Modelagem

A técnica foi aplicada quando o resultado depende da combinação de condições.

| Regra | Combinação de condições | Valor usado no teste | Resultado esperado |
|---|---|---|---|
| R1 | S/S/S | Dr. Marcelo/Médico/619... | 201 - adicionado |
| R2 | S/S/N | telefone vazio | bloqueio |
| R3 | N/S/S | nome vazio | bloqueio |

## Passos do teste

1. Preparar o estado inicial informado na modelagem.
2. Informar exatamente o valor indicado na tabela.
3. Executar a ação principal do endpoint ou da tela.
4. Conferir status, mensagem ou elemento visível esperado.

## Evidência esperada

A evidência deve aparecer no relatório Postman ou Robot relacionado, contendo o caso executado, o resultado esperado, o resultado obtido e o status aprovado/reprovado.
