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












