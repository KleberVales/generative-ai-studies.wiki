# Integrações do OCI Generative AI com Frameworks e Serviços

O OCI Generative AI oferece poderosas capacidades que podem ser ampliadas ao se integrar com frameworks de código aberto e outros serviços da OCI, permitindo a construção de aplicações sofisticadas.

## 1. Integração com o LangChain

### O que é o LangChain?

O LangChain é um framework projetado para desenvolver aplicações alimentadas por modelos de linguagem. Ele facilita a criação de aplicações contextuais que usam LLMs para responder com base em um contexto fornecido, oferecendo diversos componentes modulares.

### Componentes Principais do LangChain:

- Modelos de Linguagem (LLMs): O núcleo da aplicação.

- Prompts: Modelos para estruturar a entrada para os LLMs.

- Memória (Memory): Mecanismo para armazenar e recuperar o histórico de conversas.

- Cadeias (Chains): Estruturas para conectar múltiplos componentes em um fluxo de trabalho.

- Armazenamentos Vetoriais (Vector Stores): Bancos de dados para armazenar e buscar embeddings.

- Carregadores de Documento (Document Loaders): Para importar dados de várias fontes.

- Divisores de Texto (Text Splitters): Para quebrar documentos grandes em pedaços menores.

A beleza do LangChain está na capacidade de intercâmbio desses componentes. Por exemplo, você pode trocar um LLM por outro com alterações mínimas de código.

### Modelos no LangChain:

- LLMs: Modelos de completamento de texto puro. Recebem um prompt em string como entrada e retornam uma string de completamento.

- Modelos de Chat: São LLMs especialmente ajustados para conversas. Recebem uma lista de mensagens (com papel - role - e conteúdo) como entrada e retornam uma mensagem de IA.

### Prompts no LangChain:

- Prompt Template: Criado a partir de uma string Python formatada, combinando texto fixo e espaços reservados preenchidos durante a execução. Usado principalmente com modelos de geração.

- Chat Prompt Template: Composto por uma lista de mensagens de chat (ex.: mensagem do sistema, mensagem do usuário). Usado com modelos de chat.

Cadeias (Chains) no LangChain:
As cadeias permitem orquestrar vários componentes. Existem duas formas principais de criá-las:

1. LCEL (LangChain Expression Language): A maneira declarativa e preferida.

2. Classes Python do LangChain: Como a classe LLMChain.

### Fluxo de Trabalho Básico: Prompt + Cadeia + LLM

Em vez de invocar um LLM apenas com a consulta do usuário, um fluxo típico no LangChain é:

- Entrada: A consulta do usuário é recebida.

- Prompt: Um modelo de prompt combina a consulta com texto fixo (ex.: instruções) e variáveis de contexto coletadas em tempo de execução para criar um valor de prompt final.

- Cadeia (Chain): Uma cadeia opera em sequência: aceita a entrada, passa para o modelo de prompt e, em seguida, envia o valor de prompt gerado para o LLM.

- Saída: O LLM processa o prompt e gera uma resposta.

### Memória (Memory) no LangChain:

A memória é usada para tornar as conversas com um chatbot contextuais.

- Funcionamento: A cadeia recupera o histórico de conversa (uma série de mensagens) da memória e o passa para o LLM junto com a nova pergunta. Após receber a resposta, a cadeia grava a nova pergunta e a resposta de volta na memória para futuras interações.

- Tipos: O LangChain oferece vários tipos de memória, que podem retornar desde o histórico completo até um resumo ou mesmo entidades específicas extraídas (ex.: nomes).

## 2. Integração com o Oracle Database 23ai

O Oracle Database 23ai pode atuar como um armazenamento vetorial (vector store) de alto desempenho, e o LangChain oferece classes Python para interagir com ele.

### Como o OCI Generative AI se integra ao Oracle 23ai:

- Geração de Embeddings: É possível usar o OCI Generative AI service (via DBMS_VECTOR_CHAIN ou APIs REST) para gerar os embeddings dos seus dados fora do banco de dados antes de armazená-los no Oracle 23ai.

