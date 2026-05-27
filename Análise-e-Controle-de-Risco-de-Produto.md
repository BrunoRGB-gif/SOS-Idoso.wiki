# Análise e Controle de Risco de Produto

Esta página apresenta a FMEA de produto do sistema SOS Idoso. A análise considera falhas do comportamento do produto, desconsiderando falhas de processo, gestão ou operação.

## Escala usada

- Severidade (S): 1 baixo impacto, 10 risco crítico ao usuário ou à privacidade.
- Ocorrência (O): 1 improvável, 10 muito frequente.
- Detecção (D): 1 fácil de detectar, 10 difícil de detectar antes de afetar o usuário.
- RPN: S x O x D.

## Tabela FMEA

| Falha | Integrante | Função / comportamento | Efeito | Causa provável | S | O | D | RPN | Ação recomendada |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| F1 | DE SOUSA SANÇÃO, DIOGO | Cadastro aceita e-mail inválido | Conta criada com contato incorreto | Validação de formato ausente ou incompleta | 7 | 4 | 3 | 84 | Validar formato de e-mail no cliente e API |
| F2 | DE SOUSA SANÇÃO, DIOGO | Cadastro aceita senha fraca | Conta vulnerável a acesso indevido | Regra mínima de senha insuficiente | 8 | 3 | 4 | 96 | Testar senha abaixo do mínimo e senha válida |
| F3 | DE SOUSA SANÇÃO, DIOGO | Login permite credencial incorreta | Acesso não autorizado à área de cuidado | Falha na verificação da senha | 10 | 2 | 3 | 60 | Testar login com senha inválida e usuário inexistente |
| F4 | DE SOUSA SANÇÃO, DIOGO | Sessão expirada continua aceita | Usuário acessa dados após logout/expiração | Falha ao invalidar cookie de sessão | 9 | 3 | 5 | 135 | Testar acesso após logout e sessão expirada |
| F5 | DE SOUSA SANÇÃO, DIOGO | Mensagem de erro de autenticação não aparece | Usuário não entende falha de acesso | Tratamento incompleto de erro da API | 5 | 4 | 4 | 80 | Testar retorno visual para erro de login/cadastro |
| F6 | EDUARDO FERREIRA DE SOUZA, ARTHUR | Cadastro de idoso aceita idade zero ou negativa | Perfil de idoso fica inconsistente | Limite inferior não validado | 7 | 4 | 3 | 84 | Testar idade 0, 1 e 130 |
| F7 | EDUARDO FERREIRA DE SOUZA, ARTHUR | Cadastro de idoso aceita idade acima de 130 | Dados clínicos pouco confiáveis | Limite superior não validado | 6 | 3 | 4 | 72 | Testar idade 130 e 131 |
| F8 | EDUARDO FERREIRA DE SOUZA, ARTHUR | Cadastro de idoso aceita nome vazio | Histórico fica sem identificação clara | Campo obrigatório ignorado | 8 | 3 | 3 | 72 | Testar nome vazio e preenchido |
| F9 | EDUARDO FERREIRA DE SOUZA, ARTHUR | Rede de cuidado aceita contato sem telefone | Contato de emergência não pode ser acionado | Validação de telefone ausente | 8 | 4 | 4 | 128 | Testar contato sem telefone |
| F10 | EDUARDO FERREIRA DE SOUZA, ARTHUR | Rede de cuidado associa contato ao idoso errado | Dados compartilhados com pessoa incorreta | Uso incorreto do identificador do idoso | 9 | 2 | 5 | 90 | Testar inclusão vinculada ao idoso selecionado |
| F11 | RYAN GOMES BARBOSA, BRUNO | Triagem classifica sinal crítico como moderado | Usuário pode atrasar chamada ao SAMU | Regra de severidade incompleta | 10 | 3 | 4 | 120 | Testar relatos com falta de respiração e dor no peito |
| F12 | RYAN GOMES BARBOSA, BRUNO | Triagem não reconhece palavras-chave comuns | Usuário recebe fluxo genérico inadequado | Mapa de termos insuficiente | 7 | 5 | 4 | 140 | Testar variações de relato para queda, engasgo e dor |
| F13 | RYAN GOMES BARBOSA, BRUNO | Atalho de emergência leva ao fluxo errado | Orientação exibida não corresponde ao problema | Mapeamento incorreto do botão | 8 | 3 | 3 | 72 | Testar todos os atalhos da tela inicial |
| F14 | RYAN GOMES BARBOSA, BRUNO | Ocorrência anônima salva sem resposta final | Registro fica incompleto | Falta de validação de gotHelp | 6 | 4 | 4 | 96 | Testar finalização sem resposta de ajuda |
| F15 | RYAN GOMES BARBOSA, BRUNO | Ocorrência anônima não registra severidade | Relatório perde criticidade do atendimento | Payload incompleto no salvamento | 8 | 3 | 5 | 120 | Testar payload de ocorrência anônima |
| F16 | MENDES ARAGÃO, EDUARDO | Ocorrência autenticada salva sem idoso | Histórico fica impossível de rastrear | Validação de elderId ausente | 9 | 3 | 3 | 81 | Testar salvamento sem idoso selecionado |
| F17 | MENDES ARAGÃO, EDUARDO | Ocorrência autenticada salva sem sintomas | Histórico perde contexto clínico | Campos obrigatórios incompletos | 7 | 4 | 4 | 112 | Testar sintomas vazios |
| F18 | MENDES ARAGÃO, EDUARDO | Pedido médico aceita descrição vazia | Médico recebe pedido sem contexto | Descrição não obrigatória | 8 | 4 | 3 | 96 | Testar descrição vazia e preenchida |
| F19 | MENDES ARAGÃO, EDUARDO | Pedido médico grava localização inválida | Equipe visualiza posição incorreta | Conversão de latitude/longitude falha | 7 | 3 | 5 | 105 | Testar coordenadas numéricas e inválidas |
| F20 | MENDES ARAGÃO, EDUARDO | Pedido crítico é aberto sem confirmação | Usuário envia pedido por engano | Ausência de confirmação para caso grave | 6 | 3 | 4 | 72 | Testar confirmação antes do envio crítico |
| F21 | MENDONCA DA COSTA, GABRIEL | Médico não consegue assumir pedido aberto | Fila permanece sem responsável | Regra de perfil ou status incorreta | 9 | 3 | 4 | 108 | Testar médico assumindo pedido aberto |
| F22 | MENDONCA DA COSTA, GABRIEL | Usuário não médico assume pedido | Pessoa sem autorização interfere no atendimento | Controle de perfil incompleto | 10 | 2 | 3 | 60 | Testar cuidador tentando assumir pedido |
| F23 | MENDONCA DA COSTA, GABRIEL | Mensagem médica vazia é aceita | Conversa recebe resposta sem orientação | Campo mensagem sem validação | 6 | 4 | 3 | 72 | Testar mensagem vazia e mensagem válida |
| F24 | MENDONCA DA COSTA, GABRIEL | Resposta médica não muda pedido para em atendimento | Equipe não percebe que o caso foi assumido | Atualização automática de status ausente | 7 | 3 | 5 | 105 | Testar envio de primeira mensagem médica |
| F25 | MENDONCA DA COSTA, GABRIEL | Mensagem aparece no pedido errado | Orientação médica vai para paciente incorreto | Uso incorreto do requestId | 10 | 2 | 5 | 100 | Testar resposta vinculada ao pedido selecionado |
| F26 | HELER DE OLIVEIRA RORIZ, EDUARDO | Status aceita valor inexistente | Painel mostra estado inválido | Enum de status não validado | 8 | 3 | 3 | 72 | Testar status cancelado e closed |
| F27 | HELER DE OLIVEIRA RORIZ, EDUARDO | Usuário sem acesso altera status de pedido | Pedido é encerrado por pessoa indevida | Validação de permissão incompleta | 10 | 2 | 4 | 80 | Testar alteração por usuário sem acesso |
| F28 | HELER DE OLIVEIRA RORIZ, EDUARDO | Histórico mostra ocorrência de outro idoso | Quebra de privacidade e rastreabilidade | Filtro por idoso falha | 10 | 2 | 5 | 100 | Testar histórico por idoso selecionado |
| F29 | HELER DE OLIVEIRA RORIZ, EDUARDO | Logout não encerra sessão no servidor | Usuário continua autenticado após sair | Cookie/sessão não removido | 9 | 3 | 4 | 108 | Testar bootstrap após logout |
| F30 | HELER DE OLIVEIRA RORIZ, EDUARDO | Bootstrap retorna dados inconsistentes | Tela inicial mostra estado incorreto | Montagem incorreta do payload inicial | 7 | 3 | 5 | 105 | Testar bootstrap autenticado e anônimo |

