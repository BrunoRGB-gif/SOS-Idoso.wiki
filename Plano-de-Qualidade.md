# Plano de Qualidade

Este plano usa a ISO/IEC 25010 como referência e define metas mensuráveis para os atributos mais relevantes do SOS Idoso.

## Índice pretendido para os atributos de qualidade

| Atributo ISO/IEC 25010 | Subcaracterística usada | Índice pretendido |
|---|---|---|
| Adequação funcional | Completude e correção funcional | 100% dos fluxos críticos cobertos por teste de API ou interface. |
| Usabilidade | Operabilidade e proteção contra erro do usuário | 90% das tarefas testadas devem ser concluídas sem ajuda externa. |
| Confiabilidade | Maturidade e recuperabilidade | 0 perda de registro nos testes de cadastro, ocorrência, pedido e mensagem. |
| Segurança | Confidencialidade e autenticidade | 100% das ações restritas devem exigir sessão e perfil autorizado. |
| Eficiência de desempenho | Comportamento temporal | 95% das ações testadas devem responder em até 2 segundos no ambiente local. |
| Manutenibilidade | Analisabilidade e testabilidade | 100% dos fluxos avaliados devem ter script de teste ou documentação de validação associada. |

## Justificativa dos atributos

| Atributo | Justificativa no projeto |
|---|---|
| Adequação funcional | O sistema precisa entregar triagem, cadastro de idoso, histórico e pedido médico conforme as regras. |
| Usabilidade | O usuário pode estar em situação de urgência e precisa entender rapidamente o que fazer. |
| Confiabilidade | Ocorrências e pedidos médicos não podem sumir ou ficar incompletos. |
| Segurança | Dados de idosos e pedidos médicos são sensíveis e exigem controle de acesso. |
| Eficiência de desempenho | Orientações de emergência precisam aparecer sem demora perceptível. |
| Manutenibilidade | As regras de triagem e os testes devem ser fáceis de revisar quando o produto evoluir. |

## Metas, métricas e metodologia de validação

| Atributo | Meta mensurável | Métrica | Como validar | Critério de aprovação |
|---|---|---|---|---|
| Adequação funcional | 24/24 testes de interface aprovados e endpoints principais com respostas esperadas | Taxa de aprovação de testes | Executar Robot Framework e collections Postman | 100% dos testes planejados aprovados |
| Usabilidade | Tarefas críticas com até 5 interações principais | Número de cliques/envios até concluir fluxo | Observar scripts Robot e fluxo manual | Usuário consegue iniciar triagem, cadastrar idoso ou pedir ajuda sem caminho confuso |
| Confiabilidade | Nenhum registro válido perdido após cadastro/salvamento | Registro aparece no bootstrap, histórico ou painel após ação | Comparar resposta da API e tela após operação | Registro criado aparece na tela ou resposta |
| Segurança | Ações restritas retornam 401/403 quando não autorizadas | Percentual de bloqueios corretos | Testar endpoints sem sessão, com cuidador e com médico | 100% dos bloqueios esperados funcionando |
| Eficiência de desempenho | Resposta local até 2 segundos em 95% das ações testadas | Tempo de resposta observado no Postman/navegador | Medir tempo de requisição e carregamento local | Ação principal não ultrapassa 2 segundos na execução local |
| Manutenibilidade | Cada fluxo testado possui arquivo Robot/Postman e página de documentação | Rastreabilidade entre requisito, falha e teste | Conferir Wiki, scripts e matriz de rastreabilidade | Todo fluxo crítico possui referência de teste |

## Ferramentas e procedimentos

| Ferramenta/procedimento | Uso |
|---|---|
| Postman | Executar endpoints, status code, payload e mensagens de erro. |
| Robot Framework + SeleniumLibrary | Automatizar interação real com a interface. |
| GitHub Wiki | Registrar requisitos, FMEA, rastreabilidade, modelagem e relatórios. |
| GitHub Repository | Versionar código, scripts, collections e evidências. |
| Navegador Chrome | Conferir comportamento visual e fluxo de usuário. |

## Métodos recomendáveis não viáveis na disciplina

| Método | Como seria aplicado em cenário real |
|---|---|
| Teste de carga | Usar k6/JMeter para simular muitos usuários consultando triagem e abrindo pedidos. |
| Auditoria de segurança | Revisar autenticação, cookies, controle de acesso e exposição de dados sensíveis. |
| Teste formal com usuários idosos/familiares | Medir tempo, erros e compreensão das orientações em tarefas reais. |
| Monitoramento em produção | Usar logs, métricas e alertas para acompanhar erros, disponibilidade e tempo de resposta. |
| Validação clínica | Profissionais de saúde revisariam as orientações de primeiros socorros antes de uso real. |
