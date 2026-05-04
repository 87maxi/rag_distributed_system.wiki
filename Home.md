# rag_distributed_system - Wiki

Sistema RAG (Retrieval-Augmented Generation) distribuido para asistencia de codificación con arquitectura dual "El Bibliotecario y El Sabio".

## Índice

- [[Arquitectura del Sistema]] — Diagramas de arquitectura, componentes y flujos de datos
- [[Embedding Server]] — Servicio de embeddings con Sentence Transformers
- [[Bibliotecario Server]] — Servicio de resumen de historial e identificación de entidades
- [[Critic Server]] — Servicio de reranking de resultados de búsqueda
- [[Indexer]] — Motor de indexación con watchdog de archivos y LangChain splitters
- [[MCP Bridge]] — Orquestador principal con SSE y stdio transport
- [[Sabio Client]] — Abstracción LLM multi-proveedor (Ollama, DMR, vLLM, OpenAI)
- [[vLLM Server]] — Servidor de inferencia vLLM para LLM remoto
- [[Configuraciones Docker]] — docker-compose.yml, dmr.yml, local-models.yml
- [[Scripts de Instalación]] — install-dmr.sh, install-vllm.sh, install-llama-cpp.sh
- [[Informe de Análisis]] — Bugs, problemas críticos y matriz de riesgo
- [[Plan de Refactorización]] — Fases de mejora y código propuesto

---

## Visión General

### ¿Qué es rag_distributed_system?

Un sistema RAG distribuido diseñado para asistir en tareas de programación. Integra un pipeline completo de:

1. **Indexación** de código fuente en tiempo real (Watchdog + Qdrant)
2. **Búsqueda semántica** con query expansion (Embeddings + reranking)
3. **Compresión de contexto** con resumen de historial (TinyLlama)
4. **Generación de respuestas** con LLM intercambiable (Ollama/DMR/vLLM/OpenAI)

### Topología de Hardware

| Máquina | GPU | Servicios |
|---------|-----|-----------|
| Local | GTX 1650 (4GB) | Ollama, Qdrant, Phoenix, Embedding Server, Bibliotecario, Critic, Indexer, MCP Bridge |
| Remota (192.168.0.50) | GPU dedicada | vLLM (El Sabio principal) |

### Flujo Principal de RAG

```
Usuario → MCP Bridge → Bibliotecario (resumen) → Embedding Server (vector) → Qdrant (búsqueda)
                                                    ↓
                    Sabio (respuesta) ← Critic (reranking) ← Qdrant (resultados)
```
