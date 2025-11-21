# OCI Generative AI

## Visão Geral do OCI Generative AI Service

### O que é o Serviço?

O OCI Generative AI Service é um serviço totalmente gerenciado que oferece um conjunto de Modelos de Linguagem Grande (LLMs) personalizáveis por meio de uma única API, para a construção de aplicações de IA generativa.

- Acesso Unificado por API: Oferece flexibilidade para usar diferentes modelos base (foundation models) com alterações mínimas de código.

- Arquitetura Serverless: Não é necessário gerenciar nenhuma infraestrutura subjacente.

## 1. Os Três Pilares Principais do Serviço

O serviço é definido por três características fundamentais:

1. Escolha de Modelos Base Pré-treinados: Fornecidos pela Meta e Cohere.

2. Ajuste Fino (Fine-Tuning) Flexível: Permite criar modelos personalizados com seus próprios dados.

3. Clusters de IA Dedicados: Infraestrutura de GPU para fine-tuning e inferência.

## 2. Como o Serviço Funciona?

O funcionamento básico é direto:

- Entrada: O usuário fornece um texto de entrada (um prompt).

- Processamento: O serviço "raciocina" sobre o texto.

- Saída: Gera uma resposta inteligente.

O serviço é construído para entender, gerar e processar linguagem humana em grande escala, permitindo casos de uso como:

- Chatbots e diálogo.

- Geração de texto.

- Recuperação de informação.

- Busca semântica.

## 3. Modelos Base Pré-treinados

O serviço oferece duas categorias principais de modelos:

### A. Modelos de Chat (Conversacionais)

Estes são modelos sintonizados para seguir instruções e manter conversas, mantendo o contexto das interações anteriores.

- Command R+ (Cohere):

   - Modelo mais poderoso.

   - Capacidade maior: suporta prompts de até 128.000 tokens.

   - Custo mais elevado.

- Command R (Cohere):

   - Modelo de entrada, mais acessível.

   - Capacidade: suporta prompts de até 16.000 tokens.

- Llama 3 70B Instruct (Meta):

   - Um dos modelos de última geração da Meta, também otimizado para seguir instruções.

### B. Modelos de Embedding (Vetorização)

Embeddings convertem texto em vetores numéricos, permitindo que computadores entendam relacionamentos semânticos entre pedaços de texto.

- Embed English (Cohere):

   - Focado em texto em inglês.

- Embed Multilingual (Cohere):

   - Suporta mais de 100 idiomas.

   - Permite:

       - Buscar com uma consulta em francês em documentos franceses.

       - Buscar com uma consulta em chinês em documentos franceses (busca cruzada entre idiomas).

Principal Caso de Uso: Busca Semântica, onde o foco é o significado do texto, e não apenas a correspondência de palavras-chave (busca léxica).

## 4. Ajuste Fino (Fine-Tuning) Flexível

O fine-tuning é o processo de otimizar um modelo pré-treinado usando um conjunto de dados menor e específico de um domínio, resultando em um modelo personalizado.

- Benefícios:

   - Melhora o desempenho do modelo em tarefas e domínios específicos.

   - Aumenta a eficiência do modelo para sua necessidade particular.

- Quando Usar: Quando um modelo pré-treinado não tem um desempenho adequado para sua tarefa ou precisa aprender algo novo.

- Método T-FEW no OCI:

   - O serviço utiliza uma técnica eficiente chamada T-FEW.

   - Insere novas camadas no modelo base e atualiza apenas uma fração dos seus pesos (parâmetros).

   - Resultado: Reduz drasticamente o tempo de treinamento e o custo comparado ao fine-tuning tradicional (que atualiza todas ou a maioria das camadas).

## 5. Clusters de IA Dedicados

Para hospedar as cargas de trabalho de fine-tuning e inferência, o serviço oferece clusters de IA dedicados.

- O que são: Recursos de computação baseados em GPU isolados para cada cliente.

