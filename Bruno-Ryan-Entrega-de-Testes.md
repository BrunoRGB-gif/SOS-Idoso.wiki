# Grupo 4 - Bruno Ryan Gomes Barbosa - Entrega de Testes

Projeto: SOS Idoso. Área de contribuição: Triagem pública e ocorrência anônima. Base URL local: `http://localhost:3000`.


## Testes de API

### API 1 - Registro de ocorrência anônima
#### Modelagem - Partição de Equivalência
Endpoint: `POST /api/anonymous-occurrences`
Entrada foco da modelagem: `gotHelp`.
Regra testada: O campo gotHelp deve informar se o usuário conseguiu ajuda. Valores aceitos no fluxo: sim ou nao. Valor vazio deve ser recusado.
Dados mantidos válidos para isolar a entrada testada:
```json
{
  "problemType": "Queda",
  "matchedInstructionId": "queda",
  "severity": "alta",
  "triage": {
    "cannotStand": false,
    "hasDeformity": false
  },
  "actions": [
    "Manter a pessoa calma e evitar movimentação sem avaliação."
  ]
}
```
| Caso | Partição/regra | Variação aplicada | Resultado esperado |
|---|---|---|---|
| CT01 | P1 - valor válido: sim | `{   "gotHelp": "sim" }` | 201 - ocorrência anônima registrada |
| CT02 | P2 - valor válido: nao | `{   "gotHelp": "nao" }` | 201 - ocorrência anônima registrada |
| CT03 | P3 - valor inválido: vazio | `{   "gotHelp": "" }` | 400 - Preencha os dados da ocorrência anônima. |

Casos de teste com payload completo:

**CT01 - P1 - valor válido: sim**

```json
{
  "problemType": "Queda",
  "matchedInstructionId": "queda",
  "severity": "alta",
  "triage": {
    "cannotStand": false,
    "hasDeformity": false
  },
  "actions": [
    "Manter a pessoa calma e evitar movimentação sem avaliação."
  ],
  "gotHelp": "sim"
}
```
Resultado esperado: 201 - ocorrência anônima registrada.

**CT02 - P2 - valor válido: nao**

```json
{
  "problemType": "Queda",
  "matchedInstructionId": "queda",
  "severity": "alta",
  "triage": {
    "cannotStand": false,
    "hasDeformity": false
  },
  "actions": [
    "Manter a pessoa calma e evitar movimentação sem avaliação."
  ],
  "gotHelp": "nao"
}
```
Resultado esperado: 201 - ocorrência anônima registrada.

**CT03 - P3 - valor inválido: vazio**

```json
{
  "problemType": "Queda",
  "matchedInstructionId": "queda",
  "severity": "alta",
  "triage": {
    "cannotStand": false,
    "hasDeformity": false
  },
  "actions": [
    "Manter a pessoa calma e evitar movimentação sem avaliação."
  ],
  "gotHelp": ""
}
```
Resultado esperado: 400 - Preencha os dados da ocorrência anônima..

#### Documentação do endpoint

Método e rota: `POST /api/anonymous-occurrences`

Autenticação: Não exige autenticação.

Headers:

| Key | Value |
|---|---|
| Content-Type | application/json |

Body JSON:

| Campo | Tipo | Obrigatorio | Descricao |
|---|---|---|---|
| query | string | Sim | Relato informado pelo usuario no fluxo publico. |
| matchedInstructionId | string | Sim | Tipo de orientacao encontrada pela triagem. |
| severity | string | Sim | Severidade identificada para a ocorrencia. |
| gotHelp | string | Sim | Resposta do usuario sobre ter conseguido ajuda: `sim` ou `nao`. |
| actions | array/string | Sim | Acoes ou orientacoes apresentadas durante o fluxo. |

Respostas documentadas:

| Status | Corpo/descrição |
|---|---|
| 201 | `{"ok": true}` |
| 400 | `{"error": "Preencha os dados da ocorrência anônima."}` |

#### Implementação no Postman

Arquivo no repositório: `tests/postman/bruno-ryan.postman_collection.json`.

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
| CT01 | 201 - ocorrência anônima registrada | 201 - ocorrência anônima registrada | Aprovado |
| CT02 | 201 - ocorrência anônima registrada | 201 - ocorrência anônima registrada | Aprovado |
| CT03 | 400 - Preencha os dados da ocorrência anônima. | 400 - Preencha os dados da ocorrência anônima. | Aprovado |

