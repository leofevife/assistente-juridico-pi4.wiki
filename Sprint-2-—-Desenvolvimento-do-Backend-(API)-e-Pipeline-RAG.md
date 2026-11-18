Documentação técnica da Sprint 2 do **Projeto Integrador 4: Assistente Jurídico CDC** (FAESA).

---

## 1. Visão Geral e Objetivos da Sprint

A **Sprint 2** teve como objetivo central transformar os componentes de dados gerados na Sprint 1 (base vetorial do Código de Defesa do Consumidor indexada no Qdrant) em uma API de serviços robusta, segura e escalável, preparando o ecossistema para a integração com a interface web (Sprint 3) e para a avaliação quantitativa via RAGAS (Sprint 4).

### Entregáveis Chave Concluídos
- Estruturação arquitetural em camadas (`api`, `core`, `services`, `data`).
- Configuração do servidor **FastAPI** com ciclo de vida gerenciado (`lifespan`).
- Implementação dos endpoints de chat (`/api/v1/chat`), liveness (`/api/v1/health`) e readiness (`/api/v1/ready`).
- Orquestração do pipeline RAG utilizando **LangChain** (LCEL) com devolução de fontes citadas.
- Mecanismos de segurança: rate limiting por IP, CORS restrito, cabeçalhos HTTP defensivos e higienização de entradas.
- Suíte inicial de testes automatizados com mocks e doubles em **pytest** (posteriormente ampliada no projeto para **70 testes** entre `backend/tests` e `avaliacao/tests`).

---

## 2. Tecnologias Utilizadas e Justificativas

| Tecnologia | Função no Projeto | Justificativa Técnica |
| :--- | :--- | :--- |
| **Python 3.11+ (3.14 no ambiente)** | Linguagem principal | Ecossistema padrão para Inteligência Artificial, manipulação de texto e orquestração de LLMs. |
| **FastAPI** | Framework Web / API | Alta performance assíncrona (ASGI), tipagem estrita com Pydantic, geração automática de documentação interativa (Swagger UI / OpenAPI) e injeção de dependências. |
| **Uvicorn** | Servidor ASGI | Servidor leve e rápido para aplicações assíncronas em Python. |
| **LangChain (LCEL)** | Orquestrador RAG | Permite construir cadeias declarativas, modulares e assíncronas (*LangChain Expression Language*), desacoplando a recuperação documental da chamada ao modelo de linguagem. |
| **Groq API (`ChatGroq`)** | Provedor de Inferência LLM | Inferência em chips LPU (*Language Processing Units*) com baixíssima latência e suporte nativo a fallbacks entre modelos. |
| **Qdrant Cloud** | Banco de Dados Vetorial | Banco especializado em busca por similaridade de cosseno (HNSW), com suporte a metadados estruturados (Título, Capítulo, Seção, Artigo). |
| **BAAI/bge-m3** | Modelo de Embedding | Modelo multilíngue de alta capacidade (1024 dimensões), compatível com endpoint HTTP (`HuggingFaceEndpointEmbeddings` / `hf-inference`) para baixo consumo de RAM em produção ou execução local (`HuggingFaceEmbeddings`). |
| **Pydantic & Pydantic Settings** | Validação e Configuração | Validação em tempo de execução das entradas e respostas e mascaramento de credenciais sensíveis via `SecretStr`. |
| **Pytest & HTTPX** | Testes Automatizados | Execução de testes rápidos e isolados de regressão, sem custos de API ou dependência de rede externa. |

---

## 3. O Que Foi Desenvolvido e Por Que Foi Feito

### 3.1. Arquitetura Modular em Camadas

O backend foi organizado em módulos com responsabilidades bem delimitadas:

```text
backend/
├── api/          # Entrada HTTP, rotas, schemas Pydantic e dependências
├── core/         # Configurações globais, segurança, logging e rate limit
├── data/         # Acesso à infraestrutura vetorial (Qdrant, BGE-M3 e RetrieverCDC)
├── services/     # Regras de negócio e cadeia RAG (LangChain + ChatGroq)
├── tests/        # Bateria de testes unitários e de integração
└── main.py       # Inicialização FastAPI, lifespan, CORS e middleware
```

