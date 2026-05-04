# Scripts de Instalación

## Overview

El proyecto incluye 4 scripts de instalación para configurar las dependencias de infraestructura:

| Script | Función | Longitud |
|--------|---------|----------|
| `install-dmr.sh` | Instala Docker Model Runner (DMR) y MCP Gateway | 129 líneas |
| `install-vllm.sh` | Instala vLLM con detección de hardware multi-distro | 312 líneas |
| `install-llama-cpp.sh` | Instala llama.cpp con detección de hardware | 189 líneas |
| `integrate-dmr.sh` | Integra vLLM con DMR en `/opt` | 119 líneas |

---

## install-dmr.sh

### Función

Instala Docker Model Runner (DMR) y el MCP Gateway para usar modelos locales vía Docker.

### Flujo

```mermaid
flowchart TD
    A[Detectar distro] --> B[Ubuntu/Debian?]
    B -->|Sí| C[apt-get install]
    B -->|No| D[Fedora/RHEL?]
    D -->|Sí| E[dnf install]
    D -->|No| F[Arch?]
    F -->|Sí| G[pacman -S]
    C --> H[Install Go 1.21+]
    E --> H
    G --> H
    H --> I[Clone docker/model-runner]
    I --> J[Build model-cli]
    J --> K[Install to ~/.docker/cli-plugins/docker-model]
    K --> L[Clone docker/mcp-gateway]
    L --> M[make docker-mcp]
    M --> N[Done]
```

### Detección de Distro

```bash
# install-dmr.sh:7-28
detect_and_install_deps() {
    if command -v apt-get &>/dev/null; then
        sudo apt-get update && sudo apt-get install -y ...
    elif command -v dnf &>/dev/null; then
        sudo dnf install -y ...
    elif command -v pacman &>/dev/null; then
        sudo pacman -S --noconfirm ...
    fi
}
```

### Dependencias

- Go 1.21+
- Docker
- Make
- Git

### Instalación

```bash
chmod +x install-dmr.sh
./install-dmr.sh
```

### Resultado

```bash
# DMR CLI
~/.docker/cli-plugins/docker-model

# MCP Gateway (Docker image)
docker mcp ...
```

---

## install-vllm.sh

### Función

Instala vLLM con detección avanzada de hardware, distribución y versión de Python.

### Detección de Hardware

```mermaid
flowchart TD
    A[nvidia-smi?] -->|Sí| B[Check driver version]
    B -->|>= 525| C[cu121]
    B -->|>= 470| D[cu118]
    A -->|No| E[nvcc?]
    E -->|Sí| F[AMD ROCm experimental]
    E -->|No| G[CPU fallback]
```

### Detección de Python

```bash
# install-vllm.sh:80-88
find_python_executable() {
    for ver in 3.11 3.10 3.9 3.8; do
        if command -v python$ver &>/dev/null; then
            PYTHON="python$ver"
            break
        fi
    done
}
```

### PyTorch Index Selection

```bash
# install-vllm.sh:140-160
detect_hardware_and_torch_index() {
    DRIVER_VERSION=$(nvidia-smi --query-gpu=driver_version --format=csv | tail -1)
    DRIVER_NUM=$(echo "$DRIVER_VERSION" | cut -d. -f1)

    if [ "$DRIVER_NUM" -ge 525 ]; then
        TORCH_INDEX="https://download.pytorch.org/whl/cu121"
    elif [ "$DRIVER_NUM" -ge 470 ]; then
        TORCH_INDEX="https://download.pytorch.org/whl/cu118"
    else
        TORCH_INDEX="https://download.pytorch.org/whl/cpu"
    fi
}
```

### Instalación

```bash
# install-vllm.sh:256-306
install_vllm() {
    python3 -m venv vllm-venv
    source vllm-venv/bin/activate
    pip install torch --index-url "$TORCH_INDEX"
    pip install vllm fastapi uvicorn httpx transformers accelerate
}
```

### Dependencias

- Python 3.8-3.11
- pip / uv (opcional)
- NVIDIA driver >= 470 (para GPU)
- NVIDIA Container Toolkit

### Resultado

```bash
vllm-venv/
├── bin/python
├── bin/pip
└── lib/python3.x/site-packages/
    ├── vllm/
    ├── torch/
    ├── transformers/
    ├── accelerate/
    └── fastapi/
```