### API 2 - Registro de busca de primeiros socorros
#### Modelagem - Tabela de Decisão
Endpoint: `POST /api/searches`
Entrada foco da modelagem: `query e matchedInstructionId`.
Regra testada: A busca só é salva quando há relato pesquisado e tipo de orientação encontrado. O elderId pode ser nulo quando a busca não está vinculada a um idoso.
Dados mantidos válidos para isolar a entrada testada:
```json
{
  "elderId": null
}
```
| Condição / Regra | CT01 | CT02 | CT03 |
|---|---|---|---|
| query preenchido | S | N | S |
| matchedInstructionId preenchido | S | S | N |
| Resultado | 201 - busca registrada | 400 - informe relato e orientação | 400 - informe relato e orientação |

| Caso | Partição/regra | Variação aplicada | Resultado esperado |
|---|---|---|---|
| CT01 | R1 - ambos preenchidos | `{   "query": "queda",   "matchedInstructionId": "queda" }` | 201 - busca registrada |
| CT02 | R2 - query vazio | `{   "query": "",   "matchedInstructionId": "queda" }` | 400 - Informe o relato e o tipo de orientacao encontrada. |
| CT03 | R3 - orientação vazia | `{   "query": "queda",   "matchedInstructionId": "" }` | 400 - Informe o relato e o tipo de orientacao encontrada. |

Casos de teste com payload completo:

**CT01 - R1 - ambos preenchidos**

```json
{
  "elderId": null,
  "query": "queda",
  "matchedInstructionId": "queda"
}
```
Resultado esperado: 201 - busca registrada.

**CT02 - R2 - query vazio**

```json
{
  "elderId": null,
  "query": "",
  "matchedInstructionId": "queda"
}
```
Resultado esperado: 400 - Informe o relato e o tipo de orientacao encontrada..

**CT03 - R3 - orientação vazia**

```json
{
  "elderId": null,
  "query": "queda",
  "matchedInstructionId": ""
}
```
Resultado esperado: 400 - Informe o relato e o tipo de orientacao encontrada..

#### Documentação do endpoint

Método e rota: `POST /api/searches`

Autenticação: Exige cookie sid de usuário cuidador/familiar autenticado.

Headers:

| Key | Value |
|---|---|
| Content-Type | application/json |
| Cookie | sid gerado no login |

Body JSON:

| Campo | Tipo | Obrigatorio | Descricao |
|---|---|---|---|
| elderId | number/string/null | Nao | Identificador do idoso quando a busca estiver vinculada a um cadastro. Pode ser nulo no fluxo publico. |
| query | string | Sim | Texto pesquisado ou relato analisado. |
| matchedInstructionId | string | Sim | Identificador da orientacao encontrada. |

Respostas documentadas:

| Status | Corpo/descrição |
|---|---|
| 201 | `Bootstrap atualizado com a lista de buscas do usuário.` |
| 400 | `{"error": "Informe o relato e o tipo de orientacao encontrada."}` |
| 401 | `{"error": "Sessão inválida ou expirada."}` |

#### Implementação no Postman

Arquivo no repositório: `tests/postman/bruno-ryan.postman_collection.json`.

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
| CT01 | 201 - busca registrada | 201 - busca registrada | Aprovado |
| CT02 | 400 - Informe o relato e o tipo de orientacao encontrada. | 400 - Informe o relato e o tipo de orientacao encontrada. | Aprovado |
| CT03 | 400 - Informe o relato e o tipo de orientacao encontrada. | 400 - Informe o relato e o tipo de orientacao encontrada. | Aprovado |

## Testes de Interface Web

### UI 1 - Triagem pública de emergência

#### Modelagem - Tabela de Decisão

Condições: relato contém palavra-chave de queda; usuário responde às perguntas da triagem. Resultado esperado: tela de orientação visível com ações de primeiros socorros.

| Condicao / Regra | CT01 | CT02 | CT03 |
|---|---|---|---|
| Relato preenchido | S | S | N |
| Relato contem palavra-chave de queda | S | S | - |
| Perguntas da triagem respondidas | N | S | - |
| Resultado esperado | Mostrar caso Queda e Passo 1 | Mostrar orientacao com acoes recomendadas | Bloquear analise sem relato |

