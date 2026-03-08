## Índice de Atributos de Qualidade
- Funcionalidade
- Confiabilidade
- Usabilidade
- Eficiência de desempenho
- Manutenibilidade
- Portabilidade

---

## Atributos Relevantes e Justificativa

- **Funcionalidade**: O sistema deve fornecer instruções de primeiros socorros corretas e registro de ocorrências.  
- **Confiabilidade**: O sistema deve garantir que os dados de ocorrências não sejam perdidos e estejam sempre disponíveis.  
- **Usabilidade**: O sistema deve ser simples e acessível para idosos e cuidadores.  
- **Eficiência de desempenho**: O sistema deve responder rapidamente às consultas e registros.  
- **Manutenibilidade**: O sistema deve permitir fácil atualização das instruções médicas.  
- **Portabilidade**: O sistema deve funcionar em dispositivos móveis e desktop.  

---

## Metas Quantitativas / Critérios Mensuráveis

- **Funcionalidade**: 100% das instruções validadas por profissionais de saúde.  
- **Confiabilidade**: Disponibilidade mínima de 99% durante o semestre.  
- **Usabilidade**: Testes com usuários idosos devem alcançar pelo menos 80% de satisfação.  
- **Eficiência de desempenho**: Tempo de resposta inferior a 2 segundos em consultas.  
- **Manutenibilidade**: Atualizações de conteúdo devem ser aplicadas em menos de 1 semana.  
- **Portabilidade**: Compatibilidade com os principais navegadores e Android/iOS.  

---

## Metodologia de Validação

- **Funcionalidade**: Revisão por profissionais de saúde.  
- **Confiabilidade**: Testes de carga e monitoramento de uptime.  
- **Usabilidade**: Questionários e testes de usabilidade com idosos e cuidadores.  
- **Eficiência de desempenho**: Testes de tempo de resposta com ferramentas de benchmark.  
- **Manutenibilidade**: Avaliação do tempo médio para corrigir erros e atualizar instruções.  
- **Portabilidade**: Testes em diferentes dispositivos e navegadores.  

---

## Métricas Utilizadas

- **Disponibilidade (%)**  
- **Tempo de resposta (ms)**  
- **Taxa de satisfação (%)**  
- **Tempo médio de correção (dias)**  
- **Compatibilidade (número de plataformas suportadas)**  

---

## Ferramentas ou Procedimentos de Medição

- **Monitoramento de uptime**: GitHub Actions + logs de servidor.  
- **Testes de desempenho**: JMeter ou ferramentas similares.  
- **Testes de usabilidade**: Questionários aplicados em grupo piloto.  
- **Testes de portabilidade**: Execução em múltiplos navegadores e dispositivos.  

---

## Métodos Recomendáveis (não viáveis na disciplina)

- **Testes de carga em larga escala**: Em cenário real, seriam aplicados com centenas de usuários simultâneos.  
- **Auditoria externa de qualidade**: Profissionais independentes validariam as métricas.  
- **Monitoramento contínuo em produção**: Ferramentas como New Relic ou Datadog seriam usadas para acompanhar desempenho e confiabilidade.  
