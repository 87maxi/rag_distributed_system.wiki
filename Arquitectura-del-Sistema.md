# Arquitectura del Sistema

## Descripción General

rag_distributed_system es un pipeline RAG (Retrieval-Augmented Generation) distribuido con arquitectura de microservicios. El sistema separa responsabilidades en servicios independientes comunicados vía HTTP, orquestados por MCP Bridge.

### Modelo Conceptual: "El Bibliotecario y El Sabio"

| Rol | Componente | Modelo | Función |
|-----|-----------|--------|---------|
| **El Bibliotecario** | `bibliotecario_server` | TinyLlama-1.1B | Resume historial de conversación e identifica entidades (clases, funciones, archivos) |
| **El Crítico** | `critic_server` | TinyLlama-1.1B | Reordena resultados de búsqueda por relevancia (reranking) |
| **El Sabio** | `sabio_client.py` | Configurables (Qwen 0.5B, 20B, 7B, GPT-4o-mini) | Genera la respuesta final al usuario |

---

## Diagrama de Arquitectura (Componentes)

```mermaid
graph TB
    subgraph "Editor IDE"
        A[Zed / Continue.dev]
    end

    subgraph "MCP Bridge - Orquestador"
        B1[MCP SSE:8002]
        B2[MCP stdio]
    end

    subgraph "Microservicios IA - GPU 0"
        C[Bibliotecario:8001<br/>TinyLlama-1.1B]
        D[Critic:8002<br/>TinyLlama-1.1B]
        E[Embedding Server:8000<br/>all-MiniLM-L6-v2]
    end

    subgraph "Data Layer"
        F[Qdrant:6333<br/>DB Vectorial]
        G[Indexer<br/>Watchdog]
    end

    subgraph "Observabilidad"
        H[Phoenix:6006<br/>OpenTelemetry]
    end

    subgraph "Sabio - LLM Principal"
        I1[Ollama:11434]
        I2[DMR:12434]
        I3[vLLM:8000]
        I4[OpenAI]
    end

    A -->|MCP SSE| B1
    A -->|MCP stdio| B2
    B1 --> C
    B1 --> D
    B1 --> E
    B2 --> E
    B1 --> I1
    B1 --> I2
    B1 --> I3
    B2 --> I1
    B2 --> I2
    B1 --> F
    B2 --> F
    G -->|Watchdog| F
    G --> E
    B1 --> H
    G --> H
    I1 -->|embeddings| E
```

---

## Diagrama de Secuencia - Pipeline RAG Completo

```mermaid
sequenceDiagram
    participant U as Usuario (IDE)
    participant M as MCP Bridge
    participant B as Bibliotecario
    participant E as Embedding Server
    participant Q as Qdrant
    participant C as Critic
    participant S as Sabio (LLM)

    U->>M: MCP Request (chat/query)
    M->>M: get_compressed_memory(history)
    M->>B: POST /summarize_and_identify/
    B->>B: TinyLlama generate
    B-->>M: summary + entities

    M->>M: generate_search_variations(query)
    M->>E: POST /embed (variations)
    E-->>M: embeddings averages

    M->>Q: search(query_vector, limit)
    Q-->>M: top_k documents

    opt use_reranker=true
        M->>C: POST /rerank(query, docs, top_n)
        C->>C: TinyLlama rerank
        C-->>M: reranked_documents
    end

    M->>M: build_prompt(summary + context + query)
    M->>S: POST /v1/chat/completions
    S-->>M: final_response
    M-->>U: MCP Response
```

---

## Diagrama de Secuencia - Pipeline de Indexación

```mermaid
sequenceDiagram
    participant FS as File System
    participant W as Watchdog
    participant I as Indexer
    participant H as Hash Cache
    participant E as Embedding Server
    participant Q as Qdrant

    FS->>W: File created/modified
    W->>I: Event queue
    I->>H: get_file_hash(path)
    alt Hash changed or new
        I->>I: Split file (LangChain splitter)
        loop per chunk
            I->>E: POST /embed(chunk)
            E-->>I: embedding
            I->>I: Extract metadata (imports, functions)
            I->>Q: upsert(chunk, embedding, metadata)
        end
        I->>H: store_hash(path)
    else Hash unchanged
        I->>I: Skip (no change detected)
    end
```

---

## Diagrama de Clases

