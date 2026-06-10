# Análise e Controle de Risco de Produto

Esta página apresenta a FMEA de produto do SOS Idoso. A análise considera apenas falhas do comportamento do produto, sem tratar processo, gestão ou operação.

## Escala usada

- Severidade (S): 1 = baixo impacto, 10 = risco crítico ao usuário, privacidade ou atendimento.
- Ocorrência (O): 1 = improvável, 10 = muito frequente.
- Detecção (D): 1 = fácil detectar antes de afetar o usuário, 10 = difícil detectar.
- RPN = S x O x D.

## Tabela FMEA

| ID | Integrante | Função do produto | Modo de falha do produto | Efeito da falha | Causa provável | S | O | D | RPN | Ação de controle baseada em teste |
|---|---|---|---|---|---|---|---|---|---|---|
| F1 | Diogo de Sousa Sanção | Cadastro de conta | Sistema aceita e-mail sem formato válido | Conta fica com contato incorreto | Validação de formato ausente | 7 | 4 | 3 | 84 | Testar e-mail sem @ e e-mail válido |
| F2 | Diogo de Sousa Sanção | Cadastro de conta | Sistema aceita senha com menos de 6 caracteres | Conta fica vulnerável | Regra mínima de senha não aplicada | 8 | 3 | 4 | 96 | Testar senha com 5 e 6 caracteres |
| F3 | Diogo de Sousa Sanção | Login | Sistema autentica senha incorreta | Acesso indevido à área da equipe | Comparação de senha falha | 10 | 2 | 3 | 60 | Testar senha incorreta |
| F4 | Diogo de Sousa Sanção | Sessão | Sessão continua válida após logout | Usuário continua acessando dados privados | Cookie/sessão não invalidado | 9 | 3 | 5 | 135 | Testar bootstrap após logout |
| F5 | Diogo de Sousa Sanção | Mensagens de autenticação | Erro de login não aparece para o usuário | Usuário não entende falha | Erro da API não exibido na tela | 5 | 4 | 4 | 80 | Testar feedback visual de login inválido |
| F6 | Arthur Eduardo Ferreira de Souza | Cadastro de idoso | Sistema aceita idade 0 ou negativa | Perfil fica clinicamente inconsistente | Limite inferior não validado | 7 | 4 | 3 | 84 | Testar idade 0, 1 e 2 |
| F7 | Arthur Eduardo Ferreira de Souza | Cadastro de idoso | Sistema salva idoso sem contato de emergência | Equipe não consegue acionar responsável | Campo obrigatório ignorado | 9 | 3 | 3 | 81 | Testar contato vazio |
| F8 | Arthur Eduardo Ferreira de Souza | Cadastro de idoso | Sistema salva idoso sem nome | Histórico fica sem identificação | Campo obrigatório ignorado | 8 | 3 | 3 | 72 | Testar nome vazio |
| F9 | Arthur Eduardo Ferreira de Souza | Rede de cuidado | Sistema aceita contato sem telefone | Contato não pode ser acionado | Telefone não validado | 8 | 4 | 4 | 128 | Testar telefone vazio |
| F10 | Arthur Eduardo Ferreira de Souza | Rede de cuidado | Contato é vinculado ao idoso errado | Dados são compartilhados incorretamente | Uso incorreto do elderId | 9 | 2 | 5 | 90 | Testar vínculo ao idoso selecionado |
| F11 | Bruno Ryan Gomes Barbosa | Triagem pública | Relato de queda não é classificado como queda | Usuário recebe orientação inadequada | Mapa de palavras-chave incompleto | 8 | 4 | 4 | 128 | Testar relato com palavra caiu/queda |
| F12 | Bruno Ryan Gomes Barbosa | Triagem pública | Sinal crítico é classificado como moderado | Chamada ao SAMU pode atrasar | Regra de severidade incompleta | 10 | 3 | 4 | 120 | Testar falta de ar e inconsciência |
| F13 | Bruno Ryan Gomes Barbosa | Atalhos da tela inicial | Atalho abre fluxo diferente do rótulo | Orientação exibida não corresponde ao problema | Mapeamento incorreto do botão | 8 | 3 | 3 | 72 | Testar cada atalho |
| F14 | Bruno Ryan Gomes Barbosa | Finalização anônima | Fluxo finaliza sem resposta sobre ajuda | Registro fica incompleto | gotHelp não validado | 6 | 4 | 4 | 96 | Testar sim, nao e vazio |
| F15 | Bruno Ryan Gomes Barbosa | Ocorrência anônima | Payload não registra severidade | Relatório perde criticidade | Campo severity ausente | 8 | 3 | 5 | 120 | Testar severity preenchida e vazia |
| F16 | Eduardo Mendes Aragão | Ocorrência autenticada | Ocorrência é salva sem idoso | Histórico não fica rastreável | elderId não validado | 9 | 3 | 3 | 81 | Testar ocorrência sem elderId |
| F17 | Eduardo Mendes Aragão | Ocorrência autenticada | Ocorrência é salva sem sintomas | Histórico perde contexto | symptoms não obrigatório | 7 | 4 | 4 | 112 | Testar symptoms vazio |
| F18 | Eduardo Mendes Aragão | Pedido médico | Pedido é aberto sem descrição | Médico recebe pedido sem contexto | description não validada | 8 | 4 | 3 | 96 | Testar descrição 0 e 1 caractere |
| F19 | Eduardo Mendes Aragão | Pedido médico | Localização inválida é gravada como válida | Equipe visualiza posição incorreta | Conversão numérica falha | 7 | 3 | 5 | 105 | Testar latitude/longitude inválidas |
| F20 | Eduardo Mendes Aragão | Pedido crítico | Pedido crítico é enviado sem confirmação | Usuário pode enviar por engano | Confirmação visual ausente | 6 | 3 | 4 | 72 | Testar alerta de confirmação |
| F21 | Gabriel Mendonça da Costa | Painel médico | Médico não consegue assumir pedido aberto | Fila fica sem responsável | Regra de perfil/status incorreta | 9 | 3 | 4 | 108 | Testar médico assumindo pedido |
| F22 | Gabriel Mendonça da Costa | Painel médico | Cuidador consegue assumir pedido médico | Pessoa não autorizada interfere no atendimento | Controle de perfil incompleto | 10 | 2 | 3 | 60 | Testar cuidador no endpoint claim |
| F23 | Gabriel Mendonça da Costa | Resposta médica | Mensagem vazia é enviada | Conversa recebe orientação sem conteúdo | Campo message não validado | 6 | 4 | 3 | 72 | Testar mensagem vazia |
| F24 | Gabriel Mendonça da Costa | Resposta médica | Mensagem é gravada no pedido errado | Paciente recebe orientação indevida | requestId incorreto | 10 | 2 | 5 | 100 | Testar mensagem no pedido selecionado |
| F25 | Gabriel Mendonça da Costa | Status médico | Primeira resposta não muda pedido para em atendimento | Equipe não percebe que caso foi assumido | Atualização automática ausente | 7 | 3 | 5 | 105 | Testar primeira mensagem do médico |
| F26 | Eduardo Heler de Oliveira Roriz | Status do pedido | Sistema aceita status inexistente | Painel mostra estado inválido | Enum de status não validado | 8 | 3 | 3 | 72 | Testar cancelado, open e closed |
| F27 | Eduardo Heler de Oliveira Roriz | Permissão de pedido | Usuário sem acesso altera status | Pedido é encerrado por pessoa indevida | Permissão não conferida | 10 | 2 | 4 | 80 | Testar usuário sem acesso |
| F28 | Eduardo Heler de Oliveira Roriz | Histórico | Histórico mostra ocorrência de outro idoso | Privacidade e rastreabilidade quebradas | Filtro por idoso falha | 10 | 2 | 5 | 100 | Testar histórico por idoso selecionado |
| F29 | Eduardo Heler de Oliveira Roriz | Logout | Logout não remove sessão do servidor | Usuário continua autenticado | Cookie não removido | 9 | 3 | 4 | 108 | Testar logout e bootstrap |
| F30 | Eduardo Heler de Oliveira Roriz | Bootstrap | Bootstrap retorna dados privados sem sessão | Exposição de dados de idosos | Montagem de payload incorreta | 10 | 2 | 5 | 100 | Testar bootstrap anônimo |

