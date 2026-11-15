Documentação técnica da **Sprint 3**: desenvolvimento da interface web editorial em **Vue 3 + TypeScript + Vite** para consultas sobre o Código de Defesa do Consumidor (Lei nº 8.078/1990), integrada à API FastAPI do backend.

---

## 1. Visão Geral e Direção Visual

A interface foi projetada com foco em **clareza jurídica e leitura confortável**, adotando uma estética editorial ("papel e tinta") com suporte automático a tema claro e escuro, tipografia dedicada e ausência de elementos visuais supérfluos:

- **Experiência direta**: página única com campo de consulta, exemplos práticos de dúvidas de consumo, resposta fundamentada e cartões individuais para cada artigo citado como fonte.
- **Tipografia local via `@fontsource`**:
  - *Newsreader Variable* (serifa editorial para títulos e leitura da resposta jurídica);
  - *Instrument Sans Variable* (controles e elementos de interface);
  - *IBM Plex Mono* (metadados, contadores de caracteres e referências de artigos).
- **Acessibilidade e controle**: atalhos de envio no formulário, gerenciamento de foco acessível, cancelamento de requisições em andamento via `AbortController` e tradução amigável de erros HTTP (`422`, `429`, `500`, `503` e falhas de rede).

---

## 2. Stack e Arquitetura

- **Core**: Vue 3 (`<script setup lang="ts">`) + TypeScript 5.8 + Vite 7
- **Renderização segura**: Markdown processado com `marked` e sanitizado com `DOMPurify`, com vinculação automática de citações jurídicas (`Art. 49`, `Art. 18`, etc.) aos cartões da fundamentação legal
- **Testes automatizados**: `Vitest` + `@vue/test-utils` + `jsdom` (**32 testes**)

```text
frontend/
├── public/
│   └── favicon.svg
├── src/
│   ├── components/
│   │   ├── AppCabecalho.vue          # Cabeçalho e indicador de conexão com a API
│   │   ├── ConsultaFormulario.vue    # Entrada de texto, contador, atalhos e exemplos
│   │   ├── FonteArtigo.vue           # Cartão individual de artigo citado e hierarquia legal
│   │   └── RespostaPainel.vue        # Painel de resposta, estados (ocioso/loading/erro) e citações
│   ├── composables/
│   │   ├── useConsulta.ts            # Ciclo de requisição, cancelamento (AbortController) e tempo
│   │   └── useStatusApi.ts           # Sondagem periódica de prontidão (/api/v1/ready)
│   ├── services/
│   │   └── api.ts                    # Cliente HTTP com timeout, cancelamento e tradução de erros
│   ├── styles/
│   │   ├── tokens.css                # Paleta papel/tinta (claro e escuro automático) e tipografia
│   │   └── base.css                  # Reset, foco acessível e utilitários tipográficos
│   ├── types/
│   │   └── api.ts                    # Contratos TypeScript espelhados do backend
│   ├── utils/
│   │   ├── fontes.ts                 # Limpeza e deduplicação dos trechos do CDC
│   │   └── markdown.ts               # Sanitização HTML e linkagem das citações de artigos
│   ├── App.vue
│   └── main.ts
├── .env.example
├── index.html
├── package.json
├── tsconfig.json
└── vite.config.ts
```

---

## 3. Fluxo de Interação e Funcionalidades

```mermaid
sequenceDiagram
    actor Usuario as Usuário
    participant App as Vue 3 (useConsulta / useStatusApi)
    participant Proxy as Vite Dev Proxy (/api)
    participant API as Backend FastAPI

    App->>API: GET /api/v1/ready (sondagem periódica)
    API-->>App: HTTP 200 { status, banco_vetorial: true }
    Usuario->>App: Digita dúvida e envia (ou escolhe exemplo)
    App->>Proxy: POST /api/v1/chat (com AbortController e timeout)
    Proxy->>API: Encaminha requisição
    API-->>App: { resposta, fontes }
    App->>App: marked + DOMPurify + linkagem de Art. XX + deduplicação de fontes
    App-->>Usuario: Exibe resposta e cartões de fundamentação legal
```

---

## 4. Como Executar e Validar

### 4.1. Instalação e execução em desenvolvimento

1. Com o backend em execução na porta `8000`, instale as dependências e inicie o servidor Vite:

   ```powershell
   cd frontend
   npm install
   npm run dev
   ```

2. Acesse a interface em: **http://localhost:5173**

> [!NOTE]
> Em desenvolvimento, o Vite faz proxy automático de `/api` para `http://localhost:8000` (configurável em `frontend/.env.example` via `VITE_PROXY_BACKEND` ou `VITE_API_URL` para produção).

### 4.2. Comandos disponíveis

| Comando | Descrição |
| :--- | :--- |
| `npm run dev` | Servidor de desenvolvimento em `http://localhost:5173` |
| `npm test` | Executa os **32 testes** automatizados com Vitest |
| `npm run typecheck` | Verificação estrita de tipos com `vue-tsc` |
| `npm run build` | Gera o bundle otimizado de produção em `dist/` |
| `npm run preview` | Visualiza o build de produção localmente |
