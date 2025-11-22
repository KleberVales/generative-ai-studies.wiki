# Oracle Generative AI Agents: Visão Geral

## O que é o Serviço de Agentes?

O OCI Generative AI Agents é um serviço totalmente gerenciado que combina o poder dos Large Language Models (LLMs) com um sistema inteligente de recuperação de informações. Seu objetivo é criar respostas contextualmente relevantes pesquisando em uma base de conhecimento fornecida por você.

**Exemplo Prático:** Um usuário pede ao agente: "Reserve um voo para Las Vegas e um quarto no Hilton Hotel". O agente:

- Interpreta a solicitação.

- Determina as etapas necessárias.

- Recupera dados de fontes externas (ex.: APIs de companhias aéreas, hotéis).

- Executa a ação ou fornece uma resposta consolidada ("Sua viagem foi reservada").

Em resumo, os Agentes são aplicações de LLM pré-validadas e prontas para uso, que vão além do chat simples, podendo automatizar tarefas complexas.

## Arquitetura do Sistema

A arquitetura do Agente é composta por vários componentes que trabalham em conjunto:

- Interface do Usuário: O ponto de interação (chatbot, app web, interface de voz) onde o usuário insere sua consulta.

- Entradas para o LLM: O sistema alimenta o modelo de linguagem com várias informações:

   - Memória (Curto/Longo Prazo): Fornece contexto de interações passadas para manter a continuidade da conversa.

   - Ferramentas (Tools): Integra com APIs, bancos de dados e sistemas de terceiros para estender as capacidades do agente.

   - Prompt: A consulta ou tarefa específica do usuário.

- Large Language Model (LLM): O "cérebro" do agente, que realiza quatro operações-chave:

   - Raciocínio (Reasoning): Analisa as entradas para gerar respostas lógicas.

   - Ação (Acting): Decide quais ações tomar (ex.: consultar um banco, chamar uma API).

   - Persona: Mantém um tom e estilo consistentes, alinhados à marca.

   - Planejamento (Planning): Organiza respostas ou ações em fluxos de trabalho de várias etapas.

- Bases de Conhecimento Externas: O LLM acessa fontes de dados (como bancos de dados vetoriais) por meio de RAG (Retrieval-Augmented Generation) para enriquecer suas respostas com informações precisas e atualizadas.

- Resposta e Feedback Loop: A resposta gerada é entregue ao usuário e pode ser alimentada de volta na memória de curto prazo, melhorando as interações futuras.

## Conceitos Centrais do Serviço

### A. Modelo de IA Generativa

O Large Language Model (LLM) que processa entradas e gera texto coerente e contextualmente apropriado.

### B. Agente

O sistema autônomo construído sobre o LLM. O OCI suporta especificamente Agentes RAG, que se conectam a fontes de dados para recuperar informações e melhorar as respostas.

### C. Qualidade das Respostas (Para Agentes RAG)

- Capacidade de Resposta (Answerability): O modelo deve ser capaz de gerar respostas relevantes para uma variedade de consultas.

- Fundamentação (Groundedness): As respostas geradas pelo modelo devem ser rastreáveis até as fontes de dados, assegurando veracidade.

### D. Estrutura de Dados

Para funcionar, um agente acessa dados por meio de uma hierarquia:

- Repositório de Dados (Data Store): O local onde os dados residem (ex.: Bucket do Object Storage, Banco de Dados Oracle).

- Fonte de Dados (Data Source): Contém os detalhes de conexão para o Data Store.

- Base de Conhecimento (Knowledge Base): O sistema de armazenamento vetorial que ingere dados da Data Source e os organiza para recuperação eficiente pelo agente.

### E. Opções de Fonte de Dados

A Oracle oferece múltiplas opções para disponibilizar seus dados aos Agentes:

- Object Storage: Faça upload direto de arquivos (PDF, TXT) para um bucket. O serviço gerencia a ingestão automaticamente.

- Oracle Database Vector Store: Use seus próprios embeddings vetoriais de um Oracle Database 23ai ou Autonomous Database 23ai.

- OpenSearch: Traga seus próprios dados indexados do OCI Search com OpenSearch.

### F. Outros Conceitos Importantes

- Sessão: Representa uma conversa interativa, mantendo o contexto ao longo da troca.

- Endpoint do Agente: Ponto de acesso específico que permite a comunicação do agente com sistemas externos.

- Rastreamento (Trace): Histórico da conversa, mostrando os prompts do usuário e as respostas do agente. Essencial para transparência e debugging.

- Citação (Citation): A fonte de informação usada na resposta. Inclui detalhes como título, caminho, ID do documento e números de página, aumentando a confiabilidade.

- Moderação de Conteúdo: Recurso para detectar e filtrar conteúdo prejudicial tanto nos prompts do usuário quanto nas respostas geradas.

