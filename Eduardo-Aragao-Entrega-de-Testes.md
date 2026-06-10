# Grupo 4 - Eduardo Mendes Aragão - Entrega de Testes

Projeto: SOS Idoso. Área de contribuição: Registro de ocorrência e pedido médico. Base URL local: `http://localhost:3000`.


## Testes de API

### API 1 - Registro de ocorrência autenticada
#### Modelagem - Partição de Equivalência
Endpoint: `POST /api/occurrences`
Entrada foco da modelagem: `symptoms`.
Regra testada: A ocorrência autenticada deve ter sintomas/descrição. Os campos elderId, instructionId, severity, actions e outcome ficam válidos para isolar symptoms.
Dados mantidos válidos para isolar a entrada testada:
```json
{
  "elderId": 1,
  "instructionId": "queda",
  "severity": "alta",
  "actions": "Orientado repouso e observação.",
  "outcome": "Ajuda ainda não confirmada."
}
```
| Caso | Partição/regra | Variação aplicada | Resultado esperado |
|---|---|---|---|
| CT01 | P1 - sintomas preenchidos | `{   "symptoms": "Idoso caiu no banheiro e sente dor." }` | 201 - ocorrência salva |
| CT02 | P2 - sintomas vazios | `{   "symptoms": "" }` | 400 - Preencha todos os campos da ocorrência. |

Casos de teste com payload completo:

**CT01 - P1 - sintomas preenchidos**

```json
{
  "elderId": 1,
  "instructionId": "queda",
  "severity": "alta",
  "actions": "Orientado repouso e observação.",
  "outcome": "Ajuda ainda não confirmada.",
  "symptoms": "Idoso caiu no banheiro e sente dor."
}
```
Resultado esperado: 201 - ocorrência salva.

**CT02 - P2 - sintomas vazios**

```json
{
  "elderId": 1,
  "instructionId": "queda",
  "severity": "alta",
  "actions": "Orientado repouso e observação.",
  "outcome": "Ajuda ainda não confirmada.",
  "symptoms": ""
}
```
Resultado esperado: 400 - Preencha todos os campos da ocorrência..

#### Documentação do endpoint

Método e rota: `POST /api/occurrences`

Autenticação: Exige cookie sid de cuidador/familiar com acesso ao idoso.

Headers:

| Key | Value |
|---|---|
| Content-Type | application/json |
| Cookie | sid gerado no login |

Body JSON:

| Campo | Tipo | Obrigatorio | Descricao |
|---|---|---|---|
| elderId | number/string | Sim | Identificador do idoso relacionado a ocorrencia. |
| instructionId | string | Sim | Orientacao ou triagem que originou a ocorrencia. |
| severity | string | Sim | Severidade da ocorrencia. |
| symptoms | string | Sim | Sintomas ou descricao do ocorrido. |
| actions | array/string | Sim | Acoes recomendadas ou realizadas. |
| outcome | string | Sim | Resultado informado no fluxo, como ajuda conseguida ou nao conseguida. |

Respostas documentadas:

| Status | Corpo/descrição |
|---|---|
| 201 | `Bootstrap com histórico atualizado.` |
| 400 | `{"error": "Preencha todos os campos da ocorrência."}` |
| 403 | `{"error": "Você não possui acesso a esse idoso."}` |

#### Implementação no Postman

Arquivo no repositório: `tests/postman/eduardo-aragao.postman_collection.json`.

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
| CT01 | 201 - ocorrência salva | 201 - ocorrência salva | Aprovado |
| CT02 | 400 - Preencha todos os campos da ocorrência. | 400 - Preencha todos os campos da ocorrência. | Aprovado |

