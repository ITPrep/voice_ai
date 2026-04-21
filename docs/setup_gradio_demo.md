# Hướng dẫn thiết lập demo Gradio cho VibeVoice

Hướng dẫn đầy đủ để triển khai máy chủ VibeVoice ASR và khởi chạy demo web Gradio.

## Điều kiện tiên quyết

- GPU hỗ trợ CUDA
- Docker có hỗ trợ GPU (`nvidia-docker`)
- Đã clone repository VibeVoice về máy

```bash
git clone https://github.com/microsoft/VibeVoice.git
cd VibeVoice
```

---

## Bước 1 — Khởi động máy chủ ASR

Khởi chạy container Docker chạy máy chủ vLLM ASR. Script khởi động sẽ tự động xử lý toàn bộ (phụ thuộc hệ thống, cài pip, tải mô hình, tạo tokenizer, khởi động server).

### GPU đơn (mặc định)

```bash
docker run -d --gpus '"device=0"' --name vibevoice-asr-demo \
  --ipc=host \
  -p 6001:6001 \
  -e VIBEVOICE_FFMPEG_MAX_CONCURRENCY=64 \
  -e PYTORCH_ALLOC_CONF=expandable_segments:True \
  -v $(pwd):/app \
  -w /app \
  --entrypoint bash \
  vllm/vllm-openai:v0.14.1 \
  -c "python3 /app/vllm_plugin/scripts/start_server.py --port 6001"
```

### Nhiều GPU với Data Parallel (cân bằng tải)

Chạy 4 bản sao độc lập, mỗi bản trên một GPU. vLLM tự động phân phối request:

```bash
docker run -d --gpus '"device=0,1,2,3"' --name vibevoice-asr-demo \
  --ipc=host \
  -p 6001:6001 \
  -e VIBEVOICE_FFMPEG_MAX_CONCURRENCY=64 \
  -e PYTORCH_ALLOC_CONF=expandable_segments:True \
  -v $(pwd):/app \
  -w /app \
  --entrypoint bash \
  vllm/vllm-openai:v0.14.1 \
  -c "python3 /app/vllm_plugin/scripts/start_server.py --port 6001 --dp 4"
```

> **Mẹo**: Dùng `--dp N` cho data parallel N nhánh (tăng throughput). Dùng `--tp N` cho tensor parallel (mô hình lớn). Xem `docs/vibevoice-vllm-asr.md` để biết chi tiết.

### Kiểm tra log

```bash
docker logs -f vibevoice-asr-demo
```

Chờ đến khi thấy `Application startup complete.` — nghĩa là server đã sẵn sàng.

---

## Bước 2 — Xác minh máy chủ

```bash
# Kiểm tra mô hình đã được nạp
curl http://localhost:6001/v1/models
```

Kết quả mong đợi:
```json
{
  "data": [{ "id": "vibevoice", ... }]
}
```

### Kiểm tra nhanh bằng file âm thanh

```bash
docker exec -it vibevoice-asr-demo \
  python3 /app/vllm_plugin/tests/test_api.py /app/en-Alice_woman.wav \
  --url http://localhost:6001
```

---

## Bước 3 — Khởi chạy demo Gradio

### Cài `tmux` trong container (để chạy nền)

```bash
docker exec vibevoice-asr-demo apt-get install -y tmux
```

### Khởi động Gradio trong `tmux`

```bash
docker exec vibevoice-asr-demo bash -c \
  "PYTHONUNBUFFERED=1 tmux new-session -d -s gradio \
  'PYTHONUNBUFFERED=1 python3 /app/vllm_plugin/scripts/gradio_asr_demo_api_video.py \
  --api_url http://localhost:6001 --share \
  2>&1 | tee /tmp/gradio.log'"
```

### Lấy liên kết chia sẻ

Chờ khoảng 20 giây, sau đó chạy:

```bash
docker exec vibevoice-asr-demo cat /tmp/gradio.log
```

Bạn sẽ thấy:
```
✅ Connected to API: http://localhost:6001 | Model: vibevoice
🚀 Starting VibeVoice ASR Demo
* Running on local URL:  http://0.0.0.0:7860
* Running on public URL: https://xxxxxx.gradio.live
```

Liên kết `gradio.live` có thể truy cập công khai (hiệu lực 1 tuần).

### Tùy chọn Gradio

| Cờ | Mô tả | Mặc định |
|------|-------------|---------|
| `--api_url URL` | URL máy chủ vLLM | `http://localhost:8000` |
| `--share` | Tạo liên kết Gradio công khai | tắt |
| `--port PORT` | Cổng Gradio cục bộ | `7860` |
| `--cloudflared` | Dùng tunnel Cloudflare thay cho Gradio share | tắt |
| `--max_video_size MB` | Kích thước video tải lên tối đa | `50` |

---

## Quản lý dịch vụ

### Dừng Gradio (giữ máy chủ ASR chạy)

```bash
docker exec vibevoice-asr-demo tmux kill-session -t gradio
```

### Khởi động lại Gradio

Chạy lại lệnh `tmux` ở Bước 3.

### Dừng toàn bộ

```bash
docker stop vibevoice-asr-demo
docker rm vibevoice-asr-demo
```

---

## Ví dụ: Thiết lập đầy đủ trên GPU 0 với cổng 6001

```bash
# 1. Khởi động server
docker run -d --gpus '"device=0"' --name vibevoice-asr-demo \
  --ipc=host -p 6001:6001 \
  -e VIBEVOICE_FFMPEG_MAX_CONCURRENCY=64 \
  -e PYTORCH_ALLOC_CONF=expandable_segments:True \
  -v $(pwd):/app -w /app \
  --entrypoint bash \
  vllm/vllm-openai:v0.14.1 \
  -c "python3 /app/vllm_plugin/scripts/start_server.py --port 6001"

# 2. Chờ khởi động (~2 phút), rồi xác minh
docker logs -f vibevoice-asr-demo  # chờ "Application startup complete."
curl http://localhost:6001/v1/models

# 3. Cài tmux và chạy Gradio
docker exec vibevoice-asr-demo apt-get install -y tmux
docker exec vibevoice-asr-demo bash -c \
  "PYTHONUNBUFFERED=1 tmux new-session -d -s gradio \
  'PYTHONUNBUFFERED=1 python3 /app/vllm_plugin/scripts/gradio_asr_demo_api_video.py \
  --api_url http://localhost:6001 --share \
  2>&1 | tee /tmp/gradio.log'"

# 4. Lấy liên kết công khai
sleep 20 && docker exec vibevoice-asr-demo cat /tmp/gradio.log
```

## Khắc phục sự cố

| Sự cố | Cách xử lý |
|-------|-----|
| `CUDA out of memory` | Dùng GPU khác (`device=X`) hoặc giảm `--gpu-memory-utilization 0.7` trong `start_server.py` |
| Log Gradio trống | Chờ lâu hơn (~30s); Gradio có buffer output. Dùng `PYTHONUNBUFFERED=1` như trên |
| `Port already in use` | Chọn cổng khác hoặc dừng container hiện tại: `docker stop <name> && docker rm <name>` |
| Link share báo "No interface" | Gradio vẫn đang tải. Chờ `Application startup complete` trong log |
| `tmux: command not found` | Chạy `docker exec <container> apt-get install -y tmux` trước |
