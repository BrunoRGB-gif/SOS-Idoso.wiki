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
| Usabilidade | Reconhecimento de adequação | Pelo menos 90% dos participantes devem identificar onde iniciar a triagem e onde acessar a área da equipe | Percentual de participantes que apontam corretamente a ação principal da tela | Aplicar teste orientado com usuários convidados, sem explicar previamente onde clicar | 90% ou mais identificam a ação correta sem ajuda |
| Usabilidade | Aprendizagem | Pelo menos 80% dos participantes devem repetir o fluxo de triagem depois de uma primeira execução | Percentual de participantes que repetem o fluxo sem ajuda externa | Fazer duas rodadas com o mesmo participante: primeira assistida apenas por leitura da tela e segunda sem orientação | 80% ou mais concluem a segunda rodada sem ajuda |
| Usabilidade | Operabilidade | Pelo menos 90% dos participantes devem concluir triagem, cadastro de idoso ou pedido médico sem se perder no caminho | Taxa de conclusão da tarefa e número de pedidos de ajuda | Executar roteiro de tarefas com observação, registrando sucesso, falha, tempo e dúvidas | 90% ou mais concluem a tarefa proposta |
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

## Protocolo de validação das metas

Para saber se as metas foram realmente atingidas, o grupo usaria três formas de validação: teste automatizado, teste manual orientado e feedback dos usuários. No contexto da disciplina, a execução completa com usuários reais pode ser simulada com colegas, familiares ou integrantes de outro grupo. Em um cenário real, seria liberada uma versão beta controlada do produto para familiares, cuidadores e profissionais de saúde convidados.

### Teste orientado de usabilidade

| Item | Procedimento |
|---|---|
| Participantes | Pelo menos 5 pessoas convidadas para usar o sistema sem treinamento técnico. Em cenário real, incluir familiares de idosos, cuidadores e profissionais de saúde. |
| Ambiente | Sistema aberto em navegador, com base local ou ambiente beta publicado. |
| Tarefas observadas | Iniciar triagem pública, registrar ocorrência, cadastrar idoso, adicionar contato, pedir ajuda médica e fazer logout. |
| O que registrar | Se concluiu a tarefa, quanto tempo levou, onde teve dúvida, se pediu ajuda, se clicou em caminho errado e qual mensagem do sistema apareceu. |
| Como calcular | Taxa de sucesso = tarefas concluídas sem ajuda / total de tarefas executadas x 100. |
| Evidência | Planilha ou tabela com participante, tarefa, status, tempo, dificuldade observada e comentário. |

### Formulário de feedback

Depois do teste orientado, cada participante responderia um formulário simples sobre o produto. Esse formulário serviria para validar principalmente usabilidade, reconhecimento de adequação e aprendizagem.

| Pergunta de feedback | Escala usada | Meta relacionada |
|---|---|---|
| Consegui entender qual era a ação principal da tela inicial. | 1 a 5 | Reconhecimento de adequação |
| Consegui concluir a triagem sem precisar de explicação externa. | 1 a 5 | Aprendizagem e operabilidade |
| As mensagens de erro me ajudaram a corrigir o preenchimento. | 1 a 5 | Proteção contra erro do usuário |
| Eu usaria o sistema novamente em uma situação parecida. | 1 a 5 | Usabilidade geral |
| Comentário livre sobre dificuldade encontrada. | Texto aberto | Melhoria da interface |

Critério de aprovação do feedback: média mínima 4 em 5 nas perguntas fechadas e ausência de problema crítico recorrente nos comentários livres.

### Validação técnica

| Tipo de validação | Como seria feita | Evidência gerada |
|---|---|---|
| Testes de API | Executar collections no Postman e conferir status, payload e mensagens | Relatório ou prints do Postman |
| Testes de interface | Executar Robot Framework com SeleniumLibrary | `report.html`, `log.html` e `output.xml` |
| Tempo de resposta | Medir tempo das requisições no Postman e observar carregamento no navegador | Tabela com endpoint, ação e tempo medido |
| Segurança | Testar acesso sem sessão, após logout e com perfil sem permissão | Status 401/403, bloqueio visual ou ausência de ação restrita |
| Rastreabilidade | Conferir se requisitos, falhas e testes estão ligados na matriz | Página Monitoramento: Rastreabilidade |

## Ferramentas e procedimentos

| Ferramenta/procedimento | Uso |
|---|---|
| Postman | Executar endpoints, conferir status code, payload e mensagens de erro. |
| Robot Framework + SeleniumLibrary | Automatizar interação real com a interface. |
| Planilha de observação | Registrar sucesso, falha, tempo, dúvidas e comentários durante teste orientado. |
| Formulário de feedback | Coletar percepção dos participantes após uso do sistema. |
| GitHub Wiki | Registrar requisitos, FMEA, rastreabilidade, modelagem e relatórios. |
| GitHub Repository | Versionar código, scripts, collections e evidências. |
| Navegador Chrome | Conferir comportamento visual e fluxo de usuário. |

## Métodos recomendáveis não viáveis na disciplina

| Método | Como seria aplicado em cenário real |
|---|---|
| Teste formal com usuários idosos e familiares | Liberar uma versão beta controlada, acompanhar tarefas reais, aplicar formulário de feedback e avaliar tempo de conclusão, dúvidas, erros de preenchimento e compreensão das orientações. |
| Avaliação de acessibilidade completa | Aplicar WCAG com leitor de tela, contraste, navegação por teclado e validação com usuários com deficiência. |
| Teste de carga | Usar k6 ou JMeter para simular muitos usuários consultando triagem e abrindo pedidos ao mesmo tempo. |
| Auditoria de segurança | Revisar autenticação, cookies, controle de acesso, exposição de dados sensíveis e trilhas de auditoria. |
| Monitoramento em produção | Usar logs, métricas e alertas para acompanhar erros, disponibilidade e tempo de resposta. |
| Validação clínica | Profissionais de saúde revisariam as orientações de primeiros socorros antes de uso real. |
