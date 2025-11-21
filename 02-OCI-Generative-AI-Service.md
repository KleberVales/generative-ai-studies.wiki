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

# Engenharia de Prompts para Modelos de Linguagem

## 1. Conceitos Fundamentais: Prompt e Engenharia de Prompts

- Prompt: É a entrada de texto ou instrução inicial fornecida a um Modelo de Linguagem Grande (LLM). É como o usuário se comunica e interage com o modelo.

- Engenharia de Prompts: É o processo de refinar iterativamente um prompt com o objetivo de elicitar um estilo ou tipo específico de resposta do LLM. É uma arte e uma ciência de se comunicar efetivamente com a IA.

2. A Evolução dos LLMs: De Completadores a Seguidores de Instruções

Os LLMs fundamentais são, em sua essência, preditores da próxima palavra. Eles são treinados para prever a sequência mais provável de tokens com base no texto anterior.

- Exemplo: Dado o prompt "Há quatro anos e sete meses, nossos...", um LLM de completamento provavelmente continuaria com "...antepassados trouxeram à luz uma nova nação...", completando o famoso discurso de Lincoln.

No entanto, essa natureza de "completador de texto" é limitada. Para que um LLM execute uma tarefa (como responder uma pergunta), o usuário teria que formular a entrada de modo que a "continuação natural" fosse a resposta desejada, o que é impraticável.

A solução para isso foi o Ajuste Fino (Fine-Tuning) com Alinhamento.

- Alinhamento por RLHF: Modelos modernos, como o Llama 2-Chat, passam por um processo avançado de treinamento chamado Aprendizado por Reforço com Feedback Humano (RLHF).

- Como funciona:

   - Anotadores humanos escrevem prompts e avaliam as saídas do modelo.

   - Esse feedback é usado para treinar um modelo de recompensa que aprende as preferências humanas.

   - O modelo principal é então refinado (com RLHF) para alinhar seu comportamento com essas preferências, tornando-o melhor em seguir instruções escritas de forma segura e útil.

Conclusão: Os LLMs atuais que usamos (especialmente os otimizados para chat) são modelos instruídos, graças a técnicas como o RLHF. Eles foram especificamente ajustados para entender e executar comandos.

## 3. Estratégias Básicas de Engenharia de Prompts

### A. Aprendizado em Contexto (In-Context Learning) e Prompting Few-Shot

Esta é uma das estratégias mais poderosas e não envolve alterar os parâmetros do modelo. Consiste em condicionar o LLM fornecendo demonstrações da tarefa que ele deve realizar diretamente no prompt.

- K-Shot Prompting: Significa incluir K exemplos da tarefa no prompt. K pode ser 1, 2, 3, etc.

- Zero-Shot Prompting: Quando você dá apenas a descrição da tarefa, sem nenhum exemplo.

**Exemplo de *3-Shot Prompting* para Tradução:**

```text

// ISSO É O PROMPT COMPLETO ENVIADO AO MODELO
Traduza Inglês para Francês:
sea otter => loutre de mer
peppermint => menthe poivrée
plush girafe => girafe peluche
cheese => 

```
O modelo, ao ver os três exemplos, entende o padrão e completa a tradução de "cheese" para "fromage".

Eficácia: É amplamente aceito que o few-shot prompting (com exemplos) geralmente produz resultados superiores ao zero-shot prompting (sem exemplos).

### B. A Importância Crucial do Formato do Prompt
Modelos como o Llama 2 foram treinados com um formato de prompt específico. Ignorar esse formato pode levar a resultados inferiores ou inesperados.

**Exemplo do Formato Llama 2 para Diálogo:**

```text
<s>
[INST]
<<SYS>>
{Seu Prompt de Sistema Aqui}
<</SYS>>

{Mensagem do Usuário Aqui}
[/INST]
```
- Tags Específicas: O modelo espera tags como <s>, [INST], <<SYS>> para delimitar instruções do sistema e mensagens do usuário.

