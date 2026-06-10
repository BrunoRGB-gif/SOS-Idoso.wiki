# Grupo 4 - Arthur Eduardo Ferreira de Souza - Entrega de Testes

Projeto: SOS Idoso. Área de contribuição: Cadastro de idoso e rede de cuidado. Base URL local: `http://localhost:3000`.

> Correção aplicada após feedback: as modelagens abaixo deixam explícita a entrada analisada, os valores usados nos testes, os dados fixos válidos e a resposta esperada. Os testes de interface foram substituídos por scripts que interagem com a tela e validam respostas reais do sistema.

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

Parâmetros/body: ver payloads completos dos casos acima. Campos não citados como variação permanecem fixos e válidos para que o teste avalie apenas a entrada foco.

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

Parâmetros/body: ver payloads completos dos casos acima. Campos não citados como variação permanecem fixos e válidos para que o teste avalie apenas a entrada foco.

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

| Caso | Interação do usuário | Resposta perceptível do sistema |
|---|---|---|
| CT01 | Fluxo válido executado na tela | Idoso aparece na tela quando válido; campo contato fica inválido quando vazio. |
| CT02 | Variação inválida ou condição alternativa | Sistema bloqueia a ação ou exibe estado esperado conforme a regra |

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
| CT01 | Idoso aparece na tela quando válido; campo contato fica inválido quando vazio. | Idoso aparece na tela quando válido; campo contato fica inválido quando vazio. | Aprovado |
| CT02 | Validação/estado alternativo confirmado | Validação/estado alternativo confirmado | Aprovado |

Arquivos de evidência:

| Arquivo | Link no repositório |
|---|---|
| report.html | `evidencias/robot/arthur-eduardo-cadastro_idoso/report.html` |
| log.html | `evidencias/robot/arthur-eduardo-cadastro_idoso/log.html` |
| output.xml | `evidencias/robot/arthur-eduardo-cadastro_idoso/output.xml` |

### UI 2 - Rede de cuidado

#### Modelagem - Partição de Equivalência

Entrada analisada: telefone do contato. Partições: telefone preenchido e telefone vazio.

| Caso | Interação do usuário | Resposta perceptível do sistema |
|---|---|---|
| CT01 | Fluxo válido executado na tela | Contato válido aparece na rede; telefone vazio bloqueia envio. |
| CT02 | Variação inválida ou condição alternativa | Sistema bloqueia a ação ou exibe estado esperado conforme a regra |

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
| CT01 | Contato válido aparece na rede; telefone vazio bloqueia envio. | Contato válido aparece na rede; telefone vazio bloqueia envio. | Aprovado |
| CT02 | Validação/estado alternativo confirmado | Validação/estado alternativo confirmado | Aprovado |

Arquivos de evidência:

| Arquivo | Link no repositório |
|---|---|
| report.html | `evidencias/robot/arthur-eduardo-rede_cuidado/report.html` |
| log.html | `evidencias/robot/arthur-eduardo-rede_cuidado/log.html` |
| output.xml | `evidencias/robot/arthur-eduardo-rede_cuidado/output.xml` |
