# Bibliotecario Server

## Descripción

Servicio FastAPI que implementa "El Bibliotecario": un TinyLlama-1.1B especializado en dos tareas del pipeline RAG:

1. **Resumir el historial de conversación** — Comprime el contexto previo para reducir tokens del prompt
2. **Identificar entidades clave** — Extrae clases, funciones y archivos mencionados

## Modelo

- **Nombre:** `TinyLlama/TinyLlama-1.1B-Chat-v1.0`
- **Parámetros:** 1.1B
- **Formato:** bfloat16 (~2.2 GB VRAM)
- **Dispositivo:** CUDA 0

## API Endpoints

### POST `/summarize_and_identify/`

Genera un resumen de la conversación y extrae entidades clave.

**Request Body:**
```json
{
    "history": "User: how does the indexer work?\nAssistant: The indexer watches files...",
    "query": "tell me about the indexer"
}
```

**Response:**
```json
{
    "summary": "El usuario pregunta sobre el funcionamiento del indexer, que observa archivos del sistema...",
    "entities": ["Indexer", "watchdog", "Qdrant", "file_hash"]
}
```

**Implementación:**
```python
# bibliotecario_server/app.py:45-106
prompt = f"""
Eres El Bibliotecario. Tu tarea es:
1. Resumir la conversación de forma concisa en español
2. Identificar entidades clave (clases, funciones, archivos)

Conversación:
{history}

Última consulta: {query}

Responde EXACTAMENTE en este formato:
Resumen:
[aquí el resumen]

Entidades Clave:
[lista de entidades separadas por coma]
"""

generated_text = text_generator(prompt, **generation_kwargs)
```

**Parámetros de generación:**
```python
generation_kwargs = dict(
    max_new_tokens=256,
    do_sample=True,
    top_k=50,
    top_p=0.95,
    temperature=0.7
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

## Parsing de Respuestas

El parsing se basa en tags fijos:

```python
# bibliotecario_server/app.py:85-101
summary_start_tag = "Resumen:\n"
entities_start_tag = "\nEntidades Clave:"

if summary_start_tag in generated_text:
    after_summary_tag = generated_text.split(summary_start_tag, 1)[1]
    if entities_start_tag in after_summary_tag:
        summary_text = after_summary_tag.split(entities_start_tag, 1)[0].strip()
        entities_raw = after_summary_tag.split(entities_start_tag, 1)[1].strip()
        entities = [e.strip() for e in entities_raw.split(",")]
```

## Arquitectura del Servicio

```mermaid
graph TB
    subgraph "Bibliotecario Server (Port 8001)"
        A[FastAPI + uvicorn]
        B[AutoModelForCausalLM<br/>TinyLlama-1.1B]
        C[AutoTokenizer]
        D[text_generator pipeline]
    end

    A -->|POST /summarize_and_identify/| B
    B --> C
    B --> D
    D -->|generate| E[CUDA]
    A -->|GET /health| F[health]
```

## Uso en MCP Bridge

### En `main.py` (SSE transport)

```python
# mcp-bridge/main.py:122-137
async def call_bibliotecario_server(history, query, timeout=30):
    async with httpx.AsyncClient(timeout=timeout) as client:
        response = await client.post(
            f"{BIBLIOTECARIO_SERVER_HOST}/summarize_and_identify/",
            json={"history": history, "query": query}
        )
        response.raise_for_status()
        return response.json()
```

### En `stdio_server.py` (stdio transport)

Usa `sabio_client.py` directamente (sin llamar al servidor Bibliotecario):

```python
# stdio_server.py:88-120
def get_compressed_memory(history):
    sabio = SabioClient(...)
    prompt = "Resume esta conversación técnica..."
    summary = sabio.complete(prompt)
```

## Problemas Identificados

| # | Problema | Impacto |
|---|---------|---------|
| INCONSISTENTE-03 | Parsing frágil (tags fijos) | Si TinyLlama no genera exactamente "Resumen:\n", el parsing falla silenciosamente |
| INCONSISTENTE-02 | Endpoint abusado para query expansion | `generate_search_variations()` usa `/summarize_and_identify/` para generación arbitraria |
| DISEÑO-03 | TinyLlama no optimizado para español/código | Resumen de baja calidad en español |

## Configuración

| Variable | Default | Descripción |
|----------|---------|-------------|
| `BIBLIOTECARIO_SERVER_HOST` | `http://rag_bibliotecario:8001` | Endpoint para MCP Bridge |

## Docker

```dockerfile
# bibliotecario_server/Dockerfile
FROM python:3.9-slim-buster
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
EXPOSE 8001
CMD ["uvicorn", "app:app", "--host", "0.0.0.0", "--port", "8001"]
```

## Dependencias

```
torch
transformers
fastapi
uvicorn
accelerate
opentelemetry-*
```