- Componentes:

   - Pools de GPU Dedicadas: Garantia de capacidade de processamento.

   - Rede de Cluster RDMA Exclusiva: Conecta as GPUs com uma rede de ultrabaixa latência, essencial para criar clusters grandes e eficientes.

- Vantagem de Segurança: As GPUs alocadas para as tarefas de um cliente são isoladas das de outros clientes, proporcionando um ambiente seguro.


# Modelos de Chat no OCI Generative AI Service

## 1. Conceito Fundamental: Tokens

Os Modelos de Linguagem Grande (LLMs) não entendem palavras diretamente, mas sim tokens.

- O que é um token? Pode ser parte de uma palavra, uma palavra completa ou um símbolo de pontuação.

   - Exemplo: "apple" = 1 token.

   - Exemplo: "friendship" = 2 tokens ("friend" + "ship").

- Densidade de Tokens:

   - Texto simples: ~1 token por palavra, em média.

   - Texto complexo (com palavras incomuns): ~2-3 tokens por palavra, em média.

**Exemplo de Tokenização:**

Frase: "Many words map to one token, but some don't: indivisible."

- Número de palavras: 10

- Número de tokens: 15 (incluindo pontuações e a divisão de "indivisible" em "endive" e "Isabel").

## 2. Modelos de Chat Disponíveis

O serviço oferece três famílias principais de modelos:

### A. Command R+ (Cohere)

- Descrição: Modelo conversacional de alto desempenho para seguir instruções.

- Capacidades:

   - Prompt do usuário: até 128.000 tokens.

   - Resposta: até 4.000 tokens por execução.

- Casos de Uso: Perguntas e Respostas (Q&A), recuperação de informação, análise de sentimento, chat.

### B. Command R (Cohere)

- Descrição: Versão menor e mais rápida do Command R+, quase tão capaz.

- Capacidades:

   - Prompt do usuário: até 16.000 tokens.

   - Resposta: até 4.000 tokens por execução.

- Casos de Uso: Ideal quando velocidade e custo são fatores críticos.

### C. Llama 3.1 (Meta)

- Descrição: Família de modelos da Meta, disponível em dois tamanhos.

- Capacidades (para ambos os tamanhos):

   - Prompt do usuário e Resposta: até 128.000 tokens por execução.

- Modelos:

   - Llama 3.1 405B: Modelo de 405 bilhões de parâmetros, o maior publicamente disponível no mercado. Adequado para aplicações empresariais complexas.

   - Llama 3.1 70B: Modelo de 70 bilhões de parâmetros.

## 3. Parâmetros para Controlar a Saída do Modelo

Você pode ajustar vários parâmetros para obter o comportamento desejado na geração de texto.

### A. Máximo de Tokens de Saída

- O que faz: Define o número máximo de tokens que o modelo pode gerar em uma única resposta.

### B. Substituição do Preâmbulo (Preamble Override)

- O que é o Preâmbulo: Uma mensagem de contexto inicial que define o comportamento e estilo geral do modelo durante o chat.

- Substituição: Permite personalizar esse comportamento.

- Exemplo Prático:

   - Preâmbulo Padrão: "Você é um assistente útil." → Resposta: "Claro, posso ajudá-lo com isso..."

   - Preâmbulo Substituído: "Responda como um pirata." → Resposta: "Arrr, claro, meus amáveis marinheros!"

### C. Temperatura (Temperature)

- O que faz: Controla a aleatoriedade da saída.

- Como funciona:

   - Temperatura Baixa (próxima de 0): A saída é mais determinística e previsível. O modelo escolhe quase sempre o token mais provável.

      - Ex: "O céu é [azul]" (probabilidade de 95%).

   - Temperatura Alta (ex: 1 ou mais): A distribuição de probabilidades é "achatada". A saída torna-se mais criativa e imprevisível, pois tokens menos prováveis têm mais chance de serem escolhidos.

      - Ex: "O céu é [o limite]" ou "O céu é [vermelho ao anoitecer]".

### D. Top K

- O que faz: Instrui o modelo a escolher o próximo token apenas entre os K tokens mais prováveis.

