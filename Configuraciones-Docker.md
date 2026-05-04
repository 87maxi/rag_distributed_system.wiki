# Configuraciones Docker

## Overview

El proyecto mantiene 3 configuraciones de Docker Compose para diferentes escenarios de despliegue.

---

## 1. docker-compose.yml — Configuración Básica

**Uso:** Quick start con Ollama como Sabio, sin microservicios locales.

### Servicios

| Servicio | Imagen | Puerto | GPU | Descripción |
|----------|--------|--------|-----|-------------|
| `rag_qdrant` | `qdrant/qdrant:gpu-nvidia-latest` | 6333, 6334 | GPU 1 | DB Vectorial |
| `rag_phoenix` | `arizephoenix/phoenix:nightly` | 6006, 4317, 4318 | CPU | Observabilidad |
| `rag_ollama` | `./ollama-local` (build) | 11434 | GPU 1 | LLM + Embeddings local |
| `tabby` | `tabbyml/tabby` | 8181 | GPU 1 | Code completion (StarCoder-1B + Qwen2-1.5B) |
| `rag-indexer` | `./indexer` (build) | — | CPU | File watchdog + indexer |
| `rag-mcp-server` | `./mcp-bridge` (build) | 8002 | CPU | MCP Bridge SSE |

### Configuración de Sabio

```yaml
# docker-compose.yml
rag-mcp-server:
  environment:
    - SABIO_BASE_URL=http://rag_ollama:11434
    - SABIO_MODEL=qwen2.5:0.5b
```

### Sin Microservicios IA

Esta configuración **NO** incluye:
- Embedding Server
- Bibliotecario Server
- Critic Server

### Red

```yaml
networks:
  default:
    name: rag_network
    driver: bridge
```

### Problemas Conocidos

| Problema | Descripción |
|----------|-------------|
| GPU device_ids conflict | Usa `device_ids: ["1"]` pero GTX 1650 tiene solo GPU 0 |
| Ollama healthcheck | `localhost:11434` puede no resolver dentro del container |

---

## 2. docker-compose-dmr.yml — Configuración Completa

**Uso:** Pipeline RAG completo con DMR como Sabio + microservicios IA locales.

### Servicios Adicionales

| Servicio | Build | Puerto | GPU | Descripción |
|----------|-------|--------|-----|-------------|
| `rag_embedding_server` | `./embedding_server` | 8000 | GPU 0 | Embeddings dedicados |
| `rag_bibliotecario` | `./bibliotecario_server` | 8001 | GPU 0 | Resumen + entity extraction |
| `rag_critic_server` | `./critic_server` | 8003:8002 | GPU 0 | Reranking |

### Configuración de Sabio

```yaml
# docker-compose-dmr.yml
rag-mcp-server:
  environment:
    - SABIO_BASE_URL=http://host.docker.internal:12434  # DMR
    - SABIO_MODEL=ai/qwen2.5
    - QDRANT_COLLECTION_NAME=code_chunks
    - EMBEDDING_SERVER_HOST=http://rag_embedding_server:8000
    - BIBLIOTECARIO_SERVER_HOST=http://rag_bibliotecario:8001
    - CRITIC_SERVER_HOST=http://rag_critic_server:8002
```

### Puertos Expuestos

| Puerto | Servicio |
|--------|----------|
| 6333 | Qdrant REST |
| 6334 | Qdrant gRPC |
| 6006 | Phoenix UI |
| 4317 | Phoenix OTLP gRPC |
| 4318 | Phoenix OTLP HTTP |
| 11434 | Ollama |
| 8000 | Embedding Server |
| 8001 | Bibliotecario Server |
| 8002 | MCP Bridge (SSE) |
| 8003 | Critic Server (host mapping) |
| 8181 | Tabby |

### Problemas Conocidos

| Problema | Descripción |
|----------|-------------|
| GPU device_ids conflict | Todos los servicios IA usan GPU 0, compiten VRAM (4GB total) |
| Critic port mismatch | Healthcheck usa `localhost:8002` pero expuesto en `8003` |