## Matriz FMEA - Severidade x Ocorrência

Cada célula lista os modos de falha posicionados por Severidade (linha) e Ocorrência (coluna).

| Severidade / Ocorrência | O1 | O2 | O3 | O4 | O5 | O6 | O7 | O8 | O9 | O10 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| S10 | - | F3, F22, F25, F27, F28 | F11 | - | - | - | - | - | - | - |
| S9 | - | F10 | F4, F16, F21, F29 | - | - | - | - | - | - | - |
| S8 | - | - | F2, F8, F13, F15, F26 | F9, F18 | - | - | - | - | - | - |
| S7 | - | - | F19, F24, F30 | F1, F6, F17 | F12 | - | - | - | - | - |
| S6 | - | - | F7, F20 | F14, F23 | - | - | - | - | - | - |
| S5 | - | - | - | F5 | - | - | - | - | - | - |
| S4 | - | - | - | - | - | - | - | - | - | - |
| S3 | - | - | - | - | - | - | - | - | - | - |
| S2 | - | - | - | - | - | - | - | - | - | - |
| S1 | - | - | - | - | - | - | - | - | - | - |

## Priorização

Os maiores RPNs devem ser tratados primeiro. No SOS Idoso, os riscos mais relevantes envolvem classificação incorreta de emergência, acesso indevido a dados, associação de registros ao idoso errado e perda de contexto em pedidos médicos.
