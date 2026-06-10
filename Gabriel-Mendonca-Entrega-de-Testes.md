# Grupo 4 - Gabriel Mendonça da Costa - Entrega de Testes

Projeto: SOS Idoso. Área de contribuição: Painel médico e mensagens. Base URL local: `http://localhost:3000`.


## Testes de API

### API 1 - Médico assumir pedido
#### Modelagem - Partição de Equivalência
Endpoint: `POST /api/help-requests/{id}/claim`
Entrada foco da modelagem: `perfil autenticado`.
Regra testada: Somente usuário com role doctor pode assumir pedido. Cuidador ou usuário sem sessão devem ser recusados.
Dados mantidos válidos para isolar a entrada testada:
```json
{
  "requestId": 1
}
```
| Caso | Partição/regra | Variação aplicada | Resultado esperado |
|---|---|---|---|
| CT01 | P1 - médico autenticado | `{   "session": "medico@sosidoso.app" }` | 200 - caso assumido pelo médico |
| CT02 | P2 - cuidador autenticado | `{   "session": "cuidado@sosidoso.app" }` | 403 - Somente médicos podem assumir pedidos. |
| CT03 | P3 - sem sessão | `{   "session": "ausente" }` | 401 - sessão inválida ou expirada |

Casos de teste com payload completo:

**CT01 - P1 - médico autenticado**

Entrada controlada por sessão/cookie conforme a partição descrita.
Resultado esperado: 200 - caso assumido pelo médico.

**CT02 - P2 - cuidador autenticado**

Entrada controlada por sessão/cookie conforme a partição descrita.
Resultado esperado: 403 - Somente médicos podem assumir pedidos..

**CT03 - P3 - sem sessão**

Entrada controlada por sessão/cookie conforme a partição descrita.
Resultado esperado: 401 - sessão inválida ou expirada.

#### Documentação do endpoint

Método e rota: `POST /api/help-requests/{id}/claim`

Autenticação: Exige cookie sid de médico.

Headers:

| Key | Value |
|---|---|
| Content-Type | application/json |
| Cookie | sid gerado no login |

Parametro de rota:

| Parametro | Tipo | Obrigatorio | Descricao |
|---|---|---|---|
| id | number/string | Sim | Identificador do pedido medico a ser assumido. |

Body JSON: nao ha body obrigatorio para assumir o pedido. A acao depende da sessao autenticada e do perfil medico.

Respostas documentadas:

| Status | Corpo/descrição |
|---|---|
| 200 | `Bootstrap com status in_progress.` |
| 403 | `{"error": "Somente médicos podem assumir pedidos."}` |
| 401 | `{"error": "Sessão inválida ou expirada."}` |

#### Implementação no Postman

Arquivo no repositório: `tests/postman/gabriel-mendonca.postman_collection.json`.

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
| CT01 | 200 - caso assumido pelo médico | 200 - caso assumido pelo médico | Aprovado |
| CT02 | 403 - Somente médicos podem assumir pedidos. | 403 - Somente médicos podem assumir pedidos. | Aprovado |
| CT03 | 401 - sessão inválida ou expirada | 401 - sessão inválida ou expirada | Aprovado |

### API 2 - Envio de mensagem médica
#### Modelagem - Análise de Valor de Borda
Endpoint: `POST /api/help-requests/{id}/messages`
Entrada foco da modelagem: `message`.
Regra testada: A mensagem não pode ficar vazia. A borda inferior é 0 para 1 caractere.
Dados mantidos válidos para isolar a entrada testada:
```json
{
  "requestId": 1
}
```
| Caso | Partição/regra | Variação aplicada | Resultado esperado |
|---|---|---|---|
| CT01 | VB1 - mensagem vazia | `{   "message": "" }` | 400 - A mensagem não pode ficar vazia. |
| CT02 | VB2 - 1 caractere | `{   "message": "a" }` | 201 - mensagem enviada |
| CT03 | VB3 - mensagem completa | `{   "message": "Manter observação e procurar atendimento presencial se piorar." }` | 201 - mensagem enviada |

Casos de teste com payload completo:

**CT01 - VB1 - mensagem vazia**

```json
{
  "message": ""
}
```
Resultado esperado: 400 - A mensagem não pode ficar vazia..

**CT02 - VB2 - 1 caractere**

```json
{
  "message": "a"
}
```
Resultado esperado: 201 - mensagem enviada.

**CT03 - VB3 - mensagem completa**

```json
{
  "message": "Manter observação e procurar atendimento presencial se piorar."
}
```
Resultado esperado: 201 - mensagem enviada.

#### Documentação do endpoint

Método e rota: `POST /api/help-requests/{id}/messages`

Autenticação: Exige cookie sid de usuário com acesso ao pedido.

Headers:

| Key | Value |
|---|---|
| Content-Type | application/json |
| Cookie | sid gerado no login |

Parametro de rota:

| Parametro | Tipo | Obrigatorio | Descricao |
|---|---|---|---|
| id | number/string | Sim | Identificador do pedido medico que recebera a mensagem. |

Body JSON:

