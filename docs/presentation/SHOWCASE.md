<p align="center"><img src="images/banner-en.png" alt="HiTechCloud NVIDIA AI Hub Models"></p>

# HiTechCloud NVIDIA AI Hub Models: showcase

**English** · [Tiếng Việt](SHOWCASE.vi.md) · [Back to README](../../README.md)

579 AI models described in one YAML format, served as plain files.

Download: [PowerPoint](hitechcloud-nvidia-ai-hub-models-en.pptx) · [PDF](hitechcloud-nvidia-ai-hub-models-en.pdf)

## Why keep a registry

| Before | With this project |
| --- | --- |
| Model facts are spread over many model pages | One manifest per model, same fields everywhere |
| It is hard to tell what fits your GPU | Each entry states a minimum GPU memory in GB |
| Automation breaks when a catalogue changes | Pin a release bundle or an image tag |

## What each manifest tells you

<img src="images/features-en.png" alt="Identity; Size; Licence; Where to get it; Capabilities; Two languages">

## From manifest to catalogue

<img src="images/flow-en.png" alt="Manifest → Index → Publish → Consume">

## What is in the repository

| Part | What it does |
| --- | --- |
| index.yaml | Machine-readable index of all 579 models |
| llm, vision, embedding, … | 17 category folders with the manifests |
| Dockerfile, nginx.conf | Static server with CORS and /healthz |
| .github/workflows/ | Image publishing and release bundles |

## Three ways to use it

1. Run the container and read index.yaml over HTTP
2. Download the .tar.gz or .zip bundle of a release
3. Clone the repository and read the files directly

```bash
docker run --rm -p 8080:80 \
  ghcr.io/hitechcloudvn/hitechcloud-nvidia-ai-hub-models:latest

curl http://127.0.0.1:8080/index.yaml
curl http://127.0.0.1:8080/llm/<slug>.yaml
```

## What it does not do

- **Metadata only.** Check the licence and hardware needs on the model page before you deploy
- **Generator not included.** The script that writes the manifests is not in this repository
- **Not a model server.** Run the models with Ollama, vLLM or another runtime

## Deck preview

[<img src="images/deck-en.png" alt="Deck preview">](hitechcloud-nvidia-ai-hub-models-en.pdf)
