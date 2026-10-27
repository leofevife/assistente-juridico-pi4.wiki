# FastAPI no Assistente Jurídico PI4

FastAPI é o framework Python usado para expor o serviço RAG como uma API HTTP. No projeto, ele recebe a pergunta do frontend, encaminha ao serviço de consulta do CDC e devolve uma resposta JSON. Os conceitos abaixo seguem a documentação oficial; os detalhes da implementação foram conferidos em `backend/app/main.py` e `backend/app/api.py`.

## Como o FastAPI funciona tecnicamente

Uma API HTTP define um contrato de comunicação: o cliente envia um método, um caminho, cabeçalhos e, quando necessário, um corpo; o servidor responde com um código de status, cabeçalhos e dados. Aqui, o React é o cliente e a aplicação Python recebe as consultas. `POST /api/v1/consultas` identifica uma operação pelo conjunto método + caminho.

O FastAPI combina componentes com responsabilidades distintas:

| Componente | Responsabilidade |
| --- | --- |
| Uvicorn | Escuta a porta HTTP e entrega as requisições à aplicação ASGI. |
| ASGI | Interface de comunicação entre o servidor e a aplicação Python, com suporte a execução assíncrona. |
| Starlette | Base web usada pelo FastAPI para roteamento, middleware e respostas HTTP. |
| FastAPI | Integra rotas, tipos Python, dependências, validação e geração do contrato OpenAPI. |
| Pydantic | Interpreta e valida os dados usando os modelos e restrições declarados. |

O objeto `app = FastAPI(...)` representa a aplicação. Ao importar `main.py`, Python executa os registros de rotas e middleware; o servidor passa a encaminhar requisições para esse objeto. O FastAPI não executa o modelo de linguagem por conta própria: a função da rota chama o serviço RAG do projeto.

