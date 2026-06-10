# Grupo 4 - Arthur Eduardo Ferreira de Souza - Entrega de Testes

Projeto: SOS Idoso. Área de contribuição: Cadastro de idoso e rede de cuidado. Base URL local: `http://localhost:3000`.


## Testes de API

### API 1 - Cadastro de idoso
#### Modelagem - Análise de Valor de Borda
Endpoint: `POST /api/elders`
Entrada foco da modelagem: `age`.
Regra testada: A API aceita idade a partir de 1. Os campos name e emergencyContact ficam preenchidos para isolar a idade.
Dados mantidos válidos para isolar a entrada testada:
```json
{
  "name": "José Silva",
  "emergencyContact": "Ana - 61999999999",
  "conditions": "Hipertensão",
  "risks": "Risco de queda"
}
```
| Caso | Partição/regra | Variação aplicada | Resultado esperado |
|---|---|---|---|
| CT01 | VB1 - abaixo do limite | `{   "age": 0 }` | 400 - Preencha nome, idade e contato prioritário do perfil. |
| CT02 | VB2 - exatamente no limite | `{   "age": 1 }` | 201 - idoso cadastrado |
| CT03 | VB3 - acima do limite | `{   "age": 2 }` | 201 - idoso cadastrado |

Casos de teste com payload completo:

**CT01 - VB1 - abaixo do limite**

```json
{
  "name": "José Silva",
  "emergencyContact": "Ana - 61999999999",
  "conditions": "Hipertensão",
  "risks": "Risco de queda",
  "age": 0
}
```
Resultado esperado: 400 - Preencha nome, idade e contato prioritário do perfil..

**CT02 - VB2 - exatamente no limite**

```json
{
  "name": "José Silva",
  "emergencyContact": "Ana - 61999999999",
  "conditions": "Hipertensão",
  "risks": "Risco de queda",
  "age": 1
}
```
Resultado esperado: 201 - idoso cadastrado.

**CT03 - VB3 - acima do limite**

```json
{
  "name": "José Silva",
  "emergencyContact": "Ana - 61999999999",
  "conditions": "Hipertensão",
  "risks": "Risco de queda",
  "age": 2
}
```
Resultado esperado: 201 - idoso cadastrado.

#### Documentação do endpoint

Método e rota: `POST /api/elders`

Autenticação: Exige cookie sid de cuidador/familiar autenticado.

Headers:

| Key | Value |
|---|---|
| Content-Type | application/json |
| Cookie | sid gerado no login |

Body JSON:

| Campo | Tipo | Obrigatorio | Descricao |
|---|---|---|---|
| name | string | Sim | Nome do idoso. |
| age | number | Sim | Idade do idoso. Deve ser maior que zero. |
| emergencyContact | string | Sim | Contato prioritario para emergencia. |

Respostas documentadas:

| Status | Corpo/descrição |
|---|---|
| 201 | `Bootstrap com idoso cadastrado.` |
| 400 | `{"error": "Preencha nome, idade e contato prioritário do perfil."}` |
| 401 | `{"error": "Sessão inválida ou expirada."}` |
| 403 | `{"error": "Este perfil não pode cadastrar idosos por este painel."}` |

#### Implementação no Postman

Arquivo no repositório: `tests/postman/arthur-eduardo.postman_collection.json`.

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
| CT01 | 400 - Preencha nome, idade e contato prioritário do perfil. | 400 - Preencha nome, idade e contato prioritário do perfil. | Aprovado |
| CT02 | 201 - idoso cadastrado | 201 - idoso cadastrado | Aprovado |
| CT03 | 201 - idoso cadastrado | 201 - idoso cadastrado | Aprovado |

### API 2 - Inclusão na rede de cuidado
#### Modelagem - Partição de Equivalência
Endpoint: `POST /api/care-team`
Entrada foco da modelagem: `phone`.
Regra testada: O contato da rede de cuidado deve ter telefone. Nome e papel ficam válidos para isolar o telefone.
Dados mantidos válidos para isolar a entrada testada:
```json
{
  "elderId": 1,
  "name": "Dr. Marcelo",
  "role": "Médico",
  "email": "medico@sosidoso.app"
}
```
| Caso | Partição/regra | Variação aplicada | Resultado esperado |
|---|---|---|---|
| CT01 | P1 - telefone preenchido | `{   "phone": "61988887777" }` | 201 - pessoa adicionada à rede |
| CT02 | P2 - telefone vazio | `{   "phone": "" }` | 400 - Preencha nome, papel e telefone. |

Casos de teste com payload completo:

**CT01 - P1 - telefone preenchido**

```json
{
  "elderId": 1,
  "name": "Dr. Marcelo",
  "role": "Médico",
  "email": "medico@sosidoso.app",
  "phone": "61988887777"
}
```
Resultado esperado: 201 - pessoa adicionada à rede.

**CT02 - P2 - telefone vazio**

```json
{
  "elderId": 1,
  "name": "Dr. Marcelo",
  "role": "Médico",
  "email": "medico@sosidoso.app",
  "phone": ""
}
```
Resultado esperado: 400 - Preencha nome, papel e telefone..

#### Documentação do endpoint

Método e rota: `POST /api/care-team`

Autenticação: Exige cookie sid de cuidador/familiar com acesso ao idoso.

