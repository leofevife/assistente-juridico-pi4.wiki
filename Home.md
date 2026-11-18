Bem-vindo à Wiki oficial do **Assistente Jurídico CDC** (*Projeto Integrador 4 — FAESA*), um sistema de perguntas e respostas baseado em **RAG (Retrieval-Augmented Generation)** especializado exclusivamente no **Código de Defesa do Consumidor (Lei nº 8.078/1990)**.

> [!NOTE]
> Este sistema tem caráter acadêmico e informativo. As respostas baseiam-se exclusivamente nos artigos indexados do CDC e não substituem aconselhamento jurídico profissional.

---

## Arquitetura Geral

```mermaid
flowchart LR
    PDF["CDC.pdf"] --> Ing["Sprint 1: Ingestão<br/>120 Artigos · BAAI/bge-m3"]
    Ing --> Qdrant[("Qdrant Cloud<br/>cdc_vetores")]
    UI["Sprint 3: Frontend<br/>Vue 3 + TypeScript"] <-->|HTTP / JSON| API["Sprint 2: Backend API<br/>FastAPI + RetrieverCDC + ChatGroq"]
    API <--> Qdrant
    Eval["Sprint 4: Avaliação RAGAS<br/>32 casos Ground Truth"] --> API
```

---

## Índice da Documentação por Sprint

| Etapa | Página da Wiki | Escopo Documentado |
| :--- | :--- | :--- |
| **Sprint 1** | [[Ingestão e Processamento Textual do CDC|Sprint-1-—-Ingestão-e-Processamento-Textual-do-CDC]] | Extração do PDF (`pdfplumber`), corte estrito da Lei nº 8.078/1990, parsing por artigo com metadados hierárquicos e carga vetorial no Qdrant Cloud (`BAAI/bge-m3`). |
| **Sprints 1 e 2** | [[Ciclo RAG (Recuperação Semântica e Geração)|Sprint-1-e-2-—-Ciclo-RAG-(Recuperação-Semântica-e-Geração)]] | `RetrieverCDC` híbrido (pool denso `k=120` + filtro defensivo + reordenação lexical por IDF), regras de aterramento jurídico no prompt e fallback entre modelos na Groq. |
| **Sprint 2** | [[Desenvolvimento do Backend (API) e Pipeline RAG|Sprint-2-—-Desenvolvimento-do-Backend-(API)-e-Pipeline-RAG]] | Arquitetura em camadas FastAPI, endpoints `/chat`, `/health` e `/ready`, rate limiting por IP, cabeçalhos de segurança HTTP e testes com `pytest`. |
| **Sprint 3** | [[Desenvolvimento do Frontend (Interface Web)|Sprint-3-—-Desenvolvimento-do-Frontend-(Interface-Web)]] | Interface editorial em Vue 3 + TypeScript + Vite, renderização sanitizada com `marked` e `DOMPurify`, citações clicáveis de artigos e testes em Vitest. |
| **Sprint 4** | [[Avaliação Automatizada com RAGAS e Ground Truth|Sprint-4-—-Avaliação-Automatizada-com-RAGAS-e-Ground-Truth]] | Curadoria de 32 casos de Ground Truth, CLI `avaliacao`, diagnóstico completo do `baseline`, correções aplicadas e validação final das metas. |

---

## Indicadores Consolidados do Projeto

| Dimensão | Resultado Atual | Referência |
| :--- | :--- | :--- |
| **Base vetorial indexada** | `120` artigos da Lei nº 8.078/1990 (`1024` dimensões, `BAAI/bge-m3`) | `scripts/ingestao.py` |
| **Faithfulness (RAGAS)** | **`0,884`** (`32/32` casos válidos; meta `> 0,850`) | `avaliacao/resultados/pos-ajuste/relatorio.md` |
| **Answer Relevance (RAGAS)** | **`0,807`** (`32/32` casos válidos; meta `> 0,800`) | `avaliacao/resultados/pos-ajuste/relatorio.md` |
| **Recall dos artigos de referência** | **`0,969`** (`30/32` casos com recall `1,000`) | `avaliacao/resultados/pos-ajuste/relatorio.md` |
| **Citação dos artigos de referência** | **`0,938`** | `avaliacao/resultados/pos-ajuste/relatorio.md` |
| **Testes automatizados** | `70` testes Python (`pytest`) + `32` testes Frontend (`Vitest`) | `backend/tests`, `avaliacao/tests`, `frontend/src` |

---

## Links do Repositório Principal

- [Página Inicial do Repositório (`README.md`)](https://github.com/leofevife/assistente-juridico-pi4/blob/main/README.md)
- [Guia do Backend (`backend/README.md`)](https://github.com/leofevife/assistente-juridico-pi4/blob/main/backend/README.md)
- [Guia do Frontend (`frontend/README.md`)](https://github.com/leofevife/assistente-juridico-pi4/blob/main/frontend/README.md)
- [Guia de Avaliação RAGAS (`avaliacao/README.md`)](https://github.com/leofevife/assistente-juridico-pi4/blob/main/avaliacao/README.md)
