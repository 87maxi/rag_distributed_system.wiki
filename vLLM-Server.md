# vLLM Server

## Descripción

Servidor de inferencia vLLM para ejecutar LLMs de alta performance en la máquina remota (192.168.0.50). Se usa como "El Sabio" principal en la configuración completa (docker-compose-dmr.yml).

## Dockerfile

```dockerfile
# vllm/Dockerfile
FROM nvidia/cuda:12.1.0-runtime-ubuntu22.04

ENV DEBIAN_FRONTEND=noninteractive
RUN apt-get update && apt-get install -y \
    python3.10 python3.10-dev python3-pip \
    build-essential git curl wget \
    && rm -rf /var/lib/apt/lists/*

# Install Python packages
RUN pip install --no-cache-dir \
    torch --index-url https://download.pytorch.org/whl/cu121 \
    vllm \
    diffusers \
    accelerate \
    transformers \
    fastapi \
    uvicorn \
    httpx

EXPOSE 8000

HEALTHCHECK --interval=30s --timeout=10s --start-period=5s --retries=3 \
    CMD curl -f http://localhost:8000/health || exit 1

CMD ["python3", "-m", "vllm.entrypoints.openai.api_server", \
     "--host", "0.0.0.0", \
     "--port", "8000", \
     "--trust-remote-code"]
```

## Configuración del Servidor

El servidor se inicia con flags por defecto que pueden ser sobrescritos:

```bash
python3 -m vllm.entrypoints.openai.api_server \
    --host 0.0.0.0 \
    --port 8000 \
    --trust-remote-code
```

## Modelo Recomendado

```bash
# vllm/sabio_configs/vllm.env
SABIO_BASE_URL=http://localhost:8080
SABIO_MODEL=Qwen/Qwen2.5-7B-Instruct
SABIO_API_KEY=none
SABIO_TIMEOUT=120
```

## Verificación

```python
# vllm/verify.py
import torch
import vllm
import transformers
import diffusers

print(f"vLLM version: {vllm.__version__}")
print(f"PyTorch version: {torch.__version__}")
print(f"CUDA available: {torch.cuda.is_available()}")
print(f"GPU count: {torch.cuda.device_count()}")
for i in range(torch.cuda.device_count()):
    print(f"GPU {i}: {torch.cuda.get_device_name(i)}")
print(f"Transformers version: {transformers.__version__}")
print(f"Diffusers version: {diffusers.__version__}")
```

## Instalación en Host (install-vllm.sh)

```bash
# install-vllm.sh:256-306
# Detects OS, Python version, and hardware
# Selects correct PyTorch index:
#   - NVIDIA cu121 (driver >= 525)
#   - NVIDIA cu118 (driver >= 470)
#   - AMD rocm5.7 (experimental)
#   - CPU fallback

install_vllm() {
    python3 -m venv vllm-venv
    source vllm-venv/bin/activate
    pip install torch --index-url https://download.pytorch.org/whl/cu121
    pip install vllm fastapi uvicorn httpx transformers accelerate
}
```

## Integración con Docker

En `docker-compose-dmr.yml`, vLLM se configura como el Sabio:

```yaml
# docker-compose-dmr.yml (servicio no definido explícitamente,
# se asume que corre en máquina remota 192.168.0.50)
# El MCP Bridge se conecta con:
# SABIO_BASE_URL=http://host.docker.internal:12434  (DMR)
# o
# SABIO_BASE_URL=http://192.168.0.50:8000           (vLLM remote)
```

## API Compatible con OpenAI

vLLM expone la misma API que OpenAI:

```bash
# List models
curl http://localhost:8000/v1/models

# Chat completions
curl http://localhost:8000/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "Qwen/Qwen2.5-7B-Instruct",
    "messages": [
      {"role": "user", "content": "Hello"}
    ]
  }'
```

## Health Check

```bash
# Verificar que vLLM está corriendo
curl -f http://localhost:8000/health
```

## Dependencias

```
vllm
torch (with CUDA 12.1)
diffusers
accelerate
transformers
fastapi
uvicorn
httpx
```

## Docker (verify)

```bash
# verify-vllm-docker.sh:215-235
# Builds vllm-gpu:latest and tests it
docker build -t vllm-gpu:latest ./vllm
docker run --gpus all -p 8000:8000 vllm-gpu:latest python3 /app/verify.py
```
