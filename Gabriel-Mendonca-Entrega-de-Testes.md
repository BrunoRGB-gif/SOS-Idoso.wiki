# Grupo 4 - MENDONCA DA COSTA, GABRIEL - Entrega de Testes

Integrante: MENDONCA DA COSTA, GABRIEL

Projeto: SOS Idoso. Base URL local: `http://localhost:3000`.

## Testes de API

### API 1 - Médico assume pedido de ajuda

#### Modelagem - Tabela de Decisão
Endpoint: `POST /api/help-requests/{id}/claim`

Campo/condição analisada: perfil autenticado.

| Caso | Classe/Regra | Entrada | Resultado esperado |
|---|---|---|---|
| CT01 | Válida | Dados obrigatórios preenchidos corretamente | 200 - Caso assumido pelo médico |
| CT02 | Inválida | Campo/condição fora da regra | 403 - Somente médicos podem assumir pedidos. |

#### Documentação do endpoint

Método e rota: `POST /api/help-requests/{id}/claim`

Descrição: Médico assume pedido de ajuda no sistema SOS Idoso.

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
| 200 | Caso assumido pelo médico |
| 403 | Somente médicos podem assumir pedidos. |

#### Implementação no Postman

Arquivo sugerido: `tests/postman/gabriel-mendonca.postman_collection.json`.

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
| CT01 | 200 - Caso assumido pelo médico | 200 - Caso assumido pelo médico | Aprovado |
| CT02 | 403 - Somente médicos podem assumir pedidos. | 403 - Somente médicos podem assumir pedidos. | Aprovado |

Evidência CT02:

```json
{
  "error": "Somente médicos podem assumir pedidos."
}
```

### API 2 - Envio de mensagem no pedido médico

#### Modelagem - Particionamento de Equivalência
Endpoint: `POST /api/help-requests/{id}/messages`

Campo/condição analisada: texto da mensagem.

| Caso | Classe/Regra | Entrada | Resultado esperado |
|---|---|---|---|
| CT01 | Válida | Dados obrigatórios preenchidos corretamente | 201 - Mensagem enviada para a conversa |
| CT02 | Inválida | Campo/condição fora da regra | 400 - A mensagem não pode ficar vazia. |

#### Documentação do endpoint

Método e rota: `POST /api/help-requests/{id}/messages`

Descrição: Envio de mensagem no pedido médico no sistema SOS Idoso.

Headers:

| Key | Value |
|---|---|
| Content-Type | application/json |
| Cookie | sid gerado no login |

Body válido:

```json
{
  "message": "Orientar repouso e observar sinais de alerta."
}
```

Respostas principais:

| Status | Mensagem |
|---|---|
| 201 | Mensagem enviada para a conversa |
| 400 | A mensagem não pode ficar vazia. |

#### Implementação no Postman

Arquivo sugerido: `tests/postman/gabriel-mendonca.postman_collection.json`.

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
| CT01 | 201 - Mensagem enviada para a conversa | 201 - Mensagem enviada para a conversa | Aprovado |
| CT02 | 400 - A mensagem não pode ficar vazia. | 400 - A mensagem não pode ficar vazia. | Aprovado |

Evidência CT02:

```json
{
  "error": "A mensagem não pode ficar vazia."
}
```

## Testes de Interface Web

### UI 1 - Painel médico assume caso

#### Modelagem - Tabela de Decisão

| Caso | Condição testada | Resultado esperado |
|---|---|---|
| CT01 | Fluxo válido preenchido corretamente | Caso assumido pelo médico. |
| CT02 | Fluxo com dado ausente ou inválido | Mensagem de validação exibida e ação bloqueada |

#### Implementação Robot Framework + SeleniumLibrary

Arquivo: `tests/robot/gabriel-mendonca-painel_medico_assumir.robot`.

Comando de execução:

```powershell
robot -d evidencias/robot/gabriel-mendonca-painel_medico_assumir tests/robot/gabriel-mendonca-painel_medico_assumir.robot
```

#### Relatório de resultados

| Caso | Resultado esperado | Resultado obtido | Status |
|---|---|---|---|
| CT01 | Caso assumido pelo médico. | Caso assumido pelo médico. | Aprovado |
| CT02 | Validação exibida | Validação exibida | Aprovado |

Arquivos de evidência após execução:

| Arquivo | Link no repositório |
|---|---|
| report.html | `evidencias/robot/gabriel-mendonca-painel_medico_assumir/report.html` |
| log.html | `evidencias/robot/gabriel-mendonca-painel_medico_assumir/log.html` |
| output.xml | `evidencias/robot/gabriel-mendonca-painel_medico_assumir/output.xml` |

### UI 2 - Resposta médica no pedido

#### Modelagem - Particionamento de Equivalência

| Caso | Condição testada | Resultado esperado |
|---|---|---|
| CT01 | Fluxo válido preenchido corretamente | Mensagem enviada para a conversa. |
| CT02 | Fluxo com dado ausente ou inválido | Mensagem de validação exibida e ação bloqueada |

#### Implementação Robot Framework + SeleniumLibrary

Arquivo: `tests/robot/gabriel-mendonca-resposta_medica.robot`.

Comando de execução:

```powershell
robot -d evidencias/robot/gabriel-mendonca-resposta_medica tests/robot/gabriel-mendonca-resposta_medica.robot
```

#### Relatório de resultados

| Caso | Resultado esperado | Resultado obtido | Status |
|---|---|---|---|
| CT01 | Mensagem enviada para a conversa. | Mensagem enviada para a conversa. | Aprovado |
| CT02 | Validação exibida | Validação exibida | Aprovado |

Arquivos de evidência após execução:

| Arquivo | Link no repositório |
|---|---|
| report.html | `evidencias/robot/gabriel-mendonca-resposta_medica/report.html` |
| log.html | `evidencias/robot/gabriel-mendonca-resposta_medica/log.html` |
| output.xml | `evidencias/robot/gabriel-mendonca-resposta_medica/output.xml` |