- Prompt de Sistema: A seção <<SYS>> é usada para guiar o comportamento do modelo (ex.: "Você é um assistente útil e seguro. Seja conciso em suas respostas."). Alterar esse contexto influencia diretamente a saída.

**Conclusão:** Para obter os melhores resultados, é essencial seguir estritamente o formato de prompt documentado para o modelo que você está usando.

## 4. Estratégias Avançadas de Prompting

### A. Prompting de Cadeia de Pensamento (Chain-of-Thought)

Esta técnica é usada para tarefas complexas que exigem raciocínio. A ideia é instruir o modelo a decompor o problema em etapas menores, mostrando o "passo a passo" do raciocínio.

- Como funciona: O prompt inclui exemplos onde a resposta mostra os passos intermediários de cálculo ou lógica, não apenas a resposta final.

- Exemplo (Problema de Lógica):

   - Pergunta: "Uma fazenda tem 15 ovelhas e 8 cabras. Todas as ovelhas menos 5 fugiram. Quantos animais sobraram?"

   - Resposta do Modelo (com Chain-of-Thought):

       - *"Calcule quantas ovelhas fugiram: 15 ovelhas totais - 5 que não fugiram = 10 ovelhas que fugiram."*

       - *"Calcule quantas ovelhas sobraram: 15 - 10 = 5 ovelhas."*

       - *"Some as ovelhas restantes com as cabras: 5 ovelhas + 8 cabras = 13 animais."*

       - Resposta Final: "13"

Esta abordagem permite que o modelo resolva problemas multi-etapas com muito mais precisão.

### B. Cadeia de Pensamento Zero-Shot (Zero-Shot Chain-of-Thought)

Uma variação da técnica anterior que não requer exemplos no prompt.

- Como funciona: Basta anexar uma frase como "Vamos pensar passo a passo" ou "Vamos resolver isso gradualmente" ao final da pergunta.

- Exemplo:

   - Pergunta: "Se uma pizza é dividida em 8 pedaços e João comeu 3, qual fração da pizza resta? Vamos pensar passo a passo."

   - O modelo, guiado por essa instrução, provavelmente quebrará o problema sozinho: *"João comeu 3/8. A pizza inteira é 8/8. Portanto, restam 8/8 - 3/8 = 5/8."*

É uma estratégia simples e surpreendentemente eficaz para induzir o raciocínio lógico sem a necessidade de exemplos prévios.

## Resumo das Estratégias

Estratégia | Descrição | Melhor Para
-- | -- | --
Zero-Shot | Apenas a instrução, sem exemplos. | Tarefas simples e diretas.
Few-Shot | A instrução + alguns exemplos. | Ensinar padrões ou formatos específicos de resposta.
Formato de Prompt | Seguir a estrutura exata que o modelo espera. | Garantir o desempenho ideal, especialmente em modelos como Llama 2.
Cadeia de Pensamento | Incluir ou solicitar etapas de raciocínio. | Problemas complexos de matemática, lógica ou planejamento.

# Personalizando Modelos de Linguagem com Seus Dados

## 1. Por que não Treinar um LLM do Zero?

Treinar um Modelo de Linguagem Grande (LLM) a partir do zero com seus dados não é uma ideia recomendada devido a três grandes obstáculos:

- Custo Proibitivo:

   - Treinar um modelo com ~10 bilhões de parâmetros pode custar cerca de US$ 1 milhão.

- Volume Massivo de Dados:

   - Modelos como o Llama 2 da Meta foram treinados em 2 trilhões de tokens (equivalente a aproximadamente um bilhão de peças processuais).

   - É necessário um enorme volume de dados anotados e categorizados, o que é intensivo em mão de obra.

- Alta Especialização Técnica:

   - O pré-treinamento exige um conhecimento profundo para monitorar o desempenho do modelo, lidar com falhas de hardware e entender suas limitações.

## 2. As Três Estratégias Práticas de Personalização
Dada a inviabilidade de treinar do zero, existem três abordagens principais para customizar LLMs para suas necessidades.

### Estratégia A: Aprendizado em Contexto (In-Context Learning)

