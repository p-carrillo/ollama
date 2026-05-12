# Ollama with GPU and Web UI

This directory includes a `compose.yml` to run:

- `ollama`, with persistent model storage mounted from the host.
- `open-webui`, a web interface to manage and chat with Ollama from your browser.

## Requirements

- Docker and Docker Compose v2.
- NVIDIA GPU drivers installed on the host.
- GPU support enabled in Docker (via `nvidia-container-toolkit`).

## Enable NVIDIA GPU Support in Docker

Follow the official documentation:

- NVIDIA Container Toolkit docs: https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/
- Install guide (Linux): https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/install-guide.html
- Docker with NVIDIA GPUs (`--gpus`): https://docs.docker.com/config/containers/resource_constraints/#gpu

## Start the Stack

```bash
docker compose up -d
```

## Access

- Ollama API: `http://localhost:11434`
- Open WebUI: `http://localhost:3011`

## Notes

- The Ollama container will use NVIDIA GPU acceleration when Docker detects the NVIDIA runtime correctly.
- If your models folder already contains an existing Ollama installation, it will be reused automatically.