- SELECT AI: O recurso SELECT AI do Oracle 23ai pode utilizar o OCI Generative AI service para traduzir perguntas em linguagem natural em consultas SQL, permitindo que usuários consultem dados de forma intuitiva.

- Aplicações Híbridas: Desenvolvedores podem usar o Python SDK para criar aplicações que utilizam simultaneamente os modelos do OCI Generative AI e o armazenamento vetorial do Oracle Database 23ai, combinando o melhor dos dois serviços.

## Resumo das Possibilidades de Integração

Framework/Serviço | Função na Integração | Benefício
-- | -- | --
LangChain | Framework de orquestração para aplicações de LLM. | Acelera o desenvolvimento com componentes modulares e intercambiáveis (modelos, prompts, memória, cadeias).
Oracle Database 23ai | Armazenamento Vetorial (Vector Store) de alto desempenho. | Fornece um banco de dados robusto e seguro para armazenar e buscar embeddings para sistemas RAG.
OCI Generative AI | Fornece os modelos de LLM e Embedding. | Oferece os modelos de IA generativa de última geração que alimentam toda a aplicação.

Ao combinar o OCI Generative AI com o LangChain e o Oracle Database 23ai, você pode construir aplicações de IA poderosas, contextuais e fundamentadas em dados corporativos, de maneira eficiente e segura.

# Geração Aumentada por Recuperação (RAG)

## 1. O Problema que o RAG Resolve

Os modelos de linguagem tradicionais geram respostas com base apenas nos dados com os quais foram treinados. Isso apresenta duas limitações principais:

- Desatualização: O conhecimento do modelo pode ficar obsoleto após sua data de treinamento.

- Falta de Contexto Específico: O modelo não tem acesso a informações internas, privadas ou específicas de uma organização (ex.: manuais, políticas, bases de conhecimento).

## 2. O que é RAG?

A Geração Aumentada por Recuperação (RAG) é uma arquitetura que supera essas limitações. Ela recupera informações atualizadas e específicas de fontes externas (como bancos de dados ou documentos) e as fornece ao LLM junto com a pergunta do usuário.

Dessa forma, o LLM recebe um contexto muito mais rico e relevante para gerar uma resposta precisa e fundamentada.

## 3. Benefícios do RAG

- Reduz Alucinações e Vieses: Ao puxar informações de fontes externas variadas e confiáveis, o RAG pode mitigar erros e vieses presentes nos dados de treinamento original do modelo.

- Supera Limites de Contexto: Em vez de alimentar o LLM com documentos inteiros (que podem exceder o limite de tokens), o RAG envia apenas os trechos mais relevantes (Top K).

- Expande a Capacidade do Modelo: Permite que o LLM responda a perguntas sobre tópicos muito específicos ou recentes sem a necessidade de um retreinamento massivo e caro.

## 4. O Pipeline do RAG: Um Processo em 3 Fases

O funcionamento do RAG pode ser dividido em três fases principais: Ingestão, Recuperação e Geração.

### Fase 1: Ingestão (Preparação do Conhecimento)

Esta fase é offline e prepara a base de conhecimento para consultas futuras.

- Carregamento de Documentos: Os documentos originais (ex.: manuais PDF, artigos, páginas web) são carregados no sistema.

- Fragmentação (Chunking): Os documentos são divididos em pedaços menores (chunks). Isso é crucial para isolar seções relevantes de texto e facilitar a busca precisa.

- Criação de Embeddings: Cada chunk de texto é convertido em um vetor numérico chamado embedding. Esse vetor captura o significado semântico do texto.

- Indexação: Os embeddings são armazenados e organizados em um banco de dados vetorial. Esse índice permite buscas rápidas e eficientes por similaridade.

### Fase 2: Recuperação (Busca pelo Contexto Relevante)

Esta fase é acionada quando um usuário faz uma pergunta.

- Consulta do Usuário: O usuário faz uma pergunta.

- Conversão da Consulta: A pergunta é convertida em um embedding usando o mesmo modelo da Fase 1.

