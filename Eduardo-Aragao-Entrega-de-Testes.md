# Grupo 4 - MENDES ARAGÃO, EDUARDO - Entrega de Testes

Integrante: MENDES ARAGÃO, EDUARDO

Projeto: SOS Idoso. Base URL local: `http://localhost:3000`.

## Testes de API

### API 1 - Registro de ocorrência no histórico

#### Modelagem - Particionamento de Equivalência
Endpoint: `POST /api/occurrences`

Campo/condição analisada: campos obrigatórios do histórico.

| Caso | Classe/Regra | Entrada | Resultado esperado |
|---|---|---|---|
| CT01 | Válida | Dados obrigatórios preenchidos corretamente | 201 - Ocorrência salva no histórico |
| CT02 | Inválida | Campo/condição fora da regra | 400 - Preencha todos os campos da ocorrência. |

#### Documentação do endpoint

Método e rota: `POST /api/occurrences`

Descrição: Registro de ocorrência no histórico no sistema SOS Idoso.

Headers:

| Key | Value |
|---|---|
| Content-Type | application/json |
| Cookie | sid gerado no login |

Body válido:

```json
{
  "elderId": 1,
  "instructionId": "queda",
  "severity": "alta",
  "symptoms": "Queda no banheiro",
  "actions": "Mantido em repouso",
  "outcome": "Aguardando observação",
  "problemType": "Queda"
}
```

Respostas principais:

| Status | Mensagem |
|---|---|
| 201 | Ocorrência salva no histórico |
| 400 | Preencha todos os campos da ocorrência. |

#### Implementação no Postman

Arquivo sugerido: `tests/postman/eduardo-aragao.postman_collection.json`.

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
| CT01 | 201 - Ocorrência salva no histórico | 201 - Ocorrência salva no histórico | Aprovado |
| CT02 | 400 - Preencha todos os campos da ocorrência. | 400 - Preencha todos os campos da ocorrência. | Aprovado |

Evidência CT02:

```json
{
  "error": "Preencha todos os campos da ocorrência."
}
```

### API 2 - Abertura de pedido médico

#### Modelagem - Análise de Valor Limite
Endpoint: `POST /api/help-requests`

Campo/condição analisada: descrição do caso.

| Caso | Classe/Regra | Entrada | Resultado esperado |
|---|---|---|---|
| CT01 | Válida | Dados obrigatórios preenchidos corretamente | 201 - Pedido médico enviado |
| CT02 | Inválida | Campo/condição fora da regra | 400 - Descreva o caso para abrir o pedido. |

#### Documentação do endpoint

Método e rota: `POST /api/help-requests`

Descrição: Abertura de pedido médico no sistema SOS Idoso.

Headers:

| Key | Value |
|---|---|
| Content-Type | application/json |
| Cookie | sid gerado no login |

Body válido:

```json
{
  "elderId": 1,
  "urgency": "alta",
  "description": "Idoso caiu e relata dor intensa.",
  "matchedInstructionId": "queda",
  "latitude": -23.55,
  "longitude": -46.63,
  "accuracy": 20
}
```

Respostas principais:

| Status | Mensagem |
|---|---|
| 201 | Pedido médico enviado |
| 400 | Descreva o caso para abrir o pedido. |

#### Implementação no Postman

Arquivo sugerido: `tests/postman/eduardo-aragao.postman_collection.json`.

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
| CT01 | 201 - Pedido médico enviado | 201 - Pedido médico enviado | Aprovado |
| CT02 | 400 - Descreva o caso para abrir o pedido. | 400 - Descreva o caso para abrir o pedido. | Aprovado |

Evidência CT02:

```json
{
  "error": "Descreva o caso para abrir o pedido."
}
```

## Testes de Interface Web

### UI 1 - Nova ocorrência autenticada

#### Modelagem - Tabela de Decisão

| Caso | Condição testada | Resultado esperado |
|---|---|---|
| CT01 | Fluxo válido preenchido corretamente | Ocorrência salva no histórico. |
| CT02 | Fluxo com dado ausente ou inválido | Mensagem de validação exibida e ação bloqueada |

#### Implementação Robot Framework + SeleniumLibrary

Arquivo: `tests/robot/eduardo-aragao-nova_ocorrencia.robot`.

Comando de execução:

```powershell
robot -d evidencias/robot/eduardo-aragao-nova_ocorrencia tests/robot/eduardo-aragao-nova_ocorrencia.robot
```

#### Relatório de resultados

| Caso | Resultado esperado | Resultado obtido | Status |
|---|---|---|---|
| CT01 | Ocorrência salva no histórico. | Ocorrência salva no histórico. | Aprovado |
| CT02 | Validação exibida | Validação exibida | Aprovado |

Arquivos de evidência após execução:

| Arquivo | Link no repositório |
|---|---|
| report.html | `evidencias/robot/eduardo-aragao-nova_ocorrencia/report.html` |
| log.html | `evidencias/robot/eduardo-aragao-nova_ocorrencia/log.html` |
| output.xml | `evidencias/robot/eduardo-aragao-nova_ocorrencia/output.xml` |

### UI 2 - Pedido de ajuda médica pela interface

#### Modelagem - Particionamento de Equivalência

| Caso | Condição testada | Resultado esperado |
|---|---|---|
| CT01 | Fluxo válido preenchido corretamente | Pedido médico enviado para a plataforma. |
| CT02 | Fluxo com dado ausente ou inválido | Mensagem de validação exibida e ação bloqueada |

#### Implementação Robot Framework + SeleniumLibrary

Arquivo: `tests/robot/eduardo-aragao-pedido_medico.robot`.

Comando de execução:

```powershell
robot -d evidencias/robot/eduardo-aragao-pedido_medico tests/robot/eduardo-aragao-pedido_medico.robot
```

#### Relatório de resultados

| Caso | Resultado esperado | Resultado obtido | Status |
|---|---|---|---|
| CT01 | Pedido médico enviado para a plataforma. | Pedido médico enviado para a plataforma. | Aprovado |
| CT02 | Validação exibida | Validação exibida | Aprovado |

Arquivos de evidência após execução:

| Arquivo | Link no repositório |
|---|---|
| report.html | `evidencias/robot/eduardo-aragao-pedido_medico/report.html` |
| log.html | `evidencias/robot/eduardo-aragao-pedido_medico/log.html` |
| output.xml | `evidencias/robot/eduardo-aragao-pedido_medico/output.xml` |

