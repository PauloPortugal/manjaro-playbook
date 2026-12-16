# AI Role

Installs a local LLM runtime (Ollama) and tooling for working with open-weight models.

## Layout

Each tool has its own task file, imported by `tasks/main.yml`; handlers follow the same pattern
(`handlers/main.yml` imports `handlers/<tool>.yml`). To add a tool (e.g. aider), create
`tasks/<tool>.yml`, give it its own `ai_<tool>_*` variables and tag, and import it from `tasks/main.yml`.

| File | Purpose |
|------|---------|
| `tasks/ollama.yml` | Install, configure and start Ollama; pull models |
| `tasks/huggingface.yml` | Install the Hugging Face CLI |
| `tasks/tools.yml` | General AI tooling (official repos and AUR) |
| `tasks/openclaw.yml` | Install OpenClaw with its official installer |
| `handlers/ollama.yml` | Restart Ollama |

## What it installs

- **ollama** + **ollama-vulkan** - Local LLM server with the Vulkan GPU backend
- **vulkan-radeon** - Mesa Vulkan driver for AMD GPUs
- **python-huggingface-hub** - `hf` CLI for downloading models and datasets from Hugging Face
- **opencode** - Open source coding agent
- **uv** - Python package and environment manager for AI tooling
- **openclaw** (official installer) - Open source AI assistant
- **hermes-agent** (AUR) - Self-improving AI agent built by Nous Research
- Optional extra AUR tools via `ai_tools_aur` (e.g. `open-webui`)

## What it configures

1. Adds the `ollama` user to the `render` group so it can use the GPU
2. Grants `/usr/bin/ollama` the `cap_perfmon` capability so Vulkan reports real GPU memory
3. Optionally writes a systemd drop-in with extra environment (`ai_ollama_environment`)
4. Enables and starts `ollama.service` (listens on `127.0.0.1:11434`)
5. Optionally pulls models listed in `ai_ollama_models`

## Variables

| Variable | Default | Purpose |
|----------|---------|---------|
| `ai_ollama_packages` | `[ollama, ollama-vulkan, vulkan-radeon]` | Runtime packages. Use `ollama-rocm` or `ollama-cuda` for other GPUs |
| `ai_ollama_perfmon_capability` | `true` | Grant `cap_perfmon` to the ollama binary |
| `ai_ollama_environment` | `{}` | Extra `Environment=` entries for `ollama.service` |
| `ai_ollama_models` | `[]` | Models to pull, e.g. `[qwen3:14b, gemma3:12b]` |
| `ai_huggingface_packages` | `[python-huggingface-hub]` | Hugging Face CLI packages |
| `ai_tools` | `[opencode, uv]` | General tools from official repos |
| `ai_tools_aur` | `[hermes-agent]` | General tools from the AUR |

Example, pulling models on a single run:

```bash
ansible-playbook playbook.yml -l localhost \
  --extra-vars='{"user_name":"USERNAME","user_git_name":"GIT_USERNAME","user_email":"EMAIL","ai_ollama_models":["qwen3:14b"]}' \
  --ask-become-pass --tags ai
```

## Tags

- `ai` - All AI tasks
- `ollama` - Ollama configuration only
- `ollama-models` - Pull models only
- `huggingface` - Hugging Face CLI only
- `ai-tools` - General AI tools only
- `ai-aur` - AUR tools only
- `openclaw` - OpenClaw only

## Notes

- Models are stored in `/var/lib/ollama` and take several GB each.
- Keep Ollama on `127.0.0.1`. If you set `OLLAMA_HOST=0.0.0.0`, add a matching UFW rule
  restricted to your LAN.
- If you run Open WebUI in Docker, publish it on localhost only (`-p 127.0.0.1:3000:8080`):
  Docker-published ports bypass UFW.
- A pacman upgrade of `ollama` drops the `cap_perfmon` capability. Re-run `--tags ollama` to restore it.
- OpenClaw is installed at its latest version, and skipped if already present. Upgrade it with
  `openclaw update`, and run `openclaw onboard` once to set it up.
- With nvm, OpenClaw is installed under Node.js 24 and is only on the `PATH` while that version is
  active. An existing nvm default is left alone; switch it with `nvm alias default 24`.

## Usage

```bash
ollama run qwen3:14b        # chat with a model
ollama ps                   # loaded models and whether they run on GPU or CPU
hf download <repo-id>       # download a model from Hugging Face
```
