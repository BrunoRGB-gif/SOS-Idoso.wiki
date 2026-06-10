# CT-TD-29 - Tabela de Decisao - Painel medico

| Campo | Conteudo |
|---|---|
| Identificador | CT-TD-29 |
| Tipo | Aceite |
| Tecnica | Tabela de Decisao |
| Entrada foco | perfil + pedido aberto + acao assumir |
| Regra avaliada | O resultado depende da combinacao entre as condicoes da tabela. |
| Responsavel | Gabriel Mendonca da Costa |

## Modelagem

Nesta tecnica, cada coluna representa uma regra de decisao. S = condicao verdadeira, N = condicao falsa e - = condicao que nao interfere naquela regra.

| Condicao / Regra | CT01 | CT02 | CT03 | CT04 |
|---|---|---|---|---|
| Usuario autenticado | S | S | S | N |
| Perfil medico | S | N | S | - |
| Pedido aberto disponivel | S | S | N | - |
| Resultado esperado | Permitir assumir pedido | Negar permissao | Mostrar painel sem pedido aberto | Solicitar login |

## Casos derivados da tabela

| Caso | Combinacao testada | Resultado esperado |
|---|---|---|
| CT01 | Medico autenticado com pedido aberto | Permitir assumir pedido |
| CT02 | Cuidador autenticado com pedido aberto | Negar permissao |
| CT03 | Medico autenticado sem pedido aberto | Mostrar painel sem pedido aberto |
| CT04 | Usuario sem sessao | Solicitar login |

## Passos do teste

1. Preparar o estado inicial indicado no caso derivado.
2. Aplicar a combinacao de condicoes da coluna correspondente.
3. Executar a acao principal do endpoint ou da tela.
4. Conferir status, mensagem ou elemento visivel esperado.

## Evidencia esperada

A evidencia deve aparecer no relatorio Postman ou Robot relacionado, contendo o caso executado, o resultado esperado, o resultado obtido e o status aprovado/reprovado.
