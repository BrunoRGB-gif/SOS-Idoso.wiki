# CT-TD-18 - Tabela de Decisao - Finalizacao anonima

| Campo | Conteudo |
|---|---|
| Identificador | CT-TD-18 |
| Tipo | Aceite |
| Tecnica | Tabela de Decisao |
| Entrada foco | triagem concluida + resposta sobre ajuda |
| Regra avaliada | O resultado depende da combinacao entre as condicoes da tabela. |
| Responsavel | Bruno Ryan Gomes Barbosa |

## Modelagem

Nesta tecnica, cada coluna representa uma regra de decisao. S = condicao verdadeira, N = condicao falsa e - = condicao que nao interfere naquela regra.

| Condicao / Regra | CT01 | CT02 | CT03 | CT04 |
|---|---|---|---|---|
| Triagem concluida | S | S | S | N |
| Usuario respondeu que conseguiu ajuda | S | N | N | - |
| Usuario respondeu que nao conseguiu ajuda | N | S | N | - |
| Resposta sobre ajuda ausente | N | N | S | - |
| Resultado esperado | Encerrar e voltar ao inicio | Mostrar opcoes de continuidade | Manter pergunta obrigatoria | Nao exibir finalizacao |

## Casos derivados da tabela

| Caso | Combinacao testada | Resultado esperado |
|---|---|---|
| CT01 | Triagem concluida e resposta Sim | Encerrar e voltar ao inicio |
| CT02 | Triagem concluida e resposta Ainda nao | Mostrar opcoes de continuidade |
| CT03 | Triagem concluida sem resposta | Manter pergunta obrigatoria |
| CT04 | Triagem nao concluida | Nao exibir finalizacao |

## Passos do teste

1. Preparar o estado inicial indicado no caso derivado.
2. Aplicar a combinacao de condicoes da coluna correspondente.
3. Executar a acao principal do endpoint ou da tela.
4. Conferir status, mensagem ou elemento visivel esperado.

## Evidencia esperada

A evidencia deve aparecer no relatorio Postman ou Robot relacionado, contendo o caso executado, o resultado esperado, o resultado obtido e o status aprovado/reprovado.
