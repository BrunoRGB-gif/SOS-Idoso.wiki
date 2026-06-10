# Análise e Controle de Risco de Produto

Esta página apresenta a FMEA de produto do sistema SOS Idoso. A análise considera falhas do produto, não falhas de processo ou gestão.

## Escala usada

- S = Severidade: impacto da falha, de 1 a 10.
- O = Ocorrência: chance de a falha acontecer, de 1 a 10.
- D = Detecção: dificuldade de perceber a falha antes de afetar o usuário, de 1 a 10.
- RPN = S x O x D.

## Tabela FMEA - Modos de falha

| ID | Aluno | Funcao | Modo de falha | Efeito | Causa | S | O | D | RPN |
|---|---|---|---|---|---|---|---|---|---|
| F1 | Diogo | Cadastro conta | Aceita e-mail sem formato valido | Contato incorreto | Validacao de formato ausente | 7 | 4 | 3 | 84 |
| F2 | Diogo | Cadastro conta | Aceita senha com menos de 6 caracteres | Conta vulneravel | Regra minima de senha nao aplicada | 8 | 3 | 4 | 96 |
| F3 | Diogo | Login | Autentica senha incorreta | Acesso indevido | Comparacao de senha falha | 10 | 2 | 3 | 60 |
| F4 | Diogo | Sessao | Sessao continua valida apos logout | Dados privados continuam acessiveis | Cookie/sessao nao invalidado | 9 | 3 | 5 | 135 |
| F5 | Diogo | Login | Erro de login nao aparece | Usuario nao entende a falha | Erro da API nao exibido | 5 | 4 | 4 | 80 |
| F6 | Arthur | Cadastro idoso | Aceita idade 0 ou negativa | Perfil inconsistente | Limite inferior nao validado | 7 | 4 | 3 | 84 |
| F7 | Arthur | Cadastro idoso | Salva idoso sem contato | Equipe nao consegue acionar responsavel | Campo obrigatorio ignorado | 9 | 3 | 3 | 81 |
| F8 | Arthur | Cadastro idoso | Salva idoso sem nome | Historico sem identificacao | Campo obrigatorio ignorado | 8 | 3 | 3 | 72 |
| F9 | Arthur | Rede cuidado | Aceita contato sem telefone | Contato nao pode ser acionado | Telefone nao validado | 8 | 4 | 4 | 128 |
| F10 | Arthur | Rede cuidado | Vincula contato ao idoso errado | Dados compartilhados incorretamente | Uso incorreto do elderId | 9 | 2 | 5 | 90 |
| F11 | Bruno | Triagem | Relato de queda nao vira fluxo de queda | Orientacao inadequada | Mapa de palavras-chave incompleto | 8 | 4 | 4 | 128 |
| F12 | Bruno | Triagem | Sinal critico vira moderado | Chamada ao SAMU pode atrasar | Regra de severidade incompleta | 10 | 3 | 4 | 120 |
| F13 | Bruno | Atalhos | Atalho abre fluxo errado | Orientacao nao corresponde ao problema | Mapeamento incorreto do botao | 8 | 3 | 3 | 72 |
| F14 | Bruno | Finalizacao | Finaliza sem resposta sobre ajuda | Registro incompleto | gotHelp nao validado | 6 | 4 | 4 | 96 |
| F15 | Bruno | Ocorrencia anonima | Nao registra severidade | Relatorio perde criticidade | Campo severity ausente | 8 | 3 | 5 | 120 |
| F16 | Aragao | Ocorrencia | Salva ocorrencia sem idoso | Historico sem rastreio | elderId nao validado | 9 | 3 | 3 | 81 |
| F17 | Aragao | Ocorrencia | Salva ocorrencia sem sintomas | Historico perde contexto | symptoms nao obrigatorio | 7 | 4 | 4 | 112 |
| F18 | Aragao | Pedido medico | Abre pedido sem descricao | Medico recebe pedido sem contexto | description nao validada | 8 | 4 | 3 | 96 |
| F19 | Aragao | Pedido medico | Grava localizacao invalida | Equipe visualiza posicao incorreta | Conversao numerica falha | 7 | 3 | 5 | 105 |
| F20 | Aragao | Pedido critico | Envia pedido critico sem confirmacao | Usuario envia por engano | Confirmacao visual ausente | 6 | 3 | 4 | 72 |
| F21 | Gabriel | Painel medico | Medico nao assume pedido aberto | Fila fica sem responsavel | Regra de perfil/status incorreta | 9 | 3 | 4 | 108 |
| F22 | Gabriel | Painel medico | Cuidador assume pedido medico | Pessoa sem autorizacao interfere | Controle de perfil incompleto | 10 | 2 | 3 | 60 |
| F23 | Gabriel | Resposta medica | Mensagem vazia e enviada | Conversa sem orientacao | Campo message nao validado | 6 | 4 | 3 | 72 |
| F24 | Gabriel | Resposta medica | Mensagem vai para pedido errado | Paciente recebe orientacao indevida | requestId incorreto | 10 | 2 | 5 | 100 |
| F25 | Gabriel | Status medico | Resposta nao muda status | Equipe nao percebe atendimento | Atualizacao automatica ausente | 7 | 3 | 5 | 105 |
| F26 | Roriz | Status pedido | Aceita status inexistente | Painel mostra estado invalido | Enum de status nao validado | 8 | 3 | 3 | 72 |
| F27 | Roriz | Permissao | Usuario sem acesso altera status | Pedido encerrado por pessoa indevida | Permissao nao conferida | 10 | 2 | 4 | 80 |
| F28 | Roriz | Historico | Mostra ocorrencia de outro idoso | Quebra privacidade | Filtro por idoso falha | 10 | 2 | 5 | 100 |
| F29 | Roriz | Logout | Logout nao remove sessao | Usuario continua autenticado | Cookie nao removido | 9 | 3 | 4 | 108 |
| F30 | Roriz | Bootstrap | Retorna dados privados sem sessao | Exposicao de dados | Payload montado incorretamente | 10 | 2 | 5 | 100 |