- Busca por Similaridade: O sistema busca no banco de dados vetorial pelos chunks cujos embeddings são mais similares ao embedding da pergunta.

- Seleção do Top K: O sistema seleciona um número pré-definido (K) dos chunks mais relevantes encontrados na busca.

### Fase 3: Geração (Criação da Resposta Fundamentada)

Esta fase combina a pergunta do usuário com o contexto recuperado para gerar a resposta final.

- Montagem do Prompt: Os chunks mais relevantes (Top K) recuperados são inseridos em um prompt que também contém a pergunta original do usuário.

- Geração pela LLM: Este prompt enriquecido com contexto é enviado para o Modelo de Linguagem (LLM).

- Resposta Contextualizada: O LLM gera uma resposta coerente e relevante, fundamentada nas informações específicas que lhe foram fornecidas. A resposta final é então entregue ao usuário.

## Conclusão

A arquitetura RAG é extremamente eficaz para cenários em que os modelos generativos precisam ser suplementados com informações específicas, atualizadas ou privadas que não estão contidas em seus dados de treinamento originais. Ela transforma um LLM genérico em um especialista bem-informado sobre o seu domínio específico.

# Fase de Ingestão no RAG: Preparando os Dados

A fase de ingestão é o primeiro e crucial passo em um pipeline RAG, onde preparamos a base de conhecimento para que ela possa ser eficientemente consultada. Esta fase é composta por duas etapas principais: Carregamento e Fragmentação dos documentos.

## 1. Carregamento de Documentos

O processo começa com a importação dos documentos que formarão a base de conhecimento do sistema.

- Fontes e Formatos Diversos: Os documentos podem vir de várias fontes e ter diversos formatos, como PDF, CSV, HTML, JSON, Word, entre outros.

- Frameworks de Apoio: A maioria dos frameworks de LLM, como o LangChain, oferece classes carregadoras (loader classes) específicas para lidar com cada tipo de documento.

- Escala: Essas classes suportam tanto o carregamento de um documento único quanto de todos os documentos em um diretório específico, automatizando o processo.

## 2. Fragmentação de Documentos (Chunking)

Após o carregamento, os documentos precisam ser quebrados em partes menores, conhecidas como chunks ou fragmentos. Esta etapa é vital para a eficácia do RAG.

Considerações Chave para uma Boa Fragmentação:

### A. Tamanho do Chunk

- Limitação do Modelo: O tamanho máximo de um chunk é limitado pela janela de contexto do LLM (o número máximo de tokens que ele pode processar de uma vez).

- Equilíbrio é Fundamental:

   - Chunks Muito Pequenos: Podem perder o significado semântico por não conterem contexto suficiente.

   - Chunks Muito Grandes: Podem ser pouco específicos e dificultar a recuperação precisa da informação mais relevante, além de correr o risco de não caber no prompt final.

### B. Sobreposição de Chunks (Chunk Overlap)

- Objetivo: Manter a continuidade do contexto entre os fragmentos.

- Como Funciona: Ao criar um chunk, inclui-se uma pequena parte do final do chunk anterior no início do próximo.

- Benefício: Isso evita que ideias ou fatos importantes sejam "cortados" no meio entre dois chunks, melhorando a coerência das informações recuperadas.

### C. Preservação da Estrutura Semântica

- Estratégia Inteligente: Os divisores de texto (text splitters) não cortam o documento aleatoriamente. Eles tentam respeitar a estrutura natural do texto.

- Hierarquia de Separadores: O divisor geralmente tenta primeiro quebrar o texto em parágrafos. Se os parágrafos forem muito longos, ele tenta quebrar em sentenças e, por último, em palavras.

- Resultado: O objetivo é criar chunks que, dentro do tamanho desejado, sejam unidades de significado ricas e autocontidas.

## 3. Exemplo de Código (Ilustrativo)
Abaixo está um exemplo simplificado de como essas etapas são implementadas em código, por exemplo, usando LangChain para um documento PDF:

