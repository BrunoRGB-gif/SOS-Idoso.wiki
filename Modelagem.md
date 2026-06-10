# Modelagem

Esta página reúne os casos de teste modelados pelo Grupo 4. As técnicas foram aplicadas com entradas específicas, valores concretos e respostas esperadas para cada cenário.

## Como as técnicas foram aplicadas

| Técnica | Como foi aplicada corretamente |
|---|---|
| Partição de Equivalência (PE) | Foco em uma entrada ou poucas entradas dependentes. Ex.: status = open/in_progress/closed são válidos; status = cancelado é inválido. |
| Análise de Valor de Borda (BVA/VB) | Foco nos limites de uma entrada. Ex.: senha com 5 caracteres é inválida, 6 é válida; descrição com 0 caracteres é inválida, 1 é válida. |
| Tabela de Decisão (TD) | Foco em combinações de condições. Cada coluna representa uma regra de decisão e cada linha representa uma condição. Ex.: salvar ocorrência depende de idoso selecionado, triagem concluída e resposta de ajuda selecionada. |

## Modelo usado para Tabela de Decisão

| Condição / Regra | CT01 | CT02 | CT03 |
|---|---|---|---|
| Condição 1 satisfeita | S | S | N |
| Condição 2 satisfeita | S | N | S |
| Resultado esperado | Ação permitida | Ação bloqueada pela condição 2 | Ação bloqueada pela condição 1 |

Legenda:

- S: condição verdadeira.
- N: condição falsa.
- -: condição não interfere naquela regra.

## Páginas principais de modelagem

As modelagens detalhadas dos testes práticos estão nas páginas individuais de cada integrante:

| Integrante | Página |
|---|---|
| Bruno Ryan Gomes Barbosa | [Bruno Ryan Entrega de Testes](https://github.com/BrunoRGB-gif/SOS-Idoso/wiki/Bruno-Ryan-Entrega-de-Testes) |
| Diogo de Sousa Sanção | [Diogo Sancao Entrega de Testes](https://github.com/BrunoRGB-gif/SOS-Idoso/wiki/Diogo-Sancao-Entrega-de-Testes) |
| Arthur Eduardo Ferreira de Souza | [Arthur Eduardo Entrega de Testes](https://github.com/BrunoRGB-gif/SOS-Idoso/wiki/Arthur-Eduardo-Entrega-de-Testes) |
| Eduardo Mendes Aragão | [Eduardo Aragao Entrega de Testes](https://github.com/BrunoRGB-gif/SOS-Idoso/wiki/Eduardo-Aragao-Entrega-de-Testes) |
| Gabriel Mendonça da Costa | [Gabriel Mendonca Entrega de Testes](https://github.com/BrunoRGB-gif/SOS-Idoso/wiki/Gabriel-Mendonca-Entrega-de-Testes) |
| Eduardo Heler de Oliveira Roriz | [Eduardo Roriz Entrega de Testes](https://github.com/BrunoRGB-gif/SOS-Idoso/wiki/Eduardo-Roriz-Entrega-de-Testes) |

## Critério adotado nas modelagens

As modelagens informam a entrada ou condição analisada, a classe de valor usada no teste e a resposta esperada do sistema. Nos casos de tabela de decisão, a documentação apresenta primeiro a combinação das condições e depois os casos derivados da tabela.