- O que é: Ensinar o modelo a realizar uma tarefa fornecendo demonstrações diretamente no prompt.

- Técnicas:

   - Few-Shot Prompting: Incluir alguns exemplos de entrada e saída no prompt.

   - Exemplo: Fornecer pares "inglês => francês" para ensinar tradução.

   - Chain-of-Thought Prompting: Instruir o modelo a decompor um problema complexo em etapas e resolver cada uma.

- Vantagem: Simples, rápido e sem custo de treinamento.

- Limitação Principal: Restrita pelo tamanho da janela de contexto do modelo (ex: 4.096 tokens). Muitos exemplos ou contextos longos não cabem no prompt.

### Estratégia B: Ajuste Fino (Fine-Tuning)

- O que é: Otimizar um modelo já pré-treinado usando um conjunto de dados menor e específico do seu domínio.

- Quando Usar:

   - Quando o modelo pré-treinado tem desempenho insuficiente em uma tarefa específica.

   - Quando os dados necessários são grandes demais para caber no prompt.

   - Quando a latência (tempo de resposta) do modelo atual é muito alta.

- Vantagens:

   - Melhora o Desempenho: O modelo se adapta ao estilo, tom e preferências humanas desejadas, gerando respostas mais relevantes.

   - Aumenta a Eficiência: Reduz o número de tokens necessários para um bom desempenho, podendo resultar em um modelo menor e mais rápido.

Desvantagens:

   - Requer um conjunto de dados rotulado, que pode ser caro e demorado para criar.

   - Processo complexo e que exige mão de obra especializada.

### Estratégia C: Geração Aumentada por Recuperação (RAG)

- O que é: Conectar o LLM a uma base de conhecimento externa (ex: banco de dados, wiki, documentos) para fornecer respostas fundamentadas (grounded) em informações específicas.

- Como Funciona (Exemplo - Chatbot de Varejo):

   - Usuário pergunta: "Posso devolver o vestido que acabei de comprar?"

   - O sistema RAG recupera a política de devolução da base de dados da empresa.

   - O LLM gera uma resposta fundamentada nessa política: "Devoluções devem ser feitas em até 30 dias. Itens comprados em promoção não podem ser devolvidos."

- Quando Usar:

   - Quando os dados mudam com frequência (ex: políticas internas).

   - Para reduzir alucinações, forçando o modelo a se basear em dados concretos.

- Vantagens:

   - Acesso a dados sempre atualizados.

   - Respostas verificáveis e fundamentadas.

   - Não requer fine-tuning** do modelo.

- Desvantagens:

   - Configuração mais complexa.

   - Requer uma fonte de dados compatível para alimentar o sistema.

## 3. Comparação e Quadro Decisório

A tabela abaixo resume quando usar cada técnica:

Técnica | Melhor Para... | Vantagens | Desvantagens
-- | -- | -- | --
Prompting (Few-Shot) | Tarefas que o LLM já basicamente entende; prototipagem rápida. | Simples, sem custo de treinamento. | Limitado pelo contexto; adiciona latência.
Ajuste Fino (Fine-Tuning) | Quando o LLM performa mal em uma tarefa; necessidade de estilo específico; alta latência. | Alta performance; modelo eficiente. | Consome muitos recursos; precisa de dados rotulados.
RAG | Dados que mudam rápido; mitigar alucinações; acessar conhecimento privado. | Dados atualizados; respostas fundamentadas. | Complexo de configurar; precisa de base de dados.

**Como Escolher? Um Framework Prático**

A escolha não é "ou um ou outro", mas sim "quando e como combiná-los". Pense em duas dimensões:

Otimização de Contexto (Eixo X): O que o modelo precisa saber? (Informações específicas, dados atualizados).

Otimização do LLM (Eixo Y): O que o modelo precisa fazer? (Seguir instruções complexas, adotar um estilo).

**A Jornada Típica de Personalização:**

- Comece com Prompting Simples: É a forma mais rápida de testar e estabelecer uma linha de base de desempenho.

- Evolua para Few-Shot: Adicione exemplos no prompt para melhorar a qualidade das respostas.