python
```py

# 1. CARREGAMENTO: Usar uma classe para ler o PDF
from langchain.document_loaders import PyPDFLoader

loader = PyPDFLoader("caminho/para/seu/documento.pdf")
text = loader.load()  # Extrai o texto de todas as páginas

# 2. FRAGMENTAÇÃO: Configurar e usar o divisor de texto
from langchain.text_splitter import RecursiveCharacterTextSplitter

# Configura o divisor com tamanho e sobreposição definidos
text_splitter = RecursiveCharacterTextSplitter(
    chunk_size=1000,   # Tamanho aproximado de cada chunk em caracteres
    chunk_overlap=200   # Número de caracteres de sobreposição entre chunks
)

# Divide o texto carregado em chunks
chunks = text_splitter.split_text(text)

```

**Explicação do Código:**

- PyPDFLoader: Classe especializada para carregar e extrair texto de arquivos PDF.

- RecursiveCharacterTextSplitter: Um divisor de texto comum que segue a hierarquia de separadores (ex.: "\n\n" para parágrafos, depois "\n", depois " ") para criar os chunks.

- chunk_size=1000: Define o tamanho alvo para cada fragmento.

- chunk_overlap=200: Garante uma sobreposição de 200 caracteres entre chunks consecutivos para preservar o contexto.

# Embeddings e Armazenamento Vetorial no RAG

## 1. O que são Embeddings?

Para que máquinas possam entender o significado das palavras, foi desenvolvido o conceito de embeddings.

- Analogia Humana: Um humano sabe que a palavra "tigre" é semanticamente similar a "leão" e "elefante" (animais) e não a "maçã" ou "Paris".

- Representação para Máquinas: Embeddings são representações numéricas (vetores) de palavras, frases ou documentos que capturam seu significado semântico.

- Princípio de Funcionamento: Palavras, frases ou documentos com significados similares possuem embeddings numericamente próximos em um espaço multidimensional. Itens com significados diferentes têm embeddings distantes.

**Exemplo Visual (em 2D):**

Imagine um gráfico onde palavras como "cachorro", "gato" e "leão" formam um agrupamento (cluster). A palavra "tigre", ao ser convertida em um embedding, seria posicionada próxima a esse agrupamento de animais, e distante de agrupamentos como "maçã", "banana" (frutas) ou "Paris", "Tóquio" (lugares).

## 2. Gerando Embeddings a Partir dos Chunks

Após dividir os documentos em chunks, a próxima etapa é converter cada chunk de texto em seu respectivo embedding.

- Modelos de Embedding: Essa conversão é feita usando modelos de embedding treinados especificamente para essa tarefa.

- Opções com Oracle 23ai:

   - Fora do Banco de Dados: É possível usar modelos de terceiros (como os do OCI Generative AI) via APIs.

   - Dentro do Banco de Dados (Recomendado para Segurança): O Oracle 23ai permite importar modelos no formato ONNX e gerar os embeddings diretamente dentro do banco de dados, mantendo os dados confidenciais sempre no ambiente seguro da OCI.

## 3. Armazenando os Embeddings no Oracle Database 23ai

Para realizar buscas semânticas eficientes, os embeddings gerados precisam ser armazenados de forma adequada.

- Novo Tipo de Dado: O Oracle 23ai introduziu o tipo de dado VECTOR especificamente para armazenar embeddings.

- Criação da Tabela: Você pode criar uma tabela com uma coluna do tipo VECTOR, assim como tem colunas para VARCHAR2, NUMBER, etc.

- Inserção de Dados: É possível usar instruções INSERT e UPDATE SQL convencionais para armazenar os vetores nessa coluna, junto com os metadados do chunk (ex.: ID do documento, número da página).

## 4. Exemplo de Código (Fluxo Completo)
O trecho de código abaixo (em Python, usando um framework como LangChain) ilustra o processo completo: desde a conexão com o banco até o armazenamento dos chunks vetorizados.

python

