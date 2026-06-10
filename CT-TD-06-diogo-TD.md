# CT-TD-06 - Tabela de Decisao - Cadastro de conta

| Campo | Conteudo |
|---|---|
| Identificador | CT-TD-06 |
| Tipo | Aceite |
| Tecnica | Tabela de Decisao |
| Entrada foco | nome + e-mail + senha + perfil |
| Regra avaliada | O resultado depende da combinacao entre as condicoes da tabela. |
| Responsavel | Diogo de Sousa Sancao |

## Modelagem

Nesta tecnica, cada coluna representa uma regra de decisao. S = condicao verdadeira, N = condicao falsa e - = condicao que nao interfere naquela regra.

| Condicao / Regra | CT01 | CT02 | CT03 | CT04 |
|---|---|---|---|---|
| Nome preenchido | S | N | S | S |
| E-mail em formato valido | S | S | N | S |
| Senha com tamanho minimo | S | S | S | N |
| Perfil selecionado | S | S | S | S |
| Resultado esperado | Conta criada | Nome obrigatorio | E-mail invalido | Senha invalida |

## Casos derivados da tabela

| Caso | Combinacao testada | Resultado esperado |
|---|---|---|
| CT01 | Nome, e-mail, senha e perfil validos | Conta criada |
| CT02 | Nome vazio com demais campos validos | Nome obrigatorio |
| CT03 | E-mail sem formato valido | E-mail invalido |
| CT04 | Senha curta | Senha invalida |

## Passos do teste

1. Preparar o estado inicial indicado no caso derivado.
2. Aplicar a combinacao de condicoes da coluna correspondente.
3. Executar a acao principal do endpoint ou da tela.
4. Conferir status, mensagem ou elemento visivel esperado.

## Evidencia esperada

A evidencia deve aparecer no relatorio Postman ou Robot relacionado, contendo o caso executado, o resultado esperado, o resultado obtido e o status aprovado/reprovado.
