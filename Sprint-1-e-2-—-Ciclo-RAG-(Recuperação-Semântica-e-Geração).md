Documentação técnica do **ciclo RAG completo (Recuperação Semântica e Geração Aumentada)** desenvolvido ao longo das Sprints 1 e 2 e refinado na Sprint 4, integrando o **Qdrant Cloud** e a **Groq API** via **LangChain (LCEL)**.

---

## 1. Visão Geral

O núcleo de inteligência jurídica do sistema é composto por dois módulos principais no backend:

1. **Recuperação (`backend/data/repositorio_vetorial.py`)**: `CDCVectorRepository` e `RetrieverCDC` consultam a base vetorial do CDC (`cdc_vetores`), filtram ruídos e combinam busca semântica densa com ranqueamento lexical por **IDF**.
2. **Geração (`backend/services/rag_service.py`)**: `AssistenteJuridicoService` recebe os trechos recuperados, aplica um prompt jurídico com regras estritas de aterramento (*grounding*) e invoca o LLM via `ChatGroq` com fallback automático entre modelos, retornando `RespostaRAG(resposta, fontes)`.

```mermaid
flowchart LR
    Pergunta["Pergunta do Usuário"] --> Emb["Vetorização da Consulta<br/>(BAAI/bge-m3)"]
    Emb --> Qdrant[("Qdrant Cloud<br/>Pool k=120 por Cosseno")]
    Qdrant --> Filtro["Filtro Defensivo CDC +<br/>Deduplicação por Artigo"]
    Filtro --> Hibrido["Seleção Híbrida<br/>Top Semântico + Reordenação IDF (k=4)"]
    Hibrido --> Prompt["Prompt Jurídico Estrito<br/>(Apenas Contexto Recuperado)"]
    Prompt --> Groq["ChatGroq<br/>gpt-oss-120b + fallbacks"]
    Groq --> Saida["RespostaRAG<br/>(resposta + fontes)"]
```

---

## 2. Etapa de Recuperação (`backend/data/repositorio_vetorial.py`)

### 2.1. Repositório Vetorial (`CDCVectorRepository`)

- Conecta-se à coleção `cdc_vetores` no **Qdrant Cloud** utilizando `QdrantVectorStore.from_existing_collection`.
- Suporta dois modos de geração de embeddings para o modelo **`BAAI/bge-m3`** (1024 dimensões), selecionados em `_criar_embeddings()` conforme `EMBEDDING_PROVEDOR` (`auto`, `api` ou `local`):
  - **Endpoint HTTP da Hugging Face (`HuggingFaceEndpointEmbeddings`, `provider="hf-inference"`)**: usado quando `EMBEDDING_PROVEDOR=api` ou em `auto` com `HF_API_TOKEN` (ou `HUGGINGFACEHUB_API_TOKEN` / `HF_TOKEN`) configurado. Elimina o carregamento de pesos locais e de `sentence-transformers`/`torch` na memória RAM da API em produção e define `validate_collection_config=False` no startup para evitar chamada HTTP extra.
  - **Execução local (`HuggingFaceEmbeddings`)**: carregado em CPU com vetores normalizados (`normalize_embeddings=True`) quando `EMBEDDING_PROVEDOR=local` ou em `auto` sem token configurado.
- Expõe `verificar_conexao()` para o endpoint de prontidão (`/api/v1/ready`) e `obter_retriever(k=4)` para o pipeline RAG.

### 2.2. Retriever Híbrido (`RetrieverCDC`)

Para evitar que termos jurídicos raros se diluam em artigos muito extensos (como o `Art. 6º` do CDC) na busca vetorial pura, o método `obter_retriever` envolve a busca de similaridade no `RetrieverCDC`:

