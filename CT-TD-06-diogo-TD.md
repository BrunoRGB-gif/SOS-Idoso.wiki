# CT-TD-06 - Tabela de Decisão - Autenticação e cadastro de usuário

| Campo | Conteúdo |
|---|---|
| Identificador | CT-TD-06 |
| Integrante | DE SOUSA SANÇÃO, DIOGO |
| Tipo | Controle de Falha |
| Técnica | Tabela de Decisão |
| Requisito relacionado | R3 - Permitir cadastro e atualização de perfil de idoso. |
| Modo de falha relacionado | F6 - Cadastro de idoso aceita idade zero ou negativa |
| Pré-condições | Sistema SOS Idoso disponível em localhost e dados mínimos cadastrados quando houver autenticação. |
| Dados de entrada | Dados válidos e inválidos definidos conforme a técnica selecionada. |
| Resultado esperado | O sistema deve aceitar entradas válidas, bloquear entradas inválidas e exibir mensagem compatível com a regra de negócio. |

## Modelagem

### Técnica aplicada

Tabela de Decisão.

### Cenários derivados

| Cenário | Entrada / condição | Resultado esperado |
|---|---|---|
| 1 | Entrada válida para Autenticação e cadastro de usuário. | Fluxo concluído com sucesso. |
| 2 | Entrada inválida ou condição de risco relacionada a F6. | Sistema bloqueia, orienta ou registra a falha conforme o comportamento esperado. |

## Passos do teste

1. Acessar o sistema SOS Idoso.
2. Navegar até a funcionalidade relacionada a Autenticação e cadastro de usuário.
3. Informar os dados definidos no cenário.
4. Executar a ação principal da tela ou endpoint.
5. Conferir mensagem, status ou evidência apresentada.

## Evidência esperada

O teste deve ser rastreado na matriz da página Monitoramento: Rastreabilidade e relacionado aos relatórios da suíte Robot ou à collection Postman correspondente.
