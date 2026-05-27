# Plano de Qualidade

Este plano foi elaborado com base no modelo de qualidade da ISO/IEC 25010, selecionando atributos relevantes para o sistema SOS Idoso.

## Índice Pretendido de Qualidade

| Atributo | Meta |
|---|---|
| Adequação funcional | 100% dos fluxos principais testados |
| Confiabilidade | Ausência de perda de registros nos testes executados |
| Usabilidade | Fluxos principais concluídos com poucos passos e mensagens claras |
| Eficiência de desempenho | Resposta das ações principais em até 2 segundos em ambiente local |
| Segurança | Acesso autenticado exigido para dados de idosos e ocorrências |
| Manutenibilidade | Código organizado em módulos e funções de responsabilidade clara |
| Portabilidade | Funcionamento em navegador desktop e layout responsivo |

## Atributos Relevantes e Justificativa

| Atributo ISO/IEC 25010 | Justificativa |
|---|---|
| Adequação funcional | O sistema precisa entregar corretamente triagem, cadastro, histórico e pedidos médicos. |
| Confiabilidade | Registros de ocorrência e pedidos médicos não podem desaparecer ou ficar inconsistentes. |
| Usabilidade | Usuários em situação de emergência precisam entender rapidamente o que fazer. |
| Eficiência de desempenho | A orientação precisa aparecer rapidamente, principalmente em contexto de risco. |
| Segurança | Dados de idosos, históricos e pedidos médicos exigem controle de acesso. |
| Manutenibilidade | As regras de triagem e os fluxos podem precisar de atualização durante a evolução do produto. |
| Portabilidade | O sistema deve funcionar em desktop e dispositivos móveis. |

## Metas Quantitativas ou Critérios Mensuráveis

| Atributo | Critério mensurável |
|---|---|
| Adequação funcional | 100% dos endpoints e fluxos testados devem retornar resultado esperado nos testes definidos. |
| Confiabilidade | 0 falhas de persistência nos testes de cadastro, ocorrência e pedido médico. |
| Usabilidade | Mensagens de erro/sucesso devem aparecer em todos os fluxos com validação. |
| Eficiência de desempenho | Requisições principais devem responder em até 2 segundos em ambiente local. |
| Segurança | 100% das ações restritas devem exigir sessão autenticada e perfil autorizado. |
| Manutenibilidade | Alterações de validação devem ocorrer em arquivos/funções localizáveis sem duplicação excessiva. |
| Portabilidade | Interface deve permanecer utilizável em largura desktop e mobile. |

## Metodologia para Validação do Índice Obtido

O índice será validado por meio de testes de API, testes automatizados de interface com Robot Framework, revisão das páginas da Wiki e conferência dos relatórios de execução.

| Atributo | Forma de validação |
|---|---|
| Adequação funcional | Collections Postman e scripts Robot. |
| Confiabilidade | Relatórios de execução e respostas obtidas nos endpoints. |
| Usabilidade | Testes de interface e verificação de mensagens na tela. |
| Eficiência de desempenho | Observação do tempo de resposta em execução local. |
| Segurança | Testes de acesso autenticado, logout e perfis autorizados. |
| Manutenibilidade | Revisão da organização dos arquivos e contribuições do grupo. |
| Portabilidade | Execução no navegador e verificação visual em telas diferentes. |

## Métricas Utilizadas

| Métrica | Como medir |
|---|---|
| Taxa de testes aprovados | Total de testes aprovados dividido pelo total executado. |
| Quantidade de falhas controladas | Modos de falha FMEA cobertos por testes de controle. |
| Tempo de resposta | Observação ou ferramenta de rede do navegador/Postman. |
| Cobertura de requisitos | Matriz de rastreabilidade entre testes e requisitos. |
| Cobertura de falhas | Matriz de rastreabilidade entre testes e modos de falha. |
| Clareza de mensagens | Verificação das mensagens exibidas ao usuário nos testes. |

## Ferramentas ou Procedimentos de Medição

| Ferramenta / procedimento | Uso |
|---|---|
| Postman | Execução e validação dos testes de API. |
| Robot Framework + SeleniumLibrary | Execução dos testes automatizados de interface. |
| GitHub Wiki | Registro da documentação, modelagens, FMEA e rastreabilidade. |
| GitHub Repository | Versionamento do código, scripts e evidências. |
| Navegador Chrome | Execução visual dos fluxos testados. |

## Métodos Recomendáveis Não Viáveis na Disciplina

| Método | Como seria aplicado em cenário real |
|---|---|
| Teste de carga com muitos usuários simultâneos | Ferramentas como JMeter ou k6 simulariam grande volume de acessos à triagem e aos pedidos médicos. |
| Auditoria externa de segurança | Especialistas avaliariam autenticação, sessão, exposição de dados e permissões. |
| Teste formal com usuários idosos | Um grupo representativo executaria tarefas reais enquanto seriam medidos tempo, erros e satisfação. |
| Monitoramento contínuo em produção | Ferramentas como Datadog, New Relic ou Grafana acompanhariam disponibilidade, tempo de resposta e erros. |
| Validação clínica profissional | Profissionais de saúde revisariam periodicamente as orientações de primeiros socorros. |
