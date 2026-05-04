# Plan de Refactorización

> **Basado en:** Informe de Análisis (`Informe-de-Análisis`)
> **Objetivo:** Corregir críticos, eliminar duplicación, mejorar resiliencia y performance

---

## Fase 1: Correcciones Críticas (Blockers)

### 1.1 Corrección de Asignación de GPU

**Objetivo:** Unificar asignación de GPU para evitar OOM en GTX 1650 (4GB).

**Solución Propuesta:**
1. **Embedding Server** usa la GPU (~150MB, más ligero)
2. **Bibliotecario + Critic** comparten GPU pero NO simultáneamente
3. **Qdrant** puede usar CPU para indexación si la GPU se satura

**Cambios propuestos:**
```yaml
# docker-compose.gpu-single.yml (nuevo)
services:
  rag_embedding_server:
    deploy:
      resources:
        reservations:
          devices:
            - driver: nvidia
              device_ids: ["0"]
              capabilities: [gpu]

  rag_bibliotecario:
    deploy:
      resources:
        reservations:
          devices:
            - driver: nvidia
              device_ids: ["0"]
              capabilities: [gpu]

  # Qdrant sin GPU dedicada (usa CPU)
  rag_qdrant:
    environment:
      - QDRANT__GPU__INDEXING=false
```

---

### 1.2 Corrección de Código Sincrónico en Contexto Async

**Ubicación:** `mcp-bridge/main.py:238`

```python
# ANTES (main.py:238):
def get_compressed_memory(history: List[types.ChatMessage]) -> str:
    bibliotecario_response = call_bibliotecario_server(full_history_text, last_query)

# DESPUÉS:
async def get_compressed_memory(history: List[types.ChatMessage]) -> str:
    bibliotecario_response = await call_bibliotecario_server(full_history_text, last_query)
```

---

### 1.3 Corrección de IGNORED_PATHS en Indexer

**Ubicación:** `indexer/indexer.py:129-153`

```python
# ANTES:
IGNORED_PATHS = {
    "node_modules", "/.","  /data/", "/venv/", ...
}

# DESPUÉS:
IGNORE_PATTERNS = [
    "node_modules", "__pycache__", ".git", ".github", ".vscode",
    ".next", ".cache", "venv", "dist", "build", "out", "gen",
    "broadcast", "forge-std", "openzeppelin-contracts",
]

def _is_path_ignored(path_str: str) -> bool:
    path_parts = Path(path_str).parts
    for part in path_parts:
        for pattern in IGNORE_PATTERNS:
            if pattern in part:
                return True
    for pattern in IGNORE_PATTERNS:
        if pattern in path_str:
            return True
    return False
```

---

### 1.4 Unificación de Nombre de Colección Qdrant

```python
# stdio_server.py:44 — CAMBIAR:
COLLECTION_NAME = "code_base"

# POR:
COLLECTION_NAME = os.getenv("QDRANT_COLLECTION_NAME", "code_chunks")
```

Y en todos los docker-compose files:
```yaml
environment:
  - QDRANT_COLLECTION_NAME=code_chunks
```

---

### 1.5 Corrección de Escape de Newlines

```python
# main.py:354 — CAMBIAR:
result = "\\n".join(tree)

# POR:
result = "\n".join(tree)
```

---

## Fase 2: Eliminación de Duplicación

### 2.1 Consolidación de Lógica MCP Bridge

**Objetivo:** Eliminar duplicación entre `main.py` y `stdio_server.py`.

**Estructura Propuesta:**
```
mcp-bridge/
├── main.py              # Servidor SSE (HTTP)
├── stdio_server.py      # Servidor stdio (CLI)
├── sabio_client.py      # Abstracción LLM
├── rag_pipeline/        # NUEVO: Lógica compartida
│   ├── __init__.py
│   ├── compressed_memory.py
│   ├── search_expansion.py
│   ├── query_vector.py
│   ├── reranking.py
│   └── project_structure.py
└── sabio_configs/
```

---

## Fase 3: Resiliencia

### 3.1 Circuit Breaker