```py

# 1. CONEXÃO COM O BANCO DE DADOS
# Estabelece a conexão com o Oracle Database 23ai
from langchain.vectorstores.utils import OracleDB
db_connection = OracleDB.connect(
    username="seu_usuario",
    password="sua_senha",
    dsn="nome_do_serviço"
)

# 2. PREPARAÇÃO DOS DOCUMENTOS
# Converte a lista de 'chunks' em uma lista de objetos 'Document' (com conteúdo e metadados)
from langchain.schema import Document

documents_list = []
for chunk in chunks:  # 'chunks' foi gerado na etapa anterior de fragmentação
    # Cria um dicionário de metadados para o chunk (ex.: ID, link, página)
    metadata = {"id": chunk.id, "link": chunk.source, "page": chunk.page_number}
    # Cria o objeto Document com o texto e seus metadados
    doc = Document(page_content=chunk.text, metadata=metadata)
    documents_list.append(doc)

# 3. CRIAÇÃO DO MODELO DE EMBEDDING
# Utiliza o OCI Generative AI Service para gerar os vetores
from langchain.embeddings import OCIGenAIEmbeddings

embedding_model = OCIGenAIEmbeddings(
    model_id="cohere.embed-multilingual-v3.0",  # Modelo de embedding
    service_endpoint="https://inference.generativeai.us-chicago-1.oci.oraclecloud.com",
    compartment_id="ocid1.compartment.oc1.....",
)

# 4. ARMAZENAMENTO NO BANCO VETORIAL
# Cria e popula a tabela vetorial no Oracle 23ai
from langchain.vectorstores import OracleVS

vector_store = OracleVS.from_documents(
    documents=documents_list,     # Lista de documentos
    embedding=embedding_model,    # Modelo para criar os embeddings
    db_connection=db_connection,  # Conexão com o banco
    table_name="MINHA_TABELA_VETORIAL",  # Nome da tabela que será criada
    distance_strategy="COSINE"    # Estratégia para medir similaridade (Cosseno)
)

```

**Explicação do Código:**

1. Conexão (OracleDB.connect): Conecta à instância do Oracle Database 23ai.

2. Documentos (Document): Transforma os chunks de texto em uma estrutura padronizada que contém o conteúdo e metadados.

3. Modelo (OCIGenAIEmbeddings): Configura o cliente para usar um modelo de embedding específico do OCI Generative AI.

4. Armazenamento (OracleVS.from_documents): É o coração do processo. Este método:

    - Pega a lista de documentos.

    - Usa o embedding_model para converter o page_content de cada documento em um vetor.

    - Conecta-se ao banco via db_connection.

    - Cria uma tabela com o nome table_name (se não existir) com uma coluna VECTOR.

    - Insere cada documento junto com seu embedding na tabela.

    - Configura a distance_strategy (ex.: COSINE) que define como a similaridade entre vetores será calculada nas buscas futuras.

Após a execução desse código, sua base de conhecimento estará vetorizada e armazenada no Oracle 23ai, pronta para ser consultada de forma semântica na fase de recuperação (Retrieval) do RAG.

# Retrivial e Generation

Após preparar a base de conhecimento (ingestão), chegamos à fase central do RAG: a recuperação dos dados mais relevantes para responder à pergunta do usuário.

## 1. O Processo de Recuperação

Quando um usuário faz uma pergunta, o sistema segue estes passos para encontrar o contexto mais relevante:

- Codificação da Consulta: A pergunta do usuário é convertida em um embedding usando o mesmo modelo que foi usado para codificar os chunks dos documentos. Isso coloca a pergunta no mesmo "espaço semântico" que a base de conhecimento.

- Busca Vetorial: O embedding da pergunta é usado para realizar uma busca de similaridade no banco de dados vetorial onde os chunks estão armazenados.

- Seleção do Top K: A busca retorna os K chunks mais similares à consulta (ex.: os 3 mais relevantes). O objetivo é fornecer contexto sucinto e direto ao LLM, sem sobrecarregá-lo com informação irrelevante.

## 2. Como a Busca por Similaridade Funciona

A busca vetorial encontra itens similares comparando os embeddings usando medidas matemáticas de distância ou similaridade.

**Métricas de Similaridade Principais:**

