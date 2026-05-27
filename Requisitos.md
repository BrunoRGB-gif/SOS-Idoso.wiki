# Requisitos

## RF1 - Consulta de orientações de primeiros socorros

- **Classificação**: Funcional
- **Prioridade**: Alta
- **Referência**: RdN1, RdN4, HU1, HU4
- **Descrição**: O sistema deve permitir que qualquer usuário consulte orientações de primeiros socorros de forma rápida, pública e sem login.
- **Critério de aceitação (Gherkin)**:

```gherkin
Dado que o usuário acessa a tela inicial
Quando ele seleciona uma situação de emergência
Então o sistema deve exibir orientações iniciais compatíveis com a situação escolhida
```

---

## RF2 - Cadastro e autenticação de usuário

- **Classificação**: Funcional
- **Prioridade**: Alta
- **Referência**: RdN2, RdN7
- **Descrição**: O sistema deve permitir cadastro, login e logout de usuários da rede de cuidado.
- **Critério de aceitação (Gherkin)**:

```gherkin
Dado que o usuário possui credenciais válidas
Quando ele realiza login
Então o sistema deve abrir a área autenticada correspondente ao seu perfil
```

---

## RF3 - Cadastro de idoso

- **Classificação**: Funcional
- **Prioridade**: Alta
- **Referência**: RdN3, HU2
- **Descrição**: O sistema deve permitir que usuários autorizados cadastrem e atualizem dados de idosos.
- **Critério de aceitação (Gherkin)**:

```gherkin
Dado que o cuidador está autenticado
Quando ele informa nome, idade e contato de emergência do idoso
Então o sistema deve salvar o perfil do idoso
```

---

## RF4 - Registro de ocorrência

- **Classificação**: Funcional
- **Prioridade**: Alta
- **Referência**: RdN2, RdN3, HU2
- **Descrição**: O sistema deve permitir que usuários autenticados registrem ocorrências vinculadas ao idoso.
- **Critério de aceitação (Gherkin)**:

```gherkin
Dado que o cuidador está autenticado e selecionou um idoso
Quando ele registra uma ocorrência com sintomas e ações realizadas
Então o sistema deve salvar a ocorrência no histórico do idoso
```

---

## RF5 - Consulta de histórico

- **Classificação**: Funcional
- **Prioridade**: Média
- **Referência**: RdN3, HU3
- **Descrição**: O sistema deve disponibilizar histórico de ocorrências para usuários autorizados.
- **Critério de aceitação (Gherkin)**:

```gherkin
Dado que o usuário autorizado acessa o painel
Quando ele consulta o histórico de um idoso
Então o sistema deve listar as ocorrências registradas para aquele idoso
```

---

## RF6 - Pedido de ajuda médica

- **Classificação**: Funcional
- **Prioridade**: Alta
- **Referência**: RdN6, RdN7, HU5
- **Descrição**: O sistema deve permitir abertura, acompanhamento e resposta de pedidos médicos.
- **Critério de aceitação (Gherkin)**:

```gherkin
Dado que o cuidador descreve uma situação que exige acompanhamento médico
Quando ele abre um pedido médico
Então o sistema deve registrar o pedido e disponibilizá-lo ao painel médico
```

---

## RNF1 - Usabilidade

- **Classificação**: Não funcional
- **Prioridade**: Alta
- **Referência**: RdN5, HU4
- **Descrição**: A interface deve apresentar linguagem simples, botões claros e fluxo adequado para uso em situações de urgência.
- **Critério de aceitação (Gherkin)**:

```gherkin
Dado que o usuário acessa o sistema em um dispositivo móvel
Quando ele visualiza a tela inicial
Então as ações principais devem estar visíveis e utilizáveis sem sobreposição de elementos
```

---

## RNF2 - Segurança

- **Classificação**: Não funcional
- **Prioridade**: Alta
- **Referência**: RdN2, RdN3, RdN7
- **Descrição**: Dados de idosos, ocorrências e pedidos médicos devem ser acessados apenas por usuários autenticados e autorizados.
- **Critério de aceitação (Gherkin)**:

```gherkin
Dado que um usuário não autenticado tenta acessar uma ação restrita
Quando a requisição é enviada
Então o sistema deve negar o acesso e informar sessão inválida ou expirada
```