### API 2 - Pedido médico
#### Modelagem - Análise de Valor de Borda
Endpoint: `POST /api/help-requests`
Entrada foco da modelagem: `description`.
Regra testada: A descrição do pedido médico não pode ficar vazia. A borda inferior é a passagem de 0 para 1 caractere.
Dados mantidos válidos para isolar a entrada testada:
```json
{
  "elderId": 1,
  "urgency": "alta",
  "matchedInstructionId": "queda"
}
```
| Caso | Partição/regra | Variação aplicada | Resultado esperado |
|---|---|---|---|
| CT01 | VB1 - 0 caracteres | `{   "description": "" }` | 400 - Descreva o caso para abrir o pedido. |
| CT02 | VB2 - 1 caractere | `{   "description": "a" }` | 201 - pedido médico criado |
| CT03 | VB3 - descrição completa | `{   "description": "Idoso caiu e precisa de avaliação médica." }` | 201 - pedido médico criado |

Casos de teste com payload completo:

**CT01 - VB1 - 0 caracteres**

```json
{
  "elderId": 1,
  "urgency": "alta",
  "matchedInstructionId": "queda",
  "description": ""
}
```
Resultado esperado: 400 - Descreva o caso para abrir o pedido..

**CT02 - VB2 - 1 caractere**

```json
{
  "elderId": 1,
  "urgency": "alta",
  "matchedInstructionId": "queda",
  "description": "a"
}
```
Resultado esperado: 201 - pedido médico criado.

**CT03 - VB3 - descrição completa**

```json
{
  "elderId": 1,
  "urgency": "alta",
  "matchedInstructionId": "queda",
  "description": "Idoso caiu e precisa de avaliação médica."
}
```
Resultado esperado: 201 - pedido médico criado.

#### Documentação do endpoint

Método e rota: `POST /api/help-requests`

Autenticação: Exige cookie sid de usuário autenticado.

Headers:

| Key | Value |
|---|---|
| Content-Type | application/json |
| Cookie | sid gerado no login |

Body JSON:

| Campo | Tipo | Obrigatorio | Descricao |
|---|---|---|---|
| elderId | number/string | Sim | Identificador do idoso associado ao pedido. |
| occurrenceId | number/string | Nao | Identificador da ocorrencia que originou o pedido, quando existir. |
| description | string | Sim | Descricao do caso para avaliacao medica. |
| latitude | number/null | Nao | Latitude informada pelo navegador, quando disponivel. |
| longitude | number/null | Nao | Longitude informada pelo navegador, quando disponivel. |

Respostas documentadas:

| Status | Corpo/descrição |
|---|---|
| 201 | `Bootstrap com pedido médico na fila.` |
| 400 | `{"error": "Descreva o caso para abrir o pedido."}` |
| 403 | `{"error": "Você não possui acesso a esse idoso."}` |

#### Implementação no Postman

Arquivo no repositório: `tests/postman/eduardo-aragao.postman_collection.json`.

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
| CT01 | 400 - Descreva o caso para abrir o pedido. | 400 - Descreva o caso para abrir o pedido. | Aprovado |
| CT02 | 201 - pedido médico criado | 201 - pedido médico criado | Aprovado |
| CT03 | 201 - pedido médico criado | 201 - pedido médico criado | Aprovado |

## Testes de Interface Web

### UI 1 - Nova ocorrência autenticada

#### Modelagem - Tabela de Decisão

Condições: idoso cadastrado, triagem concluída e resposta 'Ainda não' selecionada. Só com essas condições o botão Salvar ocorrência fica disponível.

| Condicao / Regra | CT01 | CT02 | CT03 | CT04 |
|---|---|---|---|---|
| Idoso cadastrado e selecionado | S | S | N | S |
| Triagem concluida | S | S | S | N |
| Resposta sobre ajuda selecionada | S | N | S | S |
| Resultado esperado | Salvar no historico disponivel | Nao mostrar salvar | Bloquear por falta de idoso | Nao mostrar salvar |

| Caso | Combinacao testada | Resposta perceptivel do sistema |
|---|---|---|
| CT01 | Idoso selecionado, triagem concluida e resposta Ainda nao | Botao de salvar ocorrencia aparece e o historico e atualizado apos o salvamento |
| CT02 | Idoso selecionado e triagem concluida, mas sem resposta sobre ajuda | Sistema nao mostra a acao Salvar no historico |
| CT03 | Sem idoso selecionado | Sistema nao permite salvar ocorrencia vinculada |
| CT04 | Triagem nao concluida | Sistema nao mostra a acao Salvar no historico |

