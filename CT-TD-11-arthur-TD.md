# CT-TD-11 - Tabela de Decisao - Cadastro de idoso

| Campo | Conteudo |
|---|---|
| Identificador | CT-TD-11 |
| Tipo | Aceite |
| Tecnica | Tabela de Decisao |
| Entrada foco | nome + idade + contato prioritario |
| Regra avaliada | O resultado depende da combinacao entre as condicoes da tabela. |
| Responsavel | Arthur Eduardo Ferreira de Souza |

## Modelagem

Nesta tecnica, cada coluna representa uma regra de decisao. S = condicao verdadeira, N = condicao falsa e - = condicao que nao interfere naquela regra.

| Condicao / Regra | CT01 | CT02 | CT03 | CT04 |
|---|---|---|---|---|
| Nome preenchido | S | N | S | S |
| Idade valida | S | S | N | S |
| Contato prioritario preenchido | S | S | S | N |
| Resultado esperado | Idoso cadastrado | Nome obrigatorio | Idade invalida | Contato obrigatorio |

## Casos derivados da tabela

| Caso | Combinacao testada | Resultado esperado |
|---|---|---|
| CT01 | Nome, idade e contato preenchidos | Idoso cadastrado |
| CT02 | Nome vazio | Nome obrigatorio |
| CT03 | Idade fora da regra | Idade invalida |
| CT04 | Contato prioritario vazio | Contato obrigatorio |

## Passos do teste

1. Preparar o estado inicial indicado no caso derivado.
2. Aplicar a combinacao de condicoes da coluna correspondente.
3. Executar a acao principal do endpoint ou da tela.
4. Conferir status, mensagem ou elemento visivel esperado.

## Evidencia esperada

A evidencia deve aparecer no relatorio Postman ou Robot relacionado, contendo o caso executado, o resultado esperado, o resultado obtido e o status aprovado/reprovado.
