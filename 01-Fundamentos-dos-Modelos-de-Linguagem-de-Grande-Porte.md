# Introdução aos LLMs

## O que é um Modelo de Linguagem?

Em sua essência, um modelo de linguagem é um modelo probabilístico de texto.

Mas o que isso significa? Vamos a um exemplo prático:

Suponha a seguinte frase: "Escrevi para o zoológico para me enviarem um animal de estimação. Eles me enviaram um ____" (a abertura de um livro infantil).

Um modelo de linguagem calculará para nós uma distribuição sobre um vocabulário. Isto é:

- O modelo conhece um conjunto de palavras (o seu vocabulário).

- Para aquele espaço em branco na frase, o modelo atribuirá uma probabilidade a cada palavra do seu vocabulário, indicando a chance de ela aparecer ali.

É importante notar que, ao processar uma sequência de palavras, o modelo gera uma probabilidade para cada palavra do seu vocabulário, mas não para palavras fora dele.