- Incorpore o RAG: Se o problema é falta de contexto ou dados privados, conecte o modelo à sua base de conhecimento.

- Considere o Fine-Tuning: Se, mesmo com RAG, o modelo não gera respostas no estilo ou formato desejado, use fine-tuning para refinar seu comportamento.

- Otimize Iterativamente: Você pode voltar e melhorar o sistema RAG (ex: o mecanismo de busca) mesmo após o fine-tuning, em um ciclo contínuo de melhoria.

Conclusão: Essas três técnicas são complementares e aditivas. Um projeto robusto de IA frequentemente utilizará uma combinação de prompting, RAG e fine-tuning em diferentes estágios para atingir o resultado ideal.

# Fine-Tuning e Inferência no OCI Generative AI Service

## 1. Conceitos Fundamentais

- Fine-Tuning (Ajuste Fino): É o processo de pegar um modelo base pré-treinado e fornecer treinamento adicional usando um conjunto de dados personalizados. O resultado é um Modelo Personalizado (Custom Model).

- Inferência: No contexto de LLMs, refere-se ao processo onde o modelo recebe um novo texto de entrada e gera texto de saída com base no que aprendeu durante o treinamento e o fine-tuning. O ponto de acesso para isso é chamado de Endpoint de Modelo.

## 2. Fluxo de Trabalho no OCI Generative AI

### A. Fluxo do Fine-Tuning (Criação de Modelo Personalizado)

- Criar um Cluster de IA Dedicado do tipo "Fine-Tuning Cluster".

- Preparar os Dados de Treinamento (conjunto de dados anotados com pares de entrada/saída).

- Iniciar o Processo de Fine-Tuning no cluster.

- Obter o Modelo Personalizado gerado pelo processo.

### B. Fluxo da Inferência (Hospedagem e Uso do Modelo)

- Criar um Cluster de IA Dedicado do tipo "Hosting Cluster" (Cluster de Hospedagem).

- Criar um Endpoint de Modelo neste cluster.

- Servir Tráfego: Enviar solicitações para o endpoint e receber respostas do modelo.

## 3. Clusters de IA Dedicados

Os clusters são o coração do serviço para fine-tuning e inferência.

- Conceito: Implantação de GPU de locatário único (single-tenant). As GPUs no cluster hospedam apenas os seus modelos, não sendo compartilhadas com outros clientes.

- Vantagens:

   - Desempenho Consistente: A vazão (throughput) do modelo é previsível.

   - Facilidade de Dimensionamento: É mais fácil determinar o tamanho do cluster necessário.

- Tipos de Cluster:

   - Fine-Tuning Cluster: Usado exclusivamente para treinar modelos personalizados.

   - Hosting Cluster: Usado exclusivamente para hospedar os endpoints de modelo e realizar inferência.

## 4. O Fine-Tuning T-Few: Eficiente e Econômico

O OCI Generative AI suporta duas técnicas de fine-tuning:

### A. Fine-Tuning Tradicional (Vanilla)

- Atualiza os pesos de todas (ou da maioria) das camadas do modelo base.

- Desvantagens: Requer mais tempo de treinamento e tem custo de serviço mais alto.

### B. Fine-Tuning T-Few (Recomendado)

Esta é uma técnica de Few-Shot Parameter Efficient Fine-Tuning (PEFT), muito mais eficiente.

- Como Funciona:

   - Camadas Adicionais: Insere novas camadas no modelo base. Essas camadas representam apenas ~0,01% do tamanho total do modelo original.

   - Atualização Seletiva: Durante o fine-tuning, apenas os pesos dessas novas camadas T-Few são atualizados. Os pesos originais do modelo base permanecem praticamente intactos.

- Vantagens:

   - Redução drástica no tempo de treinamento.

   - Redução significativa do custo comparado ao método Vanilla.

   - Mantém a qualidade e a capacidade do modelo, adaptando-o à nova tarefa.

**Processo Simplificado do T-Few:**

- Parte dos pesos do modelo base e de um conjunto de dados anotado.

