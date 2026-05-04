# Embedding Server

## Descripción

Servicio FastAPI dedicado para la generación de embeddings semánticos de texto. Es el primer componente del pipeline RAG que transforma queries y chunks de código en vectores numéricos utilizables por Qdrant para búsqueda por similitud.

## Modelo

- **Nombre:** `all-MiniLM-L6-v2` (Sentence Transformers)
- **Dimensiones:** 384
- **Distancia Qdrant:** COSINE
- **Dispositivo:** CUDA si está disponible, CPU fallback

```python
# embedding_server/app.py
model = SentenceTransformer(
    "all-MiniLM-L6-v2",
    device="cuda" if torch.cuda.is_available() else "cpu"
)
```

## API Endpoints

### POST `/embed`

Genera embeddings para una lista de textos.

**Request Body:**
```json
{
    "texts": [
        "how to implement a binary search in Python",
        "función de ordenamiento quicksort en Rust"
    ]
}
```

**Response:**
```json
{
    "embeddings": [
        [0.123, -0.456, 0.789, ...],  // 384 floats
        [0.321, 0.654, -0.987, ...]   // 384 floats
    ]
}
```

**Código de implementación:**
```python
# embedding_server/app.py:25-36
@app.post("/embed")
async def embed(request: EmbedRequest):
    with tracer.start_as_current_span("embed") as span:
        if model is None:
            raise HTTPException(status_code=500, detail="Model not loaded")
        embeddings = model.encode(
            request.texts,
            convert_to_numpy=False,
            convert_to_tensor=True
        )
        span.set_attribute("num_texts", len(request.texts))
        return {"embeddings": embeddings.tolist()}
```

### GET `/health`

Verifica que el servicio y el modelo están operativos.

**Response:**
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
    subgraph "Embedding Server (Port 8000)"
        A[FastAPI + uvicorn]
        B[SentenceTransformer<br/>all-MiniLM-L6-v2]
        C[OTel Tracing]
    end

    A -->|POST /embed| B
    A -->|health| C
    B -->|model.encode| D[CUDA / CPU]
```

## Dependencias

```
torch
transformers
sentence-transformers
fastapi
uvicorn
opentelemetry-* (tracing)
```

## Docker

```dockerfile
# embedding_server/Dockerfile
FROM python:3.9-slim-buster
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
EXPOSE 8000
CMD ["uvicorn", "app:app", "--host", "0.0.0.0", "--port", "8000"]
```

## Uso en el Pipeline

```mermaid
graph LR
    Q[Query] --> ES[Embedding Server]
    CH[Code Chunk] --> ES
    ES -->|384-dim vector| QD[Qdrant]
```

El Embedding Server es consumido por:
1. **Indexer** — al generar embeddings de chunks de código
2. **MCP Bridge** — al generar vectors de query (con query expansion)
3. **Ollama** — `nomic-embed-text` como alternativa

## Problemas Identificados

| # | Problema | Impacto |
|---|---------|---------|
| DISEÑO-04 | Sin batch optimization | Performance subóptima en GPU |
| DISEÑO-04 | Sin padding para secuencias de longitud variable | Paralelismo de tensores no aprovechado |

## Configuración

| Variable | Default | Descripción |
|----------|---------|-------------|
| `EMBEDDING_SERVER_HOST` | `http://rag_embedding_server:8000` | Endpoint para otros servicios |
