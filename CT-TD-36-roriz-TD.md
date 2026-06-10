# CT-TD-36 - Tabela de Decisao - Bootstrap

| Campo | Conteudo |
|---|---|
| Identificador | CT-TD-36 |
| Tipo | Aceite |
| Tecnica | Tabela de Decisao |
| Entrada foco | estado da sessao + logout |
| Regra avaliada | O resultado depende da combinacao entre as condicoes da tabela. |
| Responsavel | Eduardo Heler de Oliveira Roriz |

## Modelagem

Nesta tecnica, cada coluna representa uma regra de decisao. S = condicao verdadeira, N = condicao falsa e - = condicao que nao interfere naquela regra.

| Condicao / Regra | CT01 | CT02 | CT03 |
|---|---|---|---|
| Cookie de sessao valido | S | N | N |
| Logout executado | N | S | N |
| Resultado esperado | Retornar usuario autenticado | Retornar user null | Retornar user null sem dados privados |

## Casos derivados da tabela

| Caso | Combinacao testada | Resultado esperado |
|---|---|---|
| CT01 | Cookie valido antes do logout | Retornar usuario autenticado |
| CT02 | Cookie removido apos logout | Retornar user null |
| CT03 | Sem cookie de sessao | Retornar user null sem dados privados |

## Passos do teste

1. Preparar o estado inicial indicado no caso derivado.
2. Aplicar a combinacao de condicoes da coluna correspondente.
3. Executar a acao principal do endpoint ou da tela.
4. Conferir status, mensagem ou elemento visivel esperado.

## Evidencia esperada

A evidencia deve aparecer no relatorio Postman ou Robot relacionado, contendo o caso executado, o resultado esperado, o resultado obtido e o status aprovado/reprovado.