- Gera um conjunto suplementar de pesos (as camadas T-Few, ~0,01% do modelo).

- Propaga e ajusta apenas esses pesos T-Few durante o treinamento, sem alterar massivamente o modelo original.

## 5. Eficiência na Inferência com Modelos T-Few

A inferência é computacionalmente cara. A arquitetura T-Few traz uma grande vantagem também nesta etapa.

### O Problema: Memória de GPU Limitada

- GPUs têm memória finita.

- Trocar entre modelos diferentes geralmente exige recarregar todo o modelo na memória, causando alta sobrecarga (overhead) e latência.

### A Solução: Compartilhamento de Parâmetros

Em um Hosting Cluster do OCI:

- É possível hospedar 1 endpoint do modelo base + até n endpoints de modelos personalizados (fine-tuned) concorrentemente no mesmo cluster.

- Como os modelos personalizados T-Few compartilham ~99,99% dos pesos com o modelo base, a arquitetura permite o compartilhamento de parâmetros.

- Benefício: As partes comuns dos modelos são carregadas na memória da GPU uma única vez e compartilhadas entre todas as instâncias.

- Resultado:

   - Redução massiva no uso de memória GPU.

   - Sobrecarga mínima ao alternar entre solicitações para diferentes modelos derivados do mesmo base.

   - Custo de inferência significativamente menor, pois você consegue servir mais modelos com menos recursos.

**Recursos Adicionais:**

Os endpoints podem ser desativados e reativados conforme a necessidade, permitindo um gerenciamento flexível de custos.

## Resumo das Vantagens do T-Few no OCI


Estágio | Vantagem
-- | --
Treinamento (Fine-Tuning) | Mais rápido e barato que o método Vanilla.
Inferência (Hosting) | Compartilhamento de memória no cluster, permitindo múltiplos modelos com custo reduzido e sobrecarga mínima.

# Dimensionamento e Precificação de Clusters de IA Dedicados no OCI

## 1. Tipos de Unidade de Cluster

Existem quatro tipos principais de clusters de IA dedicados no OCI Generative AI Service, cada um projetado para tipos específicos de modelo e tarefa.

Tipo de Unidade de Cluster | Finalidade Principal | Modelos Suportados (Exemplos)
-- | -- | --
Large Cohere Dedicated | Fine-tuning e Hospedagem | Família Cohere Command R (ex: Command R+).
Small Cohere Dedicated | Fine-tuning e Hospedagem | Família Cohere Command R (ex: Command R).
Embed Cohere Dedicated | Apenas Hospedagem | Modelos de Embedding da Cohere (Inglês, Multilíngue e versões Lite).
Large Meta Dedicated | Fine-tuning e Hospedagem | Família Meta Llama (ex: Llama 3.3 70B, Llama 3.1 405B, Llama 3.2 Vision).

**Observações Importantes:**

- Sem Mistura: Os clusters são específicos do provedor do modelo. Você não pode usar um cluster Cohere para modelos Meta, e vice-versa.

- Limites de Serviço: Por padrão, o limite para essas unidades é zero em seu tenancy. É necessário solicitar um aumento de limite de serviço usando os nomes específicos de SKU (ex: dedicated-unit-large-cohere-count) para poder provisioná-las.

- Sem Fine-tuning para Embeddings: Não é suportado o ajuste fino de modelos de embedding, apenas sua hospedagem para inferência.

## 2. Guia de Dimensionamento por Modelo

A tabela abaixo mostra quantas unidades de cada tipo são necessárias para diferentes atividades. Consulte sempre a documentação mais recente, pois essas especificações podem mudar.

Modelo | Atividade | Tipo de Unidade Requerido | Quantidade de Unidades
-- | -- | -- | --
Cohere Command R+ | Hospedagem | Large Cohere Dedicated | 2
Cohere Command R | Fine-Tuning | Small Cohere Dedicated | 8
Cohere Command R | Hospedagem | Small Cohere Dedicated | 1
Meta Llama 3.3 / 3.1 | Fine-Tuning | Large Meta Dedicated | 4
Meta Llama 3.3 / 3.1 | Hospedagem | Large Meta Dedicated | 1
Cohere Embed Models | Hospedagem | Embed Cohere Dedicated | 1

