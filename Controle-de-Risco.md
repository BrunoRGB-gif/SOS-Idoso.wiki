# Controle de Risco

As ações abaixo são testes de controle ligados diretamente aos modos de falha da FMEA.

| Teste de controle | Modo de falha controlado | Descrição sucinta do teste | Resultado esperado |
|---|---|---|---|
| TF01 | F1 - Sistema aceita e-mail sem formato válido | Testar e-mail sem @ e e-mail válido. | Sistema bloqueia a falha ou apresenta resposta esperada. |
| TF02 | F2 - Sistema aceita senha com menos de 6 caracteres | Testar senha com 5 e 6 caracteres. | Sistema bloqueia a falha ou apresenta resposta esperada. |
| TF03 | F3 - Sistema autentica senha incorreta | Testar senha incorreta. | Sistema bloqueia a falha ou apresenta resposta esperada. |
| TF04 | F4 - Sessão continua válida após logout | Testar bootstrap após logout. | Sistema bloqueia a falha ou apresenta resposta esperada. |
| TF05 | F5 - Erro de login não aparece para o usuário | Testar mensagem visual de login inválido. | Sistema bloqueia a falha ou apresenta resposta esperada. |
| TF06 | F6 - Sistema aceita idade 0 ou negativa | Testar idade 0, 1 e 2. | Sistema bloqueia a falha ou apresenta resposta esperada. |
| TF07 | F7 - Sistema salva idoso sem contato de emergência | Testar contato vazio. | Sistema bloqueia a falha ou apresenta resposta esperada. |
| TF08 | F8 - Sistema salva idoso sem nome | Testar nome vazio. | Sistema bloqueia a falha ou apresenta resposta esperada. |
| TF09 | F9 - Sistema aceita contato sem telefone | Testar telefone vazio. | Sistema bloqueia a falha ou apresenta resposta esperada. |
| TF10 | F10 - Contato é vinculado ao idoso errado | Testar vínculo ao idoso selecionado. | Sistema bloqueia a falha ou apresenta resposta esperada. |
| TF11 | F11 - Relato de queda não é classificado como queda | Testar relato com palavra caiu/queda. | Sistema bloqueia a falha ou apresenta resposta esperada. |
| TF12 | F12 - Sinal crítico é classificado como moderado | Testar falta de ar e inconsciência. | Sistema bloqueia a falha ou apresenta resposta esperada. |
| TF13 | F13 - Atalho abre fluxo diferente do rótulo | Testar cada atalho. | Sistema bloqueia a falha ou apresenta resposta esperada. |
| TF14 | F14 - Fluxo finaliza sem resposta sobre ajuda | Testar sim, nao e vazio. | Sistema bloqueia a falha ou apresenta resposta esperada. |
| TF15 | F15 - Payload não registra severidade | Testar severity preenchida e vazia. | Sistema bloqueia a falha ou apresenta resposta esperada. |
| TF16 | F16 - Ocorrência é salva sem idoso | Testar ocorrência sem elderId. | Sistema bloqueia a falha ou apresenta resposta esperada. |
| TF17 | F17 - Ocorrência é salva sem sintomas | Testar symptoms vazio. | Sistema bloqueia a falha ou apresenta resposta esperada. |
| TF18 | F18 - Pedido é aberto sem descrição | Testar descrição 0 e 1 caractere. | Sistema bloqueia a falha ou apresenta resposta esperada. |
| TF19 | F19 - Localização inválida é gravada como válida | Testar latitude/longitude inválidas. | Sistema bloqueia a falha ou apresenta resposta esperada. |
| TF20 | F20 - Pedido crítico é enviado sem confirmação | Testar alerta de confirmação. | Sistema bloqueia a falha ou apresenta resposta esperada. |
| TF21 | F21 - Médico não consegue assumir pedido aberto | Testar médico assumindo pedido. | Sistema bloqueia a falha ou apresenta resposta esperada. |
| TF22 | F22 - Cuidador consegue assumir pedido médico | Testar cuidador no endpoint claim. | Sistema bloqueia a falha ou apresenta resposta esperada. |
| TF23 | F23 - Mensagem vazia é enviada | Testar mensagem vazia. | Sistema bloqueia a falha ou apresenta resposta esperada. |
| TF24 | F24 - Mensagem é gravada no pedido errado | Testar mensagem no pedido selecionado. | Sistema bloqueia a falha ou apresenta resposta esperada. |
| TF25 | F25 - Primeira resposta não muda pedido para em atendimento | Testar primeira mensagem do médico. | Sistema bloqueia a falha ou apresenta resposta esperada. |
| TF26 | F26 - Sistema aceita status inexistente | Testar cancelado, open e closed. | Sistema bloqueia a falha ou apresenta resposta esperada. |
| TF27 | F27 - Usuário sem acesso altera status | Testar usuário sem acesso. | Sistema bloqueia a falha ou apresenta resposta esperada. |
| TF28 | F28 - Histórico mostra ocorrência de outro idoso | Testar histórico por idoso selecionado. | Sistema bloqueia a falha ou apresenta resposta esperada. |
| TF29 | F29 - Logout não remove sessão do servidor | Testar logout e bootstrap. | Sistema bloqueia a falha ou apresenta resposta esperada. |
| TF30 | F30 - Bootstrap retorna dados privados sem sessão | Testar bootstrap anônimo. | Sistema bloqueia a falha ou apresenta resposta esperada. |
