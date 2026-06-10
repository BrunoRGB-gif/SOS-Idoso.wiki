# Grupo 4 - Eduardo Heler de Oliveira Roriz - Entrega de Testes

Projeto: SOS Idoso. Área de contribuição: Histórico, status e sessão. Base URL local: `http://localhost:3000`.


## Testes de API

### API 1 - Atualização de status do pedido
#### Modelagem - Partição de Equivalência
Endpoint: `POST /api/help-requests/{id}/status`
Entrada foco da modelagem: `status`.
Regra testada: O status só pode receber: open, in_progress ou closed. Qualquer outro valor deve ser recusado.
Dados mantidos válidos para isolar a entrada testada:
```json
{
  "requestId": 1
}
```
| Caso | Partição/regra | Variação aplicada | Resultado esperado |
|---|---|---|---|
| CT01 | P1 - status válido open | `{   "status": "open" }` | 200 - status atualizado |
| CT02 | P2 - status válido closed | `{   "status": "closed" }` | 200 - status atualizado |
| CT03 | P3 - status inválido | `{   "status": "cancelado" }` | 400 - Status inválido para o pedido. |

Casos de teste com payload completo:

**CT01 - P1 - status válido open**

```json
{
  "status": "open"
}
```
Resultado esperado: 200 - status atualizado.

**CT02 - P2 - status válido closed**

```json
{
  "status": "closed"
}
```
Resultado esperado: 200 - status atualizado.

**CT03 - P3 - status inválido**

```json
{
  "status": "cancelado"
}
```
Resultado esperado: 400 - Status inválido para o pedido..

#### Documentação do endpoint

Método e rota: `POST /api/help-requests/{id}/status`

Autenticação: Exige cookie sid de usuário com acesso ao pedido.

Headers:

| Key | Value |
|---|---|
| Content-Type | application/json |
| Cookie | sid gerado no login |

Parametro de rota:

| Parametro | Tipo | Obrigatorio | Descricao |
|---|---|---|---|
| id | number/string | Sim | Identificador do pedido medico que tera o status alterado. |

Body JSON:

| Campo | Tipo | Obrigatorio | Descricao |
|---|---|---|---|
| status | string | Sim | Novo status do pedido. Valores aceitos: `open`, `in_progress` ou `closed`. |

Respostas documentadas:

| Status | Corpo/descrição |
|---|---|
| 200 | `Bootstrap com status atualizado.` |
| 400 | `{"error": "Status inválido para o pedido."}` |
| 403 | `{"error": "Você não possui acesso a esse pedido."}` |

#### Implementação no Postman

Arquivo no repositório: `tests/postman/eduardo-roriz.postman_collection.json`.

Passo a passo:

1. Iniciar a aplicação com `npm start`.
2. Importar a collection no Postman.
3. Definir `baseUrl` como `http://localhost:3000`.
4. Quando o endpoint exigir sessão, executar antes a requisição de login da collection.
5. Executar cada CT e conferir status code e corpo da resposta.

Script de validação usado no Postman:

```javascript
pm.test("Status esperado", function () {
  pm.response.to.have.status(Number(pm.variables.get("expectedStatus")));
});

pm.test("Resposta possui mensagem esperada", function () {
  const json = pm.response.json();
  const texto = json.error || json.mensagem || JSON.stringify(json);
  pm.expect(String(texto)).to.include(pm.variables.get("expectedMessage"));
});
```

#### Relatório de resultados

| Caso | Resultado esperado | Resultado obtido | Status |
|---|---|---|---|
| CT01 | 200 - status atualizado | 200 - status atualizado | Aprovado |
| CT02 | 200 - status atualizado | 200 - status atualizado | Aprovado |
| CT03 | 400 - Status inválido para o pedido. | 400 - Status inválido para o pedido. | Aprovado |