Métrica | O que Mede? | Característica
-- | -- | --
Produto Escalar (Dot Product) | A magnitude da projeção de um vetor sobre o outro. | Considera tanto o ângulo quanto a magnitude (tamanho) dos vetores.
Similaridade do Cosseno (Cosine) | Apenas o ângulo entre os vetores. | Ignora a magnitude, focando apenas na direção. É muito comum em PLN.

**Interpretação no Contexto de PLN:**

- Ângulo Pequeno: Significa que os significados (semântica) são muito próximos.

- Magnitude Alta: Pode indicar um conteúdo semanticamente mais rico ou complexo.

## 3. A Importância dos Índices para Escala

Comparar a consulta com cada um dos chunks armazenados (busca linear) é inviável quando se tem milhões de vetores. Para isso, usamos índices vetoriais.

- Função do Índice: São estruturas de dados especializadas que organizam os embeddings para permitir buscas de similaridade extremamente rápidas e eficientes, mesmo em grandes volumes.

- Técnicas Utilizadas: Os índices usam técnicas como agrupamento (clustering), particionamento e grafos de vizinhos para reduzir drasticamente o espaço de busca.

**Tipos Comuns de Índices:**

- HNSW (Hierarchical Navigable Small World):

   - Um grafo de vizinhos mantido em memória.

   - Muito eficiente e preciso para buscas de similaridade aproximada.

- IVF (Inverted File Flat):

   - Baseado em particionamento.

   - Agrupa embeddings similares em "cestas" (clusters). A busca primeiro identifica a cestas mais promissoras e depois procura dentro delas, tornando o processo muito mais rápido.

## 4. Geração da Resposta Final

Uma vez recuperados os K chunks mais relevantes:

- Eles são inseridos em um prompt junto com a pergunta original do usuário.

- Este prompt contextualizado é enviado ao LLM.

- O LLM, agora com acesso a informações específicas e fundamentadas, gera uma resposta precisa e contextualizada.

## 5. Exemplo de Código para a Fase de Recuperação

O trecho de código abaixo (em Python, usando LangChain) ilustra como orquestrar toda a fase de recuperação e geração.

python

```py

# 1. IMPORTAR BIBLIOTECAS NECESSÁRIAS
from langchain.chains import RetrievalQA
from langchain_community.chat_models import ChatOCIGenAI
from langchain_community.vectorstores import OracleVS

# 2. CONFIGURAR O BANCO VETORIAL (Já populado anteriormente)
vector_store = OracleVS(
    embedding_model=embedding_model,      # O mesmo modelo de embedding usado antes
    db_connection=db_connection,          # Conexão com o Oracle 23ai
    table_name="MINHA_TABELA_VETORIAL",   # Tabela onde os chunks estão armazenados
    distance_strategy="COSINE"            # Estratégia de similaridade (Cosseno)
)

# 3. CRIAR O "RECUPERADOR" (Retriever)
# Configura o mecanismo de busca para retornar os 3 chunks mais similares
retriever = vector_store.as_retriever(
    search_type="similarity",
    search_kwargs={"k": 3}
)

# 4. INICIALIZAR O MODELO DE LLM (Chat)
llm = ChatOCIGenAI(
    model_id="cohere.command-r-plus",  # Modelo de chat a ser usado
    service_endpoint="https://inference.generativeai.us-chicago-1.oci.oraclecloud.com",
    compartment_id="ocid1.compartment.oc1.....",
)

# 5. CRIAR A CADEIA (Chain) DE RECUPERAÇÃO E GERAÇÃO
# Esta cadeia integra automaticamente o retriever e o LLM.
qa_chain = RetrievalQA.from_chain_type(
    llm=llm,
    retriever=retriever,
    return_source_documents=True  # Importante: Pede para retornar as fontes usadas
)

# 6. EXECUTAR A CONSULTA
pergunta_do_usuario = "Qual é a política de reembolso para itens em promoção?"
resultado = qa_chain.invoke({"query": pergunta_do_usuario})

# Exibir a resposta gerada pelo LLM
print("Resposta:", resultado["result"])

# Opcional: Exibir os documentos fonte que foram usados como contexto
print("\n--- Documentos Fonte Utilizados ---")
for doc in resultado["source_documents"]:
    print(f"Conteúdo: {doc.page_content}...")
    print(f"Fonte: {doc.metadata.get('source', 'N/A')}")
    print("---")

```
### Explicação do Código:

