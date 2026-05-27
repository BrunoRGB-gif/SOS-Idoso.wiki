# CT-VB-28 - Análise de Valor de Borda - Painel médico e mensagens

| Campo | Conteúdo |
|---|---|
| Identificador | CT-VB-28 |
| Integrante | MENDONCA DA COSTA, GABRIEL |
| Tipo | Controle de Falha |
| Técnica | Análise de Valor de Borda |
| Requisito relacionado | R12 - Permitir consulta de histórico e dados de acompanhamento. |
| Modo de falha relacionado | F28 - Histórico mostra ocorrência de outro idoso |
| Pré-condições | Sistema SOS Idoso disponível em localhost e dados mínimos cadastrados quando houver autenticação. |
| Dados de entrada | Dados válidos e inválidos definidos conforme a técnica selecionada. |
| Resultado esperado | O sistema deve aceitar entradas válidas, bloquear entradas inválidas e exibir mensagem compatível com a regra de negócio. |

## Modelagem

### Técnica aplicada

Análise de Valor de Borda.

### Cenários derivados

| Cenário | Entrada / condição | Resultado esperado |
|---|---|---|
| 1 | Entrada válida para Painel médico e mensagens. | Fluxo concluído com sucesso. |
| 2 | Entrada inválida ou condição de risco relacionada a F28. | Sistema bloqueia, orienta ou registra a falha conforme o comportamento esperado. |

## Passos do teste

1. Acessar o sistema SOS Idoso.
2. Navegar até a funcionalidade relacionada a Painel médico e mensagens.
3. Informar os dados definidos no cenário.
4. Executar a ação principal da tela ou endpoint.
5. Conferir mensagem, status ou evidência apresentada.

## Evidência esperada

O teste deve ser rastreado na matriz da página Monitoramento: Rastreabilidade e relacionado aos relatórios da suíte Robot ou à collection Postman correspondente.
