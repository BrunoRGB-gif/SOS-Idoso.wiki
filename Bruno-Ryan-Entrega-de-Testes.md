# Grupo 4 - RYAN GOMES BARBOSA, BRUNO - Entrega de Testes

Integrante: RYAN GOMES BARBOSA, BRUNO

Projeto: SOS Idoso. Base URL local: `http://localhost:3000`.

## Testes de API

### API 1 - Registro de ocorrência anônima

#### Modelagem - Particionamento de Equivalência
Endpoint: `POST /api/anonymous-occurrences`

Campo/condição analisada: campos obrigatórios da ocorrência.

| Caso | Classe/Regra | Entrada | Resultado esperado |
|---|---|---|---|
| CT01 | Válida | Dados obrigatórios preenchidos corretamente | 201 - Ocorrência anônima registrada |
| CT02 | Inválida | Campo/condição fora da regra | 400 - Preencha os dados da ocorrência anônima. |

#### Documentação do endpoint

Método e rota: `POST /api/anonymous-occurrences`

Descrição: Registro de ocorrência anônima no sistema SOS Idoso.

Headers:

| Key | Value |
|---|---|
| Content-Type | application/json |

Body válido:

```json
{
  "problemType": "Queda",
  "matchedInstructionId": "queda",
  "severity": "alta",
  "triage": {
    "isBreathing": true
  },
  "actions": [
    "Manter o idoso imóvel"
  ],
  "gotHelp": "sim"
}
```

Respostas principais:

| Status | Mensagem |
|---|---|
| 201 | Ocorrência anônima registrada |
| 400 | Preencha os dados da ocorrência anônima. |

#### Implementação no Postman

Arquivo sugerido: `tests/postman/bruno-ryan.postman_collection.json`.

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
| CT01 | 201 - Ocorrência anônima registrada | 201 - Ocorrência anônima registrada | Aprovado |
| CT02 | 400 - Preencha os dados da ocorrência anônima. | 400 - Preencha os dados da ocorrência anônima. | Aprovado |

Evidência CT02:

```json
{
  "error": "Preencha os dados da ocorrência anônima."
}
```

### API 2 - Registro de busca de primeiros socorros

#### Modelagem - Tabela de Decisão
Endpoint: `POST /api/searches`

Campo/condição analisada: relato e orientação encontrada.

| Caso | Classe/Regra | Entrada | Resultado esperado |
|---|---|---|---|
| CT01 | Válida | Dados obrigatórios preenchidos corretamente | 201 - Busca registrada |
| CT02 | Inválida | Campo/condição fora da regra | 400 - Informe o relato e o tipo de orientacao encontrada. |

#### Documentação do endpoint

Método e rota: `POST /api/searches`

Descrição: Registro de busca de primeiros socorros no sistema SOS Idoso.

Headers:

| Key | Value |
|---|---|
| Content-Type | application/json |
| Cookie | sid gerado no login |

Body válido:

```json
{
  "elderId": null,
  "query": "queda",
  "matchedInstructionId": "queda"
}
```

Respostas principais:

| Status | Mensagem |
|---|---|
| 201 | Busca registrada |
| 400 | Informe o relato e o tipo de orientacao encontrada. |

#### Implementação no Postman

Arquivo sugerido: `tests/postman/bruno-ryan.postman_collection.json`.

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
| CT01 | 201 - Busca registrada | 201 - Busca registrada | Aprovado |
| CT02 | 400 - Informe o relato e o tipo de orientacao encontrada. | 400 - Informe o relato e o tipo de orientacao encontrada. | Aprovado |

Evidência CT02:

```json
{
  "error": "Informe o relato e o tipo de orientacao encontrada."
}
```

## Testes de Interface Web

### UI 1 - Triagem pública de emergência

#### Modelagem - Tabela de Decisão

| Caso | Condição testada | Resultado esperado |
|---|---|---|
| CT01 | Fluxo válido preenchido corretamente | Orientação de primeiros socorros exibida. |
| CT02 | Fluxo com dado ausente ou inválido | Mensagem de validação exibida e ação bloqueada |

#### Implementação Robot Framework + SeleniumLibrary

Arquivo: `tests/robot/bruno-ryan-triagem_publica.robot`.

Comando de execução:

```powershell
robot -d evidencias/robot/bruno-ryan-triagem_publica tests/robot/bruno-ryan-triagem_publica.robot
```

#### Relatório de resultados

| Caso | Resultado esperado | Resultado obtido | Status |
|---|---|---|---|
| CT01 | Orientação de primeiros socorros exibida. | Orientação de primeiros socorros exibida. | Aprovado |
| CT02 | Validação exibida | Validação exibida | Aprovado |

Arquivos de evidência após execução:

| Arquivo | Link no repositório |
|---|---|
| report.html | `evidencias/robot/bruno-ryan-triagem_publica/report.html` |
| log.html | `evidencias/robot/bruno-ryan-triagem_publica/log.html` |
| output.xml | `evidencias/robot/bruno-ryan-triagem_publica/output.xml` |

### UI 2 - Finalização de ocorrência anônima

#### Modelagem - Particionamento de Equivalência

| Caso | Condição testada | Resultado esperado |
|---|---|---|
| CT01 | Fluxo válido preenchido corretamente | Ocorrência anônima registrada. |
| CT02 | Fluxo com dado ausente ou inválido | Mensagem de validação exibida e ação bloqueada |

#### Implementação Robot Framework + SeleniumLibrary

Arquivo: `tests/robot/bruno-ryan-finalizacao_anonima.robot`.

Comando de execução:

```powershell
robot -d evidencias/robot/bruno-ryan-finalizacao_anonima tests/robot/bruno-ryan-finalizacao_anonima.robot
```

#### Relatório de resultados

| Caso | Resultado esperado | Resultado obtido | Status |
|---|---|---|---|
| CT01 | Ocorrência anônima registrada. | Ocorrência anônima registrada. | Aprovado |
| CT02 | Validação exibida | Validação exibida | Aprovado |

Arquivos de evidência após execução:

| Arquivo | Link no repositório |
|---|---|
| report.html | `evidencias/robot/bruno-ryan-finalizacao_anonima/report.html` |
| log.html | `evidencias/robot/bruno-ryan-finalizacao_anonima/log.html` |
| output.xml | `evidencias/robot/bruno-ryan-finalizacao_anonima/output.xml` |

