# Informe de Análisis

> **Fecha:** 2026-05-03
> **Proyecto:** rag_distributed_system
> **Arquitectura:** "El Bibliotecario y El Sabio" - RAG para Asistencia de Codificación
> **Total de problemas:** 18 (5 críticos, 6 altos, 5 medios, 2 bajos)

---

## Resumen Ejecutivo

Se identificaron **18 problemas** en el sistema distribuido, categorizados en:

| Categoría | Cantidad | Críticos |
|-----------|----------|----------|
| GPU/Infraestructura | 2 | 1 |
| Código/Concurrency | 2 | 1 |
| Duplicación | 1 | 0 |
| Bugs | 3 | 2 |
| Inconsistencias | 5 | 1 |
| Diseño/Arquitectura | 4 | 0 |
| Observabilidad | 1 | 0 |

---

## Críticos (Prioridad Alta)

### CRÍTICO-01: Conflictos de Asignación de GPU

**Ubicación:** `docker-compose.yml:14-18`, `docker-compose-dmr.yml:51-56`, `docker-compose.local-models.yml:9-13`

**Problema:** Los archivos docker-compose asignan GPUs inconsistentemente:
- `docker-compose.yml` usa `device_ids: ["1"]` para Qdrant, Ollama y Tabby
- `docker-compose-dmr.yml` usa `device_ids: ["0"]` para embedding_server, bibliotecario y critic

**Contexto:** La GTX 1650 del usuario tiene **4GB VRAM y un solo chip GPU (GPU 0)**. No existe GPU 1 física.

**Impacto:**
- OOM (Out of Memory) en containers
- Containers reiniciándose constantemente
- Sistema funcionalmente roto en hardware real

---

### CRÍTICO-02: Código Síncrono Dentro de Contexto Async

**Ubicación:** `mcp-bridge/main.py:238`

**Problema:** `get_compressed_memory()` es síncrona pero llama a `call_bibliotecario_server()` que usa `httpx.AsyncClient`:

```python
# main.py:238-264
def get_compressed_memory(history: List[types.ChatMessage]) -> str:
    # ...
    bibliotecario_response = call_bibliotecario_server(full_history_text, last_query)
    # ^^^ async function called WITHOUT await
```

**Funciones afectadas:**
- `get_compressed_memory()` (sync, llama a async sin await)
- `get_query_vector()` (llamada sync desde context async)

**Impacto:**
- Bloquea el event loop de uvicorn
- Degradación severa de performance
- Timeout en llamadas del LLM
- Sistema se siente "colgado"

---

### CRÍTICO-03: Duplicación Masiva de Código

**Ubicación:** `mcp-bridge/stdio_server.py` (~478 líneas) vs `mcp-bridge/main.py` (~653 líneas)

**Problema:** Dos implementaciones paralelas con lógica casi idéntica:

| Función | main.py | stdio_server.py | Diferencia |
|---------|---------|-----------------|------------|
| `get_compressed_memory` | Línea 238 | Línea 88 | Prompts diferentes |
| `generate_search_variations` | Línea 161 | Línea 128 | main usa bibliotecario, stdio usa sabio directo |
| `get_query_vector` | Línea 267 | Línea 154 | stdio tiene fallback a sabio.embeddings |
| `rerank_search_results` | Línea 194 (via critic) | Línea 203 | stdio usa sabio directo |
| `get_project_structure` | Línea 321 | Línea 249 | Variaciones menores |

**Impacto:**
- Mantener dos copias es propenso a errores
- Los prompts divergen entre implementaciones
- Cualquier fix debe aplicarse en DOS lugares

---

### CRÍTICO-04: Bug en IGNORED_PATHS del Indexer

**Ubicación:** `indexer/indexer.py:129-133`

**Problema:** El string `"/.","  /data/"` tiene:
1. Espacio extra antes de `/data/`
2. `"/."` no coincide con ningún path real de sistema de archivos
3. Los paths relativos dentro del container no tendrán prefijo `/`

```python
# indexer/indexer.py:129-133
IGNORED_PATHS = {
    "node_modules", "/.","  /data/", "/venv/", "/dist/", "/build/",
    ...
}
```

**Impacto:**
- Archivos de `node_modules` pueden ser indexados
- Directorios `.git/` pueden no ser ignorados correctamente
- Ruido en los embeddings

---

### CRÍTICO-05: Inconsistencia de Nombre de Colección Qdrant

**Ubicación:** `mcp-bridge/main.py:37`, `mcp-bridge/stdio_server.py:44`

**Problema:** Diferentes componentes usan diferentes nombres de colección:

| Componente | Valor | Archivo |
|------------|-------|---------|
| MCP Bridge (SSE) | `code_chunks` (default) | `main.py:37` |
| MCP Bridge (stdio) | `code_base` (hardcoded) | `stdio_server.py:44` |
| Indexer | `code_chunks` (default) | `indexer/indexer.py:27` |

**Impacto:**
- Si se usa stdio_server con el indexer, las búsquedas retornan **0 resultados**
- El indexer crea `code_chunks` pero stdio busca en `code_base`

---

### CRÍTICO-06: Escape Incorrecto de Newlines

**Ubicación:** `mcp-bridge/main.py:354`

**Problema:** `result = "\\n".join(tree)` produce el string literal `\n` (backslash + n) en vez de salto de línea real.

**Comparación:**
```python
# main.py:354 — INCORRECTO
result = "\\n".join(tree)

# stdio_server.py:272 — CORRECTO
return "\n".join(structure)
```

**Impacto:**
- El árbol del proyecto se envía al LLM como una línea larga con `\n` literal
- El LLM no puede parsear correctamente la estructura del proyecto

---