**Exemplo de Dimensionamento:**

Suponha que você queira fazer o fine-tuning e depois hospedar o modelo Cohere Command R.

- Fine-tuning: Requer 8 unidades do tipo Small Cohere Dedicated.

- Hospedagem: Requer 1 unidade do tipo Small Cohere Dedicated.

- Total Necessário: 8 + 1 = 9 unidades de Small Cohere Dedicated. Você precisaria solicitar o aumento do limite de serviço para 9.

## 3. Precificação: Um Exemplo Prático

Vamos calcular o custo mensal para um cenário específico.

**Cenário: "Bob"**

- Objetivo: Fazer fine-tuning do modelo Cohere Command R e depois hospedá-lo.

- Frequência: Executa o fine-tuning uma vez por semana durante um mês (4 vezes).

- Duração do Fine-tuning: Cada job leva 5 horas para ser concluído.

- Hospedagem: O modelo personalizado fica hospedado continuamente durante o mês inteiro.

### Passo 1: Calcular as Horas-Unidade Necessárias

Atividade | Unidades Requeridas | Duração | Cálculo das Horas-Unidade
-- | -- | -- | --
Fine-tuning | 8 unidades | 5 horas/semana × 4 semanas | 8 × 5 × 4 = 160 horas-unidade
Hospedagem | 1 unidade | 24h/dia × 31 dias = 744 horas/mês | 1 × 744 = 744 horas-unidade

Total de Horas-Unidade no Mês: 160 (fine-tuning) + 744 (hospedagem) = 904 horas-unidade

### Passo 2: Calcular o Custo Total

- Suponha que o preço por hora-unidade do Small Cohere Dedicated seja $6.50 (valor ilustrativo; verifique o preço atual).

- Cálculo: 904 horas-unidade × $6.50/hora-unidade = $5,876.00

**Considerações de Cobrança:**

- Hospedagem: Cobrança mínima é por um mês completo (744 horas), mesmo que você desligue o cluster antes.

- Fine-tuning: Cobrança mínima é por 1 hora. Trabalhos com duração inferior a 1 hora serão cobrados como 1 hora. Após a primeira hora, a cobrança é por hora de uso.

## Resumo das Informações Chave

Escolha o Tipo de Cluster Corretamente: A seleção depende do provedor do modelo (Cohere/Meta) e da tarefa (fine-tuning/hospedagem/embedding).

Solicite Aumento de Limite: Lembre-se de solicitar o aumento dos limites de serviço para as unidades de cluster necessárias antes de começar.

Dimensione com a Tabela: Use a tabela de dimensionamento para calcular quantas unidades você precisa para seus modelos e atividades específicos.

Entenda o Modelo de Custo: O custo é baseado em horas-unidade. A hospedagem tem um compromisso mínimo de um mês, enquanto o fine-tuning é cobrado pelo tempo de execução real (com mínimo de 1 hora).

# Configuração de Fine-Tuning em IA Generativa

## 1. Métodos de Treinamento: T-Few e LoRA

O serviço oferece dois métodos de Ajuste Fino Eficiente de Parâmetros (PEFT), que permitem adaptar um modelo sem reconstruí-lo completamente.

- **Objetivo do PEFT:** Fazer pequenos ajustes em um modelo complexo para uma nova tarefa, sem alterar todos os seus parâmetros.

Analogia: Pense em um modelo de deep learning como uma máquina complexa com muitas peças.

Método | Analogia | Funcionamento Técnico
-- | -- | --
T-Few | Adicionar "peças auxiliares" à máquina. | Insere novas camadas no modelo para ajustar seu comportamento, modificando apenas uma fração mínima dos pesos (~0,01%).
LoRA (Low Rank Adaptation) | Acoplar "engrenagens especiais" à máquina. | Adiciona e treina matrizes de baixo posto nos mecanismos de atenção do modelo, deixando os pesos originais congelados.

