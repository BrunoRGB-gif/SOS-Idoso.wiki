# CT-VB-10 - Análise de Valor de Borda - Cadastro de idoso e rede de cuidado

| Campo | Conteúdo |
|---|---|
| Identificador | CT-VB-10 |
| Integrante | EDUARDO FERREIRA DE SOUZA, ARTHUR |
| Tipo | Controle de Falha |
| Técnica | Análise de Valor de Borda |
| Requisito relacionado | R4 - Permitir cadastro de contatos da rede de cuidado. |
| Modo de falha relacionado | F10 - Rede de cuidado associa contato ao idoso errado |
| Pré-condições | Sistema SOS Idoso disponível em localhost e dados mínimos cadastrados quando houver autenticação. |
| Dados de entrada | Dados válidos e inválidos definidos conforme a técnica selecionada. |
| Resultado esperado | O sistema deve aceitar entradas válidas, bloquear entradas inválidas e exibir mensagem compatível com a regra de negócio. |

## Modelagem

### Técnica aplicada

Análise de Valor de Borda.

### Cenários derivados

| Cenário | Entrada / condição | Resultado esperado |
|---|---|---|
| 1 | Entrada válida para Cadastro de idoso e rede de cuidado. | Fluxo concluído com sucesso. |
| 2 | Entrada inválida ou condição de risco relacionada a F10. | Sistema bloqueia, orienta ou registra a falha conforme o comportamento esperado. |

## Passos do teste

1. Acessar o sistema SOS Idoso.
2. Navegar até a funcionalidade relacionada a Cadastro de idoso e rede de cuidado.
3. Informar os dados definidos no cenário.
4. Executar a ação principal da tela ou endpoint.
5. Conferir mensagem, status ou evidência apresentada.

## Evidência esperada

O teste deve ser rastreado na matriz da página Monitoramento: Rastreabilidade e relacionado aos relatórios da suíte Robot ou à collection Postman correspondente.