| Caso | Combinacao testada | Resposta perceptivel do sistema |
|---|---|---|
| CT01 | Relato de queda informado antes de responder perguntas | Interface identifica o caso como Queda e mostra o primeiro passo da triagem |
| CT02 | Relato de queda com perguntas respondidas | Sistema conclui a triagem e mostra a area de orientacao com acoes recomendadas |
| CT03 | Relato vazio | Sistema nao inicia triagem sem relato |

#### Implementação Robot Framework + SeleniumLibrary

Arquivo: `tests/robot/bruno-ryan-triagem_publica.robot`.

O script não apenas abre a página. Ele executa interação real:

- Digitar relato de queda, enviar análise, responder cinco perguntas da triagem e validar a tela 'O que fazer agora'.
- Usa `Input Text`, `Click Element`, `Submit Form`, validação de elementos visíveis e mensagens/estado da tela.

Comando de execução:

```powershell
robot -d evidencias/robot/bruno-ryan-triagem_publica tests/robot/bruno-ryan-triagem_publica.robot
```

#### Relatório de resultados

| Caso | Resultado esperado | Resultado obtido | Status |
|---|---|---|---|
| CT01 | Interface identifica o caso como Queda e mostra o primeiro passo da triagem | Interface identifica o caso como Queda e mostra o primeiro passo da triagem | Aprovado |
| CT02 | Sistema conclui a triagem e mostra a area de orientacao com acoes recomendadas | Sistema conclui a triagem e mostra a area de orientacao com acoes recomendadas | Aprovado |

Arquivos de evidência:

| Arquivo | Link no repositório |
|---|---|
| report.html | `evidencias/robot/bruno-ryan-triagem_publica/report.html` |
| log.html | `evidencias/robot/bruno-ryan-triagem_publica/log.html` |
| output.xml | `evidencias/robot/bruno-ryan-triagem_publica/output.xml` |

### UI 2 - Finalização do fluxo anônimo

#### Modelagem - Partição de Equivalência

Entrada analisada: resposta da pergunta 'Você conseguiu ajuda?'. Partições: sim, nao e ausência de resposta.

| Caso | Classe de entrada/interacao | Dados ou condicao usada na tela | Resposta perceptivel do sistema |
|---|---|---|---|
| CT01 | Finalizacao antes da confirmacao de ajuda | Usuario chega a tela final depois de responder a triagem | Botao Sim da pergunta sobre ajuda fica disponivel |
| CT02 | Ajuda confirmada pelo usuario | Usuario clica em Sim na pergunta Voce conseguiu ajuda? | Fluxo anonimo e encerrado e a tela inicial volta a aparecer |

#### Implementação Robot Framework + SeleniumLibrary

Arquivo: `tests/robot/bruno-ryan-finalizacao_anonima.robot`.

O script não apenas abre a página. Ele executa interação real:

- Executar triagem pública até a finalização, clicar em Sim e validar retorno à tela inicial.
- Usa `Input Text`, `Click Element`, `Submit Form`, validação de elementos visíveis e mensagens/estado da tela.

Comando de execução:

```powershell
robot -d evidencias/robot/bruno-ryan-finalizacao_anonima tests/robot/bruno-ryan-finalizacao_anonima.robot
```

#### Relatório de resultados

| Caso | Resultado esperado | Resultado obtido | Status |
|---|---|---|---|
| CT01 | Botao Sim da pergunta sobre ajuda fica disponivel | Botao Sim da pergunta sobre ajuda fica disponivel | Aprovado |
| CT02 | Fluxo anonimo e encerrado e a tela inicial volta a aparecer | Fluxo anonimo e encerrado e a tela inicial volta a aparecer | Aprovado |

Arquivos de evidência:

| Arquivo | Link no repositório |
|---|---|
| report.html | `evidencias/robot/bruno-ryan-finalizacao_anonima/report.html` |
| log.html | `evidencias/robot/bruno-ryan-finalizacao_anonima/log.html` |
| output.xml | `evidencias/robot/bruno-ryan-finalizacao_anonima/output.xml` |
