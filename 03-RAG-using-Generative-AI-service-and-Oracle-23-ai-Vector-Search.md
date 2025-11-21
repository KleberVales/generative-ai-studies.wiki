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







