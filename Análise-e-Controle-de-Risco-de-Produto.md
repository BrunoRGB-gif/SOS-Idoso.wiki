# Análise e Controle de Risco de Produto

Esta página apresenta a FMEA de produto do sistema SOS Idoso. A análise considera falhas do produto, ou seja, comportamentos incorretos que podem acontecer no sistema, desconsiderando problemas de processo, gestão ou operação.

## Escala usada

- Severidade: impacto da falha, de 1 a 10.
- Ocorrência: chance de a falha acontecer, de 1 a 10.
- Detecção: dificuldade de perceber a falha antes de afetar o usuário, de 1 a 10.
- RPN = Severidade x Ocorrência x Detecção.

## Explicação das colunas da tabela FMEA

| Coluna | Explicação |
|---|---|
| Integrante | Pessoa do grupo responsável pela análise daquele modo de falha. |
| Função | O que aquela parte do sistema deve fazer. Exemplo: registrar uma ocorrência. |
| Modo de falha | O que pode dar errado nessa função. Exemplo: o sistema permitir registrar ocorrência sem descrição. |
| Efeito | O problema causado se essa falha acontecer. Exemplo: a equipe recebe uma ocorrência incompleta e não entende qual ajuda o idoso precisa. |
| Causa | O motivo provável da falha. Exemplo: falta de validação do campo descrição. |
| Severidade | O quanto a falha é grave. Quanto maior a nota, maior o impacto para o usuário ou para o atendimento. |
| Ocorrência | A chance dessa falha acontecer. Quanto maior a nota, maior a probabilidade de acontecer. |
| Detecção | O quanto é difícil perceber a falha antes dela causar problema. Quanto maior a nota, mais difícil é detectar. |
| RPN | A nota final do risco, calculada por Severidade x Ocorrência x Detecção. |
| Ação de controle | O teste ou verificação usada pelo grupo para evitar ou encontrar a falha. |

## Tabela FMEA

