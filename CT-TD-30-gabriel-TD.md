# CT-TD-30 - Tabela de Decisao - Resposta medica

| Campo | Conteudo |
|---|---|
| Identificador | CT-TD-30 |
| Tipo | Aceite |
| Tecnica | Tabela de Decisao |
| Entrada foco | pedido selecionado + perfil medico + mensagem |
| Regra avaliada | O resultado depende da combinacao entre as condicoes da tabela. |
| Responsavel | Gabriel Mendonca da Costa |

## Modelagem

Nesta tecnica, cada coluna representa uma regra de decisao. S = condicao verdadeira, N = condicao falsa e - = condicao que nao interfere naquela regra.

| Condicao / Regra | CT01 | CT02 | CT03 | CT04 |
|---|---|---|---|---|
| Perfil medico autenticado | S | S | N | S |
| Pedido selecionado | S | S | S | N |
| Mensagem preenchida | S | N | S | S |
| Resultado esperado | Mensagem enviada | Bloquear mensagem vazia | Negar permissao | Solicitar selecao de pedido |

## Casos derivados da tabela

| Caso | Combinacao testada | Resultado esperado |
|---|---|---|
| CT01 | Medico, pedido selecionado e mensagem preenchida | Mensagem enviada |
| CT02 | Medico, pedido selecionado e mensagem vazia | Bloquear mensagem vazia |
| CT03 | Usuario sem perfil medico | Negar permissao |
| CT04 | Sem pedido selecionado | Solicitar selecao de pedido |

## Passos do teste

1. Preparar o estado inicial indicado no caso derivado.
2. Aplicar a combinacao de condicoes da coluna correspondente.
3. Executar a acao principal do endpoint ou da tela.
4. Conferir status, mensagem ou elemento visivel esperado.

## Evidencia esperada

A evidencia deve aparecer no relatorio Postman ou Robot relacionado, contendo o caso executado, o resultado esperado, o resultado obtido e o status aprovado/reprovado.