**Por que foi feito:**
Garante baixo acoplamento e alta coesão. A camada HTTP desconhece os detalhes internos do Qdrant, e a camada de serviço aceita injeção de dependências (`llm` e `repository`), facilitando tanto os testes automatizados quanto evoluções como a introdução do `RetrieverCDC` híbrido e dos fallbacks na Sprint 4.

---

### 3.2. Gerenciamento Centralizado de Configuração (`backend/core/config.py`)

- Mapeia variáveis de ambiente (`backend/.env`) por meio do `pydantic-settings`.
- Campos confidenciais (`QDRANT_API_KEY`, `GROQ_API_KEY`, `HF_API_TOKEN`) utilizam o tipo `SecretStr`, evitando vazamento acidental em logs ou respostas HTTP.
- Suporte à seleção do provedor de embeddings (`EMBEDDING_PROVEDOR`: `auto`, `api` ou `local`) e aos aliases `HF_API_TOKEN`, `HUGGINGFACEHUB_API_TOKEN` e `HF_TOKEN`.
- Suporte flexível para origens permitidas de CORS (lista JSON ou texto separado por vírgula).
- Desativação automática da documentação interativa (`/docs` e `/redoc`) quando `AMBIENTE=producao`.

**Por que foi feito:**
Centraliza parâmetros que variam entre desenvolvimento e produção, seguindo os princípios do *12-Factor App*.

---

### 3.3. Ciclo de Vida da Aplicação e Otimização de Recursos (`backend/main.py`)

- A inicialização do cliente de embeddings e da conexão com o Qdrant foi encapsulada no gerenciador de contexto `lifespan` do FastAPI.
- Em modo remoto (`EMBEDDING_PROVEDOR=api` ou `auto` com `HF_API_TOKEN`), apenas o cliente HTTP `HuggingFaceEndpointEmbeddings` (`hf-inference`) é criado no startup, sem carregar pesos do `BAAI/bge-m3` na memória RAM; no modo local, o carregamento em CPU ocorre uma única vez na inicialização.
- O repositório vetorial e o serviço RAG são compartilhados no `app.state`.

**Por que foi feito:**
Evita sobrecarga por requisição no modo local e viabiliza containers enxutos de produção com baixo consumo de memória RAM via endpoint HTTP.

---

### 3.4. Rota de Chat e Resposta Estruturada com Fontes (`backend/api/routes/chat.py`)

- **Rota**: `POST /api/v1/chat`
- **Payload de entrada** (`PerguntaRequest`, `extra="forbid"`): `{"pergunta": "string"}` (entre 3 caracteres e `PERGUNTA_TAMANHO_MAXIMO`, padrão 1000).
- **Payload de saída** (`RespostaChat`):

```json
{
  "resposta": "Texto da resposta fundamentada no CDC...",
  "fontes": [
    {
      "lei": "Lei 8.078/1990 (CDC)",
      "titulo": "Título I",
      "capitulo": "Capítulo VI",
      "secao": "Seção I",
      "artigo": "49",
      "trecho": "[...] Art. 49 O consumidor pode desistir do contrato..."
    }
  ]
}
```

**Por que foi feito:**
Viabiliza tanto a exibição interativa das fontes citadas na interface web (Sprint 3) quanto o cálculo de *Faithfulness* e cobertura de artigos na avaliação RAGAS (Sprint 4).

---

### 3.5. Segurança e Resiliência

1. **Limitador de Taxa de Requisições (`backend/core/rate_limit.py`)**:
   - Janela deslizante assíncrona por IP (`RATE_LIMIT_REQUISICOES` e `RATE_LIMIT_JANELA_SEGUNDOS`).
   - Retorna HTTP `429 Too Many Requests` com cabeçalho `Retry-After` ao exceder a cota.
   - *Motivo:* protege a API contra abusos (DoS) e controla consumo na API da Groq.

2. **Defesas contra *Prompt Injection* e Alucinações (`backend/services/rag_service.py`)**:
   - O prompt do sistema instrui explicitamente a ignorar comandos inseridos na dúvida do usuário que tentem alterar as regras jurídicas ou o papel do assistente.
   - Retorna `MENSAGEM_SEM_CONTEXTO` quando os trechos recuperados não respondem à pergunta.

