# Plano de Qualidade

Este plano usa a ISO/IEC 25010 como referência para definir os atributos de qualidade mais importantes do SOS Idoso. Cada atributo foi dividido em subcaracterísticas, porque a norma não trata qualidade apenas como uma ideia geral. Por exemplo, usabilidade envolve aprendizagem, operação da interface, prevenção de erro e acessibilidade.

## Índice pretendido para os atributos de qualidade

| Atributo ISO/IEC 25010 | Subcaracterística avaliada | Índice pretendido |
|---|---|---|
| Adequação funcional | Completude funcional | 100% dos fluxos principais representados nos requisitos devem ter pelo menos um teste associado. |
| Adequação funcional | Correção funcional | 100% dos testes de aceite executados devem retornar o resultado esperado. |
| Usabilidade | Reconhecimento de adequação | O usuário deve identificar a ação principal da tela sem instrução externa. |
| Usabilidade | Aprendizagem | Uma pessoa do grupo deve conseguir repetir o fluxo testado seguindo apenas a interface. |
| Usabilidade | Operabilidade | Os fluxos críticos devem ser concluídos sem caminho confuso ou ação escondida. |
| Usabilidade | Proteção contra erro do usuário | Campos obrigatórios e entradas inválidas devem ser bloqueados ou indicados visualmente. |
| Usabilidade | Acessibilidade | Botões e campos principais devem ser acessíveis por seletores estáveis e texto visível. |
| Confiabilidade | Maturidade | Fluxos válidos testados não devem gerar erro inesperado. |
| Confiabilidade | Recuperabilidade | Após uma ação válida, o registro deve continuar visível ao recarregar ou consultar a área correspondente. |
| Segurança | Confidencialidade | Dados da área da equipe não devem aparecer para usuário sem sessão. |
| Segurança | Autenticidade | Ações restritas devem exigir login válido. |
| Segurança | Responsabilização | Registros importantes devem ficar vinculados ao usuário, idoso ou pedido relacionado. |
| Eficiência de desempenho | Comportamento temporal | 95% das ações principais devem responder em até 2 segundos no ambiente local. |
| Manutenibilidade | Testabilidade | Fluxos críticos devem ter scripts ou casos de teste documentados. |
| Manutenibilidade | Analisabilidade | Requisitos, riscos e testes devem estar rastreáveis na Wiki. |

## Justificativa dos atributos

| Atributo | Justificativa no projeto |
|---|---|
| Adequação funcional | O sistema precisa cumprir os comportamentos essenciais: triagem, cadastro de idoso, histórico, pedido médico, resposta médica e controle de sessão. |
| Usabilidade | O produto pode ser usado em situação de urgência. A pessoa precisa entender rapidamente onde clicar, o que preencher e qual orientação recebeu. |
| Confiabilidade | Ocorrências, pedidos e mensagens médicas não podem desaparecer depois de registrados. |
| Segurança | O sistema guarda dados de idosos, ocorrências e pedidos médicos, então precisa controlar sessão, perfil e acesso. |
| Eficiência de desempenho | Em um fluxo de emergência, a orientação precisa aparecer sem demora perceptível. |
| Manutenibilidade | O projeto tem várias regras de triagem, risco e teste; por isso precisa ser fácil conferir onde cada requisito foi validado. |

## Metas, métricas e metodologia de validação