| Integrante | Função | Modo de falha | Efeito | Causa | Severidade | Ocorrência | Detecção | RPN | Ação de controle |
|---|---|---|---|---|---|---|---|---|---|
| Diogo de Sousa Sanção | Cadastro de conta | Sistema aceita e-mail sem formato válido | Conta fica com contato incorreto | Validação de formato ausente | 7 | 4 | 3 | 84 | Testar e-mail sem @ e e-mail válido |
| Diogo de Sousa Sanção | Cadastro de conta | Sistema aceita senha com menos de 6 caracteres | Conta fica vulnerável | Regra mínima de senha não aplicada | 8 | 3 | 4 | 96 | Testar senha com 5 e 6 caracteres |
| Diogo de Sousa Sanção | Login | Sistema autentica usuário com senha incorreta | Acesso indevido à área da equipe | Comparação de senha falha | 10 | 2 | 3 | 60 | Testar senha incorreta |
| Diogo de Sousa Sanção | Sessão | Sessão continua válida após logout | O usuário continua acessando dados privados | Cookie ou sessão não invalidada | 9 | 3 | 5 | 135 | Testar acesso ao bootstrap após logout |
| Diogo de Sousa Sanção | Login | Erro de login não aparece para o usuário | Usuário não entende por que não conseguiu entrar | Erro da API não exibido na interface | 5 | 4 | 4 | 80 | Testar mensagem visual de login inválido |
| Arthur Eduardo Ferreira de Souza | Cadastro de idoso | Sistema aceita idade 0 ou negativa | Perfil do idoso fica inconsistente | Limite inferior de idade não validado | 7 | 4 | 3 | 84 | Testar idade 0, 1 e 2 |
| Arthur Eduardo Ferreira de Souza | Cadastro de idoso | Sistema salva idoso sem contato prioritário | Equipe não consegue acionar responsável | Campo obrigatório ignorado | 9 | 3 | 3 | 81 | Testar cadastro com contato vazio |
| Arthur Eduardo Ferreira de Souza | Cadastro de idoso | Sistema salva idoso sem nome | Histórico fica sem identificação clara | Campo obrigatório ignorado | 8 | 3 | 3 | 72 | Testar cadastro com nome vazio |
| Arthur Eduardo Ferreira de Souza | Rede de cuidado | Sistema aceita contato sem telefone | Contato não pode ser acionado em emergência | Telefone não validado | 8 | 4 | 4 | 128 | Testar contato com telefone vazio |
| Arthur Eduardo Ferreira de Souza | Rede de cuidado | Sistema vincula contato ao idoso errado | Dados são compartilhados com pessoa incorreta | Uso incorreto do identificador do idoso | 9 | 2 | 5 | 90 | Testar vínculo ao idoso selecionado |
| Bruno Ryan Gomes Barbosa | Triagem pública | Relato de queda não abre fluxo de queda | Usuário recebe orientação inadequada | Mapa de palavras-chave incompleto | 8 | 4 | 4 | 128 | Testar relato contendo queda e caiu |
| Bruno Ryan Gomes Barbosa | Triagem pública | Sinal crítico é classificado como moderado | Chamada ao SAMU pode atrasar | Regra de severidade incompleta | 10 | 3 | 4 | 120 | Testar falta de ar e inconsciência |
| Bruno Ryan Gomes Barbosa | Atalhos da tela inicial | Atalho abre fluxo errado | Orientação não corresponde ao problema informado | Mapeamento incorreto do botão | 8 | 3 | 3 | 72 | Testar cada atalho da tela inicial |
| Bruno Ryan Gomes Barbosa | Finalização anônima | Sistema finaliza sem resposta sobre ajuda recebida | Registro fica incompleto | Campo de confirmação não validado | 6 | 4 | 4 | 96 | Testar respostas sim, não e vazio |
| Bruno Ryan Gomes Barbosa | Ocorrência anônima | Sistema não registra severidade da ocorrência | Relatório perde criticidade | Campo de severidade ausente | 8 | 3 | 5 | 120 | Testar severidade preenchida e vazia |
| Eduardo Mendes Aragão | Ocorrência autenticada | Sistema salva ocorrência sem idoso vinculado | Histórico não fica rastreável | Identificador do idoso não validado | 9 | 3 | 3 | 81 | Testar ocorrência sem idoso selecionado |
| Eduardo Mendes Aragão | Ocorrência autenticada | Sistema salva ocorrência sem sintomas | Histórico perde contexto clínico | Campo de sintomas não obrigatório | 7 | 4 | 4 | 112 | Testar sintomas vazios |
| Eduardo Mendes Aragão | Pedido médico | Sistema abre pedido sem descrição | Médico recebe pedido sem contexto | Descrição não validada | 8 | 4 | 3 | 96 | Testar descrição com 0 e 1 caractere |
| Eduardo Mendes Aragão | Pedido médico | Sistema grava localização inválida | Equipe visualiza posição incorreta | Conversão numérica falha | 7 | 3 | 5 | 105 | Testar latitude e longitude inválidas |
| Eduardo Mendes Aragão | Pedido crítico | Sistema envia pedido crítico sem confirmação | Usuário pode enviar pedido por engano | Confirmação visual ausente | 6 | 3 | 4 | 72 | Testar alerta de confirmação |
| Gabriel Mendonça da Costa | Painel médico | Médico não consegue assumir pedido aberto | Fila fica sem responsável | Regra de perfil ou status incorreta | 9 | 3 | 4 | 108 | Testar médico assumindo pedido aberto |
| Gabriel Mendonça da Costa | Painel médico | Cuidador consegue assumir pedido médico | Pessoa sem autorização interfere no atendimento | Controle de perfil incompleto | 10 | 2 | 3 | 60 | Testar cuidador tentando assumir pedido médico |
| Gabriel Mendonça da Costa | Resposta médica | Sistema envia mensagem vazia | Conversa recebe orientação sem conteúdo | Campo de mensagem não validado | 6 | 4 | 3 | 72 | Testar envio de mensagem vazia |
| Gabriel Mendonça da Costa | Resposta médica | Mensagem é enviada para pedido errado | Paciente recebe orientação indevida | Identificador do pedido incorreto | 10 | 2 | 5 | 100 | Testar mensagem no pedido selecionado |
| Gabriel Mendonça da Costa | Status médico | Primeira resposta não muda pedido para em atendimento | Equipe não percebe que já existe atendimento | Atualização automática ausente | 7 | 3 | 5 | 105 | Testar primeira mensagem do médico |
| Eduardo Heler de Oliveira Roriz | Status do pedido | Sistema aceita status inexistente | Painel mostra estado inválido | Lista de status permitidos não validada | 8 | 3 | 3 | 72 | Testar status inválido e status permitidos |
| Eduardo Heler de Oliveira Roriz | Permissão de pedido | Usuário sem acesso altera status do pedido | Pedido é encerrado por pessoa indevida | Permissão não conferida | 10 | 2 | 4 | 80 | Testar alteração com usuário sem acesso |
| Eduardo Heler de Oliveira Roriz | Histórico | Sistema mostra ocorrência de outro idoso | Quebra de privacidade | Filtro por idoso falha | 10 | 2 | 5 | 100 | Testar histórico por idoso selecionado |
| Eduardo Heler de Oliveira Roriz | Logout | Sistema não remove sessão no servidor | Usuário continua autenticado | Cookie não removido | 9 | 3 | 4 | 108 | Testar logout e consulta posterior de sessão |
| Eduardo Heler de Oliveira Roriz | Bootstrap | Sistema retorna dados privados sem sessão | Exposição de dados privados | Resposta montada sem conferir autenticação | 10 | 2 | 5 | 100 | Testar bootstrap sem usuário autenticado |

## Matriz FMEA - Severidade x Ocorrência

A matriz abaixo mostra a prioridade dos riscos usando a relação entre severidade e ocorrência. Quanto maior a severidade e a ocorrência, maior a prioridade de controle.

| Ocorrência / Severidade | Severidade 1 a 3 | Severidade 4 a 6 | Severidade 7 a 8 | Severidade 9 a 10 |
|---|---|---|---|---|
| Ocorrência 1 a 2 | Baixo | Baixo | Médio | Médio |
| Ocorrência 3 a 4 | Baixo | Médio | Alto | Alto |
| Ocorrência 5 a 6 | Médio | Médio | Alto | Crítico |
| Ocorrência 7 a 10 | Médio | Alto | Crítico | Crítico |

## Riscos priorizados

| Função | Modo de falha | RPN | Prioridade |
|---|---|---|---|
| Sessão | Sessão continua válida após logout | 135 | Alta |
| Rede de cuidado | Sistema aceita contato sem telefone | 128 | Alta |
| Triagem pública | Relato de queda não abre fluxo de queda | 128 | Alta |
| Triagem pública | Sinal crítico é classificado como moderado | 120 | Alta |
| Ocorrência anônima | Sistema não registra severidade da ocorrência | 120 | Alta |

## Conclusão

A FMEA indica que os maiores riscos do produto estão ligados a sessão, triagem, rede de cuidado e registro de ocorrências. Por isso, as ações de controle foram definidas principalmente como testes de validação de entrada, testes de permissão, testes de sessão e testes de comportamento visível na interface.