3. **Cabeçalhos de Segurança HTTP**:
   - Inclusão automática de `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, `Referrer-Policy: no-referrer` e `Cache-Control: no-store`.

4. **Tratamento Global de Exceções**:
   - Falhas internas inesperadas são registradas em log estruturado, mas o cliente recebe apenas HTTP `500 Internal Server Error` genérico, sem exposição de *stack traces* ou caminhos do servidor.

---

### 3.6. Monitoramento de Saúde (`backend/api/routes/saude.py`)

- `GET /api/v1/health`: verificação de *liveness* (confirma processo HTTP ativo e versão).
- `GET /api/v1/ready`: verificação de *readiness* (testa a disponibilidade da coleção `cdc_vetores` no Qdrant Cloud; retorna HTTP `503` em caso de indisponibilidade).

---

### 3.7. Suíte de Testes Automatizados (`backend/tests/`)

A suíte do backend (somada posteriormente aos testes de `avaliacao/tests/`, totalizando **70 testes** com `python -m pytest`) valida sem depender de rede externa:

- Validação e higienização de esquemas Pydantic (`PerguntaRequest`, limites e rejeição de campos extras).
- Seleção de provedor de embeddings (`auto`, `api`, `local`), aliases de `HF_API_TOKEN` e mascaramento de segredos.
- Bloqueio e liberação por janela temporal do `rate_limit`.
- Políticas de CORS e cabeçalhos HTTP de segurança.
- Fluxo de chat, tratamento de erros (`422`, `429`, `500`, `503`) e prontidão.
- Seleção híbrida de documentos (`RetrieverCDC`), criação de embeddings locais/remotos, montagem de prompt e resposta com fontes usando doubles de teste.

---

## 4. Fluxo de Execução da Requisição (RAG)

```mermaid
sequenceDiagram
    autonumber
    actor Usuario as Usuário / Frontend (Vue.js)
    participant API as FastAPI (/api/v1/chat)
    participant RateLimit as Limitador de Taxa
    participant Service as AssistenteJuridicoService
    participant Retriever as RetrieverCDC (Qdrant + BGE-M3 + IDF)
    participant LLM as Groq (gpt-oss-120b + fallbacks)

    Usuario->>API: POST /api/v1/chat { "pergunta": "..." }
    API->>RateLimit: Verifica limite por IP
    alt Limite excedido
        RateLimit-->>Usuario: HTTP 429 Too Many Requests (Retry-After)
    else Permitido
        API->>Service: responder_com_fontes(pergunta)
        Service->>Retriever: Busca pool k=120 + filtro CDC + IDF -> k=4
        Retriever-->>Service: Documentos do CDC + Metadados
        alt Nenhum documento encontrado
            Service-->>API: MENSAGEM_SEM_CONTEXTO
        else Documentos encontrados
            Service->>LLM: Prompt estrito + Contexto da Lei + Pergunta
            LLM-->>Service: Resposta jurídica fundamentada
            Service-->>API: RespostaRAG(resposta, fontes)
        end
        API-->>Usuario: HTTP 200 { resposta, fontes }
    end
```

---

## 5. Como Executar e Validar

### 5.1. Instalação das Dependências

```powershell
# Ambiente completo (desenvolvimento, embeddings locais, ingestão, testes e RAGAS)
pip install -r requirements-dev.txt

# Ou instalação enxuta apenas para execução da API em produção (com HF_API_TOKEN)
pip install -r requirements.txt
```

### 5.2. Configuração do `.env`

Crie `backend/.env` a partir de `backend/.env.example`:

```env
AMBIENTE=desenvolvimento
QDRANT_URL=https://seu-cluster.cloud.qdrant.io:6333
QDRANT_API_KEY=sua-chave-qdrant
QDRANT_COLECAO=cdc_vetores
GROQ_API_KEY=sua-chave-groq
GROQ_MODELO=openai/gpt-oss-120b
EMBEDDING_PROVEDOR=auto
HF_API_TOKEN=
```

### 5.3. Execução dos Testes Automatizados

Na raiz do repositório (`assistente-juridico/`):

```powershell
python -m pytest
```

### 5.4. Inicialização do Servidor

Execute sempre a partir da **raiz do repositório** para que o pacote `backend` esteja no `PYTHONPATH`:

```powershell
python -m uvicorn backend.main:app --reload
```

Documentação interativa da API: **http://localhost:8000/docs**