- Exemplo: Para a frase "O nome daquele país é [ ]" e K=3, o modelo só considerará os 3 tokens principais (ex: "Estados", "Países", "República") e ignorará todos os outros.

### E. Top P (Amostragem de Núcleo)

- O que faz: Seleciona o próximo token a partir de um conjunto de tokens cujas probabilidades somadas não ultrapassam P (um valor entre 0 e 1).

- Exemplo: Com P=0.15, o modelo somará as probabilidades dos tokens mais prováveis até que a soma atinja 15%. Ele escolherá o próximo token apenas desse grupo. Se P=0.75, os 25% dos tokens menos prováveis são excluídos.

- Uso: Pode ser usado em conjunto com o Top K para um controle mais refinado.

### F. Penalidades de Frequência e Presença

Estes parâmetros ajudam a reduzir repetições no texto gerado.

- Penalidade de Frequência: Aplica uma penalidade a tokens que já apareceram no texto, escalonando com o número de vezes que o token apareceu. Um token que apareceu 10 vezes é mais penalizado do que um que apareceu 1 vez.

- Penalidade de Presença: Aplica uma penalidade a qualquer token que já tenha aparecido pelo menos uma vez, independentemente da frequência.

- Objetivo: Tornar a saída mais natural e diversa, evitando que o modelo fique "preso" repetindo as mesmas palavras ou frases.

## Resumo dos Parâmetros de Geração

Parâmetro | Função Principal | Efeito na Saída
-- | -- | --
Máximo de Tokens | Controla o tamanho da resposta. | Respostas mais curtas ou longas.
Preâmbulo | Define o comportamento e tom do modelo. | Estilo personalizado (ex: formal, descontraído, temático).
Temperatura | Controla a aleatoriedade. | Previsível (baixa) vs. Criativa (alta).
Top K | Restringe a escolha aos K tokens mais prováveis. | Foca em opções comuns; reduz surpresas.
Top P | Restringe a escolha a um grupo por probabilidade acumulada. | Equilíbrio entre coerência e diversidade.
Penalidades | Penaliza tokens repetidos. | Texto mais natural e menos repetitivo.


# Modelos de Embedding no OCI Generative AI Service

## 1. O que são Embeddings?

Embeddings são representações numéricas de um texto, convertidas em sequências de números (vetores).

- Escala do Texto: O texto pode ser uma palavra, uma frase, uma sentença, um parágrafo ou um documento inteiro.

- Objetivo Principal: Facilitar que os computadores compreendam as relações semânticas entre diferentes partes do texto, representando seu significado no espaço vetorial.

## 2. Funcionamento e Aplicações dos Embeddings

### A. Como são Gerados: Codificadores (Encoders)

- Os embeddings são gerados por modelos de LLM do tipo codificador (encoder).

- Processo: O codificador recebe o texto (ex: a frase "They sent me a") e o converte em um conjunto de vetores – um para cada palavra e, muitas vezes, um vetor que representa o significado de toda a sentença.

### B. Aplicação Prática: Tradução Automática

- Os embeddings são a base para tarefas de sequência para sequência, como a tradução automática.

- Fluxo:

   - O codificador transforma a frase de origem (ex: em inglês) em um conjunto de vetores (embeddings).

   - Esses vetores são passados para o decodificador.

   - O decodificador, de forma iterativa, gera os tokens de saída (ex: a tradução em hebraico).

### C. Embeddings de Palavras: Capturando Propriedades

- Os embeddings de palavras capturam propriedades semânticas em um espaço multidimensional.

- Exemplo Ilustrativo (em 2D):

   - Palavras como "filhote de gato" (kitten), "gato" (cat), "filhote de cachorro" (puppy), "cachorro" (dog), "leão" (lion) e "elefante" (elephant) podem ser mapeadas em um gráfico com eixos como "idade" e "tamanho".

   - Na prática, os embeddings reais usam centenas ou milhares de dimensões (coordenadas) para representar nuances muito mais complexas do significado.

