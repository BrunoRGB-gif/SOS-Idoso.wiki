# CT-VB-34 - Análise de Valor de Borda - Histórico, status e sessão

| Campo | Conteúdo |
|---|---|
| Identificador | CT-VB-34 |
| Integrante | HELER DE OLIVEIRA RORIZ, EDUARDO |
| Tipo | Controle de Falha |
| Técnica | Análise de Valor de Borda |
| Requisito relacionado | R2 - Permitir login e logout com sessão segura. |
| Modo de falha relacionado | F4 - Sessão expirada continua aceita |
| Pré-condições | Sistema SOS Idoso disponível em localhost e dados mínimos cadastrados quando houver autenticação. |
| Dados de entrada | Dados válidos e inválidos definidos conforme a técnica selecionada. |
| Resultado esperado | O sistema deve aceitar entradas válidas, bloquear entradas inválidas e exibir mensagem compatível com a regra de negócio. |

## Modelagem

### Técnica aplicada

Análise de Valor de Borda.

### Cenários derivados

| Cenário | Entrada / condição | Resultado esperado |
|---|---|---|
| 1 | Entrada válida para Histórico, status e sessão. | Fluxo concluído com sucesso. |
| 2 | Entrada inválida ou condição de risco relacionada a F4. | Sistema bloqueia, orienta ou registra a falha conforme o comportamento esperado. |

## Passos do teste

1. Acessar o sistema SOS Idoso.
2. Navegar até a funcionalidade relacionada a Histórico, status e sessão.
3. Informar os dados definidos no cenário.
4. Executar a ação principal da tela ou endpoint.
5. Conferir mensagem, status ou evidência apresentada.

## Evidência esperada

O teste deve ser rastreado na matriz da página Monitoramento: Rastreabilidade e relacionado aos relatórios da suíte Robot ou à collection Postman correspondente.
