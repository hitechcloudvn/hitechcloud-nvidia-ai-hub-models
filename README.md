<p align="center"><img src="docs/presentation/images/banner-en.png" alt="HiTechCloud NVIDIA AI Hub Models: 579 AI models described in one YAML format, served as plain files"></p>

# HiTechCloud NVIDIA AI Hub Models

**English** · [Tiếng Việt](README.vi.md)

A registry of 579 models in 17 categories. Each model has one YAML manifest with its publisher, size, context window, licence, formats, minimum GPU memory and download names. It feeds the **NVIDIA AI Hub** catalogue and MCP server, and any other tool that can read YAML. It holds descriptions only, no model weights.

**Showcase**: [features, flow, components](docs/presentation/SHOWCASE.md) · **Overview deck**: [PowerPoint](docs/presentation/hitechcloud-nvidia-ai-hub-models-en.pptx), [PDF](docs/presentation/hitechcloud-nvidia-ai-hub-models-en.pdf)

<p align="center"><img src="docs/presentation/images/features-en.png" alt="What each manifest tells you: Identity; Size; Licence; Where to get it; Capabilities; Two languages"></p>

## How it works

<p align="center"><img src="docs/presentation/images/flow-en.png" alt="Manifest → Index → Publish → Consume"></p>

## Categories

| Category | Models | Description |
|---|---|---|
| [Agent & Tools](agent/) | 22 | Tool-calling / function-calling model tuned for agents and automation. |
| [Speech Recognition](asr/) | 23 | Speech-to-text model for transcription and voice pipelines. |
| [Audio & Sound](audio/) | 24 | Audio model for music generation, sound synthesis, speech and audio understanding. |
| [Code LLM](code/) | 46 | Code-focused model for generation, completion, refactoring and debugging. |
| [Domain Expert](domain/) | 22 | Domain-specialized model (medical, finance, legal, science). |
| [Embedding](embedding/) | 58 | Text embedding model for semantic search, RAG and clustering. |
| [Graph ML](graph/) | 19 | Graph neural network and knowledge-graph model for structured data. |
| [General LLM](llm/) | 112 | General-purpose large language model for chat, summarization and reasoning. |
| [Multimodal](multimodal/) | 18 | Multimodal model handling text, image, audio or video together. |
| [Reasoning LLM](reasoning/) | 43 | Reasoning-tuned model with long chain-of-thought for math, science and planning. |
| [Reranker](rerank/) | 18 | Reranking model to improve retrieval precision in RAG pipelines. |
| [Safety & Moderation](safety/) | 15 | Guardrail model for prompt safety, content moderation and policy checks. |
| [3D Generation](threed/) | 18 | 3D asset generation model (mesh, point cloud, NeRF, Gaussian splatting). |
| [Text-to-Speech](tts/) | 28 | Speech synthesis model for natural voice generation. |
| [Video](video/) | 26 | Video generation or video understanding model. |
| [Vietnamese NLP](vietnamese/) | 23 | Vietnamese language model tuned for local NLP workloads. |
| [Vision & VLM](vision/) | 64 | Vision-language model for image understanding, OCR and visual Q&A. |

## Manifest format

One file per model: `<category>/<slug>.yaml`. Example:

```yaml
slug: qwen2.5-7b-instruct
name: Qwen2.5 7B Instruct
family: Qwen2.5
publisher: Qwen
category: llm
task: text-generation
params_b: 7.6
context_window: 32768
license: apache-2.0
languages: [en, zh, multilingual]
formats: [safetensors, gguf]
quants: [Q3_K_M, Q4_K_M, Q5_K_M, Q8_0, fp16]
hf_repo: Qwen/Qwen2.5-7B-Instruct
hf_repo_gguf: Qwen/Qwen2.5-7B-Instruct-GGUF
ollama_tag: qwen2.5:7b
capabilities: [chat, tools, json-mode]
standards: [huggingface, gguf, mcp, openai-api, openai-function-calling, chatml]
api_compat: [ollama, openai, litellm]
min_gpu_ram_gb: 11
recommended_recipes: [ollama-runtime, open-webui, anythingllm]
```

The files also carry `schema_version`, `description`, `description_vi` and `upstream` (the model page). `index.yaml` repeats the main fields for every model, with counts per category, capability and standard.

Values used in `standards`: `chatml`, `gguf`, `huggingface`, `mcp`, `mteb`, `openai-api`, `openai-audio-speech`, `openai-audio-transcriptions`, `openai-embeddings`, `openai-function-calling`, `openai-rerank`, `openai-structured-output`, `openai-vision`, `safetensors`, `tei-rerank`.

## Use the registry

As a container (nginx on port 80, CORS open, `/healthz` for checks):

```bash
docker pull ghcr.io/hitechcloudvn/hitechcloud-nvidia-ai-hub-models:latest
docker run --rm -p 8080:80 ghcr.io/hitechcloudvn/hitechcloud-nvidia-ai-hub-models:latest
curl http://127.0.0.1:8080/index.yaml
```

As a versioned bundle (`.tar.gz` or `.zip`) from [Releases](https://github.com/hitechcloudvn/hitechcloud-nvidia-ai-hub-models/releases):

```bash
curl -LO https://github.com/hitechcloudvn/hitechcloud-nvidia-ai-hub-models/releases/latest/download/hitechcloud-nvidia-ai-hub-models.tar.gz
```

## Integration with NVIDIA AI Hub

These routes belong to the NVIDIA AI Hub application that reads this registry, not to the container above.

- `GET /api/models/registry`: browse, search and filter the catalogue
- `GET /api/models/registry/{slug}`: full manifest of one model
- `GET /api/models/registry/categories`: category summary
- `POST /api/mcp`: MCP JSON-RPC endpoint (tools such as `search_models`, `model_detail`, `list_recipes`, `hub_health`)
- `python -m daemon.mcp_server`: MCP stdio server for Claude Desktop, VS Code, Cursor and other MCP clients

## Maintenance

- The manifests are produced by `generate_model_registry.py`, which is kept outside this repository. Changes made by hand here can be overwritten by the next generation.
- [docker-publish.yml](.github/workflows/docker-publish.yml) builds and pushes the image on every push to `main` and every tag. [release.yml](.github/workflows/release.yml) publishes the bundles on tags.

## Licence

The registry is under the Pho Tue Non-Commercial Use License v1.0, see [LICENSE](LICENSE). Each model keeps its own licence, written in the `license` field of its manifest.

Maintained by **Pho Tue SoftWare Solutions JSC**.

## Project documents

[License](LICENSE) · [Security policy](SECURITY.md) · [Contributing](CONTRIBUTING.md) · [Code of conduct](CODE_OF_CONDUCT.md) · [Support](SUPPORT.md)
