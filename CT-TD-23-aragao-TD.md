# CT-TD-23 - Tabela de Decisao - Salvar ocorrencia autenticada

| Campo | Conteudo |
|---|---|
| Identificador | CT-TD-23 |
| Tipo | Aceite |
| Tecnica | Tabela de Decisao |
| Entrada foco | idoso + triagem + resposta sobre ajuda |
| Regra avaliada | O resultado depende da combinacao entre as condicoes da tabela. |
| Responsavel | Eduardo Mendes Aragao |

## Modelagem

Nesta tecnica, cada coluna representa uma regra de decisao. S = condicao verdadeira, N = condicao falsa e - = condicao que nao interfere naquela regra.

| Condicao / Regra | CT01 | CT02 | CT03 | CT04 |
|---|---|---|---|---|
| Idoso cadastrado/selecionado | S | S | N | S |
| Triagem concluida | S | S | S | N |
| Resposta sobre ajuda selecionada | S | N | S | S |
| Resultado esperado | Salvar no historico disponivel | Nao mostrar salvar | Bloquear por falta de idoso | Nao mostrar salvar |

## Casos derivados da tabela

| Caso | Combinacao testada | Resultado esperado |
|---|---|---|
| CT01 | Idoso selecionado, triagem concluida e ajuda respondida | Salvar no historico disponivel |
| CT02 | Idoso e triagem ok, mas ajuda sem resposta | Nao mostrar salvar |
| CT03 | Sem idoso selecionado | Bloquear por falta de idoso |
| CT04 | Triagem nao concluida | Nao mostrar salvar |

## Passos do teste

1. Preparar o estado inicial indicado no caso derivado.
2. Aplicar a combinacao de condicoes da coluna correspondente.
3. Executar a acao principal do endpoint ou da tela.
4. Conferir status, mensagem ou elemento visivel esperado.

## Evidencia esperada

A evidencia deve aparecer no relatorio Postman ou Robot relacionado, contendo o caso executado, o resultado esperado, o resultado obtido e o status aprovado/reprovado.