Implementar patrón Circuit Breaker para todas las llamadas HTTP:
```python
# Propuesta: usar tenacity o implementación custom
from tenacity import retry, stop_after_attempt, wait_exponential

@retry(
    stop=stop_after_attempt(3),
    wait=wait_exponential(multiplier=1, min=1, max=10),
    retry=retry_if_exception_type((httpx.ConnectTimeout, httpx.ConnectError))
)
async def call_with_retry(func, *args, **kwargs):
    return await func(*args, **kwargs)
```

### 3.2 Validación de Input

```python
# Validar entradas antes de procesar
def validate_query(query: str) -> bool:
    if not query or len(query.strip()) == 0:
        raise ValueError("Query cannot be empty")
    if len(query) > 1000:
        raise ValueError("Query too long")
    return True
```

---

## Fase 4: Mejoras de Diseño

### 4.1 Servidor Unificado

Propuesta: Consolidar Bibliotecario + Critic en un solo servidor con routing:
```
POST /process
{
    "task": "summarize",    // o "rerank", "generate_variations"
    "input": {...}
}
```

### 4.2 Caché de Project Structure

```python
from functools import lru_cache
from pathlib import Path

@lru_cache(maxsize=4)
def get_cached_project_structure(root_path: str, ttl: int = 300) -> str:
    """Project structure con TTL de 5 minutos."""
    return get_project_structure(Path(root_path))
```

### 4.3 Hash Cache con LRU

```python
from collections import OrderedDict

class LRUCache(OrderedDict):
    def __init__(self, maxsize=10000):
        super().__init__()
        self.maxsize = maxsize

    def __setitem__(self, key, value):
        if len(self) >= self.maxsize:
            self.popitem(last=False)
        super().__setitem__(key, value)
```

### 4.4 Parsing Robusto

```python
# Bibliotecario: parsing con fallback
def parse_bibliotecario_response(text):
    # Intentar parsing estructurado
    if "Resumen:" in text:
        return structured_parse(text)
    # Fallback: usar todo como summary, entidades vacías
    return {"summary": text.strip(), "entities": []}
```

---

## Fase 5: Configuración y Documentación

### 5.1 Archivo .env Template

```bash
# .env.template
QDRANT_HOST=rag_qdrant
QDRANT_COLLECTION_NAME=code_chunks
EMBEDDING_SERVER_HOST=http://rag_embedding_server:8000
BIBLIOTECARIO_SERVER_HOST=http://rag_bibliotecario:8001
CRITIC_SERVER_HOST=http://rag_critic_server:8002
PROJECT_ROOT=/app/code
PHOENIX_ENDPOINT=http://rag_phoenix:4318/v1/traces

# Sabio
SABIO_BASE_URL=http://localhost:11434
SABIO_MODEL=qwen2.5:0.5b
SABIO_API_KEY=none
SABIO_TIMEOUT=30
```

### 5.2 Documentación de Troubleshooting

| Síntoma | Causa Probable | Solución |
|---------|----------------|----------|
| Containers reiniciándose | GPU OOM (device_ids conflict) | Usar `docker-compose.gpu-single.yml` |
| Búsquedas retornan 0 resultados | Collection name mismatch | Unificar a `code_chunks` |
| MCP Bridge lento/colgado | Sync calls en async context | Agregar `await` a llamadas async |
| Node_modules indexados | IGNORED_PATHS bug | Corregir patrón con `IGNORE_PATTERNS` |
| Tree del proyecto ilegible | Newline escape bug | `"\\n"` → `"\n"` |

---

## Resumen de Cambios por Archivo

| Archivo | Cambios | Fase |
|---------|---------|------|
| `docker-compose.yml` | GPU device_ids, healthchecks | 1 |
| `docker-compose-dmr.yml` | GPU device_ids, healthchecks | 1 |
| `docker-compose.local-models.yml` | GPU device_ids | 1 |
| `mcp-bridge/main.py` | async/await, newline escape, collection name | 1, 2 |
| `mcp-bridge/stdio_server.py` | Collection name | 1, 2 |
| `mcp-bridge/rag_pipeline/` | NUEVO: módulos compartidos | 2 |
| `indexer/indexer.py` | IGNORED_PATHS, LRU cache | 1, 4 |
| `bibliotecario_server/app.py` | Parsing robusto | 4 |
| `critic_server/app.py` | Parsing robusto | 4 |