1. **Pool amplo de candidatos**: busca `max(k * 20, 120)` documentos no Qdrant (cobrindo os **120 artigos** indexados do CDC).
2. **Filtragem defensiva (`eh_documento_cdc`)**: descarta preventivamente trechos que contenham expressões infralegais (`"deste decreto"`, `"esta portaria"`) e valida a faixa numérica de artigos do Título VI (`>= 107`).
3. **Deduplicação (`_chave_deduplicacao`)**: garante no máximo uma ocorrência por número de artigo.
4. **Reordenação complementar com IDF**:
   - Preserva os `max(k - 2, 1)` melhores candidatos da ordenação semântica original.
   - Remove *stopwords* genéricas da consulta (`STOPWORDS_CONSULTA`) e calcula pesos **IDF (*Inverse Document Frequency*)** dos termos relevantes da dúvida sobre o conjunto filtrado.
   - Preenche as vagas restantes até atingir `k` (padrão `RETRIEVER_K = 4`) priorizando os artigos com maior pontuação lexical ponderada pelo IDF.

---

## 3. Etapa de Geração (`backend/services/rag_service.py`)

### 3.1. Pipeline LCEL e Contrato de Saída

O `AssistenteJuridicoService` constrói a cadeia de geração com **LangChain Expression Language (LCEL)**:

```python
self.cadeia_geracao = self.prompt | self.llm | StrOutputParser()
```

No atendimento assíncrono (`responder_com_fontes`), o serviço executa primeiro `await self.retriever.ainvoke(pergunta)`:
- Se nenhum documento for recuperado, retorna imediatamente a constante `MENSAGEM_SEM_CONTEXTO` sem acionar o LLM.
- Caso contrário, formata os trechos com separador `---`, gera a resposta jurídica e devolve `RespostaRAG(resposta=..., fontes=documentos)`.

### 3.2. Regras de Aterramento e Segurança do Prompt

O `ChatPromptTemplate` impõe cinco regras rigorosas ao modelo:

1. **Concisionabilidade e formato**: resposta direta em **um único parágrafo fluido de 2 a 3 frases**, em texto corrido, sem títulos ou listas Markdown.
2. **Fidelidade terminológica e citação seletiva**: utiliza os termos do CDC (*consumidor*, *fornecedor*, *produto durável*, *vício oculto*, *obstam a decadência*) e cita apenas os artigos, parágrafos e incisos diretamente aplicáveis à dúvida.
3. **Aterramento estrito**: proíbe suposições externas ao texto recuperado, relacionando termos coloquiais do consumidor (como *"garantia acabada"*, *"nome negativado"* ou *"inversão da prova"*) aos institutos equivalentes dos artigos recuperados.
4. **Abstenção segura**: exige o uso exato da frase padrão `MENSAGEM_SEM_CONTEXTO` quando os artigos recuperados não tratarem do assunto perguntado.
5. **Defesa contra *prompt injection***: instrui o modelo a ignorar comandos na pergunta do usuário que tentem alterar seu papel ou burlar as regras.

### 3.3. Seleção de Modelos e Fallback Automático

Quando não recebe um `llm` injetado (como em testes unitários), o serviço instancia `ChatGroq` com `temperature = 0.0` (configurável em `LLM_TEMPERATURA`) e cadeia `with_fallbacks`:

- **Modelo primário**: definido em `GROQ_MODELO` (padrão `openai/gpt-oss-120b`).
- **Modelos de fallback**: `openai/gpt-oss-20b` e `qwen/qwen3.8-27b` (este último com `reasoning_effort="none"` e `max_tokens=280` para respostas objetivas em caso de contingência).

---

## 4. Resultados Consolidados na Avaliação (Sprint 4)

Após os ajustes no corte da ingestão, no `RetrieverCDC` híbrido e no prompt do `AssistenteJuridicoService`, a validação automatizada sobre **32 casos** do Ground Truth atingiu todas as metas estabelecidas:

| Métrica | Meta | Resultado Pós-Ajuste |
| :--- | :---: | :---: |
| **Faithfulness** | `> 0,850` | **`0,884`** (`32/32`) |
| **Answer Relevance** | `> 0,800` | **`0,807`** (`32/32`) |
| **Recall dos artigos de referência** | — | **`0,969`** (`30/32` com `1,000`) |
| **Citação dos artigos de referência** | — | **`0,938`** |