---

## install-llama-cpp.sh

### Función

Instala llama.cpp desde source con optimización de hardware (CUDA o CPU).

### Detección de Hardware

```bash
# install-llama-cpp.sh:75-95
detect_hardware() {
    if command -v nvidia-smi &>/dev/null; then
        CUDA_ENABLED=true
        echo "CUDA detected"
    elif command -v nvcc &>/dev/null; then
        CUDA_ENABLED=true
        echo "nvcc detected"
    else
        CUDA_ENABLED=false
        echo "CPU only"
    fi
}
```

### Compilador

```bash
# install-llama-cpp.sh:50-70
find_best_compiler() {
    for compiler in gcc-14 gcc-13 gcc-12 gcc-11 clang; do
        if command -v "$compiler" &>/dev/null; then
            CC="$compiler"
            break
        fi
    done
}
```

### CMake Configuration

```bash
# install-llama-cpp.sh:155-175
cmake -B build \
    -DCMAKE_BUILD_TYPE=Release \
    -DLLAMA_CURL=ON \
    $([ "$CUDA_ENABLED" = true ] && echo "-DGGML_CUDA=ON") \
    $([ "$CUDA_ENABLED" = true ] && echo "-DCMAKE_CUDA_ARCHITECTURES=all-major")
```

### Resultado

```bash
~/bin/llama.cpp/bin/
├── llama-cli
├── llama-server
├── llama-quantize
├── llama-bench
└── ...

~/.local/bin/
├── llama-cli -> ~/bin/llama.cpp/bin/llama-cli
├── llama-server -> ~/bin/llama.cpp/bin/llama-server
└── ...
```

### Instalación

```bash
chmod +x install-llama-cpp.sh
./install-llama-cpp.sh
```

---

## integrate-dmr.sh

### Función

Integra vLLM con Docker Model Runner en `/opt` (requiere sudo).

### Flujo

```mermaid
flowchart TD
    A[sudo integrate-dmr.sh] --> B[Create /opt/vllm-local]
    B --> C[uv init + venv]
    C --> D[Install torch+cuda121+vllm+diffusers+accelerate+transformers]
    D --> E[Create /opt/vllm-env]
    E --> F[Symlink vllm + python3 binaries]
    F --> G[Write version file]
    G --> H[Create /opt/diffusers-env]
    H --> I[Symlink + version 0.26.0]
    I --> J[Create /opt/sglang-env]
    J --> K[Symlink]
```

### Resultado

```bash
/opt/
├── vllm-local/           # uv project root
│   ├── .venv/
│   ├── pyproject.toml
│   └── ...
├── vllm-env/
│   ├── vllm              → symlink to .venv/bin/vllm
│   ├── python3           → symlink to .venv/bin/python3
│   └── version           → version number
├── diffusers-env/
│   └── version           → 0.26.0
└── sglang-env/
    └── version           → sglang version
```

---

## verify-vllm-docker.sh

### Función

Verifica la instalación de vLLM en Docker: checks Docker, Docker Compose, NVIDIA Container Toolkit.

### Flujo

```mermaid
flowchart TD
    A[verify-vllm-docker.sh] --> B[Check Docker]
    B --> C[Check Docker Compose]
    C --> D[Check NVIDIA Container Toolkit]
    D --> E[Run nvidia-smi in container]
    E --> F[Create Dockerfile if missing]
    F --> G[Create verify.py if missing]
    G --> H[Build vllm-gpu:latest]
    H --> I[Test vLLM container]
    I --> J[Check docker-compose.yml for vLLM service]
    J --> K[Report results]
```

### Checks

| Check | Comando |
|-------|---------|
| Docker | `docker --version` |
| Docker Compose | `docker compose version` |
| NVIDIA Container Toolkit | `docker run --gpus all nvidia/cuda:12.1.0-runtime-ubuntu22.04 nvidia-smi` |

### Resultado

```bash
# Crea vllm/Dockerfile y vllm/verify.py si no existen
# Construye la imagen y la prueba
docker build -t vllm-gpu:latest ./vllm
docker run --rm --gpus all vllm-gpu:latest python3 /app/verify.py
```
