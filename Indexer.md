# Indexer

## Descripción

Motor de indexación en tiempo real que monitorea un directorio de código fuente y lo inserta en Qdrant cuando detecta cambios. Usa Watchdog para file system events, LangChain Text Splitters para chunking por lenguaje, y llama al Embedding Server para generar vectores.

## Arquitectura

```mermaid
graph TB
    subgraph "Indexer (Python Process)"
        A[Watchdog Observer]
        B[Queue Thread Worker]
        C[File Hash Cache]
        D[LangChain Splitters]
        E[Metadata Extractor]
    end

    A -->|events| B
    B -->|task| C
    C -->|hash changed| D
    D -->|chunks| E
    E -->|POST /embed| F[Embedding Server]
    E -->|upsert| G[Qdrant]

    H[/app/code] -->|mount| A
```

## Flujo de Procesamiento

```mermaid
flowchart TD
    A[File modified/created] --> B{Watchdog Event}
    B --> C[Queue: process_file_task]
    C --> D{Hash cache?}
    D -->|Same hash| E[Skip - no change]
    D -->|Different/New| F[Delete old points]
    F --> G[Read file content]
    G --> H[Split by language]
    H --> I[LangChain TextSplitter]
    I --> J{per chunk}
    J --> K[Extract metadata]
    K --> L[GET embeddings]
    L --> M[upsert to Qdrant]
    M --> N[Update hash cache]
```

## Configuración de Qdrant

```python
# indexer/indexer.py:45-53
COLLECTION_NAME = os.getenv("QDRANT_COLLECTION_NAME", "code_chunks")

# Vector config
vector_config = VectorParams(
    size=768,           # NOTE: Mismatch! Embedding server outputs 384-dim
    distance=Distance.COSINE,
    on_disk=False
)

# HNSW config
hnsw_config = HnswConfigDiff(on_disk=False)

# Optimizer config
optimizers_config = OptimizersConfigDiff(memmap_threshold=20000)
```

## Splitters por Lenguaje

```python
# indexer/indexer.py:55-63
LANGUAGE_SPLITTERS = {
    ".ts":      LangchainTextSplitter(chunk_size=1500, chunk_overlap=300),
    ".tsx":     LangchainTextSplitter(chunk_size=1500, chunk_overlap=300),
    ".py":      LangchainTextSplitter(chunk_size=1200, chunk_overlap=200),
    ".sol":     LangchainTextSplitter(chunk_size=1400, chunk_overlap=200),
    ".rs":      LangchainTextSplitter(chunk_size=1300, chunk_overlap=200),
    ".js":      LangchainTextSplitter(chunk_size=1200, chunk_overlap=200),
}
DEFAULT_SPLITTER = LangchainTextSplitter(chunk_size=1000, chunk_overlap=200)
```

## Extracción de Metadata

```python
# indexer/indexer.py:193-207
def _extract_metadata(content: str) -> Dict:
    metadata = {"imports": [], "functions": []}

    # Imports (varios lenguajes)
    metadata["imports"] = [
        line.strip() for line in content.split("\n")
        if any(keyword in line for keyword in ["import ", "from ", "use ", "#include"])
    ][:10]

    # Function definitions
    metadata["functions"] = [
        line.strip() for line in content.split("\n")
        if any(keyword in line for keyword in ["def ", "fn ", "func ", "function "])
    ][:10]

    return metadata
```

## Hash Cache

```python
# indexer/indexer.py:66-70, 79-84
file_hashes = {}  # MEMORY LEAK: dict crece indefinidamente

def get_file_hash(path: Path) -> Optional[str]:
    try:
        content = path.read_bytes()
        return hashlib.sha256(content).hexdigest()
    except (OSError, IOError):
        return None
```

## Paths Ignorados

```python
# indexer/indexer.py:129-133  (BUGGY)
IGNORED_PATHS = {
    "node_modules", "/.","  /data/", "/venv/", "/dist/", "/build/",
    "/out/", ".git", ".github", ".vscode", ".next", ".cache",
    "broadcast", "forge-std", "openzeppelin-contracts"
}
```

**Bugs identificados (CRÍTICO-04):**
- `"/.","  /data/"` — string literal con espacio extra y formato incorrecto
- `"/."` — nunca coincidirá con paths reales
- `"/.."` — busca dos puntos pero los paths usan `/../`
- Los paths relativos dentro del container no tendrán prefijo `/`