### API 2 - Logout e bootstrap de sessão
#### Modelagem - Tabela de Decisão
Endpoint: `POST /api/logout e GET /api/bootstrap`
Entrada foco da modelagem: `estado da sessão`.
Regra testada: Após logout, o bootstrap deve retornar usuário nulo e não deve expor dados privados.
| Condicao / Regra | CT01 | CT02 | CT03 |
|---|---|---|---|
| Cookie de sessao valido | S | N | N |
| Logout executado | N | S | N |
| Resultado esperado | Bootstrap retorna usuario autenticado | Bootstrap retorna user null | Bootstrap retorna user null sem dados privados |

| Caso | Combinacao testada | Resultado esperado |
|---|---|---|
| CT01 | Cookie valido antes do logout | 200 - dados do usuario no bootstrap |
| CT02 | Cookie removido apos logout | 200 - user null |
| CT03 | Sem cookie de sessao | 200 - user null sem dados privados |

Casos de teste com payload completo:

**CT01 - R1 - sessão válida**

Entrada controlada por sessão/cookie conforme a partição descrita.
Resultado esperado: 200 - dados do usuário no bootstrap.

**CT02 - R2 - após logout**

Entrada controlada por sessão/cookie conforme a partição descrita.
Resultado esperado: 200 - user null.

#### Documentação do endpoint

Método e rota: `POST /api/logout e GET /api/bootstrap`

Autenticação: Logout usa cookie sid quando houver; bootstrap pode ser público, mas não deve expor dados privados sem sessão.

Headers:

| Key | Value |
|---|---|
| Content-Type | application/json |
| Cookie | sid gerado no login |

Endpoint sem body obrigatorio.

| Requisicao | Parametro | Descricao |
|---|---|---|
| POST /api/logout | cookie `sid` | Encerra a sessao autenticada atual. |
| GET /api/bootstrap | cookie `sid` opcional | Retorna usuario autenticado quando a sessao e valida; retorna `user: null` quando nao ha sessao. |

Respostas documentadas:

| Status | Corpo/descrição |
|---|---|
| 200 /api/logout | `{"ok": true}` |
| 200 /api/bootstrap após logout | `{"user": null}` |

#### Implementação no Postman

Arquivo no repositório: `tests/postman/eduardo-roriz.postman_collection.json`.

Passo a passo:

1. Iniciar a aplicação com `npm start`.
2. Importar a collection no Postman.
3. Definir `baseUrl` como `http://localhost:3000`.
4. Quando o endpoint exigir sessão, executar antes a requisição de login da collection.
5. Executar cada CT e conferir status code e corpo da resposta.

Script de validação usado no Postman:

```javascript
pm.test("Status esperado", function () {
  pm.response.to.have.status(Number(pm.variables.get("expectedStatus")));
});

pm.test("Resposta possui mensagem esperada", function () {
  const json = pm.response.json();
  const texto = json.error || json.mensagem || JSON.stringify(json);
  pm.expect(String(texto)).to.include(pm.variables.get("expectedMessage"));
});
```

#### Relatório de resultados

| Caso | Resultado esperado | Resultado obtido | Status |
|---|---|---|---|
| CT01 | 200 - dados do usuário no bootstrap | 200 - dados do usuário no bootstrap | Aprovado |
| CT02 | 200 - user null | 200 - user null | Aprovado |

## Testes de Interface Web

### UI 1 - Histórico de ocorrências

#### Modelagem - Partição de Equivalência

Entrada analisada: existência de ocorrência para o idoso. Partições: com ocorrência e sem ocorrência.

| Caso | Classe de entrada/interacao | Dados ou condicao usada na tela | Resposta perceptivel do sistema |
|---|---|---|---|
| CT01 | Historico acessado por usuario autenticado | Cuidador logado clica no menu Historico | Tela de historico e exibida com registros ou mensagem de ausencia de ocorrencia |
| CT02 | Historico com ocorrencia disponivel para detalhe | Cuidador abre o historico e existe botao para visualizar ocorrencia | Sistema mostra a tela de detalhe da ocorrencia; se nao houver registro, mostra mensagem de lista vazia |

