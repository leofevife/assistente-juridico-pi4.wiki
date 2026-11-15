Documentação técnica da etapa de **ingestão de dados e processamento textual** do **Código de Defesa do Consumidor (Lei nº 8.078/1990)**, base que alimenta o banco vetorial do Assistente Jurídico CDC.

---

## 1. Objetivo

Transformar o arquivo PDF oficial da legislação (`scripts/resources/CDC.pdf`) em uma coleção vetorial limpa, estruturada por artigo e enriquecida com metadados hierárquicos no **Qdrant Cloud** (`cdc_vetores`), garantindo que a busca semântica recupere dispositivos jurídicos íntegros e sem contaminação por normas acessórias.

---

## 2. Pipeline de Processamento em 3 Etapas

```mermaid
flowchart LR
    PDF["scripts/resources/CDC.pdf"] --> Extracao["1. extrair_pdf.py<br/>(pdfplumber + regex)"]
    Extracao --> Txt["scripts/resources/cdc_limpo.txt"]
    Txt --> Parser["2. ingestao.py<br/>Corte em DECRETO N +<br/>Parsing por Artigo + Hierarquia"]
    Parser --> Docs["120 Artigos do CDC<br/>(Document + Metadados)"]
    Docs --> Emb["3. BAAI/bge-m3<br/>(1024 dimensões · CPU)"]
    Emb --> Qdrant[("Qdrant Cloud<br/>Coleção: cdc_vetores<br/>Distância: Cosseno")]
```

---

## 3. Extração e Higienização do PDF (`scripts/extrair_pdf.py`)

O script `scripts/extrair_pdf.py` lê o documento original com a biblioteca **`pdfplumber`** e aplica sanitização inicial antes de salvar `scripts/resources/cdc_limpo.txt`:

1. **Extração página a página**: concatena o texto de todas as páginas válidas do PDF.
2. **Remoção de numeração de páginas**: elimina linhas compostas apenas por dígitos isolados (`^\d+$\n`).
3. **Reconstrução de parágrafos**: junta quebras de linha artificiais ocorridas no meio de frases quando a linha anterior termina em letra minúscula ou vírgula e a seguinte inicia com letra minúscula (`([a-záéíóúãõç,])\n([a-záéíóúãõç])`).

---

## 4. Parsing Estruturado e Metadados (`scripts/ingestao.py`)

### Por que chunking jurídico por artigo em vez de tamanho fixo?

Cortar legislação em janelas arbitrárias de caracteres (por exemplo, 500 ou 1000 caracteres com *overlap*) separa o *caput* de um artigo de seus parágrafos (`§`) e incisos (`I, II, III...`), comprometendo o sentido normativo. Por isso, a função `extrair_artigos_estruturados` utiliza **chunking estrutural por artigo**:

- **Remoção de ruído gráfico**: descarta ocorrências da marca invertida `OGIDÓC` oriunda da diagramação do PDF.
- **Corte estrito da Lei nº 8.078/1990**: interrompe a leitura assim que encontra `^DECRETO\s+N`. Esse corte impede a indexação do Decreto nº 2.181/1997 e da Portaria SDE nº 4/1998 presentes ao final do PDF (ajuste consolidado na Sprint 4 após diagnóstico no RAGAS).
- **Detecção abrangente de artigos**: utiliza a expressão regular `^Art\.\s*(\d+[º°\dA-Za-z-]*)\.?\s*(.*)$`, aceitando tanto o indicador ordinal `º` quanto o símbolo de grau `°` (U+00B0) presente nos artigos iniciais (`Art. 1°` a `Art. 9°`) e normalizando todos os metadados para `º`.
- **Preservação da hierarquia legal**: acompanha continuamente `Título`, `Capítulo` e `Seção` correntes no texto, incorporando essas referências tanto ao cabeçalho contextual do trecho quanto aos metadados estruturados de cada documento:

| Campo de Metadado | Exemplo | Finalidade |
| :--- | :--- | :--- |
| `lei` | `Lei 8.078/1990 (CDC)` | Identifica o diploma legal indexado |
| `titulo` | `Título I` | Contextualiza a parte temática e auxilia filtros defensivos |
| `capitulo` | `Capítulo VI` | Contextualiza o capítulo na interface e citação |
| `secao` | `Seção I` | Contextualiza a seção específica quando existente |
| `artigo` | `49` | Permite deduplicação, verificação de cobertura e exibição no frontend |

O resultado final da extração totaliza **120 artigos** do Código de Defesa do Consumidor.

---

## 5. Vetorização e Carga no Qdrant Cloud

- **Modelo de Embeddings**: `BAAI/bge-m3` via `HuggingFaceEmbeddings` (`sentence-transformers`), executado em CPU com normalização L2 (`normalize_embeddings=True`), produzindo vetores densos de **1024 dimensões**.
- **Banco Vetorial**: coleção `cdc_vetores` criada/recriada no **Qdrant Cloud** com métrica de similaridade **Cosseno** (`Distance.COSINE`).
- **Envio em Lotes**: inserção em lotes de **50 documentos** por meio do `QdrantVectorStore`, garantindo estabilidade de memória e rede durante a carga.

---

## 6. Como Executar

Com `backend/.env` devidamente configurado (`QDRANT_URL`, `QDRANT_API_KEY`, `QDRANT_COLECAO` e `MODELO_EMBEDDING`):

```powershell
# 1. Extrair e limpar o texto do PDF oficial (opcional se cdc_limpo.txt já estiver atualizado)
python scripts/extrair_pdf.py

# 2. Processar os 120 artigos e recriar a coleção vetorial no Qdrant Cloud
python scripts/ingestao.py
```