## Matriz FMEA - Severidade x Ocorrência

A matriz posiciona cada modo de falha pela gravidade e pela chance de acontecer. Quanto mais alto e mais à direita, maior a prioridade de teste e controle.

| Severidade / Ocorrência | O1 | O2 | O3 | O4 | O5 | O6 | O7 | O8 | O9 | O10 |
|---|---|---|---|---|---|---|---|---|---|---|
| S10 | - | F3, F22, F24, F27, F28, F30 | F12 | - | - | - | - | - | - | - |
| S9 | - | F10 | F4, F7, F16, F21, F29 | - | - | - | - | - | - | - |
| S8 | - | - | F2, F8, F13, F15, F26 | F9, F11, F18 | - | - | - | - | - | - |
| S7 | - | - | F19, F25 | F1, F6, F17 | - | - | - | - | - | - |
| S6 | - | - | F20 | F14, F23 | - | - | - | - | - | - |
| S5 | - | - | - | F5 | - | - | - | - | - | - |
| S4 | - | - | - | - | - | - | - | - | - | - |
| S3 | - | - | - | - | - | - | - | - | - | - |
| S2 | - | - | - | - | - | - | - | - | - | - |
| S1 | - | - | - | - | - | - | - | - | - | - |

## Priorização

Os maiores RPNs devem ser tratados primeiro. No SOS Idoso, as prioridades principais são falhas que afetam triagem crítica, acesso indevido a dados, perda de histórico e pedidos médicos sem contexto.