Fonte: [servidor ASGI e execução manual](https://fastapi.tiangolo.com/deployment/manually/). A integração com modelos Pydantic é descrita em [corpo da requisição](https://fastapi.tiangolo.com/tutorial/body/).

## Organização e fluxo

`main.py` cria a aplicação com `FastAPI(...)`, configura o CORS e registra o roteador de consultas. `api.py` agrupa as rotas com `APIRouter`: o prefixo `/api/v1` da aplicação se combina com `/consultas` do roteador. Essa divisão segue o padrão de [aplicações com múltiplos arquivos](https://fastapi.tiangolo.com/tutorial/bigger-applications/).

O fluxo é: frontend → FastAPI → `AssistenteJuridicoService` → recuperação no Qdrant e geração via Groq → JSON para o frontend.

### O que acontece em uma consulta

1. O `fetch` em `front/src/services/api.ts` envia o JSON com `Content-Type: application/json`.
2. O Uvicorn recebe o HTTP e aciona a aplicação ASGI. O middleware envolve o processamento e aplica as regras de CORS às chamadas do navegador.
3. O roteador localiza a operação pelo método POST e pelo caminho `/api/v1/consultas`.
4. O FastAPI interpreta o corpo e resolve os parâmetros e as dependências da operação. `PerguntaRequest` valida os dados e `Depends` fornece o serviço RAG. A criação de uma dependência pode acontecer mesmo quando outros parâmetros da requisição apresentam erros de validação.
5. Quando a resolução é bem-sucedida, `consultar` recebe um objeto Python validado, remove espaços das pontas e chama `service.responder_duvida(pergunta)`.
6. O serviço recupera artigos no Qdrant, monta o contexto e consulta o modelo na Groq.
7. O resultado passa pelo modelo de resposta, é serializado como JSON e volta ao navegador, que exibe o Markdown.

Esta sequência descreve o caminho principal. Erros de validação ou execução interrompem esse fluxo e produzem uma resposta HTTP de erro.

## Rotas e validação

| Rota | Função no projeto |
| --- | --- |
| `GET /health` | Retorna status, nome e versão da aplicação; não testa Qdrant ou Groq. |
| `POST /api/v1/consultas` | Recebe uma pergunta e retorna `resposta` e `fontes`. Atualmente, `fontes` é uma lista vazia. |

Exemplo de corpo da consulta:

```json
{"pergunta": "Qual o prazo para desistir de uma compra pela internet?"}
```

`PerguntaRequest` usa Pydantic e `Field` para exigir uma string de 5 a 2000 caracteres. A rota também remove espaços das pontas e rejeita perguntas que fiquem com menos de 5 caracteres. O `response_model=PerguntaResponse` define e valida a estrutura de saída. Fontes: [corpo da requisição](https://fastapi.tiangolo.com/tutorial/body/) e [modelo de resposta](https://fastapi.tiangolo.com/tutorial/response-model/).

O trecho abaixo corresponde ao contrato implementado:

```python
class PerguntaRequest(BaseModel):
    pergunta: str = Field(min_length=5, max_length=2000)

class PerguntaResponse(BaseModel):
    resposta: str
    fontes: list = Field(default_factory=list)
```

`dados: PerguntaRequest` informa ao FastAPI que o parâmetro vem de um corpo estruturado. As anotações deixam de servir apenas ao editor: o framework as utiliza para validar entradas e descrever o esquema da API. `default_factory=list` cria uma lista padrão para cada instância. O campo `fontes` ainda não declara um modelo para cada item, portanto seu contrato é menos específico do que o de `resposta`.

Uma resposta bem-sucedida tem status 200 e formato semelhante a:

```json
{"resposta": "Texto produzido pelo serviço RAG.", "fontes": []}
```

O `response_model` também filtra a saída conforme os campos declarados. Uma resposta incompatível com esse modelo indica um erro do servidor; não é tratada como uma entrada inválida do usuário. Fonte: [modelo de resposta](https://fastapi.tiangolo.com/tutorial/response-model/).

## Dependências e erros

`Depends(obter_servico_rag)` fornece o serviço à rota. O `lru_cache(maxsize=1)` do Python mantém a instância criada para reutilização no processo, evitando inicializar o repositório a cada consulta. O papel do `Depends` está descrito em [injeção de dependências](https://fastapi.tiangolo.com/tutorial/dependencies/).

Dados inválidos geram HTTP 422. Exceções durante `responder_duvida` são registradas no log e convertidas em HTTP 503 com uma mensagem genérica, por meio de `HTTPException`. Falhas na criação da dependência ocorrem antes desse tratamento da rota. Referência: [tratamento de erros](https://fastapi.tiangolo.com/tutorial/handling-errors/).

Existem dois níveis diferentes de reutilização: o FastAPI normalmente reutiliza uma dependência repetida dentro da mesma requisição; o `lru_cache` aplicado no projeto preserva o serviço entre requisições no mesmo processo. Ele não armazena respostas jurídicas. Com vários processos de servidor, cada processo terá seu próprio cache e sua própria cópia do modelo de embeddings. A primeira consulta pode levar mais tempo porque a inicialização do serviço é feita sob demanda.

| Status | Significado neste projeto |
| --- | --- |
| 200 | Operação concluída e resposta serializada. |
| 422 | Corpo incompatível com o modelo ou pergunta curta após remover espaços. |
| 503 | Exceção capturada durante a chamada ao serviço RAG. |
| 500 | Pode ocorrer em falhas não tratadas, como inicialização da dependência ou validação da saída. |

Os detalhes técnicos da exceção capturada ficam no log do backend. O cliente recebe a mensagem genérica definida em `HTTPException`.

## Concorrência: `def` e `async def`

O servidor usa um loop de eventos para coordenar operações assíncronas. Uma função `async def` pode usar `await` para ceder a execução enquanto aguarda uma operação compatível, permitindo atender outras tarefas nesse intervalo. Isso ajuda em esperas de rede, mas não reduz automaticamente o custo de calcular embeddings.

Rotas e dependências declaradas com `def` são executadas pelo framework em um conjunto de threads. No projeto, `consultar` e `obter_servico_rag` usam `def`, coerente com as chamadas síncronas usadas pelo serviço. Já `health` usa `async def` e apenas monta um pequeno dicionário.

Mudar `consultar` para `async def` mantendo chamadas bloqueantes diretas pode bloquear o loop de eventos. A mudança precisaria considerar APIs assíncronas ou encaminhar o trabalho bloqueante para threads. Funções auxiliares chamadas diretamente pelo código não são transferidas automaticamente para threads pelo FastAPI. Fonte: [concorrência e async/await](https://fastapi.tiangolo.com/async/).

## CORS e execução

O `CORSMiddleware` permite que os navegadores façam chamadas a partir de `http://localhost:5173` e `http://127.0.0.1:5173`, com métodos GET e POST e cabeçalho `Content-Type`. Credenciais de navegador não são habilitadas. CORS controla o acesso entre origens no navegador; não implementa autenticação. Fonte: [CORS](https://fastapi.tiangolo.com/tutorial/cors/).

Origem é a combinação de protocolo, host e porta: `localhost:5173` e `localhost:8000` são origens diferentes. Uma consulta JSON entre essas origens normalmente gera antes uma requisição `OPTIONS`, chamada preflight. O middleware responde a essa verificação; não é necessário criar uma rota `OPTIONS` para cada consulta.

Com as dependências de `backend/requirements.txt` instaladas, execute na raiz:

```powershell
.\backend\.venv\Scripts\python.exe -m uvicorn backend.app.main:app --reload --port 8000
```

Nesse comando, `backend.app.main` é o módulo importado e `app` após os dois-pontos é o objeto ASGI. `--port 8000` define a porta; `--reload` reinicia o processo quando o código muda e é destinado ao desenvolvimento. Reiniciar também descarta o serviço mantido em cache. Fonte: [execução manual do servidor](https://fastapi.tiangolo.com/deployment/manually/).

As consultas reais precisam de `GROQ_API_KEY`, `QDRANT_URL` e `QDRANT_API_KEY` no ambiente do backend e da coleção `cdc_vetores` populada. Os arquivos `.env` permanecem ignorados pelo Git.

O FastAPI gera documentação interativa em `http://localhost:8000/docs`, documentação alternativa em `/redoc` e o esquema em `/openapi.json`. Veja [primeiros passos e documentação automática](https://fastapi.tiangolo.com/tutorial/first-steps/).

O OpenAPI é o contrato legível por ferramentas: descreve caminhos, métodos, modelos de entrada e saída e metadados. Swagger UI (`/docs`) e ReDoc (`/redoc`) apresentam esse contrato visualmente. Em `/docs`, é possível enviar uma pergunta pela opção de teste da rota; isso aciona o serviço real e depende das credenciais e da base vetorial.

## Requisitos do frontend

`front/requerimentos_front.txt` registra os nove pacotes diretos, incluindo os de desenvolvimento, como `pacote==versão`, com versões exatas do `package-lock.json`. A instalação continua sendo feita por `npm ci` dentro de `front/`; o TXT é um inventário, e as dependências transitivas são resolvidas pelo lockfile. O Node exigido pelo Vite/plugin React no lockfile é `^20.19.0 || >=22.12.0`.

Para iniciar: `npm run dev -- --port 5173 --strictPort`. Para compilar: `npm run build`. A API padrão é `http://localhost:8000`; pode ser alterada com `VITE_API_URL` em `front/.env.local`, reiniciando o Vite ou recompilando. Variáveis `VITE_*` são públicas no navegador e não devem conter credenciais.