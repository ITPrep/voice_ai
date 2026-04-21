# Triển khai VibeVoice vLLM ASR

<a href="https://huggingface.co/microsoft/VibeVoice-ASR"><img alt="Huggingface" src="https://img.shields.io/badge/%F0%9F%A4%97%20Hugging%20Face-VibeVoice--ASR-blue"></a>

Triển khai mô hình VibeVoice ASR thành dịch vụ API hiệu năng cao bằng [vLLM](https://github.com/vllm-project/vllm). Plugin này cung cấp endpoint API tương thích OpenAI cho tác vụ chuyển giọng nói thành văn bản có hỗ trợ streaming.

## 🔥 Key Features

- **🚀 Phục vụ hiệu năng cao**: Tối ưu cho suy luận ASR thông lượng lớn với continuous batching của vLLM
- **📡 API tương thích OpenAI**: Endpoint chuẩn `/v1/chat/completions` có hỗ trợ streaming
- **🎵 Hỗ trợ audio dài**: Xử lý audio dài hơn 60 phút trong một request
- **🔌 Kiến trúc plugin**: Không cần sửa mã nguồn vLLM, chỉ cài đặt và chạy
- **⚡ Data Parallel (DP)**: Chạy nhiều bản sao mô hình độc lập trên nhiều GPU với cân bằng tải tự động qua một cổng duy nhất

## 🛠️ Cài đặt

Sử dụng image Docker vLLM chính thức (khuyến nghị)

1. Clone repository
```bash
git clone https://github.com/microsoft/VibeVoice.git
cd VibeVoice
```

2. Khởi chạy server (chế độ nền)
```bash
docker run -d --gpus all --name vibevoice-vllm \
  --ipc=host \
  -p 8000:8000 \
  -e VIBEVOICE_FFMPEG_MAX_CONCURRENCY=64 \
  -e PYTORCH_ALLOC_CONF=expandable_segments:True \
  -v $(pwd):/app \
  -w /app \
  --entrypoint bash \
  vllm/vllm-openai:v0.14.1 \
  -c "python3 /app/vllm_plugin/scripts/start_server.py"
```

## ⚡ Triển khai đa GPU

Script khởi chạy hỗ trợ hai kiểu song song GPU qua cờ `--tp` và `--dp`:

| Cờ | Tên | Chức năng |
|------|------|-------------|
| `--tp N` | Tensor Parallel | Chia **một mô hình** trên N GPU (cho mô hình quá lớn với 1 GPU) |
| `--dp N` | Data Parallel | Chạy **N bản sao độc lập**, mỗi bản trên một GPU, có cân bằng tải tự động qua một cổng |

### Data Parallel (khuyến nghị để mở rộng thông lượng)

Chạy N bản sao độc lập trên N GPU với cân bằng tải tự động qua một cổng duy nhất.
Khi chỉ định `--dp N` (N > 1), script khởi chạy sẽ tự động bật N tiến trình vLLM độc lập
sau reverse proxy nginx (2×N workers) để đạt thông lượng tối ưu:

```bash
docker run -d --gpus '"device=0,1,2,3"' --name vibevoice-vllm \
  --ipc=host \
  -p 8000:8000 \
  -e VIBEVOICE_FFMPEG_MAX_CONCURRENCY=64 \
  -e PYTORCH_ALLOC_CONF=expandable_segments:True \
  -v $(pwd):/app \
  -w /app \
  --entrypoint bash \
  vllm/vllm-openai:v0.14.1 \
  -c "python3 /app/vllm_plugin/scripts/start_server.py --dp 4"
```

Chạy trên cả 8 GPU:

```bash
docker run -d --gpus all --name vibevoice-vllm \
  --ipc=host \
  -p 8000:8000 \
  -e VIBEVOICE_FFMPEG_MAX_CONCURRENCY=64 \
  -e PYTORCH_ALLOC_CONF=expandable_segments:True \
  -v $(pwd):/app \
  -w /app \
  --entrypoint bash \
  vllm/vllm-openai:v0.14.1 \
  -c "python3 /app/vllm_plugin/scripts/start_server.py --dp 8"
```

### Tensor Parallel

Chia một mô hình lên 2 GPU (hữu ích khi bộ nhớ GPU hạn chế):

```bash
docker run -d --gpus '"device=0,1"' --name vibevoice-vllm \
  --ipc=host \
  -p 8000:8000 \
  -e VIBEVOICE_FFMPEG_MAX_CONCURRENCY=64 \
  -e PYTORCH_ALLOC_CONF=expandable_segments:True \
  -v $(pwd):/app \
  -w /app \
  --entrypoint bash \
  vllm/vllm-openai:v0.14.1 \
  -c "python3 /app/vllm_plugin/scripts/start_server.py --tp 2"
```

### Kết hợp (DP × TP)

Kết hợp cả hai — ví dụ 2 bản sao, mỗi bản chia trên 2 GPU (tổng 4 GPU):

```bash
docker run -d --gpus '"device=0,1,2,3"' --name vibevoice-vllm \
  --ipc=host \
  -p 8000:8000 \
  -v $(pwd):/app \
  -w /app \
  --entrypoint bash \
  vllm/vllm-openai:v0.14.1 \
  -c "python3 /app/vllm_plugin/scripts/start_server.py --dp 2 --tp 2"
```

> **Lưu ý**: Tổng số GPU cần = `dp × tp`. Đảm bảo bạn cấp đủ thiết bị GPU trong cờ Docker `--gpus`.

3. Xem log
```bash
docker logs -f vibevoice-vllm
```

> **Lưu ý**:
> - Cờ `-d` chạy container ở chế độ nền (detached)
> - Dùng `docker stop vibevoice-vllm` để dừng dịch vụ
> - Mô hình sẽ được tải vào bộ nhớ cache HuggingFace (`~/.cache/huggingface`) trong container

## 🚀 Cách sử dụng

### Kiểm thử API

Sau khi server vLLM chạy, kiểm thử bằng script đi kèm:

```bash
# Chuyển lời nói thành văn bản cơ bản
docker exec -it vibevoice-vllm python3 vllm_plugin/tests/test_api.py /app/audio.wav

# Dùng hotword để nhận dạng tốt hơn các thuật ngữ cụ thể
docker exec -it vibevoice-vllm python3 vllm_plugin/tests/test_api.py /app/audio.wav --hotwords "Microsoft,VibeVoice"

```

```bash
# Tự phục hồi khỏi vòng lặp lặp lại (cho audio dài)
docker exec -it vibevoice-vllm python3 vllm_plugin/tests/test_api_auto_recover.py /app/audio.wav

# Tự phục hồi kết hợp hotword
docker exec -it vibevoice-vllm python3 vllm_plugin/tests/test_api_auto_recover.py /app/audio.wav --hotwords "Microsoft,VibeVoice"
```

> **Lưu ý**:
> - File audio/video phải nằm trong thư mục đã mount (`/app` trong container). Hãy chép file vào thư mục VibeVoice trước khi test.
> - Hotword giúp cải thiện nhận dạng các thuật ngữ theo miền như tên riêng, thuật ngữ kỹ thuật và tên người nói.

### Biến môi trường

| Biến | Mô tả | Mặc định |
|----------|-------------|---------|
| `VIBEVOICE_FFMPEG_MAX_CONCURRENCY` | Số tiến trình FFmpeg tối đa để giải mã audio | `64` |
| `PYTORCH_ALLOC_CONF` | Cấu hình bộ cấp phát bộ nhớ PyTorch | `expandable_segments:True` |



## 📊 Mẹo hiệu năng

1. **Bộ nhớ GPU**: Dùng `--gpu-memory-utilization 0.9` để đạt thông lượng tối đa nếu bạn có GPU chuyên dụng
2. **Batch Size**: Tăng `--max-num-seqs` để tăng mức đồng thời (cần thêm bộ nhớ GPU)
3. **Đồng thời FFmpeg**: Tinh chỉnh `VIBEVOICE_FFMPEG_MAX_CONCURRENCY` theo số nhân CPU

## 🚨 Khắc phục sự cố

### Lỗi thường gặp

1. **"CUDA out of memory"**
  - Giảm `--gpu-memory-utilization`
  - Giảm `--max-num-seqs`
  - Dùng `--max-model-len` nhỏ hơn

2. **"Audio decoding failed"**
  - Đảm bảo FFmpeg đã được cài: `ffmpeg -version`
  - Kiểm tra định dạng file audio có được hỗ trợ

3. **"Model not found"**
  - Đảm bảo đường dẫn mô hình có `config.json` và trọng số mô hình
  - Tạo file tokenizer nếu bị thiếu

4. **"Plugin not loaded"**
  - Xác minh cài đặt: `pip show vibevoice`
  - Kiểm tra entry point: `pip show -f vibevoice | grep entry`


