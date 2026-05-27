# Modelo de Caso de Teste

Esta página define o template usado pelo grupo para documentar testes de aceite e testes de controle de falha.

## Template

| Campo | Orientação |
|---|---|
| Identificador | Código único do teste, como T1, TF1 ou CT-PE-01. |
| Tipo | Aceite ou Controle de Falha. |
| Técnica | Partição de Equivalência, Análise de Valor de Borda ou Tabela de Decisão. |
| Requisito relacionado | Requisito R# coberto pelo teste. |
| Modo de falha relacionado | Modo F# coberto, quando aplicável. |
| Pré-condições | Estado necessário do sistema antes da execução. |
| Dados de entrada | Dados usados no teste. |
| Passos | Sequência objetiva de execução. |
| Resultado esperado | Comportamento esperado do produto. |
| Evidência | Link para script, relatório ou registro de execução. |

## Instruções

1. Selecionar a técnica de caixa preta adequada.
2. Relacionar o teste a pelo menos um requisito ou modo de falha.
3. Informar entradas válidas e inválidas quando a técnica exigir comparação.
4. Registrar o resultado esperado de forma verificável.
5. Relacionar a evidência no repositório quando o teste estiver implementado.
