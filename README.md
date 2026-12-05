# Computer Engineer's Zombie Apocalypse Kit

A self-contained, Docker-free local AI configuration bundle designed to run offline on constrained GPU hardware. It packages configurations, Modelfiles, systemd overrides, and launcher scripts for Ollama, OpenCode, Hermes Agent, and Open WebUI on CachyOS Linux.

## Target Environment

* **OS:** CachyOS Linux (KDE Plasma / Hyprland)
* **Shell:** Fish
* **Hardware Baseline:** 4GB VRAM GPU (NVIDIA Quadro P2000) + 32GB System RAM
* **Runtime:** Native Linux services and AppImages (no Docker)

## Repository Structure

```text
.
├── ollama/
│   ├── override.conf          # Systemd drop-in for flash attention and quantized KV cache
│   └── modelfiles/            # Custom 32K–65K context Modelfiles tuned for 4GB VRAM
├── opencode/
│   └── opencode.json          # Primary coding agent config with LSP integration
├── hermes/
│   └── ...                    # Persistent general-ops agent configs and themes
└── open-webui/
    ├── launch-openwebui.sh    # Hardware-accelerated AppImage launcher
    └── .env.example           # Local Ollama RAG and DuckDuckGo web search template
```

## Components

### 1. Ollama (`ollama/`)
* **Systemd Tuning:** Enables `OLLAMA_FLASH_ATTENTION=1` and `OLLAMA_KV_CACHE_TYPE=q8_0` to maximize context length within 4GB of VRAM.
* **Custom Modelfiles:** Pre-configured 32K and 65K context window definitions for local models (`gemma4-e2b-32k`, `gemma4-26b-qat-65k`, `qwen3-coder-30b-65k`, `qwen3.5:4b`).

### 2. OpenCode (`opencode/`)
* Primary terminal coding assistant configured for live LSP feedback and multi-file refactoring against local Ollama endpoints.

### 3. Hermes Agent (`hermes/`)
* Auxiliary agent configuration for persistent background tasks and general system operations, paired with lightweight local models.

### 4. Open WebUI (`open-webui/`)
* **Launcher Script:** Runs the desktop AppImage with X11/ANGLE GPU acceleration flags (`--ozone-platform=x11 --use-gl=angle --use-angle=gl --ignore-gpu-blocklist`).
* **RAG & Search:** Configured to use Ollama as the embedding engine (`nomic-embed-text:latest`) with DuckDuckGo web search enabled and offline fallback.

## Restoration & Setup (Fish Shell)

### 1. Apply Ollama Systemd Overrides
```fish
sudo mkdir -p /etc/systemd/system/ollama.service.d
sudo cp ollama/override.conf /etc/systemd/system/ollama.service.d/override.conf
sudo systemctl daemon-reload
sudo systemctl restart ollama
```

### 2. Rebuild Custom Modelfiles
```fish
for file in ollama/modelfiles/*.Modelfile
    set name (basename $file .Modelfile)
    ollama create $name -f $file
end
```

### 3. Restore Agent Configs
```fish
mkdir -p ~/.config/opencode ~/.config/hermes
cp opencode/opencode.json ~/.config/opencode/
cp hermes/* ~/.config/hermes/
```

### 4. Configure Open WebUI
1. Copy `open-webui/.env.example` to `.env` and adjust paths or optional API keys as needed.
2. Ensure `nomic-embed-text:latest` is pulled in Ollama (`ollama pull nomic-embed-text:latest`).
3. Launch the desktop client:
   ```fish
   ./open-webui/launch-openwebui.sh
   ```

## Security Notice

This repository intentionally excludes live API keys, `.env` files, OAuth state (`auth.json`), model caches, AppImage binaries, and SQLite databases (`webui.db`). Set any optional cloud provider keys (such as `OPENROUTER_API_KEY` or `GOOGLE_API_KEY`) via local environment variables.
