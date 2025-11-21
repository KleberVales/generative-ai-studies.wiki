# Introdução aos LLMs

## O que é um Modelo de Linguagem?

Em sua essência, um modelo de linguagem é um modelo probabilístico de texto.

Mas o que isso significa? Vamos a um exemplo prático:

Suponha a seguinte frase: "Escrevi para o zoológico para me enviarem um animal de estimação. Eles me enviaram um ____" (a abertura de um livro infantil).

Um modelo de linguagem calculará para nós uma distribuição sobre um vocabulário. Isto é:

- O modelo conhece um conjunto de palavras (o seu vocabulário).

- Para aquele espaço em branco na frase, o modelo atribuirá uma probabilidade a cada palavra do seu vocabulário, indicando a chance de ela aparecer ali.

É importante notar que, ao processar uma sequência de palavras, o modelo gera uma probabilidade para cada palavra do seu vocabulário, mas não para palavras fora dele.

## O que torna um Modelo de Linguagem "Grande" (Large)?

Os Modelos de Linguagem Grande (LLMs) não são fundamentalmente diferentes dos modelos de linguagem comuns. O "L" em LLM significa "Large" (Grande), mas este termo é um tanto vago.

- O termo "grande" refere-se ao número de parâmetros do modelo.

- Não existe um consenso ou um limite definido que determine quando um modelo se torna "grande", "extra-grande" ou "não grande".

- Em geral, quando as pessoas falam sobre LLMs, referem-se a um tipo específico de modelo de linguagem usado para gerar texto, embora isso não seja uma regra absoluta.

- O termo LLM é por vezes usado inclusive para descrever modelos menores, como o BERT, que alguns podem não considerar "grandes".

## O que podemos fazer com os LLMs? Três Áreas Técnicas Principais

Sabemos que um LLM pode calcular uma distribuição de probabilidades para palavras. Isso nos leva a três perguntas fundamentais que nortearão este módulo:

- Podemos influenciar essa distribuição?

- Que mecanismos temos para alterá-la?

- Uma vez obtida a distribuição, como podemos usá-la para gerar texto?

Para responder a essas perguntas, exploraremos três áreas técnicas principais:

**1. Arquitetura**\
**2. Como Afetar a Distribuição do LLM**\
**3. Decodificação (Decoding)**

# Arquiteturas de LLMs

## Introdução

Nesta lição, exploraremos as principais arquiteturas que formam a base dos Modelos de Linguagem Grande (LLMs). O foco estará em dois tipos fundamentais: Codificadores (Encoders) e Decodificadores (Decoders). Essas arquiteturas estão diretamente associadas a duas capacidades distintas dos modelos:

1. Criação de Embeddings (Codificadores)
2. Geração de Texto (Decodificadores)

Ambas são construídas sobre um bloco fundamental chamado Transformer, uma arquitetura revolucionária apresentada no artigo "Attention Is All You Need" (2017), que transformou o processamento de linguagem natural e o aprendizado de máquina.

## Codificadores (Encoders) e a Criação de Embeddings

Os modelos codificadores são projetados para uma tarefa principal: codificar texto, ou seja, produzir embeddings.

### O que é um Embedding?

Um embedding é a conversão de uma sequência de palavras em uma representação numérica (um vetor ou uma sequência de vetores). O objetivo é que essa representação capture a semântica ou o significado do texto.

### Funcionamento Prático: O Exemplo BERT

Imagine a frase: "Eles me enviaram um".\
Em um modelo como o BERT:

- A frase é fornecida como entrada.

- O codificador produz uma representação vetorial para cada palavra.

- Além disso, gera um vetor que representa a sentença inteira.

### Aplicações dos Codificadores

Esses vetores de saída são projetados para serem usados por outros modelos em tarefas como:

- Classificação de texto (ex.: análise de sentimentos)

- Regressão

- Busca Semântica / Vector Search: Uma aplicação extremamente poderosa. Consiste em:

   - Codificar todos os documentos de um banco de dados e armazenar seus embeddings em um índice.

   - Quando uma nova consulta (texto) é recebida, ela também é codificada.

   - O sistema então compara a similaridade do embedding da consulta com os embeddings de todos os documentos.

   - Os documentos mais similares (em significado) são retornados.

## Decodificadores (Decoders) e a Geração de Texto

Modelos decodificadores são os mais conhecidos atualmente (ex.: GPT-4, Cohere Command, Llama). Sua função é gerar texto.

### Funcionamento Básico: Um Token de Cada Vez

Um decodificador funciona de maneira sequencial:

- Recebe uma sequência de tokens (palavras ou partes de palavras) como entrada.

- Com base nessa entrada, calcula uma distribuição de probabilidade sobre todo o seu vocabulário.

- Emite o token mais provável para ser o próximo na sequência.

É crucial entender: um decodificador gera apenas um token por vez.

### Como Gerar Sequências Longas?

Para gerar frases, parágrafos ou documentos completos, o processo é iterativo e computacionalmente custoso:

- A sequência de entrada é fornecida e o modelo gera o primeiro token.

- Esse token gerado é anexado à sequência de entrada.

- Essa nova sequência, agora maior, é alimentada novamente no modelo para gerar o token seguinte.

- O processo se repete até que uma condição de parada seja atingida (ex.: um token de "fim de texto" seja gerado ou um limite de comprimento seja alcançado).

### Capacidades dos Decodificadores Modernos

Esses modelos se popularizaram devido à sua impressionante capacidade de:

- Gerar texto fluente e coerente.

- Responder a perguntas.

- Participar de diálogos.

- Realizar uma variedade de tarefas complexas.

## Modelos Codificador-Decodificador

Uma terceira arquitetaria combina os dois blocos anteriores, "colando" um codificador a um decodificador.

### Aplicação Primária: Tarefas de Sequência para Sequência

Esses modelos são tradicionalmente usados para tarefas como tradução automática. O processo funciona da seguinte forma:

- Codificação: Os tokens do texto de origem (ex.: em inglês) são passados para o codificador, que gera embeddings para toda a sentença.

- Decodificação: Esses embeddings são então passados para o decodificador.

- Geração Iterativa: O decodificador começa a gerar os tokens do texto-alvo (ex.: em português), um por vez. Cada token gerado é realimentado no decodificador, junto com a informação do codificador, para gerar o próximo token, até que a tradução esteja completa.







