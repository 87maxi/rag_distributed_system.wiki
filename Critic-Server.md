# Critic Server

## Descripción

Servicio FastAPI que implementa "El Crítico": un TinyLlama-1.1B especializado en reranking de resultados de búsqueda. Recibe documentos recuperados por Qdrant y los reordena por relevancia usando razonamiento del LLM.

## Modelo

- **Nombre:** `TinyLlama/TinyLlama-1.1B-Chat-v1.0` (mismo que Bibliotecario)
- **Parámetros:** 1.1B
- **Formato:** bfloat16 (~2.2 GB VRAM)
- **Dispositivo:** CUDA 0

## API Endpoints

### POST `/rerank/`

Reordena documentos por relevancia respecto a una query.

**Request Body:**
```json
{
    "query": "implementación de binary search en Python",
    "documents": [
        {"path": "utils/search.py", "content": "def binary_search(arr, target)..."},
        {"path": "examples/sorting.py", "content": "Quick sort implementation..."},
        {"path": "tests/test_search.py", "content": "unittest for linear search..."}
    ],
    "top_n": 3
}
```

**Response:**
```json
{
    "reranked_documents": [
        {"path": "utils/search.py", "content": "def binary_search(arr, target)..."},
        {"path": "tests/test_search.py", "content": "unittest for linear search..."},
        {"path": "examples/sorting.py", "content": "Quick sort implementation..."}
    ]
}
```

**Implementación:**
```python
# critic_server/app.py:55-116
# 1. Crear snippets (path + primeros 200 chars)
snippets = ""
for idx, doc in enumerate(documents):
    content_snippet = doc.get("content", "")[:200]
    snippets += f"[{idx}] {doc['path']}: {content_snippet}\n"

# 2. Prompt de reranking
prompt = f"""
Eres El Crítico. Evalúa la relevancia de estos fragmentos de código
para la siguiente consulta.

Consulta: {query}

Fragmentos:
{snippets}

Devuelve SOLO los índices de los {top_n} más relevantes separados por comas.
Ejemplo: 0, 2, 4
"""

# 3. Generación (determinista para reranking)
generated_text = text_generator(prompt, **generation_kwargs)

# 4. Parsing de índices
indices = [int(m) for m in re.finditer(r"\d+", response_part)]
reranked = [documents[i] for i in indices if i < len(documents)]
```

**Parámetros de generación:**
```python
generation_kwargs = dict(
    max_new_tokens=60,
    temperature=0.1  # Determinista para reranking
)
```

### GET `/health`

```json
{
    "status": "ok",
    "model_loaded": true,
    "device": "cuda"
}
```

## Arquitectura del Servicio

```mermaid
graph TB
    subgraph "Critic Server (Port 8002)"
        A[FastAPI + uvicorn]
        B[AutoModelForCausalLM<br/>TinyLlama-1.1B]
        C[AutoTokenizer]
        D[text_generator pipeline]
    end

    A -->|POST /rerank/| B
    B --> C
    B --> D
    D -->|generate temp=0.1| E[CUDA]

    F[Snippet Builder] -->|path + 200 chars| B
    G[Index Parser] -->|re.finditer| H[reranked docs]
```

## Pipeline de Reranking

```mermaid
sequenceDiagram
    participant MB as MCP Bridge
    participant Q as Qdrant
    participant C as Critic Server
    participant T as TinyLlama

    MB->>Q: search(query_vector, limit=20)
    Q-->>MB: top 20 documents
    MB->>C: POST /rerank(query, docs, top_n=3)
    C->>C: Build snippets (path + 200 chars)
    C->>T: Prompt con query + snippets
    T-->>C: "0, 7, 12"
    C->>C: Parse indices
    C-->>MB: reranked_documents (top 3)
```

## Fallback

Si el reranking falla (parsing error, modelo caído), se retorna directamente los `top_n` originales de Qdrant sin reranking.

```python
# critic_server/app.py:117-122
except Exception as e:
    log(f"Error en reranking: {e}")
    return {"reranked_documents": request.documents[:request.top_n]}
```

## Problemas Identificados

| # | Problema | Impacto |
|---|---------|---------|
| INCONSISTENTE-04 | Parsing frágil de índices | Si TinyLlama agrega espacio o cambia formato, el split falla |
| INCONSISTENTE-04 | Sin validación de rango de índices | Índice fuera de range causa IndexError |
| DISEÑO-03 | TinyLlama no optimizado para español/código | Reranking inconsistente |

## Configuración

| Variable | Default | Descripción |
|----------|---------|-------------|
| `CRITIC_SERVER_HOST` | `http://rag_critic_server:8002` | Endpoint para MCP Bridge |

## Docker

```dockerfile
# critic_server/Dockerfile
FROM python:3.9-slim-buster
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
EXPOSE 8002
CMD ["uvicorn", "app:app", "--host", "0.0.0.0", "--port", "8002"]
```

## Puertos

| Contexto | Puerto |
|----------|--------|
| Container interno | 8002 |
| Host (docker-compose-dmr.yml) | 8003 (mapeo: 8003:8002) |

## Dependencias

```
torch
transformers
fastapi
uvicorn
accelerate
re (stdlib)
json (stdlib)
opentelemetry-*
```