| Atributo | Subcaracterística | Meta mensurável | Métrica | Como validar | Critério de aprovação |
|---|---|---|---|---|---|
| Adequação funcional | Completude funcional | Todos os requisitos funcionais principais devem ter teste de aceite ou teste prático relacionado | Percentual de requisitos com teste vinculado | Conferir a página de requisitos, a matriz de rastreabilidade e as páginas de teste | 100% dos requisitos principais aparecem na rastreabilidade |
| Adequação funcional | Correção funcional | O sistema deve produzir a resposta esperada nos fluxos testados | Taxa de testes aprovados | Executar Postman e Robot Framework | 100% dos testes planejados para a entrega aprovados |
| Usabilidade | Reconhecimento de adequação | A tela inicial deve deixar claro o início da triagem e o acesso da equipe | Presença de chamada principal, campo de relato e botão de acesso | Abrir a tela inicial no navegador e verificar os elementos visíveis | Usuário encontra a triagem e o login sem instrução externa |
| Usabilidade | Aprendizagem | O fluxo de triagem deve ser repetível por alguém que viu a tela uma vez | Quantidade de dúvidas ou interrupções durante execução manual | Uma pessoa executa o fluxo de triagem usando apenas os textos da interface | Fluxo concluído sem ajuda externa |
| Usabilidade | Operabilidade | As tarefas críticas devem ter caminho direto | Número de interações principais até concluir a tarefa | Observar os scripts Robot e executar manualmente triagem, cadastro e pedido médico | Fluxo concluído sem voltar páginas ou procurar ação escondida |
| Usabilidade | Proteção contra erro do usuário | Campos obrigatórios devem impedir envio vazio ou inválido | Número de validações visuais funcionando | Executar testes de interface com senha curta, contato vazio, telefone vazio e mensagem vazia | Campo inválido bloqueia o envio ou recebe foco de erro |
| Usabilidade | Acessibilidade | Elementos principais devem ter texto ou seletor estável para automação | Percentual de botões/campos usados nos testes com seletor confiável | Conferir scripts Robot e HTML da interface | Ações principais são encontradas por texto, id, name ou data attribute |
| Confiabilidade | Maturidade | Fluxos válidos não devem quebrar durante uso normal | Quantidade de erros inesperados nos testes | Rodar a suíte Robot completa | 0 falhas inesperadas nos fluxos válidos |
| Confiabilidade | Recuperabilidade | Registros criados devem continuar disponíveis depois da ação | Registro visível em histórico, painel ou resposta da API | Criar idoso, ocorrência, pedido ou mensagem e consultar em seguida | Registro aparece na tela ou no retorno da API |
| Segurança | Confidencialidade | Área logada não deve continuar disponível depois do logout | Presença/ausência de botões da área autenticada | Executar teste de logout e verificar desaparecimento do botão Sair | Botão Sair e ações autenticadas não aparecem após logout |
| Segurança | Autenticidade | Ações restritas devem exigir sessão válida | Status 401/403 ou bloqueio visual | Testar endpoints e interface sem sessão ou com perfil incorreto | 100% dos bloqueios esperados funcionam |
| Segurança | Responsabilização | Ocorrências e pedidos devem manter vínculo com idoso, sessão ou pedido | Existência de identificador relacionado no registro | Conferir payloads, respostas da API e telas de histórico/pedido | Registro criado aparece associado ao contexto correto |
| Eficiência de desempenho | Comportamento temporal | Ações principais devem responder em até 2 segundos localmente | Tempo de resposta no Postman/navegador | Medir requisições principais e carregamento dos fluxos no ambiente local | 95% das ações medidas ficam em até 2 segundos |
| Manutenibilidade | Testabilidade | Cada fluxo crítico deve ter script ou caso de teste documentado | Quantidade de fluxos com arquivo Robot/Postman ou página de modelagem | Conferir repositório, Wiki e evidências | Todo fluxo crítico possui referência de teste |
| Manutenibilidade | Analisabilidade | Requisito, modo de falha e teste devem poder ser relacionados | Cobertura da matriz de rastreabilidade | Conferir página Monitoramento: Rastreabilidade | Testes de aceite e controle aparecem ligados aos requisitos e modos de falha |

## Ferramentas e procedimentos

| Ferramenta/procedimento | Uso |
|---|---|
| Postman | Executar endpoints, conferir status code, payload e mensagens de erro. |
| Robot Framework + SeleniumLibrary | Automatizar interação real com a interface. |
| GitHub Wiki | Registrar requisitos, FMEA, rastreabilidade, modelagem e relatórios. |
| GitHub Repository | Versionar código, scripts, collections e evidências. |
| Navegador Chrome | Conferir comportamento visual e fluxo de usuário. |

## Métodos recomendáveis não viáveis na disciplina

| Método | Como seria aplicado em cenário real |
|---|---|
| Teste formal com usuários idosos e familiares | Avaliar tempo de conclusão, dúvidas, erros de preenchimento e compreensão das orientações. |
| Avaliação de acessibilidade completa | Aplicar WCAG com leitor de tela, contraste, navegação por teclado e validação com usuários com deficiência. |
| Teste de carga | Usar k6 ou JMeter para simular muitos usuários consultando triagem e abrindo pedidos ao mesmo tempo. |
| Auditoria de segurança | Revisar autenticação, cookies, controle de acesso, exposição de dados sensíveis e trilhas de auditoria. |
| Monitoramento em produção | Usar logs, métricas e alertas para acompanhar erros, disponibilidade e tempo de resposta. |
| Validação clínica | Profissionais de saúde revisariam as orientações de primeiros socorros antes de uso real. |