## Ações de controle por teste

Esta tabela complementa a FMEA e mostra qual teste controla cada modo de falha.

| ID | Teste / ação de controle |
|---|---|
| F1 | Testar e-mail sem @ e e-mail valido |
| F2 | Testar senha com 5 e 6 caracteres |
| F3 | Testar senha incorreta |
| F4 | Testar bootstrap apos logout |
| F5 | Testar feedback visual de login invalido |
| F6 | Testar idade 0, 1 e 2 |
| F7 | Testar contato vazio |
| F8 | Testar nome vazio |
| F9 | Testar telefone vazio |
| F10 | Testar vinculo ao idoso selecionado |
| F11 | Testar relato com caiu/queda |
| F12 | Testar falta de ar e inconsciência |
| F13 | Testar cada atalho |
| F14 | Testar sim, nao e vazio |
| F15 | Testar severity preenchida e vazia |
| F16 | Testar ocorrencia sem elderId |
| F17 | Testar symptoms vazio |
| F18 | Testar descricao 0 e 1 caractere |
| F19 | Testar latitude/longitude invalidas |
| F20 | Testar alerta de confirmacao |
| F21 | Testar medico assumindo pedido |
| F22 | Testar cuidador no claim |
| F23 | Testar mensagem vazia |
| F24 | Testar mensagem no pedido selecionado |
| F25 | Testar primeira mensagem do medico |
| F26 | Testar cancelado, open e closed |
| F27 | Testar usuario sem acesso |
| F28 | Testar historico por idoso |
| F29 | Testar logout e bootstrap |
| F30 | Testar bootstrap anonimo |

## Matriz FMEA - Severidade x Ocorrência

A matriz posiciona cada modo de falha pela gravidade e pela chance de acontecer. Quanto mais alta a severidade e a ocorrência, maior a prioridade de controle.

| S/O | O1 | O2 | O3 | O4 | O5 | O6 | O7 | O8 | O9 | O10 |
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

Os modos com maior RPN ou com severidade alta devem receber prioridade. No SOS Idoso, os principais riscos são triagem crítica incorreta, acesso indevido, histórico associado ao idoso errado e pedido médico sem contexto.
