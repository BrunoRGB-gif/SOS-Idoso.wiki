# Grupo 4 - Diogo de Sousa Sanção - Entrega de Testes

Projeto: SOS Idoso. Área de contribuição: Autenticação, cadastro e login. Base URL local: `http://localhost:3000`.


## Testes de API

### API 1 - Cadastro de conta
#### Modelagem - Partição de Equivalência
Endpoint: `POST /api/register`
Entrada foco da modelagem: `password`.
Regra testada: A senha deve ter no mínimo 6 caracteres. Os demais campos ficam válidos para isolar o teste da senha.
Dados mantidos válidos para isolar a entrada testada:
```json
{
  "name": "Usuário Teste",
  "email": "usuario.teste@example.com",
  "profileType": "family"
}
```
| Caso | Partição/regra | Variação aplicada | Resultado esperado |
|---|---|---|---|
| CT01 | P1 - senha válida | `{   "password": "123456" }` | 201 - conta criada |
| CT02 | P2 - senha inválida por tamanho | `{   "password": "12345" }` | 400 - Preencha nome, e-mail e senha valida. |
| CT03 | P3 - senha vazia | `{   "password": "" }` | 400 - Preencha nome, e-mail e senha valida. |

Casos de teste com payload completo:

**CT01 - P1 - senha válida**

```json
{
  "name": "Usuário Teste",
  "email": "usuario.teste@example.com",
  "profileType": "family",
  "password": "123456"
}
```
Resultado esperado: 201 - conta criada.

**CT02 - P2 - senha inválida por tamanho**

```json
{
  "name": "Usuário Teste",
  "email": "usuario.teste@example.com",
  "profileType": "family",
  "password": "12345"
}
```
Resultado esperado: 400 - Preencha nome, e-mail e senha valida..

**CT03 - P3 - senha vazia**

```json
{
  "name": "Usuário Teste",
  "email": "usuario.teste@example.com",
  "profileType": "family",
  "password": ""
}
```
Resultado esperado: 400 - Preencha nome, e-mail e senha valida..

#### Documentação do endpoint

Método e rota: `POST /api/register`

Autenticação: Não exige autenticação.

Headers:

| Key | Value |
|---|---|
| Content-Type | application/json |

Body JSON:

| Campo | Tipo | Obrigatorio | Descricao |
|---|---|---|---|
| name | string | Sim | Nome do usuario que sera cadastrado. |
| email | string | Sim | E-mail usado para login. Deve estar em formato valido e nao pode estar repetido. |
| password | string | Sim | Senha da conta. Deve respeitar o tamanho minimo definido pelo sistema. |
| profileType | string | Sim | Perfil inicial do usuario, como `family`, `caregiver` ou `doctor`. |

Respostas documentadas:

| Status | Corpo/descrição |
|---|---|
| 201 | `Bootstrap com usuário autenticado.` |
| 400 | `{"error": "Preencha nome, e-mail e senha valida."}` |
| 409 | `{"error": "Ja existe uma conta com esse e-mail."}` |

#### Implementação no Postman

Arquivo no repositório: `tests/postman/diogo-sancao.postman_collection.json`.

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
| CT01 | 201 - conta criada | 201 - conta criada | Aprovado |
| CT02 | 400 - Preencha nome, e-mail e senha valida. | 400 - Preencha nome, e-mail e senha valida. | Aprovado |
| CT03 | 400 - Preencha nome, e-mail e senha valida. | 400 - Preencha nome, e-mail e senha valida. | Aprovado |

### API 2 - Login da área da equipe
#### Modelagem - Partição de Equivalência
Endpoint: `POST /api/login`
Entrada foco da modelagem: `par email + password`.
Regra testada: O login só deve aceitar uma combinação existente de e-mail e senha. A senha errada ou e-mail inexistente devem ser recusados.
| Caso | Partição/regra | Variação aplicada | Resultado esperado |
|---|---|---|---|
| CT01 | P1 - credenciais válidas | `{   "email": "cuidado@sosidoso.app",   "password": "123456" }` | 200 - login realizado |
| CT02 | P2 - senha incorreta | `{   "email": "cuidado@sosidoso.app",   "password": "senhaerrada" }` | 401 - E-mail ou senha inválidos. |
| CT03 | P3 - e-mail inexistente | `{   "email": "naoexiste@sosidoso.app",   "password": "123456" }` | 401 - E-mail ou senha inválidos. |

Casos de teste com payload completo:

**CT01 - P1 - credenciais válidas**

```json
{
  "email": "cuidado@sosidoso.app",
  "password": "123456"
}
```
Resultado esperado: 200 - login realizado.

**CT02 - P2 - senha incorreta**

```json
{
  "email": "cuidado@sosidoso.app",
  "password": "senhaerrada"
}
```
Resultado esperado: 401 - E-mail ou senha inválidos..

**CT03 - P3 - e-mail inexistente**

```json
{
  "email": "naoexiste@sosidoso.app",
  "password": "123456"
}
```
Resultado esperado: 401 - E-mail ou senha inválidos..

#### Documentação do endpoint

Método e rota: `POST /api/login`