```mermaid
classDiagram
    class SabioClient {
        -base_url: str
        -model: str
        -api_key: str
        -timeout: int
        +async chat(messages, **kwargs) str
        +complete(prompt, system) str
        +async health_check() bool
    }

    class MCPServer {
        -qdrant: QdrantClient
        -embedding_server: str
        -bibliotecario_server: str
        -critic_server: str
        -sabio: SabioClient
        +handle_list_tools()
        +handle_call_tool()
        +handle_sse()
        +on_chat_completion_request()
    }

    class EmbeddingServer {
        -model: SentenceTransformer
        +POST /embed(texts) embeddings
        +GET /health()
    }

    class BibliotecarioServer {
        -text_generator: pipeline
        -tokenizer: AutoTokenizer
        +POST /summarize_and_identify(history, query)
        +GET /health()
    }

    class CriticServer {
        -text_generator: pipeline
        -tokenizer: AutoTokenizer
        +POST /rerank(query, documents, top_n)
        +GET /health()
    }

    class Indexer {
        -qdrant: QdrantClient
        -file_hashes: dict
        -embedding_server: str
        -observer: Observer
        +process_file_task(file_path)
        +get_embedding(texts)
        +CodeHandler
    }

    MCPServer --> SabioClient : uses
    MCPServer --> EmbeddingServer : calls HTTP
    MCPServer --> BibliotecarioServer : calls HTTP
    MCPServer --> CriticServer : calls HTTP
    MCPServer --> QdrantClient : queries
    Indexer --> EmbeddingServer : calls HTTP
    Indexer --> QdrantClient : upserts
```

---

## Componentes y Responsabilidades

| Componente | Puerto | GPU | Responsabilidad |
|-----------|--------|-----|----------------|
| **MCP Bridge (SSE)** | 8002 | CPU | Orquestador principal, transport MCP, pipeline RAG |
| **MCP Bridge (stdio)** | N/A | CPU | Versión CLI para Zed/Continue, pipeline simplificado |
| **Bibliotecario Server** | 8001 | GPU 0 | Resumen de historial + entity extraction |
| **Critic Server** | 8002/8003 | GPU 0 | Reranking de documentos de código |
| **Embedding Server** | 8000 | GPU 0 | Generación de embeddings (384-dim) |
| **Indexer** | N/A | CPU | Watchdog, chunking, metadata extraction |
| **Qdrant** | 6333/6334 | GPU 1 (configurable) | Almacenamiento vectorial, búsqueda por similitud |
| **Ollama** | 11434 | GPU 1 | Embeddings + LLM local (alternativa a DMR/vLLM) |
| **Phoenix** | 6006/4317/4318 | CPU | Observabilidad, tracing OpenTelemetry |
| **vLLM** | 8000 (container) | GPU remota | Inferencia LLM de alta performance |

---

## Tecnologías

| Capa | Tecnología |
|------|-----------|
| LLM Local | TinyLlama-1.1B (Bibliotecario + Critic) |
| LLM Remoto | Qwen 0.5B-20B, GPT-4o-mini, configurable |
| Embeddings | all-MiniLM-L6-v2 (384-dim, COSINE) |
| Vector DB | Qdrant 1.12.1 con HNSW |
| Observabilidad | Phoenix + OpenTelemetry OTLP |
| Framework API | FastAPI + uvicorn |
| MCP | mcp>=1.1.0 (SSE + stdio transport) |
| Text Splitting | LangChain Text Splitters (by language) |
| File Watchdog | watchdog 4.0.1 |
| Orquestación | Docker Compose (3 configurations) |
| Infraestructura | NVIDIA CUDA 12.1, PyTorch |

---

## Configuraciones Docker

| Archivo | Uso | Sabio | Microservicios |
|---------|-----|-------|---------------|
| `docker-compose.yml` | Básica | Ollama | No (sin Bibliotecario/Critic) |
| `docker-compose-dmr.yml` | Completa | DMR | Sí (Embedding + Bibliotecario + Critic) |
| `docker-compose.local-models.yml` | Solo IA local | Configurable | Solo los 3 microservicios |

---

## Integración con IDE

### Continue.dev
- **Modelo:** Ollama Qwen 2.5 0.5B (`localhost:11434`)
- **MCP Server:** `http://localhost:8002/sse`
- **Config:** `continue_config.json`

### Zed
- **Transport:** MCP stdio vía `stdio_server.py`
- **Config:** `mcp_config.json` → `docker exec -i rag-mcp python3 -u /app/mcp-bridge/stdio_server.py`

---

## Problemática Conocida

| # | Problema | Gravedad | Estado |
|---|---------|---------|--------|
| 1 | GPU OOM (device_ids conflict) | Crítico | Planificado (Plan de Refactorización Fase 1) |
| 2 | Sync calls en async context | Crítico | Planificado |
| 3 | Code duplication (main.py vs stdio_server.py) | Alto | Planificado (Fase 2) |
| 4 | Qdrant collection name mismatch | Crítico | Planificado |
| 5 | IGNORED_PATHS bugs | Alto | Planificado |
| 6 | Newline escape bug | Medio | Planificado |
| 7 | Sin circuit breaker / retry | Alto | Planificado |
| 8 | Parsing frágil de respuestas | Alto | Planificado |

Ver [[Informe de Análisis]] para detalle completo de los 18 problemas identificados.

---

## Referencias

- [Informe de Análisis Completo](Informe-de-Análisis)
- [Plan de Mejoras y Refactorización](Plan-de-Refactorización)
- [rag-auto-critico.md](https://github.com/87maxi/rag_distributed_system/blob/main/rag-auto-critico.md)
