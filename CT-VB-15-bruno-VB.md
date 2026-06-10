# CT-VB-15 - Análise de Valor de Borda - Busca pública

| Campo | Conteúdo |
|---|---|
| Identificador | CT-VB-15 |
| Tipo | Aceite |
| Técnica | Análise de Valor de Borda |
| Entrada foco | query |
| Regra avaliada | Relato não pode ficar vazio. |
| Responsável | Bruno Ryan Gomes Barbosa |

## Modelagem

A técnica foi aplicada nos valores imediatamente abaixo, no limite e acima do limite da entrada analisada.

| Borda | Classe | Valor usado no teste | Resultado esperado |
|---|---|---|---|
| VB1 | Vazio | 0 caracteres | mensagem de validação |
| VB2 | Mínimo útil | 1 palavra: queda | triagem iniciada |
| VB3 | Relato completo | frase com queda e dor | triagem iniciada |

## Passos do teste

1. Preparar o estado inicial informado na modelagem.
2. Informar exatamente o valor indicado na tabela.
3. Executar a ação principal do endpoint ou da tela.
4. Conferir status, mensagem ou elemento visível esperado.

## Evidência esperada

A evidência deve aparecer no relatório Postman ou Robot relacionado, contendo o caso executado, o resultado esperado, o resultado obtido e o status aprovado/reprovado.