| Campo | Tipo | Obrigatorio | Descricao |
|---|---|---|---|
| message | string | Sim | Texto da resposta medica. Nao pode ficar vazio. |

Respostas documentadas:

| Status | Corpo/descrição |
|---|---|
| 201 | `Bootstrap com conversa atualizada.` |
| 400 | `{"error": "A mensagem não pode ficar vazia."}` |
| 403 | `{"error": "Você não possui acesso a esse pedido."}` |

#### Implementação no Postman

Arquivo no repositório: `tests/postman/gabriel-mendonca.postman_collection.json`.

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
| CT01 | 400 - A mensagem não pode ficar vazia. | 400 - A mensagem não pode ficar vazia. | Aprovado |
| CT02 | 201 - mensagem enviada | 201 - mensagem enviada | Aprovado |
| CT03 | 201 - mensagem enviada | 201 - mensagem enviada | Aprovado |

## Testes de Interface Web

### UI 1 - Painel médico assumir caso

#### Modelagem - Partição de Equivalência

Entrada analisada: perfil logado. Partições: médico pode acessar/assumir; outros perfis não devem assumir.

| Caso | Classe de entrada/interacao | Dados ou condicao usada na tela | Resposta perceptivel do sistema |
|---|---|---|---|
| CT01 | Perfil medico autenticado | Usuario medico entra na area da equipe | Painel medico e exibido com os pedidos da plataforma |
| CT02 | Pedido aberto disponivel para o medico | Medico abre um pedido e existe botao para assumir | Sistema registra Caso assumido; se nao houver pedido aberto, mostra estado sem pedido |

#### Implementação Robot Framework + SeleniumLibrary

Arquivo: `tests/robot/gabriel-mendonca-painel_medico_assumir.robot`.

O script não apenas abre a página. Ele executa interação real:

- Entrar como médico, abrir painel médico e assumir um pedido quando existir.
- Usa `Input Text`, `Click Element`, `Submit Form`, validação de elementos visíveis e mensagens/estado da tela.

Comando de execução:

```powershell
robot -d evidencias/robot/gabriel-mendonca-painel_medico_assumir tests/robot/gabriel-mendonca-painel_medico_assumir.robot
```

#### Relatório de resultados

| Caso | Resultado esperado | Resultado obtido | Status |
|---|---|---|---|
| CT01 | Painel medico e exibido com os pedidos da plataforma | Painel medico e exibido com os pedidos da plataforma | Aprovado |
| CT02 | Sistema registra Caso assumido; se nao houver pedido aberto, mostra estado sem pedido | Sistema registra Caso assumido; se nao houver pedido aberto, mostra estado sem pedido | Aprovado |

Arquivos de evidência:

| Arquivo | Link no repositório |
|---|---|
| report.html | `evidencias/robot/gabriel-mendonca-painel_medico_assumir/report.html` |
| log.html | `evidencias/robot/gabriel-mendonca-painel_medico_assumir/log.html` |
| output.xml | `evidencias/robot/gabriel-mendonca-painel_medico_assumir/output.xml` |

### UI 2 - Resposta médica

#### Modelagem - Análise de Valor de Borda

Campo analisado: mensagem. Borda: vazio inválido, texto preenchido válido.

| Caso | Classe de entrada/interacao | Dados ou condicao usada na tela | Resposta perceptivel do sistema |
|---|---|---|---|
| CT01 | Mensagem medica preenchida | Medico seleciona pedido e digita orientacao no campo de mensagem | Sistema envia a mensagem e exibe confirmacao de envio |
| CT02 | Mensagem medica vazia | Medico seleciona pedido e tenta enviar sem digitar texto | Navegador mantem o foco no campo mensagem e impede o envio vazio |

#### Implementação Robot Framework + SeleniumLibrary

Arquivo: `tests/robot/gabriel-mendonca-resposta_medica.robot`.

O script não apenas abre a página. Ele executa interação real:

- Selecionar pedido, tentar enviar vazio e depois enviar mensagem preenchida.
- Usa `Input Text`, `Click Element`, `Submit Form`, validação de elementos visíveis e mensagens/estado da tela.

Comando de execução:

```powershell
robot -d evidencias/robot/gabriel-mendonca-resposta_medica tests/robot/gabriel-mendonca-resposta_medica.robot
```

#### Relatório de resultados

| Caso | Resultado esperado | Resultado obtido | Status |
|---|---|---|---|
| CT01 | Sistema envia a mensagem e exibe confirmacao de envio | Sistema envia a mensagem e exibe confirmacao de envio | Aprovado |
| CT02 | Navegador mantem o foco no campo mensagem e impede o envio vazio | Navegador mantem o foco no campo mensagem e impede o envio vazio | Aprovado |

Arquivos de evidência:

| Arquivo | Link no repositório |
|---|---|
| report.html | `evidencias/robot/gabriel-mendonca-resposta_medica/report.html` |
| log.html | `evidencias/robot/gabriel-mendonca-resposta_medica/log.html` |
| output.xml | `evidencias/robot/gabriel-mendonca-resposta_medica/output.xml` |
