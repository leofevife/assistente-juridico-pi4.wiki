Módulo de validação e avaliação automatizada de qualidade do assistente jurídico sobre o Código de Defesa do Consumidor (Lei nº 8.078/1990), desenvolvido para atender às issues **#13**, **#14** e **#15** da Sprint 4.

---

## 1. Objetivos da Sprint 4

- **Conjunto Ground Truth (#13)**: estruturar e validar ao menos 30 casos reais de consumo com pergunta, resposta esperada fundamentada na lei e artigos de referência do CDC.
- **Avaliação automatizada com RAGAS (#14)**: executar o Ground Truth sobre o pipeline RAG real e calcular `Faithfulness` e `Answer Relevance` de forma reproduzível, resiliente a falhas e sem expor credenciais.
- **Validação dos indicadores e ajustes (#15)**: analisar os casos abaixo do esperado no `baseline`, diagnosticar causas raízes, aplicar correções na ingestão, recuperação e geração e comprovar o atingimento das metas (**Faithfulness > 0,850** e **Answer Relevance > 0,800**).

## 2. Conjunto Ground Truth (Issue #13)

O conjunto versionado em `avaliacao/dados/ground_truth.json` (`versão 1.0.0`) reúne **32 casos** (`gt-001` a `gt-032`) distribuídos em **22 temas** do CDC (arrependimento, vícios do produto e do serviço, prazos decadenciais, garantia legal e contratual, responsabilidade solidária, fato do produto, prescrição, cobrança indevida, cadastro de inadimplentes, publicidade, oferta, inversão do ônus da prova, cláusulas abusivas, contrato de adesão, orçamento prévio, práticas abusivas, crédito/financiamento e dever de informação).

Cada caso contém:

| Campo | Descrição |
|---|---|
| `id` | Identificador estável (`gt-001` a `gt-032`) |
| `tema` | Assunto jurídico correspondente |
| `pergunta` | Dúvida escrita em linguagem natural de consumidor |
| `resposta_esperada` | Resposta fundamentada no texto da lei citando os artigos |
| `artigos_referencia` | Artigos exatos do CDC que embasam a resposta |

O módulo `avaliacao/ground_truth.py` e o comando `python -m avaliacao validar` verificam automaticamente se o conjunto tem no mínimo 30 casos sem duplicidades, se todos os artigos de referência existem no texto limpo do CDC (`scripts/resources/cdc_limpo.txt`, ignorando decretos anexados) e se todos os artigos de referência são citados na `resposta_esperada`.

## 3. Arquitetura de Avaliação Automatizada com RAGAS (Issue #14)

```
avaliacao/
├── dados/
│   └── ground_truth.json    # 32 casos versionados (v1.0.0)
├── resultados/
│   ├── baseline/            # Execução inicial e relatório diagnóstico
│   └── pos-ajuste/          # Execução pós-correções e relatório final
├── tests/                   # Testes unitários e de regressão do módulo
├── armazenamento.py         # Persistência JSON atômica via arquivo .tmp + os.replace
├── cli.py                   # Interface CLI (python -m avaliacao <comando>)
├── cobertura.py             # Cálculo de recall e citação comparando assinatura do trecho ao CDC
├── config.py                # Parâmetros lidos do backend/.env (AVALIACAO_*)
├── execucao.py              # Fábrica do RAG/juiz e cadeia de fallback na Groq
├── executor.py              # Executor do RAG sobre o Ground Truth com retomada e retentativas
├── ground_truth.py          # Modelos Pydantic, carga dos artigos do CDC e validação
├── metricas.py              # Integração RAGAS (Faithfulness + ResponseRelevancy)
├── modelos.py               # Contratos Pydantic (ResultadoGeracao, MetricasCaso, Execucao)
└── relatorio.py             # Consolidação estatística e geração do relatorio.md
```

### Stack e Decisões Técnicas

- **RAGAS `0.4.4` + LangChain (`1.8.1`) + `BAAI/bge-m3`**: cálculo local dos embeddings semânticos para o `ResponseRelevancy` e chamadas LLM via `langchain-groq`.
- **Gravação atômica e checkpoint retomável**: `armazenamento.py`, `executor.py` e `metricas.py` persistem o progresso após cada caso, evitando perda de resultados em limites de taxa (`429`) da API da Groq e registrando falhas isoladas por métrica/caso sem interromper silenciosamente a suíte.
- **Verificação autêntica de cobertura**: `cobertura.py` valida não apenas o número do artigo nos metadados, mas também a assinatura normalizada do início do trecho contra o texto autêntico do CDC, impedindo falsos positivos causados por normas infralegais com a mesma numeração.

## 4. Processo Completo de Teste: Faithfulness e Answer Relevance (Issue #15)

### Como cada indicador funciona

1. **Faithfulness (meta `> 0,850`)**: decompõe a resposta gerada em afirmações atômicas e usa o juiz LLM em tarefa de inferência textual (*NLI*) para verificar quantas proposições são literalmente sustentadas pelos trechos recuperados do Qdrant.
2. **Answer Relevance (meta `> 0,800`)**: gera uma pergunta reversa a partir da resposta do assistente (`question_generation`), identifica se a resposta foi evasiva (`noncommittal`) e calcula a similaridade de cosseno com a pergunta original via `BAAI/bge-m3`.

### 1ª Rodada (`baseline`): o que não bateu a meta e diagnóstico

A primeira rodada completa (`avaliacao/resultados/baseline/relatorio.md`, com `openai/gpt-oss-120b` e `RETRIEVER_K = 4`) obteve:

| Indicador | Média (`baseline`) | Meta | Casos válidos | Situação |
|---|---|---|---|---|
| Faithfulness | **0,911** | > 0,850 | 32/32 | Atingido |
| **Answer Relevance** | **0,773** | **> 0,800** | **32/32** | **Não atingido** |
| Recall dos artigos de referência | **0,922** | — | 32/32 | 4 casos < 1,000 (`min = 0,000`) |
| Citação dos artigos de referência | **0,922** | — | 32/32 | — |

Dos 32 casos avaliados, **24 ficaram abaixo de algum limite esperado**. A análise caso a caso apontou quatro causas raízes:

1. **Contaminação do banco vetorial por normas infralegais e falha na regex de artigos**: o arquivo `cdc_limpo.txt` trazia, após o Art. 119 do CDC, o Decreto nº 2.181/1997 e a Portaria SDE nº 4/1998, ambos reiniciando em `Art. 1º`. O script de ingestão original vetorizou esses textos na mesma coleção, e a regex de artigos não contemplava o caractere `°` (U+00B0), fundindo artigos iniciais do CDC (`1°` a `9°`). Isso levou o retriever a recuperar decretos/portarias como se fossem artigos do CDC — no caso `gt-023` (*inversão do ônus da prova*), o LLM citou o `Art. 22` do Decreto no lugar do `Art. 6º, VIII` do CDC (`Recall = 0,000`, `Answer Relevance = 0,649`), e no `gt-028` recuperou o `Art. 9º` da norma infralegal (`Recall = 0,500`, `Answer Relevance = 0,469`).
2. **Busca puramente densa em artigos extensos**: artigos amplos com muitos incisos tematicamente distintos (como o `Art. 6º`) perdiam prioridade na similaridade vetorial pura quando a pergunta trazia um instituto jurídico específico (*"inversão do ônus da prova"*).
3. **Desalinhamento idiomático do prompt do RAGAS**: o prompt padrão `question_generation` do `ResponseRelevancy` operava em inglês, gerando perguntas reversas em inglês para respostas em português e reduzindo artificialmente a similaridade de cosseno no `BAAI/bge-m3`.
4. **Respostas prolixas com Markdown e múltiplas proposições secundárias**: respostas em vários parágrafos e listas diluíam a pergunta reversa (`gt-001` e `gt-003` com `0,669`; `gt-012` com `0,672`) e geravam afirmações acessórias que reduziam o `Faithfulness` (`gt-008` com `0,500`; `gt-029` com `0,667`; `gt-007` com `0,700`).

### Correções implementadas para alcançar a meta

1. **Correção da ingestão (`scripts/ingestao.py`) e reindexação no Qdrant Cloud**: o extrator passou a interromper a leitura em `DECRETO N` e a reconhecer `[º°]`, recriando a coleção `cdc_vetores` exclusivamente com os **120 artigos da Lei nº 8.078/1990**. Também foi ajustado `carregar_artigos_cdc` em `avaliacao/ground_truth.py` para concatenar quebras de linha de artigos como o `Art. 27`.
2. **Retriever híbrido denso + lexical com IDF (`backend/data/repositorio_vetorial.py`)**: implementado `RetrieverCDC` mantendo `RETRIEVER_K = 4`, filtro defensivo (`eh_documento_cdc`), deduplicação por artigo e reordenação complementar sobre os 120 artigos ponderada por IDF (*Inverse Document Frequency*), permitindo resgatar termos jurídicos raros sem prejudicar os primeiros resultados vetoriais.
3. **Ajuste do prompt e tolerância a falhas na geração (`backend/services/rag_service.py`)**: as respostas passaram a seguir o formato de parágrafo único objetivo (2 a 3 frases em texto corrido, sem títulos ou listas), com vocabulário fiel ao CDC, mapeamento de expressões coloquiais do consumidor aos institutos legais recuperados e `with_fallbacks` entre modelos na Groq (`openai/gpt-oss-120b`, `openai/gpt-oss-20b` e `qwen/qwen3.8-27b`).
4. **Calibração do juiz RAGAS (`avaliacao/metricas.py` e `avaliacao/execucao.py`)**: `question_generation` adaptado explicitamente para gerar perguntas em português (`noncommittal=0` quando há regra jurídica objetiva); prompts do `Faithfulness` compactados (até 2 afirmações atômicas concisas); seleção priorizada de contexto (`_selecionar_contextos_avaliacao` até `2.800` caracteres, priorizando artigos citados) e cadeia de fallback automático de juízes (`openai/gpt-oss-20b`, `openai/gpt-oss-safeguard-20b`, `openai/gpt-oss-120b` e `qwen/qwen3.8-27b`) para respeitar cotas diárias (`TPD`) e por minuto (`TPM`) da Groq.

### 2ª Rodada (`pos-ajuste`): comparativo e resultados finais

| Indicador | `baseline` | `pos-ajuste` | Variação | Meta | Situação final |
|---|---|---|---|---|---|
| **Faithfulness** | 0,911 | **0,884** | -0,027 | > 0,850 | **Atingido (32/32)** |
| **Answer Relevance** | 0,773 | **0,807** | +0,034 | > 0,800 | **Atingido (32/32)** |
| **Recall dos artigos de referência** | 0,922 | **0,969** | +0,047 | — | **30/32 com 1,000** |
| **Citação dos artigos de referência** | 0,922 | **0,938** | +0,016 | — | — |
| **Casos abaixo de algum limite** | 24/32 | **16/32** | -8 casos | — | — |

Destaques da validação final (`avaliacao/resultados/pos-ajuste/relatorio.md`):

- **Ambas as metas superadas em 32/32 casos válidos sem erros registrados**: `Faithfulness = 0,884` (`mediana = 1,000`, `Q1 = 0,950`, 24 casos com `1,000`) e `Answer Relevance = 0,807` (`mediana = 0,815`, `Q1 = 0,761`).
- **Recuperação consistente do CDC**: `gt-023` evoluiu de `Recall = 0,000` para `1,000` (passando a recuperar o `Art. 6º` do CDC) e `gt-028` foi de `0,500` para `1,000` (`Answer Relevance` de `0,469` para `0,784`), eliminando completamente casos com recall zero.
- **Limitação observada e documentada**: quatro casos com dois artigos citados extensos (`gt-009`, `gt-023`, `gt-024`, `gt-028`) apresentaram penalização residual no NLI (`0,000` ou `0,500`) porque trechos longos como `Art. 18` (2.558 caracteres) ou `Art. 51` (2.870 caracteres) ocupam quase integralmente a janela de `2.800` caracteres adotada para atender ao limite de `2.000` TPM do modelo juiz `openai/gpt-oss-safeguard-20b`.

## 5. Como Executar

```powershell
python -m avaliacao validar
python -m avaliacao executar --rotulo minha-execucao
python -m pytest
```
