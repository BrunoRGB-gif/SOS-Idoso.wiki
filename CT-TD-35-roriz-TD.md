# CT-TD-35 - Tabela de Decisao - Logout

| Campo | Conteudo |
|---|---|
| Identificador | CT-TD-35 |
| Tipo | Aceite |
| Tecnica | Tabela de Decisao |
| Entrada foco | sessao ativa + confirmacao de saida |
| Regra avaliada | O resultado depende da combinacao entre as condicoes da tabela. |
| Responsavel | Eduardo Heler de Oliveira Roriz |

## Modelagem

Nesta tecnica, cada coluna representa uma regra de decisao. S = condicao verdadeira, N = condicao falsa e - = condicao que nao interfere naquela regra.

| Condicao / Regra | CT01 | CT02 | CT03 |
|---|---|---|---|
| Usuario autenticado | S | S | N |
| Usuario confirma alerta de saida | S | N | - |
| Resultado esperado | Encerrar sessao | Manter sessao | Exibir area publica sem logout |

## Casos derivados da tabela

| Caso | Combinacao testada | Resultado esperado |
|---|---|---|
| CT01 | Usuario autenticado confirma sair | Encerrar sessao |
| CT02 | Usuario autenticado cancela sair | Manter sessao |
| CT03 | Usuario sem sessao | Exibir area publica sem logout |

## Passos do teste

1. Preparar o estado inicial indicado no caso derivado.
2. Aplicar a combinacao de condicoes da coluna correspondente.
3. Executar a acao principal do endpoint ou da tela.
4. Conferir status, mensagem ou elemento visivel esperado.

## Evidencia esperada

A evidencia deve aparecer no relatorio Postman ou Robot relacionado, contendo o caso executado, o resultado esperado, o resultado obtido e o status aprovado/reprovado.
