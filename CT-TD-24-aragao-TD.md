# CT-TD-24 - Tabela de Decisao - Pedir ajuda medica

| Campo | Conteudo |
|---|---|
| Identificador | CT-TD-24 |
| Tipo | Aceite |
| Tecnica | Tabela de Decisao |
| Entrada foco | sessao + idoso + triagem + ajuda nao conseguida |
| Regra avaliada | O resultado depende da combinacao entre as condicoes da tabela. |
| Responsavel | Eduardo Mendes Aragao |

## Modelagem

Nesta tecnica, cada coluna representa uma regra de decisao. S = condicao verdadeira, N = condicao falsa e - = condicao que nao interfere naquela regra.

| Condicao / Regra | CT01 | CT02 | CT03 | CT04 |
|---|---|---|---|---|
| Usuario autenticado | S | S | S | N |
| Idoso selecionado | S | S | N | S |
| Triagem concluida | S | N | S | S |
| Ajuda nao conseguida | S | S | S | S |
| Resultado esperado | Mostrar pedido medico | Nao mostrar pedido | Nao mostrar pedido | Solicitar login |

## Casos derivados da tabela

| Caso | Combinacao testada | Resultado esperado |
|---|---|---|
| CT01 | Autenticado, idoso selecionado, triagem concluida e ajuda nao conseguida | Mostrar pedido medico |
| CT02 | Triagem nao concluida | Nao mostrar pedido |
| CT03 | Sem idoso selecionado | Nao mostrar pedido |
| CT04 | Usuario sem sessao | Solicitar login |

## Passos do teste

1. Preparar o estado inicial indicado no caso derivado.
2. Aplicar a combinacao de condicoes da coluna correspondente.
3. Executar a acao principal do endpoint ou da tela.
4. Conferir status, mensagem ou elemento visivel esperado.

## Evidencia esperada

A evidencia deve aparecer no relatorio Postman ou Robot relacionado, contendo o caso executado, o resultado esperado, o resultado obtido e o status aprovado/reprovado.
