# Checklist de Correções do Feedback

Esta página registra como o grupo respondeu ao feedback da apresentação.

| Feedback do professor | Correção aplicada |
|---|---|
| Ausência de domínio das técnicas de modelagem | As páginas de entrega passaram a explicar a técnica, a entrada foco, a regra testada, os valores usados e o motivo de cada caso. |
| PE genérica demais | Cada PE foi focada em uma entrada específica, como senha, gotHelp, telefone, status ou perfil autenticado. |
| Documentação de endpoint incompleta | Cada endpoint documentado agora possui método, rota, autenticação, headers, payloads completos e respostas principais. |
| Mesmo problema de modelagem na interface | As modelagens de UI foram reescritas para descrever interação do usuário e resposta visível do sistema. |
| Scripts de interface iguais e sem validação | Os arquivos Robot foram refeitos com ações reais: login, cadastro, submit, clique, validação de campo obrigatório, histórico, pedido médico e logout. |
| Gherkin com Dado/Quando/Então incorretos | A página Requisitos foi revisada para Dado = condição inicial, Quando = ação/interação e Então = resposta perceptível. |
| Metodologia de qualidade fraca | O Plano de Qualidade foi reescrito com atributos ISO/IEC 25010 específicos, metas mensuráveis, métricas, instrumentos e critério de aprovação. |
| FMEA sem modo de falha claro | A Tabela FMEA passou a ter coluna explícita “Modo de falha do produto”. |
| Modelagem totalmente errada | As páginas centrais foram revisadas para PE, BVA e TD com valores concretos, bordas e regras de decisão. |

## Evidência de correção dos testes de interface

Execução final da suíte Robot:

```text
24 testes executados
24 aprovados
0 reprovados
```