Ambos os métodos permitem que a "máquina" (o modelo) execute uma nova tarefa sem precisar de uma reengenharia completa, sendo eficientes em custo e tempo.

## 2. Hiperparâmetros de Fine-Tuning e Suas Funções

Os hiperparâmetros controlam o processo de treinamento. Continuando com a analogia da máquina:

Hiperparâmetro | Analogia ("A Máquina") | Definição Técnica
-- | -- | --
Épocas de Treinamento (Total Training Epochs) | Quantas vezes a máquina estuda o manual de instruções. | Número de vezes que o modelo processa todo o conjunto de dados de treinamento.
Tamanho do Lote (Training Batch Size) | Quantas páginas do manual a máquina estuda de uma vez. | Número de amostras de treinamento processadas antes de o modelo atualizar seus pesos.
Taxa de Aprendizado (Learning Rate) | Quão rapidamente a máquina ajusta suas configurações com base no que aprendeu. | O tamanho do passo a cada atualização. Controla a velocidade da convergência.
Limite de Parada Antecipada (Early Stopping Threshold) | O padrão mínimo de melhoria que a máquina deve atingir para continuar estudando. | Uma métrica (ex.: perda) que, se não for melhorada, pode interromper o treinamento.
Paciência da Parada Antecipada (Early Stopping Patience) | Por quanto tempo a máquina espera sem ver melhorias antes de desistir. | Número de épocas sem melhoria antes de interromper o treinamento.
Intervalo de Log de Métricas (Log Model Metrics Interval) | Com que frequência a máquina verifica e anota seu progresso. | A cada quantos passos (steps) as métricas de avaliação são calculadas e registradas.

Nota: Os intervalos válidos e valores padrão podem mudar. Sempre consulte a documentação mais recente para configurar seu treinamento.

## 3. Avaliando os Resultados do Fine-Tuning
Após o treinamento, é crucial medir se o modelo personalizado tem um bom desempenho. Duas métricas principais são usadas:

### A. Acurácia (Accuracy)

- O que mede: A porcentagem de tokens gerados pelo modelo que correspondem exatamente aos tokens da resposta correta anotada (ground truth).

- Limitação: É uma métrica rígida. Mesmo que a saída do modelo tenha o mesmo significado, se usar sinônimos ou palavras diferentes, a acurácia será baixa.

**Exemplo de Cálculo:**

- Resposta Correta (Anotada): "O gato sentou no tapete."

- Resposta do Modelo: "O gato dormiu no carpete."

- Análise:

   - Tokens Corretos: "O", "gato", "no", "o" → 4 corretos.

   - Tokens Incorretos: "dormiu" (deveria ser "sentou"), "carpete" (deveria ser "tapete") → 2 incorretos.

- Acurácia: 4 acertos / 6 tokens totais = 67%.

### B. Perda (Loss)

- O que mede: Quão "erradas" as previsões do modelo são. É calculada pela diferença entre a distribuição de probabilidade gerada pelo modelo e a saída ideal.

- Vantagem: É a métrica preferida para IA Generativa, pois captura nuances de significado e contexto, não apenas correspondência exata de palavras.

**Exemplos Comparativos:**

1. Baixa Perda (Bom):

   - Resposta Correta: "O gato sentou no tapete."

   - Resposta do Modelo: "O gato dormiu no carpete."

   - Interpretação: Embora as palavras não sejam idênticas, o contexto e significado são muito similares (um gato realizando uma ação de repouso em um revestimento de piso). A perda é relativamente baixa.

2. Alta Perda (Ruim):

   - Resposta Correta: "O gato sentou no tapete."

   - Resposta do Modelo: "O avião voou à meia-noite."

   - Interpretação: A saída é completamente irrelevante e sem relação com a resposta correta. A perda é muito alta.

**Escala da Perda:**

- Perda = 0: Saída perfeita (praticamente impossível).

- Perda Alta: Saídas aleatórias ou muito incorretas.

- Tendência Ideal: A perda deve diminuir durante o treinamento, indicando que o modelo está aprendendo.

