# CT-TD-05 - Tabela de Decisao - Login

| Campo | Conteudo |
|---|---|
| Identificador | CT-TD-05 |
| Tipo | Aceite |
| Tecnica | Tabela de Decisao |
| Entrada foco | email preenchido + senha preenchida + credencial existente |
| Regra avaliada | O resultado depende da combinacao entre as condicoes da tabela. |
| Responsavel | Diogo de Sousa Sancao |

## Modelagem

Nesta tecnica, cada coluna representa uma regra de decisao. S = condicao verdadeira, N = condicao falsa e - = condicao que nao interfere naquela regra.

| Condicao / Regra | CT01 | CT02 | CT03 | CT04 |
|---|---|---|---|---|
| E-mail preenchido | S | S | N | S |
| Senha preenchida | S | S | S | N |
| Credencial cadastrada e correta | S | N | - | - |
| Resultado esperado | Login realizado | Credenciais invalidas | Bloqueio por e-mail obrigatorio | Bloqueio por senha obrigatoria |

## Casos derivados da tabela

| Caso | Combinacao testada | Resultado esperado |
|---|---|---|
| CT01 | E-mail cadastrado e senha correta | Login realizado |
| CT02 | E-mail cadastrado e senha incorreta | Credenciais invalidas |
| CT03 | E-mail vazio e senha preenchida | Bloqueio por e-mail obrigatorio |
| CT04 | E-mail preenchido e senha vazia | Bloqueio por senha obrigatoria |

## Passos do teste

1. Preparar o estado inicial indicado no caso derivado.
2. Aplicar a combinacao de condicoes da coluna correspondente.
3. Executar a acao principal do endpoint ou da tela.
4. Conferir status, mensagem ou elemento visivel esperado.

## Evidencia esperada

A evidencia deve aparecer no relatorio Postman ou Robot relacionado, contendo o caso executado, o resultado esperado, o resultado obtido e o status aprovado/reprovado.
