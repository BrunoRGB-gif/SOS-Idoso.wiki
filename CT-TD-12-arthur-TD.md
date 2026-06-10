# CT-TD-12 - Tabela de Decisao - Rede de cuidado

| Campo | Conteudo |
|---|---|
| Identificador | CT-TD-12 |
| Tipo | Aceite |
| Tecnica | Tabela de Decisao |
| Entrada foco | nome + papel + telefone do contato |
| Regra avaliada | O resultado depende da combinacao entre as condicoes da tabela. |
| Responsavel | Arthur Eduardo Ferreira de Souza |

## Modelagem

Nesta tecnica, cada coluna representa uma regra de decisao. S = condicao verdadeira, N = condicao falsa e - = condicao que nao interfere naquela regra.

| Condicao / Regra | CT01 | CT02 | CT03 | CT04 |
|---|---|---|---|---|
| Nome do contato preenchido | S | N | S | S |
| Papel selecionado | S | S | N | S |
| Telefone preenchido | S | S | S | N |
| Resultado esperado | Contato adicionado | Nome obrigatorio | Papel obrigatorio | Telefone obrigatorio |

## Casos derivados da tabela

| Caso | Combinacao testada | Resultado esperado |
|---|---|---|
| CT01 | Nome, papel e telefone preenchidos | Contato adicionado |
| CT02 | Nome vazio | Nome obrigatorio |
| CT03 | Papel nao selecionado | Papel obrigatorio |
| CT04 | Telefone vazio | Telefone obrigatorio |

## Passos do teste

1. Preparar o estado inicial indicado no caso derivado.
2. Aplicar a combinacao de condicoes da coluna correspondente.
3. Executar a acao principal do endpoint ou da tela.
4. Conferir status, mensagem ou elemento visivel esperado.

## Evidencia esperada

A evidencia deve aparecer no relatorio Postman ou Robot relacionado, contendo o caso executado, o resultado esperado, o resultado obtido e o status aprovado/reprovado.
