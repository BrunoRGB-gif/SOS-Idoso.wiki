# CT-TD-17 - Tabela de Decisao - Triagem publica

| Campo | Conteudo |
|---|---|
| Identificador | CT-TD-17 |
| Tipo | Aceite |
| Tecnica | Tabela de Decisao |
| Entrada foco | relato + tipo de problema + respostas da triagem |
| Regra avaliada | O resultado depende da combinacao entre as condicoes da tabela. |
| Responsavel | Bruno Ryan Gomes Barbosa |

## Modelagem

Nesta tecnica, cada coluna representa uma regra de decisao. S = condicao verdadeira, N = condicao falsa e - = condicao que nao interfere naquela regra.

| Condicao / Regra | CT01 | CT02 | CT03 | CT04 |
|---|---|---|---|---|
| Relato preenchido | S | S | S | N |
| Relato contem queda | S | N | N | - |
| Relato contem sinal critico | N | S | N | - |
| Perguntas respondidas | S | S | S | - |
| Resultado esperado | Orientacao para queda | Orientacao critica | Orientacao geral | Bloqueio por relato vazio |

## Casos derivados da tabela

| Caso | Combinacao testada | Resultado esperado |
|---|---|---|
| CT01 | Relato de queda e perguntas respondidas | Orientacao para queda |
| CT02 | Relato com falta de ar ou sinal critico | Orientacao critica |
| CT03 | Relato sem palavra especifica e perguntas respondidas | Orientacao geral |
| CT04 | Relato vazio | Bloqueio por relato vazio |

## Passos do teste

1. Preparar o estado inicial indicado no caso derivado.
2. Aplicar a combinacao de condicoes da coluna correspondente.
3. Executar a acao principal do endpoint ou da tela.
4. Conferir status, mensagem ou elemento visivel esperado.

## Evidencia esperada

A evidencia deve aparecer no relatorio Postman ou Robot relacionado, contendo o caso executado, o resultado esperado, o resultado obtido e o status aprovado/reprovado.
