<p align="center"><img src="docs/presentation/images/banner-vi.png" alt="Danh mục mô hình NVIDIA AI Hub: 579 mô hình AI mô tả theo cùng một định dạng YAML, phục vụ dạng tệp tĩnh"></p>

# Danh mục mô hình NVIDIA AI Hub

[English](README.md) · **Tiếng Việt**

Danh mục 579 mô hình thuộc 17 nhóm. Mỗi mô hình có một tệp YAML ghi nhà phát hành, kích thước, cửa sổ ngữ cảnh, giấy phép, định dạng, bộ nhớ GPU tối thiểu và tên để tải về. Dữ liệu này dùng cho catalog và MCP server của **NVIDIA AI Hub**, và cho mọi công cụ đọc được YAML. Kho chỉ chứa mô tả, không chứa trọng số mô hình.

**Showcase**: [tính năng, luồng xử lý, thành phần](docs/presentation/SHOWCASE.vi.md) · **Bài giới thiệu**: [PowerPoint](docs/presentation/hitechcloud-nvidia-ai-hub-models-vi.pptx), [PDF](docs/presentation/hitechcloud-nvidia-ai-hub-models-vi.pdf)

<p align="center"><img src="docs/presentation/images/features-vi.png" alt="Mỗi tệp cho biết gì: Định danh; Kích thước; Giấy phép; Nơi tải; Khả năng; Hai ngôn ngữ"></p>

## Cách hoạt động

<p align="center"><img src="docs/presentation/images/flow-vi.png" alt="Tệp mô tả → Chỉ mục → Phát hành → Sử dụng"></p>

## Các nhóm mô hình

| Nhóm | Số mô hình | Mô tả |
|---|---|---|
| [Agent và công cụ](agent/) | 22 | Mô hình hỗ trợ gọi công cụ (function calling) cho agent và tự động hóa. |
| [Nhận dạng giọng nói](asr/) | 23 | Mô hình chuyển giọng nói thành văn bản cho bản ghi và pipeline giọng nói. |
| [Âm thanh](audio/) | 24 | Mô hình âm thanh cho sinh nhạc, tổng hợp âm thanh, giọng nói và hiểu âm thanh. |
| [LLM lập trình](code/) | 46 | Mô hình chuyên về sinh code, hoàn thiện, tái cấu trúc và gỡ lỗi. |
| [Chuyên ngành](domain/) | 22 | Mô hình chuyên ngành (y tế, tài chính, pháp lý, khoa học). |
| [Embedding](embedding/) | 58 | Mô hình embedding cho tìm kiếm ngữ nghĩa, RAG và phân cụm. |
| [Học máy đồ thị](graph/) | 19 | Mô hình mạng nơ-ron đồ thị và knowledge graph cho dữ liệu có cấu trúc. |
| [LLM đa dụng](llm/) | 112 | Mô hình ngôn ngữ lớn đa dụng cho hội thoại, tóm tắt và suy luận. |
| [Đa phương thức](multimodal/) | 18 | Mô hình đa phương thức xử lý text, ảnh, âm thanh hoặc video. |
| [LLM suy luận](reasoning/) | 43 | Mô hình tinh chỉnh suy luận chuỗi tư duy dài cho toán, khoa học và lập kế hoạch. |
| [Rerank](rerank/) | 18 | Mô hình rerank tăng độ chính xác truy vấn trong pipeline RAG. |
| [An toàn và kiểm duyệt](safety/) | 15 | Mô hình guardrail kiểm duyệt nội dung, an toàn prompt và chính sách. |
| [Tạo 3D](threed/) | 18 | Mô hình sinh tài nguyên 3D (mesh, point cloud, NeRF, Gaussian splatting). |
| [Tổng hợp giọng nói](tts/) | 28 | Mô hình tổng hợp giọng nói tự nhiên. |
| [Video](video/) | 26 | Mô hình sinh video hoặc hiểu video. |
| [NLP tiếng Việt](vietnamese/) | 23 | Mô hình tiếng Việt tinh chỉnh cho các tác vụ NLP bản địa. |
| [Thị giác và VLM](vision/) | 64 | Mô hình thị giác-ngôn ngữ cho hiểu ảnh, OCR và hỏi đáp hình ảnh. |

## Định dạng tệp mô tả

Mỗi mô hình một tệp: `<nhóm>/<slug>.yaml`. Ví dụ:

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

Trong tệp còn có `schema_version`, `description`, `description_vi` và `upstream` (trang của mô hình). `index.yaml` lặp lại các trường chính của mọi mô hình, kèm số lượng theo nhóm, khả năng và chuẩn.

Các giá trị dùng trong `standards`: `chatml`, `gguf`, `huggingface`, `mcp`, `mteb`, `openai-api`, `openai-audio-speech`, `openai-audio-transcriptions`, `openai-embeddings`, `openai-function-calling`, `openai-rerank`, `openai-structured-output`, `openai-vision`, `safetensors`, `tei-rerank`.

## Sử dụng danh mục

Dạng container (nginx cổng 80, mở CORS, có `/healthz` để kiểm tra):

```bash
docker pull ghcr.io/hitechcloudvn/hitechcloud-nvidia-ai-hub-models:latest
docker run --rm -p 8080:80 ghcr.io/hitechcloudvn/hitechcloud-nvidia-ai-hub-models:latest
curl http://127.0.0.1:8080/index.yaml
```

Dạng gói có phiên bản (`.tar.gz` hoặc `.zip`) ở [Releases](https://github.com/hitechcloudvn/hitechcloud-nvidia-ai-hub-models/releases):

```bash
curl -LO https://github.com/hitechcloudvn/hitechcloud-nvidia-ai-hub-models/releases/latest/download/hitechcloud-nvidia-ai-hub-models.tar.gz
```

## Tích hợp với NVIDIA AI Hub

Các đường dẫn sau thuộc ứng dụng NVIDIA AI Hub đọc danh mục này, không thuộc container ở trên.

- `GET /api/models/registry`: duyệt, tìm kiếm và lọc catalog
- `GET /api/models/registry/{slug}`: tệp mô tả đầy đủ của một mô hình
- `GET /api/models/registry/categories`: tổng hợp theo nhóm
- `POST /api/mcp`: endpoint MCP JSON-RPC (các công cụ như `search_models`, `model_detail`, `list_recipes`, `hub_health`)
- `python -m daemon.mcp_server`: MCP stdio server cho Claude Desktop, VS Code, Cursor và các MCP client khác

## Bảo trì

- Các tệp mô tả do `generate_model_registry.py` sinh ra; script này nằm ngoài kho. Sửa tay ở đây có thể bị ghi đè ở lần sinh kế tiếp.
- [docker-publish.yml](.github/workflows/docker-publish.yml) build và đẩy ảnh mỗi khi có push vào `main` hoặc tag. [release.yml](.github/workflows/release.yml) phát hành gói theo tag.

## Giấy phép

Danh mục theo Pho Tue Non-Commercial Use License v1.0 (chỉ phi thương mại), xem [LICENSE](LICENSE). Mỗi mô hình giữ giấy phép riêng, ghi ở trường `license` trong tệp mô tả.

Duy trì bởi **Pho Tue SoftWare Solutions JSC**.

## Tài liệu dự án

[Giấy phép](LICENSE) · [Chính sách bảo mật](SECURITY.md) · [Đóng góp](CONTRIBUTING.md) · [Quy tắc ứng xử](CODE_OF_CONDUCT.md) · [Hỗ trợ](SUPPORT.md)