- Retriever: O objeto retriever é configurado para realizar uma busca por similaridade (similarity) e retornar os 3 melhores resultados (k=3).

- LLM de Chat: O ChatOCIGenAI é inicializado para ser o modelo que gerará a resposta final.

- Cadeia RetrievalQA: Esta classe é uma "cola" poderosa. Ela automaticamente:

   - Pega a pergunta do usuário.

   - Passa para o retriever para buscar os chunks relevantes.

   - Monta um prompt com a pergunta e o contexto recuperado.

   - Envia o prompt para o llm.

   - Retorna a resposta final e, se solicitado (return_source_documents=True), os documentos que fundamentaram a resposta, permitindo auditoria e aumentando a transparência.

## RAG em Chatbots: Adicionando Memória de Conversação

### O Cenário: Chatbots Conversacionais

Um caso de uso muito comum para a arquitetura RAG é a criação de chatbots. Diferente de uma pergunta única, um chat é uma série de perguntas e respostas onde o contexto da conversa evolui.

- Fluxo Típico:

   - O usuário faz uma pergunta.

   - O LLM fornece uma resposta.

   - O usuário faz uma pergunta de acompanhamento que se relaciona com a anterior.

### O Desafio: Perguntas Contextuais

Muitas perguntas em uma conversa são contextuais e fazem referência a informações trocadas anteriormente.

**Exemplo Prático:**

- Pergunta 1: "Conte-me sobre Las Vegas."

- Pergunta 2: "Qual é a temperatura típica lá ao longo do ano?"

Sem o histórico, a segunda pergunta ("lá") é vaga. Com o histórico, fica claro que "lá" se refere a "Las Vegas".

### A Solução: Memória de Conversação (Memory)

Para resolver isso, os sistemas de chatbot utilizam o conceito de Memória.

- O que é: A memória é um componente que armazena o histórico da conversa (as perguntas feitas e as respostas dadas).

- Como Funciona:

   - Toda vez que uma nova pergunta é feita e uma resposta é gerada, o par (pergunta, resposta) é adicionado à memória.

   - Quando uma nova pergunta chega, o sistema RAG não busca apenas por documentos relevantes. Ele também recupera o histórico da conversa da memória.

   - Tanto os documentos recuperados (via RAG) quanto o histórico de conversa são enviados como contexto para o LLM.

- Resultado: O LLM pode gerar uma resposta que é precisa (devido aos documentos recuperados) e contextualmente relevante para o fluxo da conversa (devido ao histórico).

### Frameworks de Apoio

Frameworks como o LangChain simplificam muito essa implementação, fornecendo uma variedade de classes de Memória e Cadeias (Chains) pré-construídas. Essas classes abstraem a complexidade de gerenciar o estado da conversa, permitindo que os desenvolvedores se concentrem na lógica de negócio do chatbot.


## Resumo do Fluxo de um Chatbot com RAG e Memória

- Primeira Pergunta:

   - O usuário pergunta "P1".

   - O RAG recupera documentos relevantes para "P1".

   - O LLM gera a resposta "R1" com base nesses documentos.

   - O par ("P1", "R1") é salvo na memória.

- Pergunta de Acompanhamento:

   - O usuário pergunta "P2" (que faz referência a "P1" ou "R1").

   - O RAG recupera documentos relevantes para "P2".

   - O sistema recupera o histórico da memória (P1/R1).

   - O LLM recebe: "P2" + Documentos Recuperados + Histórico da Conversa.

   - O LLM gera a resposta "R2", que é contextualmente precisa.

   - O par ("P2", "R2") é adicionado à memória, e o ciclo se repete.

Dessa forma, o RAG, quando combinado com um sistema de memória, transforma um modelo de linguagem estático em um assistente conversacional inteligente e com memória, capaz de manter diálogos coerentes e longos.