## Inconsistencias (Prioridad Media)

### INCONSISTENTE-01: Healthchecks Incorrectos

| Servicio | Problema | Ubicación |
|----------|---------|-----------|
| Ollama | `localhost:11434` puede no resolver | `docker-compose.yml:60` |
| Critic Server | Healthcheck usa `localhost:8002` pero expuesto en `8003` | `docker-compose-dmr.yml:88-103` |
| Tabby | Sin healthcheck | `docker-compose.yml:70-71` |

### INCONSISTENTE-02: Bibliotecario Usado Para Generación de Texto

**Ubicación:** `mcp-bridge/main.py:161-191`

**Problema:** `generate_search_variations()` llama al endpoint `/summarize_and_identify/` del Bibliotecario para generar variaciones de búsqueda. El endpoint está diseñado para resumir conversaciones, no para generar texto arbitrario.

**Impacto:**
- Bibliotecario (TinyLlama) no optimizado para esta tarea
- Latencia innecesaria

### INCONSISTENTE-03: Parsing Frágil de Respuestas del Bibliotecario

**Ubicación:** `bibliotecario_server/app.py:85-101`

**Problema:** El parsing se basa en tags fijos (`"Resumen:\n"`, `"\nEntidades Clave:"`). Si TinyLlama no genera exactamente esos tags, el parsing falla silenciosamente.

### INCONSISTENTE-04: Parsing Frágil de Respuestas del Crítico

**Ubicación:** `critic_server/app.py:97-115`

**Problema:** Parsing de índices depende de que el modelo responda exactamente. Si agrega espacio, cambia orden o responde en inglés, el split no funciona.

### INCONSISTENTE-05: Project Structure Inyectada en Cada Request

**Ubicación:** `mcp-bridge/main.py:583`

**Problema:** `get_project_structure()` escanea TODO el árbol de directorios en CADA request. Para proyectos grandes (1000+ archivos), genera strings de MBs.

### INCONSISTENTE-06: Sin Circuit Breaker ni Retry

**Ubicación:** `mcp-bridge/main.py:85-232`

**Problema:** Todas las llamadas a servicios internos son directas sin retry ni circuit breaker. Si un servicio cae (común con GPU OOM), todo el pipeline falla.

### INCONSISTENTE-07: Modelamiento de Errores Inconsistente

| Servicio | Comportamiento |
|----------|----------------|
| `embedding_server` | Lanza HTTP 500 si model es None |
| `bibliotecario_server` | Lanza HTTP 500 si text_generator es None |
| `critic_server` | Fallback silencioso a documentos originales |
| `main.py` | Log + retorna valores por defecto |

---

## Problemas de Diseño (Prioridad Media-Baja)

### DISEÑO-01: Memory Leak Potencial en Indexer

**Ubicación:** `indexer/indexer.py:66`

```python
file_hashes = {}  # Crec indefinidamente sin límite
```

### DISEÑO-02: Sin Rate Limiting

No hay rate limiting en ningún servicio. GPU puede ser saturada.

### DISEÑO-03: TinyLlama No Optimizado para Español/Código

Modelo entrenado principalmente con datos en inglés, pero los prompts están en español.

### DISEÑO-04: Embedding Server Sin Batch Optimization

No hay batching optimizado ni padding para secuencias de diferente longitud.

### VECTOR SIZE MISMATCH (Nuevo)

**Ubicación:** `indexer/indexer.py:47` vs `embedding_server/app.py:13`

El Indexer configura Qdrant con `size=768` pero el Embedding Server genera vectores de `384` dimensión (all-MiniLM-L6-v2). Esto es un **error de compatibilidad crítico** que causará fallos en la búsqueda.

---

## Matriz de Riesgo

| Problema | Probabilidad | Impacto | Riesgo Total |
|----------|--------------|---------|--------------|
| GPU OOM (CRÍTICO-01) | Alta | Crítico | **CRÍTICO** |
| Sync en Async (CRÍTICO-02) | Alta | Alto | **CRÍTICO** |
| Duplicación (CRÍTICO-03) | Siempre | Medio | **ALTO** |
| Ignored Paths (CRÍTICO-04) | Alta | Medio | **ALTO** |
| Colección Qdrant (CRÍTICO-05) | Siempre | Alto | **CRÍTICO** |
| Newline Escape (CRÍTICO-06) | Siempre | Medio | **MEDIO** |
| Healthchecks (INCONSISTENTE-01) | Alta | Bajo | **BAJO** |
| Bibliotecario abuse (INCONSISTENTE-02) | Siempre | Medio | **MEDIO** |
| Parsing frágil Bibliotecario (INCONSISTENTE-03) | Alta | Alto | **ALTO** |
| Parsing frágil Critic (INCONSISTENTE-04) | Alta | Alto | **ALTO** |
| Structure injection (INCONSISTENTE-05) | Siempre | Medio | **MEDIO** |
| Sin Circuit Breaker (INCONSISTENTE-06) | Alta | Alto | **ALTO** |
| Error handling (INCONSISTENTE-07) | Siempre | Bajo | **BAJO** |
| Memory leak (DISEÑO-01) | Media | Medio | **MEDIO** |
| Sin Rate Limiting (DISEÑO-02) | Media | Medio | **MEDIO** |
| TinyLlama idioma (DISEÑO-03) | Siempre | Medio | **MEDIO** |
| Embedding batch (DISEÑO-04) | Media | Bajo | **BAJO** |
| Vector size mismatch | Siempre | Crítico | **CRÍTICO** |

---

## Referencias

- [Plan de Mejoras y Refactorización](Plan-de-Refactorización)
- [Arquitectura del Sistema](Arquitectura-del-Sistema)