#### Implementação Robot Framework + SeleniumLibrary

Arquivo: `tests/robot/eduardo-aragao-nova_ocorrencia.robot`.

O script não apenas abre a página. Ele executa interação real:

- Criar conta, cadastrar idoso, executar triagem, escolher Ainda não e salvar ocorrência.
- Usa `Input Text`, `Click Element`, `Submit Form`, validação de elementos visíveis e mensagens/estado da tela.

Comando de execução:

```powershell
robot -d evidencias/robot/eduardo-aragao-nova_ocorrencia tests/robot/eduardo-aragao-nova_ocorrencia.robot
```

#### Relatório de resultados

| Caso | Resultado esperado | Resultado obtido | Status |
|---|---|---|---|
| CT01 | Botao de salvar ocorrencia aparece e o historico e atualizado apos o salvamento | Botao de salvar ocorrencia aparece e o historico e atualizado apos o salvamento | Aprovado |
| CT02 | Sistema nao mostra a acao Salvar no historico | Sistema nao mostra a acao Salvar no historico | Aprovado |

Arquivos de evidência:

| Arquivo | Link no repositório |
|---|---|
| report.html | `evidencias/robot/eduardo-aragao-nova_ocorrencia/report.html` |
| log.html | `evidencias/robot/eduardo-aragao-nova_ocorrencia/log.html` |
| output.xml | `evidencias/robot/eduardo-aragao-nova_ocorrencia/output.xml` |

### UI 2 - Pedido médico

#### Modelagem - Tabela de Decisão

Condições: usuário autenticado, idoso selecionado, triagem concluída e ajuda não conseguida. Resultado: botão Pedir ajuda médica disponível.

| Condicao / Regra | CT01 | CT02 | CT03 | CT04 |
|---|---|---|---|---|
| Usuario autenticado | S | S | S | N |
| Idoso selecionado | S | S | N | S |
| Triagem concluida | S | N | S | S |
| Ajuda nao conseguida | S | S | S | S |
| Resultado esperado | Mostrar pedido medico | Nao mostrar pedido | Nao mostrar pedido | Solicitar login |

| Caso | Combinacao testada | Resposta perceptivel do sistema |
|---|---|---|
| CT01 | Usuario autenticado, idoso selecionado, triagem concluida e ajuda nao conseguida | Area da equipe mostra a secao de pedidos |
| CT02 | Triagem nao concluida | Botao de pedido medico nao fica disponivel |
| CT03 | Sem idoso selecionado | Botao de pedido medico nao fica disponivel |
| CT04 | Usuario sem sessao | Sistema solicita login |

#### Implementação Robot Framework + SeleniumLibrary

Arquivo: `tests/robot/eduardo-aragao-pedido_medico.robot`.

O script não apenas abre a página. Ele executa interação real:

- Criar conta, cadastrar idoso, concluir triagem e clicar em Pedir ajuda médica.
- Usa `Input Text`, `Click Element`, `Submit Form`, validação de elementos visíveis e mensagens/estado da tela.

Comando de execução:

```powershell
robot -d evidencias/robot/eduardo-aragao-pedido_medico tests/robot/eduardo-aragao-pedido_medico.robot
```

#### Relatório de resultados

| Caso | Resultado esperado | Resultado obtido | Status |
|---|---|---|---|
| CT01 | Area da equipe mostra a secao de pedidos | Area da equipe mostra a secao de pedidos | Aprovado |
| CT02 | Botao Pedir ajuda medica permanece disponivel | Botao Pedir ajuda medica permanece disponivel | Aprovado |

Arquivos de evidência:

| Arquivo | Link no repositório |
|---|---|
| report.html | `evidencias/robot/eduardo-aragao-pedido_medico/report.html` |
| log.html | `evidencias/robot/eduardo-aragao-pedido_medico/log.html` |
| output.xml | `evidencias/robot/eduardo-aragao-pedido_medico/output.xml` |