### D. Similaridade Numérica e Semântica

- Por serem vetores, podemos calcular a similaridade numérica entre embeddings usando métricas como Similaridade de Cosseno ou Produto Escalar.

- Princípio Fundamental: Embeddings que são numericamente similares também são semanticamente similares (ou seja, seus significados estão próximos).

- Exemplo: O vetor da palavra "cachorro" será numericamente mais próximo do vetor de "filhote" do que dos vetores de "maçã" ou "Paris". Isso permite a formação de agrupamentos (clusters) naturais de palavras relacionadas (ex: animais, frutas, cidades).

### E. Embeddings de Sentenças e Frases

- O conceito se estende para unidades maiores de texto. Um embedding de sentença associa uma frase inteira a um vetor de números.

- Princípio: Sentenças com significados similares recebem vetores similares.

- Exemplo: A frase "companheiros caninos dizem" terá um embedding mais próximo da palavra "latido" do que de "miado", que estaria mais próximo de "amigos felinos dizem".

## 3. Caso de Uso Principal: Geração Aumentada por Recuperação (RAG)

Um dos usos mais importantes dos embeddings é viabilizar sistemas RAG (Retrieval-Augmented Generation), que conectam LLMs a dados corporativos específicos.

### Como o RAG Funciona:

- Preparação do Conhecimento:

   - Um grande corpus de documentos (ex: manuais, artigos) é dividido em pedaços (ex: parágrafos).

   - Um modelo de embedding gera um vetor para cada pedaço de texto.

   - Esses vetores são armazenados em um banco de dados vetorial.

- Operação (Quando uma Pergunta é Feita):

   - A pergunta do usuário é convertida em um vetor usando o mesmo modelo de embedding.

   - O banco de dados vetorial realiza uma busca para encontrar os pedaços de texto mais similares (usando similaridade de cosseno) ao vetor da pergunta.

   - Esses textos recuperados (o contexto relevante) são inseridos no prompt enviado ao LLM.

   - O LLM gera uma resposta fundamentada no contexto fornecido, combinando seu conhecimento geral com a informação específica recuperada.

A qualidade da recuperação é crucial para o sucesso do RAG, e é aqui que a precisão dos modelos de embedding é critical.

## 4. Modelos de Embedding Disponíveis no OCI

O serviço oferece modelos da Cohere para geração de embeddings:

Modelo | Descrição | Dimensões do Vetor | Tokens Máximos por Entrada
-- | -- | -- | --
cohere.embed-english-v3.0 | Modelo de última geração para texto em inglês. Avalia a qualidade do conteúdo, melhorando drasticamente a recuperação em sistemas RAG. | 1.024 | 512
cohere.embed-english-light-v3.0 | Versão menor e mais rápida do modelo em inglês. | 384 | 512
cohere.embed-multilingual-v3.0 | Modelo state-of-the-art para mais de 100 idiomas. Permite busca dentro do mesmo idioma e de forma cruzada (ex: consulta em francês em documentos ingleses). | 1.024 | 512
cohere.embed-multilingual-light-v3.0 | Versão menor e mais rápida do modelo multilíngue. | 384 | 512


### Informações Técnicas Adicionais:

- Entrada: Você pode enviar texto para criar embeddings de duas formas:

   - Fornecendo frases ou parágrafos individualmente via API.

   - Fazendo o upload de um arquivo.

- Limite de Lote: Um máximo de 96 entradas é permitido por execução.

- Recomendação: Sempre que possível, utilize os modelos da série v3.0 devido às suas melhorias significativas na qualidade da recuperação, especialmente com conjuntos de dados complexos.

## Resumo Final

- Embeddings são vetores numéricos que representam o significado do texto.

- Eles permitem medir a similaridade semântica e são a espinha dorsal de sistemas avançados como o RAG.

- O OCI Generative AI Service oferece uma variedade de modelos da Cohere, otimizados para inglês e multilíngue, permitindo que você adicione conhecimento específico às suas aplicações de IA Generativa de forma eficiente.





