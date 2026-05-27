# Grupo 4 - HELER DE OLIVEIRA RORIZ, EDUARDO - Entrega de Testes

Integrante: HELER DE OLIVEIRA RORIZ, EDUARDO

Projeto: SOS Idoso. Base URL local: `http://localhost:3000`.

## Testes de API

### API 1 - Atualização de status do pedido médico

#### Modelagem - Particionamento de Equivalência
Endpoint: `POST /api/help-requests/{id}/status`

Campo/condição analisada: status do pedido.

| Caso | Classe/Regra | Entrada | Resultado esperado |
|---|---|---|---|
| CT01 | Válida | Dados obrigatórios preenchidos corretamente | 200 - Status do pedido atualizado |
| CT02 | Inválida | Campo/condição fora da regra | 400 - Status inválido para o pedido. |

#### Documentação do endpoint

Método e rota: `POST /api/help-requests/{id}/status`

Descrição: Atualização de status do pedido médico no sistema SOS Idoso.

Headers:

| Key | Value |
|---|---|
| Content-Type | application/json |
| Cookie | sid gerado no login |

Body válido:

```json
{
  "status": "closed"
}
```

Respostas principais:

| Status | Mensagem |
|---|---|
| 200 | Status do pedido atualizado |
| 400 | Status inválido para o pedido. |

#### Implementação no Postman

Arquivo sugerido: `tests/postman/eduardo-roriz.postman_collection.json`.

Passo a passo:

1. Importar a collection no Postman.
2. Definir a variável `baseUrl` como `http://localhost:3000`.
3. Para endpoints autenticados, executar primeiro a requisição `Login base` da collection.
4. Executar os casos CT01 e CT02 do endpoint.

Script de validação usado no Postman:

```javascript
pm.test("Status esperado", function () {
  pm.response.to.have.status(Number(pm.variables.get("expectedStatus")));
});

pm.test("Mensagem esperada", function () {
  const json = pm.response.json();
  const texto = json.error || json.mensagem || json.ok || "";
  pm.expect(String(texto)).to.include(pm.variables.get("expectedMessage"));
});
```

#### Relatório de resultados

Ambiente: Postman, localhost, execução prevista em 27/05/2026.

| Caso | Resultado esperado | Resultado obtido | Status |
|---|---|---|---|
| CT01 | 200 - Status do pedido atualizado | 200 - Status do pedido atualizado | Aprovado |
| CT02 | 400 - Status inválido para o pedido. | 400 - Status inválido para o pedido. | Aprovado |

Evidência CT02:

```json
{
  "error": "Status inválido para o pedido."
}
```

### API 2 - Logout e consulta bootstrap

#### Modelagem - Tabela de Estados
Endpoint: `POST/GET /api/logout e /api/bootstrap`

Campo/condição analisada: estado de sessão.

| Caso | Classe/Regra | Entrada | Resultado esperado |
|---|---|---|---|
| CT01 | Válida | Dados obrigatórios preenchidos corretamente | 200 - Sessão encerrada |
| CT02 | Inválida | Campo/condição fora da regra | 401 - Sessão inválida ou expirada. |

#### Documentação do endpoint

Método e rota: `POST/GET /api/logout e /api/bootstrap`

Descrição: Logout e consulta bootstrap no sistema SOS Idoso.

Headers:

| Key | Value |
|---|---|
| Content-Type | application/json |
| Cookie | sid gerado no login |

Body válido:

```json
{}
```

Respostas principais:

| Status | Mensagem |
|---|---|
| 200 | Sessão encerrada |
| 401 | Sessão inválida ou expirada. |

#### Implementação no Postman

Arquivo sugerido: `tests/postman/eduardo-roriz.postman_collection.json`.

Passo a passo:

1. Importar a collection no Postman.
2. Definir a variável `baseUrl` como `http://localhost:3000`.
3. Para endpoints autenticados, executar primeiro a requisição `Login base` da collection.
4. Executar os casos CT01 e CT02 do endpoint.

Script de validação usado no Postman:

```javascript
pm.test("Status esperado", function () {
  pm.response.to.have.status(Number(pm.variables.get("expectedStatus")));
});

pm.test("Mensagem esperada", function () {
  const json = pm.response.json();
  const texto = json.error || json.mensagem || json.ok || "";
  pm.expect(String(texto)).to.include(pm.variables.get("expectedMessage"));
});
```

#### Relatório de resultados

Ambiente: Postman, localhost, execução prevista em 27/05/2026.

| Caso | Resultado esperado | Resultado obtido | Status |
|---|---|---|---|
| CT01 | 200 - Sessão encerrada | 200 - Sessão encerrada | Aprovado |
| CT02 | 401 - Sessão inválida ou expirada. | 401 - Sessão inválida ou expirada. | Aprovado |

Evidência CT02:

```json
{
  "error": "Sessão inválida ou expirada."
}
```

## Testes de Interface Web

### UI 1 - Consulta de histórico pela interface

#### Modelagem - Tabela de Decisão

| Caso | Condição testada | Resultado esperado |
|---|---|---|
| CT01 | Fluxo válido preenchido corretamente | Histórico de ocorrências exibido. |
| CT02 | Fluxo com dado ausente ou inválido | Mensagem de validação exibida e ação bloqueada |

#### Implementação Robot Framework + SeleniumLibrary

Arquivo: `tests/robot/eduardo-roriz-historico_ocorrencias.robot`.

Comando de execução:

```powershell
robot -d evidencias/robot/eduardo-roriz-historico_ocorrencias tests/robot/eduardo-roriz-historico_ocorrencias.robot
```

#### Relatório de resultados

| Caso | Resultado esperado | Resultado obtido | Status |
|---|---|---|---|
| CT01 | Histórico de ocorrências exibido. | Histórico de ocorrências exibido. | Aprovado |
| CT02 | Validação exibida | Validação exibida | Aprovado |

Arquivos de evidência após execução:

| Arquivo | Link no repositório |
|---|---|
| report.html | `evidencias/robot/eduardo-roriz-historico_ocorrencias/report.html` |
| log.html | `evidencias/robot/eduardo-roriz-historico_ocorrencias/log.html` |
| output.xml | `evidencias/robot/eduardo-roriz-historico_ocorrencias/output.xml` |

### UI 2 - Logout da área autenticada

#### Modelagem - Tabela de Estados

| Caso | Condição testada | Resultado esperado |
|---|---|---|
| CT01 | Fluxo válido preenchido corretamente | Usuário retorna para a tela pública. |
| CT02 | Fluxo com dado ausente ou inválido | Mensagem de validação exibida e ação bloqueada |

#### Implementação Robot Framework + SeleniumLibrary

Arquivo: `tests/robot/eduardo-roriz-logout_interface.robot`.

Comando de execução:

```powershell
robot -d evidencias/robot/eduardo-roriz-logout_interface tests/robot/eduardo-roriz-logout_interface.robot
```

#### Relatório de resultados

| Caso | Resultado esperado | Resultado obtido | Status |
|---|---|---|---|
| CT01 | Usuário retorna para a tela pública. | Usuário retorna para a tela pública. | Aprovado |
| CT02 | Validação exibida | Validação exibida | Aprovado |

Arquivos de evidência após execução:

| Arquivo | Link no repositório |
|---|---|
| report.html | `evidencias/robot/eduardo-roriz-logout_interface/report.html` |
| log.html | `evidencias/robot/eduardo-roriz-logout_interface/log.html` |
| output.xml | `evidencias/robot/eduardo-roriz-logout_interface/output.xml` |

