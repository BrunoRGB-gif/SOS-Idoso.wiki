# Requisitos Funcionais (RF)# Requisitos Funcionais (RF)

## RF1 - Consulta de instruções de primeiros socorros
- **Classificação**: Funcional  
- **Prioridade**: Alta  
- **Referência**: RdN1, HU1  
- **Descrição**: O sistema deve permitir que qualquer usuário consulte instruções de primeiros socorros de forma rápida e validada.  
- **Critério de Aceitação (Gherkin)**:  
Dado que o usuário acessa o sistema  
Quando ele seleciona “Engasgo”  
Então o sistema deve exibir instruções passo a passo validadas por profissionais  

---

## RF2 - Registro de ocorrência
- **Classificação**: Funcional  
- **Prioridade**: Alta  
- **Referência**: RdN2, HU2  
- **Descrição**: O sistema deve permitir que cuidadores cadastrados registrem ocorrências de primeiros socorros.  
- **Critério de Aceitação (Gherkin)**:  
Dado que o cuidador acessa o sistema  
Quando ele informa que ocorreu uma queda  
Então o sistema deve salvar o registro associado ao idoso  

---

## RF3 - Histórico de ocorrências
- **Classificação**: Funcional  
- **Prioridade**: Média  
- **Referência**: RdN3, HU3  
- **Descrição**: O sistema deve disponibilizar um histórico de ocorrências para médicos e cuidadores autorizados.  
- **Critério de Aceitação (Gherkin)**:  
Dado que o médico acessa o painel  
Quando ele consulta o histórico de um idoso  
Então o sistema deve exibir todas as ocorrências registradas  

---

## RF4 - Acesso simplificado
- **Classificação**: Funcional  
- **Prioridade**: Média  
- **Referência**: RdN5, HU4  
- **Descrição**: O sistema deve oferecer uma interface simplificada para idosos acessarem instruções básicas sem login.  
- **Critério de Aceitação (Gherkin)**:  
Dado que o idoso acessa o sistema  
Quando ele abre a tela inicial  
Então o sistema deve mostrar instruções básicas de primeiros socorros sem exigir login  

