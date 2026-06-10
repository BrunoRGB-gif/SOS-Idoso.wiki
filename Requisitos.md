# Requisitos

## RF1 - Consulta de orientações de primeiros socorros

- **Classificação**: Funcional
- **Prioridade**: Alta
- **Referência**: RdN1, RdN4, HU1, HU4
- **Descrição**: O sistema deve permitir que qualquer usuário consulte orientações de primeiros socorros sem login.
- **Critério de aceitação (Gherkin)**:

```gherkin
Dado que o usuário está na tela inicial pública do SOS Idoso
Quando ele digita um relato de queda e aciona a análise
Então o sistema exibe a triagem do caso Queda e, ao final, mostra orientações de primeiros socorros perceptíveis na tela
```

---

## RF2 - Cadastro e autenticação de usuário

- **Classificação**: Funcional
- **Prioridade**: Alta
- **Referência**: RdN2, RdN7
- **Descrição**: O sistema deve permitir cadastro, login e logout de usuários da rede de cuidado.
- **Critério de aceitação (Gherkin)**:

```gherkin
Dado que o usuário está na tela de login da área da equipe
Quando ele informa e-mail e senha válidos e clica em Entrar
Então o sistema abre a área autenticada e mostra as ações disponíveis para o perfil logado
```

---

## RF3 - Cadastro de idoso

- **Classificação**: Funcional
- **Prioridade**: Alta
- **Referência**: RdN3, HU2
- **Descrição**: O sistema deve permitir que usuários autorizados cadastrem e atualizem dados de idosos.
- **Critério de aceitação (Gherkin)**:

```gherkin
Dado que um familiar autenticado está na tela Adicionar idoso
Quando ele preenche nome, idade e contato de emergência e clica em Salvar
Então o sistema mostra o idoso cadastrado na área da equipe
```

---

## RF4 - Registro de ocorrência

- **Classificação**: Funcional
- **Prioridade**: Alta
- **Referência**: RdN2, RdN3, HU2
- **Descrição**: O sistema deve permitir que usuários autenticados registrem ocorrências vinculadas ao idoso.
- **Critério de aceitação (Gherkin)**:

```gherkin
Dado que um familiar autenticado possui um idoso cadastrado e concluiu a triagem
Quando ele marca que ainda não conseguiu ajuda e clica em Salvar ocorrência
Então o sistema registra a ocorrência e mostra o histórico do idoso
```

---

## RF5 - Consulta de histórico

- **Classificação**: Funcional
- **Prioridade**: Média
- **Referência**: RdN3, HU3
- **Descrição**: O sistema deve disponibilizar histórico de ocorrências para usuários autorizados.
- **Critério de aceitação (Gherkin)**:

```gherkin
Dado que o usuário autenticado está na área da equipe
Quando ele clica em Histórico
Então o sistema lista as ocorrências do idoso selecionado ou informa que não há registros
```

---

## RF6 - Pedido de ajuda médica

- **Classificação**: Funcional
- **Prioridade**: Alta
- **Referência**: RdN6, RdN7, HU5
- **Descrição**: O sistema deve permitir abertura, acompanhamento e resposta de pedidos médicos.
- **Critério de aceitação (Gherkin)**:

```gherkin
Dado que um familiar autenticado concluiu a triagem de um idoso
Quando ele marca que ainda não conseguiu ajuda e clica em Pedir ajuda médica
Então o sistema cria o pedido e o disponibiliza na fila do painel médico
```

---

## RNF1 - Usabilidade

- **Classificação**: Não funcional
- **Prioridade**: Alta
- **Referência**: RdN5, HU4
- **Descrição**: A interface deve apresentar linguagem simples, botões claros e fluxo adequado para uso em situação de urgência.
- **Critério de aceitação (Gherkin)**:

```gherkin
Dado que o usuário está usando o sistema em navegador desktop ou mobile
Quando ele visualiza a tela inicial e a triagem
Então as ações principais aparecem visíveis, sem sobreposição e com texto compreensível
```

---

## RNF2 - Segurança

- **Classificação**: Não funcional
- **Prioridade**: Alta
- **Referência**: RdN2, RdN3, RdN7
- **Descrição**: Dados de idosos, ocorrências e pedidos médicos devem ser acessados apenas por usuários autenticados e autorizados.
- **Critério de aceitação (Gherkin)**:

```gherkin
Dado que não existe sessão autenticada válida
Quando uma requisição restrita é enviada para dados de idoso, ocorrência ou pedido
Então o sistema nega o acesso com mensagem de sessão inválida ou permissão insuficiente
```

---