## Resumo das Métricas de Avaliação

Métrica | Mede... | Ideal para... | Limitação
-- | -- | -- | --
Acurácia | Correspondência exata de palavras. | Tarefas com uma única resposta correta e bem definida. | Punitiva com sinônimos e reformulações, mesmo que semanticamente corretas.
Perda (Loss) | A distância semântica/probabilística entre a previsão e o ideal. | Avaliar modelos generativos onde a criatividade e variação são aceitáveis. | Mais complexa de interpretar diretamente.

# Arquitetura de Segurança no OCI Generative AI

A segurança e a privacidade das cargas de trabalho dos clientes são um princípio de design essencial do serviço. Essa garantia é alcançada através de uma arquitetura de múltiplas camadas.

## 1. Isolamento Físico e de Rede

A base da segurança é o isolamento da infraestrutura subjacente.

- Clusters de IA Dedicados: As GPUs alocadas para as tarefas de um cliente são isoladas fisicamente das GPUs de outros clientes.

- Rede Dedicada: Essas GPUs operam dentro de uma rede RDMA (Remote Direct Memory Access) dedicada, também isolada. Isso garante alto desempenho e segurança de rede.

- Conclusão: Cada cliente recebe um ambiente de computação single-tenant (locatário único), assegurando que seus recursos não sejam compartilhados.

## 2. Isolamento Lógico de Dados e Modelos

O isolamento vai além do hardware, estendendo-se aos dados e modelos.

- Confinamento no Cluster: Um cluster de IA dedicado lida apenas com os modelos (base e personalizados) de um único cliente.

- Isolamento de Acesso: O acesso aos dados e modelos é restrito ao tenancy (conta) do cliente. Um cliente não pode visualizar, acessar ou interferir nos modelos ou dados de outro cliente.

- Exemplo Ilustrativo:

   - O Cliente 1 tem seu cluster com seus modelos personalizados. Sua aplicação só pode acessar esses modelos.

   - O Cliente 2 tem um cluster totalmente separado. A aplicação do Cliente 2 não tem como acessar os modelos do Cliente 1, e vice-versa.

Este design garante isolamento completo de modelos e dados, criando um limite de segurança claro entre diferentes clientes.

## 3. Integração com Serviços de Segurança do OCI

O serviço Generative AI se integra e aproveita os robustos serviços de segurança já existentes na plataforma OCI.

### A. Identity and Access Management (IAM)

- **Função:** Gerencia autenticação e autorização.

- **Como é usado:** Permite controlar quem (usuários, aplicações) tem acesso ao serviço e o que podem fazer.

- **Exemplo:** É possível criar políticas para que a "Aplicação X" tenha permissão para usar apenas o "Modelo Personalizado Y", enquanto a "Aplicação Z" só pode acessar o modelo base.

### B. Key Management (KMS)

- **Função:** Armazena e gerencia chaves de criptografia de forma segura.

- **Como é usado:** As chaves dos modelos base são armazenadas e gerenciadas de forma segura pelo KMS.

### C. Object Storage

- Função: Serviço de armazenamento de objetos durável e seguro.

- Como é usado: Os pesos dos modelos personalizados (resultado do fine-tuning) são armazenados no Object Storage.

- Segurança Integrada: Por padrão, todos os dados no Object Storage são criptografados, e as chaves de criptografia podem ser gerenciadas pelo serviço KMS.

## Resumo da Arquitetura de Segurança

Camada de Segurança | Mecanismo | Benefício
-- | -- | --
Infraestrutura | Clusters de GPU Dedicados + Rede RDMA Dedicada. | Isolamento físico e de rede, desempenho consistente.
Dados/Modelos | Confinamento de modelos e dados no tenancy do cliente. | Isolamento lógico, prevenção de acesso cruzado entre clientes.
Acesso e Identidade | Integração com OCI IAM. | Controle granular de acesso (autenticação e autorização).
Criptografia | Integração com OCI KMS e Object Storage. | Dados e modelos criptografados em repouso.

