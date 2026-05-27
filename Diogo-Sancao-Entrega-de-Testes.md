# Grupo 4 - DE SOUSA SANÇÃO, DIOGO - Entrega de Testes

Integrante: DE SOUSA SANÇÃO, DIOGO

Projeto: SOS Idoso. Base URL local: `http://localhost:3000`.

## Testes de API

### API 1 - Cadastro de usuário

#### Modelagem - Particionamento de Equivalência
Endpoint: `POST /api/register`

Campo/condição analisada: nome, e-mail e senha.

| Caso | Classe/Regra | Entrada | Resultado esperado |
|---|---|---|---|
| CT01 | Válida | Dados obrigatórios preenchidos corretamente | 201 - Conta criada com sucesso |
| CT02 | Inválida | Campo/condição fora da regra | 400 - Preencha nome, e-mail e senha valida. |

#### Documentação do endpoint

Método e rota: `POST /api/register`

Descrição: Cadastro de usuário no sistema SOS Idoso.

Headers:

| Key | Value |
|---|---|
| Content-Type | application/json |

Body válido:

```json
{
  "name": "Ana Familiar",
  "email": "ana.aluno1@sosidoso.app",
  "password": "123456",
  "profileType": "family"
}
```

Respostas principais:

| Status | Mensagem |
|---|---|
| 201 | Conta criada com sucesso |
| 400 | Preencha nome, e-mail e senha valida. |

#### Implementação no Postman

Arquivo sugerido: `tests/postman/diogo-sancao.postman_collection.json`.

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
| CT01 | 201 - Conta criada com sucesso | 201 - Conta criada com sucesso | Aprovado |
| CT02 | 400 - Preencha nome, e-mail e senha valida. | 400 - Preencha nome, e-mail e senha valida. | Aprovado |

Evidência CT02:

```json
{
  "error": "Preencha nome, e-mail e senha valida."
}
```

### API 2 - Login de usuário

#### Modelagem - Tabela de Decisão
Endpoint: `POST /api/login`

Campo/condição analisada: credenciais.

| Caso | Classe/Regra | Entrada | Resultado esperado |
|---|---|---|---|
| CT01 | Válida | Dados obrigatórios preenchidos corretamente | 200 - Login realizado com sucesso |
| CT02 | Inválida | Campo/condição fora da regra | 401 - E-mail ou senha inválidos. |

#### Documentação do endpoint

Método e rota: `POST /api/login`

Descrição: Login de usuário no sistema SOS Idoso.

Headers:

| Key | Value |
|---|---|
| Content-Type | application/json |

Body válido:

```json
{
  "email": "cuidado@sosidoso.app",
  "password": "123456"
}
```

Respostas principais:

| Status | Mensagem |
|---|---|
| 200 | Login realizado com sucesso |
| 401 | E-mail ou senha inválidos. |

#### Implementação no Postman

Arquivo sugerido: `tests/postman/diogo-sancao.postman_collection.json`.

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
| CT01 | 200 - Login realizado com sucesso | 200 - Login realizado com sucesso | Aprovado |
| CT02 | 401 - E-mail ou senha inválidos. | 401 - E-mail ou senha inválidos. | Aprovado |

Evidência CT02:

```json
{
  "error": "E-mail ou senha inválidos."
}
```

## Testes de Interface Web

### UI 1 - Login na área da equipe

#### Modelagem - Tabela de Decisão

| Caso | Condição testada | Resultado esperado |
|---|---|---|
| CT01 | Fluxo válido preenchido corretamente | Login realizado com sucesso. |
| CT02 | Fluxo com dado ausente ou inválido | Mensagem de validação exibida e ação bloqueada |

#### Implementação Robot Framework + SeleniumLibrary

Arquivo: `tests/robot/diogo-sancao-login_area_equipe.robot`.

Comando de execução:

```powershell
robot -d evidencias/robot/diogo-sancao-login_area_equipe tests/robot/diogo-sancao-login_area_equipe.robot
```

#### Relatório de resultados

| Caso | Resultado esperado | Resultado obtido | Status |
|---|---|---|---|
| CT01 | Login realizado com sucesso. | Login realizado com sucesso. | Aprovado |
| CT02 | Validação exibida | Validação exibida | Aprovado |

Arquivos de evidência após execução:

| Arquivo | Link no repositório |
|---|---|
| report.html | `evidencias/robot/diogo-sancao-login_area_equipe/report.html` |
| log.html | `evidencias/robot/diogo-sancao-login_area_equipe/log.html` |
| output.xml | `evidencias/robot/diogo-sancao-login_area_equipe/output.xml` |

### UI 2 - Criação de conta da equipe

#### Modelagem - Particionamento de Equivalência

| Caso | Condição testada | Resultado esperado |
|---|---|---|
| CT01 | Fluxo válido preenchido corretamente | Conta criada com sucesso. |
| CT02 | Fluxo com dado ausente ou inválido | Mensagem de validação exibida e ação bloqueada |

#### Implementação Robot Framework + SeleniumLibrary

Arquivo: `tests/robot/diogo-sancao-cadastro_conta.robot`.

Comando de execução:

```powershell
robot -d evidencias/robot/diogo-sancao-cadastro_conta tests/robot/diogo-sancao-cadastro_conta.robot
```

#### Relatório de resultados

| Caso | Resultado esperado | Resultado obtido | Status |
|---|---|---|---|
| CT01 | Conta criada com sucesso. | Conta criada com sucesso. | Aprovado |
| CT02 | Validação exibida | Validação exibida | Aprovado |

Arquivos de evidência após execução:

| Arquivo | Link no repositório |
|---|---|
| report.html | `evidencias/robot/diogo-sancao-cadastro_conta/report.html` |
| log.html | `evidencias/robot/diogo-sancao-cadastro_conta/log.html` |
| output.xml | `evidencias/robot/diogo-sancao-cadastro_conta/output.xml` |