Headers:

| Key | Value |
|---|---|
| Content-Type | application/json |
| Cookie | sid gerado no login |

Body JSON:

| Campo | Tipo | Obrigatorio | Descricao |
|---|---|---|---|
| elderId | number/string | Sim | Identificador do idoso ao qual o contato sera vinculado. |
| name | string | Sim | Nome da pessoa da rede de cuidado. |
| role | string | Sim | Papel da pessoa, como medico, cuidador ou familiar. |
| phone | string | Sim | Telefone de contato. |

Respostas documentadas:

| Status | Corpo/descrição |
|---|---|
| 201 | `Bootstrap com rede de cuidado atualizada.` |
| 400 | `{"error": "Preencha nome, papel e telefone."}` |
| 403 | `{"error": "Você não possui acesso a esse idoso."}` |

#### Implementação no Postman

Arquivo no repositório: `tests/postman/arthur-eduardo.postman_collection.json`.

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
| CT01 | 201 - pessoa adicionada à rede | 201 - pessoa adicionada à rede | Aprovado |
| CT02 | 400 - Preencha nome, papel e telefone. | 400 - Preencha nome, papel e telefone. | Aprovado |

## Testes de Interface Web

### UI 1 - Cadastro de idoso

#### Modelagem - Análise de Valor de Borda

Campo analisado: contato de emergência e idade válida. O teste positivo preenche nome, idade e contato; o negativo deixa contato vazio.

| Caso | Classe de entrada/interacao | Dados ou condicao usada na tela | Resposta perceptivel do sistema |
|---|---|---|---|
| CT01 | Cadastro de idoso com campos obrigatorios preenchidos | Nome informado, idade valida e contato prioritario preenchido | Idoso cadastrado aparece na lista da area da equipe |
| CT02 | Cadastro de idoso sem contato prioritario | Nome informado, idade valida e campo de contato vazio | Navegador mantem o campo contato invalido e impede o cadastro |

#### Implementação Robot Framework + SeleniumLibrary

Arquivo: `tests/robot/arthur-eduardo-cadastro_idoso.robot`.

O script não apenas abre a página. Ele executa interação real:

- Criar conta nova, abrir Adicionar idoso, preencher dados e salvar; depois tentar salvar sem contato.
- Usa `Input Text`, `Click Element`, `Submit Form`, validação de elementos visíveis e mensagens/estado da tela.

Comando de execução:

```powershell
robot -d evidencias/robot/arthur-eduardo-cadastro_idoso tests/robot/arthur-eduardo-cadastro_idoso.robot
```

#### Relatório de resultados

| Caso | Resultado esperado | Resultado obtido | Status |
|---|---|---|---|
| CT01 | Idoso cadastrado aparece na lista da area da equipe | Idoso cadastrado aparece na lista da area da equipe | Aprovado |
| CT02 | Navegador mantem o campo contato invalido e impede o cadastro | Navegador mantem o campo contato invalido e impede o cadastro | Aprovado |

Arquivos de evidência:

| Arquivo | Link no repositório |
|---|---|
| report.html | `evidencias/robot/arthur-eduardo-cadastro_idoso/report.html` |
| log.html | `evidencias/robot/arthur-eduardo-cadastro_idoso/log.html` |
| output.xml | `evidencias/robot/arthur-eduardo-cadastro_idoso/output.xml` |

### UI 2 - Rede de cuidado

#### Modelagem - Partição de Equivalência

Entrada analisada: telefone do contato. Partições: telefone preenchido e telefone vazio.

| Caso | Classe de entrada/interacao | Dados ou condicao usada na tela | Resposta perceptivel do sistema |
|---|---|---|---|
| CT01 | Contato da rede com telefone preenchido | Nome do contato, papel selecionado e telefone informado | Contato aparece na rede de cuidado do idoso |
| CT02 | Contato da rede sem telefone | Nome do contato e papel selecionado, mas telefone vazio | Navegador mantem o campo telefone invalido e impede o envio |

#### Implementação Robot Framework + SeleniumLibrary

Arquivo: `tests/robot/arthur-eduardo-rede_cuidado.robot`.

O script não apenas abre a página. Ele executa interação real:

- Cadastrar idoso, adicionar médico com telefone, e tentar adicionar contato sem telefone.
- Usa `Input Text`, `Click Element`, `Submit Form`, validação de elementos visíveis e mensagens/estado da tela.

Comando de execução:

```powershell
robot -d evidencias/robot/arthur-eduardo-rede_cuidado tests/robot/arthur-eduardo-rede_cuidado.robot
```

#### Relatório de resultados

| Caso | Resultado esperado | Resultado obtido | Status |
|---|---|---|---|
| CT01 | Contato aparece na rede de cuidado do idoso | Contato aparece na rede de cuidado do idoso | Aprovado |
| CT02 | Navegador mantem o campo telefone invalido e impede o envio | Navegador mantem o campo telefone invalido e impede o envio | Aprovado |

Arquivos de evidência:

| Arquivo | Link no repositório |
|---|---|
| report.html | `evidencias/robot/arthur-eduardo-rede_cuidado/report.html` |
| log.html | `evidencias/robot/arthur-eduardo-rede_cuidado/log.html` |
| output.xml | `evidencias/robot/arthur-eduardo-rede_cuidado/output.xml` |
