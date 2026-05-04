# Sabio Client

## Descripción

Capa de abstracción para el LLM principal ("El Sabio") que permite conectar con cualquier proveedor compatible con la API de OpenAI. Es intercambiable y soporta múltiples backends sin cambiar el código del MCP Bridge.

## Soporte de Proveedores

| Proveedor | Base URL | Modelo | Uso |
|-----------|----------|--------|-----|
| **Ollama** | `http://localhost:11434` | `qwen2.5:0.5b` | Local, ligero |
| **DMR** (Docker Model Runner) | `http://localhost:12434` | `ai/qwen2.5` | Local Docker |
| **vLLM** | `http://localhost:8080` | `Qwen/Qwen2.5-7B-Instruct` | Remoto, alta performance |
| **OpenAI** | `https://api.openai.com` | `gpt-4o-mini` | Cloud |

## Configuraciones Disponibles

Cada proveedor tiene su archivo de configuración en `mcp-bridge/sabio_configs/`:

### Ollama (`ollama.env`)
```bash
SABIO_BASE_URL=http://localhost:11434
SABIO_MODEL=qwen2.5:0.5b
SABIO_API_KEY=none
SABIO_TIMEOUT=30
```

### vLLM (`vllm.env`)
```bash
SABIO_BASE_URL=http://localhost:8080
SABIO_MODEL=Qwen/Qwen2.5-7B-Instruct
SABIO_API_KEY=none
SABIO_TIMEOUT=120
```

### DMR (`dmr.env`)
```bash
SABIO_BASE_URL=http://localhost:12434
SABIO_MODEL=ai/qwen2.5
SABIO_API_KEY=none
SABIO_TIMEOUT=60
# For Docker: SABIO_BASE_URL=http://host.docker.internal:12434
```

### OpenAI (`openai.env`)
```bash
SABIO_BASE_URL=https://api.openai.com
SABIO_MODEL=gpt-4o-mini
SABIO_API_KEY=sk-REPLACE_WITH_YOUR_KEY
SABIO_TIMEOUT=60
```

## Clase SabioClient

```python
# mcp-bridge/sabio_client.py:28-178
class SabioClient:
    """
    Cliente para "El Sabio" — abstracción LLM multi-proveedor.
    Compatible con cualquier API estilo OpenAI (/v1/chat/completions).
    """
    def __init__(self, base_url, model, api_key=None, timeout=30):
        self.base_url = base_url.rstrip("/")
        self.model = model
        self.timeout = timeout
        self.headers = {"Content-Type": "application/json"}
        if api_key and api_key != "none":
            self.headers["Authorization"] = f"Bearer {api_key}"

    async def chat(self, messages, timeout=None, **kwargs):
        """
        Envía mensajes al LLM y retorna el contenido del asistente.
        """
        timeout = timeout or self.timeout
        payload = {
            "model": self.model,
            "messages": messages,
            **kwargs
        }
        async with httpx.AsyncClient(timeout=timeout) as client:
            response = await client.post(
                f"{self.base_url}/v1/chat/completions",
                json=payload,
                headers=self.headers
            )
            response.raise_for_status()
            data = response.json()
            return data["choices"][0]["message"]["content"]

    def complete(self, prompt, system=None, timeout=None, **kwargs):
        """
        Wrapper sincrónico: crea messages list con optional system prompt.
        """
        messages = []
        if system:
            messages.append({"role": "system", "content": system})
        messages.append({"role": "user", "content": prompt})
        # Synchronous blocking call (runs in thread)
        return asyncio.get_event_loop().run_until_complete(
            self.chat(messages, timeout=timeout, **kwargs)
        )

    async def health_check(self):
        """Verifica disponibilidad del LLM."""
        async with httpx.AsyncClient(timeout=self.timeout) as client:
            response = await client.get(
                f"{self.base_url}/v1/models",
                headers=self.headers
            )
            response.raise_for_status()
            return response.status_code == 200
```

## Uso en MCP Bridge

```python
# mcp-bridge/main.py:628-635
sabio = SabioClient(
    base_url=SABIO_BASE_URL,
    model=SABIO_MODEL,
    api_key=os.getenv("SABIO_API_KEY", "none"),
    timeout=int(os.getenv("SABIO_TIMEOUT", "30"))
)

# En handle_chat_completion:
response = await sabio.chat(messages, timeout=SABIO_TIMEOUT)
```

## Uso en stdio_server.py (alternativo)

El stdio_server.py tiene su propia instancia y usa métodos diferentes:

```python
# stdio_server.py:65-70
sabio_client = SabioClient(
    base_url=os.getenv("SABIO_BASE_URL", "http://localhost:11434"),
    model=os.getenv("SABIO_MODEL", "qwen2.5:0.5b"),
    api_key=os.getenv("SABIO_API_KEY", "none"),
    timeout=int(os.getenv("SABIO_TIMEOUT", "30"))
)

# Usa complete() sincrónico para reranking
response_text = sabio.complete(prompt, timeout=5)
```

## Diagrama de Flujos

```mermaid
graph TB
    subgraph "MCP Bridge"
        A[handle_chat_completion]
        B[get_compressed_memory]
        C[generate_search_variations]
    end

    subgraph "SabioClient"
        D[chat async]
        E[complete sync wrapper]
    end

    subgraph "Backend LLM"
        F1[Ollama:11434]
        F2[DMR:12434]
        F3[vLLM:8080]
        F4[OpenAI:api]
    end

    A -->|async chat| D --> F1
    A -->|async chat| D --> F2
    A -->|async chat| D --> F3
    A -->|async chat| D --> F4
    B -->|sync complete| E --> F1
    C -->|sync complete| E --> F2
```

## OpenTelemetry Integration

```python
# sabio_client.py:73-99
with tracer.start_as_current_span("sabio.chat") as span:
    span.set_attribute("model", self.model)
    span.set_attribute("num_messages", len(messages))
    span.set_attribute("timeout", timeout)
    # ... HTTP call ...
    span.set_attribute("response_length", len(response_text))
```

## Dependencias

```
httpx==0.27.0
opentelemetry-api==1.25.0
opentelemetry-sdk==1.25.0
opentelemetry-exporter-otlp==1.25.0
```
