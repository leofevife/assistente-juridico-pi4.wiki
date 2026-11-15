# Assistente Jurídico CDC — Documentação do Projeto

Bem-vindo à wiki do **Assistente Jurídico CDC** (`assistente-juridico-pi4`), um sistema de consulta jurídica baseado em RAG (*Retrieval-Augmented Generation*) voltado exclusivamente para o Código de Defesa do Consumidor (Lei nº 8.078/1990).

## Páginas

- [Pipeline de Ingestão e Processamento Textual](Pipeline-de-Ingestão-e-Processamento-Textual) — Segmentação estruturada do CDC por artigos e indexação vetorial no Qdrant Cloud (`BAAI/bge-m3`).
- [Frontend — Assistente Jurídico CDC](Frontend-—-Assistente-Jurídico-CDC) — Interface web em Vue 3 + TypeScript + Vite integrada à API FastAPI.
- [Sprint 4 — Avaliação Automatizada com RAGAS e Ground Truth](Sprint-4-Avaliacao-Automatizada-com-RAGAS-e-Ground-Truth) — Ground Truth de 32 casos do CDC, automação de métricas (`Faithfulness` e `Answer Relevance`), diagnóstico do `baseline`, correções e validação final (`pos-ajuste`).
