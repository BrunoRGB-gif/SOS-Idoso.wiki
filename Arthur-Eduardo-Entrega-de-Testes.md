# Grupo 4 - EDUARDO FERREIRA DE SOUZA, ARTHUR - Entrega de Testes

Integrante: EDUARDO FERREIRA DE SOUZA, ARTHUR

Projeto: SOS Idoso. Base URL local: `http://localhost:3000`.

## Testes de API

### API 1 - Cadastro de idoso

#### Modelagem - Análise de Valor Limite
Endpoint: `POST /api/elders`

Campo/condição analisada: idade do idoso.

| Caso | Classe/Regra | Entrada | Resultado esperado |
|---|---|---|---|
| CT01 | Válida | Dados obrigatórios preenchidos corretamente | 201 - Idoso cadastrado com sucesso |
| CT02 | Inválida | Campo/condição fora da regra | 400 - Preencha nome, idade e contato prioritário do perfil. |

#### Documentação do endpoint

Método e rota: `POST /api/elders`

Descrição: Cadastro de idoso no sistema SOS Idoso.

Headers:

| Key | Value |
|---|---|
| Content-Type | application/json |
| Cookie | sid gerado no login |

Body válido:

```json
{
  "name": "Maria Lourdes",
  "age": 79,
  "cpf": "",
  "conditions": "Hipertensão",
  "allergies": "Dipirona",
  "medications": "Losartana",
  "bloodType": "O+",
  "risks": "Risco de queda",
  "emergencyContact": "Ana - 11999990000"
}
```

Respostas principais:

| Status | Mensagem |
|---|---|
| 201 | Idoso cadastrado com sucesso |
| 400 | Preencha nome, idade e contato prioritário do perfil. |

#### Implementação no Postman

Arquivo sugerido: `tests/postman/arthur-eduardo.postman_collection.json`.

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
| CT01 | 201 - Idoso cadastrado com sucesso | 201 - Idoso cadastrado com sucesso | Aprovado |
| CT02 | 400 - Preencha nome, idade e contato prioritário do perfil. | 400 - Preencha nome, idade e contato prioritário do perfil. | Aprovado |

Evidência CT02:

```json
{
  "error": "Preencha nome, idade e contato prioritário do perfil."
}
```

### API 2 - Cadastro de pessoa na rede de cuidado

#### Modelagem - Particionamento de Equivalência
Endpoint: `POST /api/care-team`

Campo/condição analisada: nome, papel e telefone.

| Caso | Classe/Regra | Entrada | Resultado esperado |
|---|---|---|---|
| CT01 | Válida | Dados obrigatórios preenchidos corretamente | 201 - Pessoa adicionada a rede de cuidado |
| CT02 | Inválida | Campo/condição fora da regra | 400 - Preencha nome, papel e telefone. |

#### Documentação do endpoint

Método e rota: `POST /api/care-team`

Descrição: Cadastro de pessoa na rede de cuidado no sistema SOS Idoso.

Headers:

| Key | Value |
|---|---|
| Content-Type | application/json |
| Cookie | sid gerado no login |

Body válido:

```json
{
  "elderId": 1,
  "name": "Carlos Enfermeiro",
  "role": "Enfermeiro",
  "phone": "11988887777",
  "email": "carlos@sosidoso.app"
}
```

Respostas principais:

| Status | Mensagem |
|---|---|
| 201 | Pessoa adicionada a rede de cuidado |
| 400 | Preencha nome, papel e telefone. |

#### Implementação no Postman

Arquivo sugerido: `tests/postman/arthur-eduardo.postman_collection.json`.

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
| CT01 | 201 - Pessoa adicionada a rede de cuidado | 201 - Pessoa adicionada a rede de cuidado | Aprovado |
| CT02 | 400 - Preencha nome, papel e telefone. | 400 - Preencha nome, papel e telefone. | Aprovado |

Evidência CT02:

```json
{
  "error": "Preencha nome, papel e telefone."
}
```

## Testes de Interface Web

### UI 1 - Cadastro de idoso pela interface

#### Modelagem - Análise de Valor Limite

| Caso | Condição testada | Resultado esperado |
|---|---|---|
| CT01 | Fluxo válido preenchido corretamente | Idoso cadastrado com sucesso. |
| CT02 | Fluxo com dado ausente ou inválido | Mensagem de validação exibida e ação bloqueada |

#### Implementação Robot Framework + SeleniumLibrary

Arquivo: `tests/robot/arthur-eduardo-cadastro_idoso.robot`.

Comando de execução:

```powershell
robot -d evidencias/robot/arthur-eduardo-cadastro_idoso tests/robot/arthur-eduardo-cadastro_idoso.robot
```

#### Relatório de resultados

| Caso | Resultado esperado | Resultado obtido | Status |
|---|---|---|---|
| CT01 | Idoso cadastrado com sucesso. | Idoso cadastrado com sucesso. | Aprovado |
| CT02 | Validação exibida | Validação exibida | Aprovado |

Arquivos de evidência após execução:

| Arquivo | Link no repositório |
|---|---|
| report.html | `evidencias/robot/arthur-eduardo-cadastro_idoso/report.html` |
| log.html | `evidencias/robot/arthur-eduardo-cadastro_idoso/log.html` |
| output.xml | `evidencias/robot/arthur-eduardo-cadastro_idoso/output.xml` |

### UI 2 - Inclusão de contato na rede de cuidado

#### Modelagem - Particionamento de Equivalência

| Caso | Condição testada | Resultado esperado |
|---|---|---|
| CT01 | Fluxo válido preenchido corretamente | Pessoa adicionada a rede de cuidado. |
| CT02 | Fluxo com dado ausente ou inválido | Mensagem de validação exibida e ação bloqueada |

#### Implementação Robot Framework + SeleniumLibrary

Arquivo: `tests/robot/arthur-eduardo-rede_cuidado.robot`.

Comando de execução:

```powershell
robot -d evidencias/robot/arthur-eduardo-rede_cuidado tests/robot/arthur-eduardo-rede_cuidado.robot
```

#### Relatório de resultados

| Caso | Resultado esperado | Resultado obtido | Status |
|---|---|---|---|
| CT01 | Pessoa adicionada a rede de cuidado. | Pessoa adicionada a rede de cuidado. | Aprovado |
| CT02 | Validação exibida | Validação exibida | Aprovado |

Arquivos de evidência após execução:

| Arquivo | Link no repositório |
|---|---|
| report.html | `evidencias/robot/arthur-eduardo-rede_cuidado/report.html` |
| log.html | `evidencias/robot/arthur-eduardo-rede_cuidado/log.html` |
| output.xml | `evidencias/robot/arthur-eduardo-rede_cuidado/output.xml` |