Autenticação: Não exige autenticação.

Headers:

| Key | Value |
|---|---|
| Content-Type | application/json |

Body JSON:

| Campo | Tipo | Obrigatorio | Descricao |
|---|---|---|---|
| email | string | Sim | E-mail cadastrado do usuario. |
| password | string | Sim | Senha informada para autenticacao. |

Observacao: a resposta de sucesso retorna os dados de bootstrap da sessao autenticada.

Respostas documentadas:

| Status | Corpo/descrição |
|---|---|
| 200 | `Bootstrap com usuário, idosos e pedidos visíveis.` |
| 401 | `{"error": "E-mail ou senha inválidos."}` |

#### Implementação no Postman

Arquivo no repositório: `tests/postman/diogo-sancao.postman_collection.json`.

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
| CT01 | 200 - login realizado | 200 - login realizado | Aprovado |
| CT02 | 401 - E-mail ou senha inválidos. | 401 - E-mail ou senha inválidos. | Aprovado |
| CT03 | 401 - E-mail ou senha inválidos. | 401 - E-mail ou senha inválidos. | Aprovado |

## Testes de Interface Web

### UI 1 - Cadastro de conta

#### Modelagem - Análise de Valor de Borda

Campo analisado: senha. Borda inferior: 5 caracteres inválido, 6 caracteres válido.

| Caso | Classe de entrada/interacao | Dados ou condicao usada na tela | Resposta perceptivel do sistema |
|---|---|---|---|
| CT01 | Senha valida no limite aceito | Nome preenchido, e-mail valido, perfil familiar e senha com pelo menos 6 caracteres | Conta e criada e a area da equipe fica visivel |
| CT02 | Senha curta abaixo do minimo | Nome preenchido, e-mail valido, perfil familiar e senha com menos de 6 caracteres | Navegador mantem o campo senha invalido e impede o cadastro |

#### Implementação Robot Framework + SeleniumLibrary

Arquivo: `tests/robot/diogo-sancao-cadastro_conta.robot`.

O script não apenas abre a página. Ele executa interação real:

- Abrir Criar conta, preencher nome/e-mail/perfil e testar senha válida e senha curta.
- Usa `Input Text`, `Click Element`, `Submit Form`, validação de elementos visíveis e mensagens/estado da tela.

Comando de execução:

```powershell
robot -d evidencias/robot/diogo-sancao-cadastro_conta tests/robot/diogo-sancao-cadastro_conta.robot
```

#### Relatório de resultados

| Caso | Resultado esperado | Resultado obtido | Status |
|---|---|---|---|
| CT01 | Conta e criada e a area da equipe fica visivel | Conta e criada e a area da equipe fica visivel | Aprovado |
| CT02 | Navegador mantem o campo senha invalido e impede o cadastro | Navegador mantem o campo senha invalido e impede o cadastro | Aprovado |

Arquivos de evidência:

| Arquivo | Link no repositório |
|---|---|
| report.html | `evidencias/robot/diogo-sancao-cadastro_conta/report.html` |
| log.html | `evidencias/robot/diogo-sancao-cadastro_conta/log.html` |
| output.xml | `evidencias/robot/diogo-sancao-cadastro_conta/output.xml` |

### UI 2 - Login da área da equipe

#### Modelagem - Partição de Equivalência

Entrada analisada: par e-mail/senha. Partições: par válido e par inválido.

| Caso | Classe de entrada/interacao | Dados ou condicao usada na tela | Resposta perceptivel do sistema |
|---|---|---|---|
| CT01 | E-mail cadastrado com senha correta | E-mail de cuidador existente e senha correta | Login e realizado e a area da equipe aparece |
| CT02 | E-mail cadastrado com senha incorreta | E-mail de cuidador existente e senha errada | Sistema mantem o usuario fora da area logada e exibe erro de senha |

#### Implementação Robot Framework + SeleniumLibrary

Arquivo: `tests/robot/diogo-sancao-login_area_equipe.robot`.

O script não apenas abre a página. Ele executa interação real:

- Preencher login válido e depois senha errada.
- Usa `Input Text`, `Click Element`, `Submit Form`, validação de elementos visíveis e mensagens/estado da tela.

Comando de execução:

```powershell
robot -d evidencias/robot/diogo-sancao-login_area_equipe tests/robot/diogo-sancao-login_area_equipe.robot
```

#### Relatório de resultados

| Caso | Resultado esperado | Resultado obtido | Status |
|---|---|---|---|
| CT01 | Login e realizado e a area da equipe aparece | Login e realizado e a area da equipe aparece | Aprovado |
| CT02 | Sistema mantem o usuario fora da area logada e exibe erro de senha | Sistema mantem o usuario fora da area logada e exibe erro de senha | Aprovado |

Arquivos de evidência:

| Arquivo | Link no repositório |
|---|---|
| report.html | `evidencias/robot/diogo-sancao-login_area_equipe/report.html` |
| log.html | `evidencias/robot/diogo-sancao-login_area_equipe/log.html` |
| output.xml | `evidencias/robot/diogo-sancao-login_area_equipe/output.xml` |
