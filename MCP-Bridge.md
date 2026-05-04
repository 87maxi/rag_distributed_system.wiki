# MCP Bridge

## Descripción

El componente central de rag_distributed_system. Es el orquestador del pipeline RAG que expone herramientas MCP (Model Context Protocol) para que IDEs como Zed y Continue.dev puedan realizar búsquedas de código semántico.

Existen dos implementaciones paralelas:

| Implementación | Transport | Uso | Archivo |
|---------------|-----------|-----|---------|
| SSE Server | HTTP SSE | IDEs remotos | `mcp-bridge/main.py` (652 líneas) |
| stdio Server | stdin/stdout | Zed / Continue.dev local | `mcp-bridge/stdio_server.py` (477 líneas) |

## Arquitectura SSE

```mermaid
graph TB
    subgraph "MCP Bridge SSE Server (Port 8002)"
        A[Starlette App]
        B[MCP Server]
        C[SSE Transport]
        D[CORS Middleware]
    end

    subgraph "Pipeline RAG"
        E[get_compressed_memory]
        F[generate_search_variations]
        G[get_query_vector]
        H[search_code]
        I[rerank_search_results]
    end

    subgraph "External Services"
        J[Embedding Server]
        K[Bibliotecario Server]
        L[Critic Server]
        M[Sabio / LLM]
        N[Qdrant]
    end

    A --> B --> C
    B --> E --> K
    E --> L
    B --> F --> K
    B --> G --> J
    B --> H --> N
    H --> I --> L
    B --> I --> M
    C -->|SSE Endpoint| O[IDE: Continue.dev]
    C -->|SSE Endpoint| P[IDE: Zed]
```

## MCP Tools Exponibles

### `search_code` (main.py) / `search` (stdio_server.py)

Busca código relevante en Qdrant usando búsqueda vectorial con query expansion.

**Parámetros:**
- `query` (string, requerido) — Query de búsqueda
- `limit` (integer, opcional, default: 5) — Máximo de resultados

**Pipeline completo (main.py):**
```mermaid
flowchart TD
    A[query] --> B[compress memory<br/>+ identify entities]
    B --> C[generate variations<br/>3x queries]
    C --> D[embed all queries]
    D --> E[average embeddings]
    E --> F[search Qdrant<br/>COSINE similarity]
    F --> G{use_reranker?}
    G -->|yes| H[Critic rerank top_n]
    G -->|no| I[top_k from Qdrant]
    H --> J[return reranked docs]
    I --> J
```

**Pipeline simplificado (stdio_server.py):**
```mermaid
flowchart TD
    A[query + history] --> B[compress memory via Sabio]
    B --> C[generate variations via Sabio]
    C --> D[search Qdrant<br/>deduplicate by id]
    D --> E[rerank via Sabio]
    E --> F[critic evaluation<br/>SUFFICIENT / INSUFFICIENT]
    F --> G[build final prompt]
```

### `get_project_structure` (main.py) / `tree` (stdio_server.py)

Escanea el árbol de directorios del proyecto.

```python
# main.py:321-354
def get_project_structure(root_path: Path) -> str:
    tree = []
    for item in sorted(root_path.rglob("*")):
        if _is_path_ignored(item):
            continue
        rel_path = item.relative_to(root_path)
        prefix = "📂 " if item.is_dir() else "📄 "
        tree.append(f"{prefix}{rel_path}")
    return "\\n".join(tree)  # BUG: debería ser "\n"
```

### `lint` (stdio_server.py only)

Verifica sintaxis de código con el Sabio.

**Parámetros:**
- `code` (string) — Código a verificar
- `language` (string) — Lenguaje del código

## Diagrama de Secuencia RAG (main.py)

```mermaid
sequenceDiagram
    participant IDE as IDE (Continue.dev)
    participant MCP as MCP Bridge
    participant B as Bibliotecario
    participant E as Embedding Server
    participant Q as Qdrant
    participant C as Critic
    participant S as Sabio (LLM)

    IDE->>MCP: ChatCompletionRequest
    MCP->>MCP: get_compressed_memory(history)
    MCP->>B: POST /summarize_and_identify/
    B-->>MCP: summary + entities

    MCP->>MCP: generate_search_variations(query)
    MCP->>B: POST /summarize_and_identify/
    B-->>MCP: variations [3 queries]

    MCP->>E: POST /embed (all queries)
    E-->>MCP: embeddings

    MCP->>MCP: average embeddings → query_vector

    MCP->>Q: search(query_vector, limit)
    Q-->>MCP: top_k docs

    opt use_reranker=true
        MCP->>C: POST /rerank(query, docs, top_n)
        C-->>MCP: reranked_docs
    end

    MCP->>MCP: build_prompt(
        system=compressed_memory + project_structure + tool_defs
        user=query + code_context
    )

    MCP->>S: POST /v1/chat/completions
    S-->>MCP: response
    MCP-->>IDE: ChatCompletionResponse
```