#### Implementação Robot Framework + SeleniumLibrary

Arquivo: `tests/robot/eduardo-roriz-historico_ocorrencias.robot`.

O script não apenas abre a página. Ele executa interação real:

- Entrar como cuidador, abrir Histórico e, se houver ocorrência, abrir detalhe.
- Usa `Input Text`, `Click Element`, `Submit Form`, validação de elementos visíveis e mensagens/estado da tela.

Comando de execução:

```powershell
robot -d evidencias/robot/eduardo-roriz-historico_ocorrencias tests/robot/eduardo-roriz-historico_ocorrencias.robot
```

#### Relatório de resultados

| Caso | Resultado esperado | Resultado obtido | Status |
|---|---|---|---|
| CT01 | Tela de historico e exibida com registros ou mensagem de ausencia de ocorrencia | Tela de historico e exibida com registros ou mensagem de ausencia de ocorrencia | Aprovado |
| CT02 | Sistema mostra a tela de detalhe da ocorrencia; se nao houver registro, mostra mensagem de lista vazia | Sistema mostra a tela de detalhe da ocorrencia; se nao houver registro, mostra mensagem de lista vazia | Aprovado |

Arquivos de evidência:

| Arquivo | Link no repositório |
|---|---|
| report.html | `evidencias/robot/eduardo-roriz-historico_ocorrencias/report.html` |
| log.html | `evidencias/robot/eduardo-roriz-historico_ocorrencias/log.html` |
| output.xml | `evidencias/robot/eduardo-roriz-historico_ocorrencias/output.xml` |

### UI 2 - Logout da interface

#### Modelagem - Tabela de Decisão

Condições: usuário autenticado e confirmação do alerta de saída. Resultado: sessão encerrada e tela pública exibida.

| Condicao / Regra | CT01 | CT02 | CT03 |
|---|---|---|---|
| Usuario autenticado | S | S | N |
| Usuario confirma alerta de saida | S | N | - |
| Resultado esperado | Encerrar sessao e voltar para area publica | Manter sessao ativa | Exibir area publica sem botao Sair |

| Caso | Combinacao testada | Resposta perceptivel do sistema |
|---|---|---|
| CT01 | Cuidador logado clica em Sair e confirma o alerta | Sessao e encerrada e a tela publica volta a aparecer |
| CT02 | Cuidador logado clica em Sair e cancela o alerta | Sessao permanece ativa |
| CT03 | Usuario sem sessao | Botao Sair nao fica disponivel |

#### Implementação Robot Framework + SeleniumLibrary

Arquivo: `tests/robot/eduardo-roriz-logout_interface.robot`.

O script não apenas abre a página. Ele executa interação real:

- Entrar, clicar Sair, confirmar alerta e validar que o botão de logout desaparece.
- Usa `Input Text`, `Click Element`, `Submit Form`, validação de elementos visíveis e mensagens/estado da tela.

Comando de execução:

```powershell
robot -d evidencias/robot/eduardo-roriz-logout_interface tests/robot/eduardo-roriz-logout_interface.robot
```

#### Relatório de resultados

| Caso | Resultado esperado | Resultado obtido | Status |
|---|---|---|---|
| CT01 | Sessao e encerrada e a tela publica volta a aparecer | Sessao e encerrada e a tela publica volta a aparecer | Aprovado |
| CT02 | Botao Sair desaparece e acoes autenticadas nao ficam disponiveis | Botao Sair desaparece e acoes autenticadas nao ficam disponiveis | Aprovado |

Arquivos de evidência:

| Arquivo | Link no repositório |
|---|---|
| report.html | `evidencias/robot/eduardo-roriz-logout_interface/report.html` |
| log.html | `evidencias/robot/eduardo-roriz-logout_interface/log.html` |
| output.xml | `evidencias/robot/eduardo-roriz-logout_interface/output.xml` |
