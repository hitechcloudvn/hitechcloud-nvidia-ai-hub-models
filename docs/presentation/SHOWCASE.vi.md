<p align="center"><img src="images/banner-vi.png" alt="Danh mục mô hình NVIDIA AI Hub"></p>

# Showcase: Danh mục mô hình NVIDIA AI Hub

[English](SHOWCASE.md) · **Tiếng Việt** · [Về README](../../README.vi.md)

579 mô hình AI mô tả theo cùng một định dạng YAML, phục vụ dạng tệp tĩnh.

Tải về: [PowerPoint](hitechcloud-nvidia-ai-hub-models-vi.pptx) · [PDF](hitechcloud-nvidia-ai-hub-models-vi.pdf)

## Vì sao cần một danh mục

| Trước đây | Với dự án này |
| --- | --- |
| Thông tin mô hình nằm rải rác ở nhiều trang | Mỗi mô hình một tệp, cùng một bộ trường |
| Khó biết mô hình nào vừa GPU của mình | Mỗi mục ghi bộ nhớ GPU tối thiểu tính bằng GB |
| Catalog thay đổi làm hỏng tự động hoá | Ghim theo bản phát hành hoặc tag của ảnh |

## Mỗi tệp cho biết gì

<img src="images/features-vi.png" alt="Định danh; Kích thước; Giấy phép; Nơi tải; Khả năng; Hai ngôn ngữ">

## Từ tệp mô tả đến catalog

<img src="images/flow-vi.png" alt="Tệp mô tả → Chỉ mục → Phát hành → Sử dụng">

## Kho gồm những gì

| Thành phần | Nhiệm vụ |
| --- | --- |
| index.yaml | Chỉ mục máy đọc được của cả 579 mô hình |
| llm, vision, embedding, … | 17 thư mục nhóm chứa tệp mô tả |
| Dockerfile, nginx.conf | Máy chủ tệp tĩnh có CORS và /healthz |
| .github/workflows/ | Đẩy ảnh và tạo gói phát hành |

## Ba cách sử dụng

1. Chạy container rồi đọc index.yaml qua HTTP
2. Tải gói .tar.gz hoặc .zip của một bản phát hành
3. Clone kho và đọc tệp trực tiếp

```bash
docker run --rm -p 8080:80 \
  ghcr.io/hitechcloudvn/hitechcloud-nvidia-ai-hub-models:latest

curl http://127.0.0.1:8080/index.yaml
curl http://127.0.0.1:8080/llm/<slug>.yaml
```

## Kho này không làm gì

- **Chỉ là mô tả.** Hãy kiểm tra giấy phép và phần cứng ở trang mô hình trước khi triển khai
- **Không kèm công cụ sinh.** Script tạo các tệp mô tả không nằm trong kho này
- **Không chạy mô hình.** Hãy chạy bằng Ollama, vLLM hoặc runtime khác

## Xem trước bài giới thiệu

[<img src="images/deck-vi.png" alt="Xem trước bài giới thiệu">](hitechcloud-nvidia-ai-hub-models-vi.pdf)