---

## 3. docker-compose.local-models.yml — Solo IA Local

**Uso:** Levantar únicamente los 3 microservicios IA compartiendo GPU 0.

### Servicios

| Servicio | Build | Puerto | GPU |
|----------|-------|--------|-----|
| `rag_embedding_server` | `./embedding_server` | 8000 | GPU 0 |
| `rag_bibliotecario` | `./bibliotecario_server` | 8001 | GPU 0 |
| `rag_critic_server` | `./critic_server` | 8002 | GPU 0 |

### Uso

```bash
docker compose -f docker-compose.local-models.yml up -d
```

### Problemas

| Problema | Descripción |
|----------|-------------|
| VRAM contention | TinyLlama (2.2GB) + MiniLM (150MB) ≈ 2.35GB de 4GB total |

---

## Diagrama de Servicios por Configuración

```mermaid
graph LR
    subgraph "docker-compose.yml (Básico)"
        A[Ollama]
        B[Qdrant]
        C[MCP Bridge]
        D[Indexer]
        E[Phoenix]
        F[Tabby]
    end

    subgraph "docker-compose-dmr.yml (Completo)"
        G[DMR]
        H[Embedding Server]
        I[Bibliotecario]
        J[Critic]
        K[Qdrant]
        L[MCP Bridge]
        M[Indexer]
        N[Phoenix]
        O[Ollama]
        P[Tabby]
    end

    subgraph "local-models.yml (Solo IA)"
        Q[Embedding]
        R[Bibliotecario]
        S[Critic]
    end

    A --> C
    B --> D
    D --> B
    C --> A
    E --> C
    E --> D

    G --> L
    H --> M
    H --> L
    I --> L
    J --> L
    K --> L
    K --> M
    L --> H
    L --> I
    L --> J
    L --> G
    M --> H
    M --> K
    N --> L
    N --> M
    O --> H
    P -.optional.-> P
```

---

## Network

Todos los servicios comparten la misma red Docker:

```yaml
# docker-compose.yml
networks:
  default:
    name: rag_network
    driver: bridge
```

Los servicios se comunican por hostname Docker:
- `rag_qdrant:6333`
- `rag_ollama:11434`
- `rag_embedding_server:8000`
- `rag_bibliotecario:8001`
- `rag_critic_server:8002`
- `rag_phoenix:4318`
- `host.docker.internal:12434` (para DMR en host)

---

## Volumes

| Path | Contenido |
|------|-----------|
| `./data/qdrant` | Datos persistentes de Qdrant |
| `./data/ollama` | Modelos de Ollama |
| `./data/phoenix` | Base de datos de Phoenix |
| `./data/indexer` | Hash cache del indexer |
| `./data/mcp` | Logs de MCP |
| `./data/models` | Modelos descargados |
| `./data/code_sync` | Código sincronizado (monitoreado por indexer) |
| `./data/vllm-cache` | Cache de vLLM |
| `./data/vllm-models` | Modelos de vLLM |

---

## GPU Configuration

### docker-compose.yml (GPU 1)
```yaml
deploy:
  resources:
    reservations:
      devices:
        - driver: nvidia
          device_ids: ["1"]
          capabilities: [gpu]
```

### docker-compose-dmr.yml (GPU 0)
```yaml
deploy:
  resources:
    reservations:
      devices:
        - driver: nvidia
          device_ids: ["0"]
          capabilities: [gpu]
```

**Problema CRÍTICO-01:** La GTX 1650 tiene solo GPU 0. `device_ids: ["1"]` causará OOM.

---

## Healthchecks

```yaml
# docker-compose.yml — Ollama
healthcheck:
  test: ["CMD", "curl", "-f", "http://localhost:11434/api/tags"]
  interval: 30s
  timeout: 10s
  retries: 5

# docker-compose-dmr.yml — Critic Server
healthcheck:
  test: ["CMD", "curl", "-f", "http://localhost:8002/health"]
  interval: 30s
  timeout: 10s
  retries: 5
```