## Chat Completion Handler

```python
# mcp-bridge/main.py:487-625
@mcp_server.on_chat_completion_request
async def handle_chat_completion(request):
    # 1. Compress memory
    compressed_memory = get_compressed_memory(request.messages)

    # 2. Build project structure
    project_structure = get_project_structure(Path(PROJECT_ROOT))

    # 3. Build system prompt
    system_prompt = f"""
    You are a helpful coding assistant...

    Compressed conversation memory:
    {compressed_memory}

    Project structure:
    {project_structure}

    Available tools:
    - search_code: Search code in the codebase
    - get_project_structure: Get project directory tree
    """

    # 4. Call Sabio (remote LLM)
    messages = [{"role": "system", "content": system_prompt}]
    messages.extend(request.messages)
    response = await sabio.chat(messages)

    # 5. Return response
    return ChatCompletionResponse(
        choices=[ChatCompletionResponseChoice(
            index=0,
            message=ChatCompletionMessage(role="assistant", content=response),
            finish_reason=FinishLength.stop
        )]
    )
```

## Configuración de Sabio

```python
# mcp-bridge/main.py:628-635
SABIO_BASE_URL = os.getenv("SABIO_BASE_URL", "http://localhost:11434")
SABIO_MODEL = os.getenv("SABIO_MODEL", "qwen2.5:0.5b")

sabio = SabioClient(
    base_url=SABIO_BASE_URL,
    model=SABIO_MODEL,
    api_key=os.getenv("SABIO_API_KEY", "none"),
    timeout=int(os.getenv("SABIO_TIMEOUT", "30"))
)
```

## Problemas Identificados

| # | Problema | Ubicación | Impacto |
|---|---------|-----------|---------|
| CRÍTICO-02 | `get_compressed_memory()` es síncrona pero llama a async functions | main.py:238 | Bloquea event loop |
| CRÍTICO-03 | Duplicación con stdio_server.py | main.py vs stdio_server.py | Mantener 2 código |
| CRÍTICO-05 | Collection name `code_chunks` vs `code_base` | main.py:37 vs stdio_server.py:44 | Búsquedas retornan 0 |
| CRÍTICO-06 | `"\\n".join()` literal | main.py:354 | Tree se envía como 1 línea |
| INCONSISTENTE-02 | Bibliotecario abusado para query expansion | main.py:161 | Endpoint mal usado |
| INCONSISTENTE-05 | Project structure en cada request | main.py:583 | Latencia alta, token waste |
| INCONSISTENTE-06 | Sin circuit breaker / retry | Todas las llamadas HTTP | Un servicio caído = todo cae |

## Dependencias

```
qdrant-client==1.12.1
httpx==0.27.0
requests==2.32.3
watchdog==4.0.1
langchain-text-splitters==0.3.5
mcp>=1.1.0
fastapi==0.111.0
uvicorn==0.30.1
opentelemetry-api==1.25.0
opentelemetry-sdk==1.25.0
opentelemetry-exporter-otlp==1.25.0
opentelemetry-instrumentation-requests==0.46b0
starlette
```

## Docker

```dockerfile
# mcp-bridge/Dockerfile
FROM python:3.11-slim
RUN apt-get update && apt-get install -y build-essential curl netcat-openbsd && rm -rf /var/lib/apt/lists/*
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
ENTRYPOINT ["python", "main.py"]
```

## Variables de Entorno

| Variable | Default | Descripción |
|----------|---------|-------------|
| `QDRANT_HOST` | `rag_qdrant` | Host de Qdrant |
| `QDRANT_COLLECTION_NAME` | `code_chunks` | Colección Qdrant |
| `EMBEDDING_SERVER_HOST` | `http://rag_embedding_server:8000` | Embedding Server |
| `BIBLIOTECARIO_SERVER_HOST` | `http://rag_bibliotecario:8001` | Bibliotecario Server |
| `CRITIC_SERVER_HOST` | `http://rag_critic_server:8002` | Critic Server |
| `PROJECT_ROOT` | `/app/code` | Raíz del proyecto |
| `PHOENIX_ENDPOINT` | `http://rag_phoenix:4318/v1/traces` | OTLP endpoint |
| `SABIO_BASE_URL` | `http://localhost:11434` | LLM principal |
| `SABIO_MODEL` | `qwen2.5:0.5b` | Modelo LLM |
| `SABIO_TIMEOUT` | `30` | Timeout en segundos |
