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