## Worker Thread

```python
# indexer/indexer.py:215-232
def worker():
    while True:
        try:
            file_path = queue.get(timeout=1)
            process_file_task(Path(file_path))
            queue.task_done()
        except Exception as e:
            log(f"Worker error: {e}")
```

## CodeHandler (Watchdog)

```python
# indexer/indexer.py:235-267
class CodeHandler(FileSystemEventHandler):
    def on_modified(self, event):
        if not event.is_directory and _should_process(event.src_path):
            log(f"File modified: {event.src_path}")
            queue.put(event.src_path)

    def on_created(self, event):
        if not event.is_directory and _should_process(event.src_path):
            log(f"File created: {event.src_path}")
            queue.put(event.src_path)
```

## Observabilidad

```python
# indexer/indexer.py:13-25
from opentelemetry import trace, metrics
from opentelemetry.sdk.trace import TracerProvider
from opentelemetry.exporter.otlp.proto.http.trace_exporter import OTLPSpanExporter

# Phoenix endpoint
PHOENIX_ENDPOINT = os.getenv("PHOENIX_ENDPOINT", "http://rag_phoenix:4318/v1/traces")

tracer = trace.get_tracer(__name__)

# Spans creados:
# - "get_embedding" (in process_file_task)
# - "process_file_task" (wrapper principal)
```

## Función Principal de Procesamiento

```python
# indexer/indexer.py:156-188
def process_file_task(file_path: Path) -> None:
    file_hash = get_file_hash(file_path)
    if file_hash == file_hashes.get(str(file_path)):
        return  # Skip: no changes

    content = file_path.read_text(errors="ignore")
    if not content or len(content) == 0:
        return

    # Split by language
    ext = file_path.suffix
    splitter = LANGUAGE_SPLITTERS.get(ext, DEFAULT_SPLITTER)
    text_splits = splitter.split_text(content)

    # Extract metadata
    metadata = _extract_metadata(content)

    # Get embeddings for chunks
    embeddings = get_embedding(text_splits)

    # Delete old points
    existing_points = qdrant.search(...)
    if existing_points:
        qdrant.delete(COLLECTION_NAME, points_selector=...)

    # Upsert new points
    qdrant.upsert(
        collection_name=COLLECTION_NAME,
        points=[
            PointStruct(
                id=uuid.uuid5(uuid.NAMESPACE_DNS, f"{file_path}:{i}"),
                vector=embedding,
                payload={"path": str(file_path), "content": text, "metadata": metadata}
            )
            for i, (text, embedding) in enumerate(zip(text_splits, embeddings))
        ]
    )

    file_hashes[str(file_path)] = file_hash
```

## Docker

```dockerfile
# indexer/Dockerfile
FROM python:3.10-slim
RUN apt-get update && apt-get install -y build-essential curl && rm -rf /var/lib/apt/lists/*
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY indexer.py .
CMD ["python", "indexer.py"]
```

No depende de GPU (corre en CPU, llama al Embedding Server remotamente).

## Variables de Entorno

| Variable | Default | Descripción |
|----------|---------|-------------|
| `QDRANT_HOST` | `rag_qdrant` | Host de Qdrant |
| `QDRANT_COLLECTION_NAME` | `code_chunks` | Nombre de colección |
| `INDEX_PATH` | `/app/code` | Directorio a monitorear |
| `EMBEDDING_SERVER_HOST` | `http://rag_embedding_server:8000` | Endpoint embedding |
| `PHOENIX_ENDPOINT` | `http://rag_phoenix:4318/v1/traces` | Endpoint OTLP |

## Dependencias

```
qdrant-client==1.12.1
requests==2.32.3
watchdog==4.0.1
langchain-text-splitters==0.3.5
opentelemetry-api==1.25.0
opentelemetry-sdk==1.25.0
opentelemetry-exporter-otlp==1.25.0
opentelemetry-exporter-otlp-proto-http==1.25.0
opentelemetry-instrumentation-requests==0.46b0
```

## Problemas Identificados

| # | Problema | Impacto |
|---|---------|---------|
| CRÍTICO-04 | IGNORED_PATHS bug | node_modules pueden ser indexados |
| DISEÑO-01 | Memory leak en file_hashes | Crece indefinidamente sin eviction |
| Vector size mismatch | Indexer usa 768, Embedding Server usa 384 | **Error de compatibilidad crítico** |
