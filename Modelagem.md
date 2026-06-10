# Modelagem

Esta página reúne os casos de teste modelados pelo Grupo 4. As técnicas foram aplicadas com entradas específicas, valores concretos e respostas esperadas para cada cenário.

## Como as técnicas foram aplicadas

| Técnica | Como foi aplicada corretamente |
|---|---|
| Partição de Equivalência (PE) | Foco em uma entrada ou poucas entradas dependentes. Ex.: status = open/in_progress/closed são válidos; status = cancelado é inválido. |
| Análise de Valor de Borda (BVA/VB) | Foco nos limites de uma entrada. Ex.: senha com 5 caracteres é inválida, 6 é válida; descrição com 0 caracteres é inválida, 1 é válida. |
| Tabela de Decisão (TD) | Foco em combinações de condições. Ex.: só salvar ocorrência quando há idoso, triagem concluída e resposta de ajuda selecionada. |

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

## Observação sobre a correção

Foram removidas descrições genéricas como "dados obrigatórios preenchidos corretamente" sem detalhamento. Quando um caso usa dados válidos, a página informa quais valores foram usados e qual entrada está sendo variada.
