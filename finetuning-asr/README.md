# Fine-tuning LoRA cho VibeVoice ASR

Thư mục này chứa các script fine-tuning LoRA (Low-Rank Adaptation) cho mô hình VibeVoice ASR.

## Yêu cầu

```bash
# Install vibevoice first
pip install -e .

pip install peft
```

## Bộ dữ liệu mẫu (Toy Dataset)

> **Lưu ý**: `toy_dataset/` trong thư mục này chứa **âm thanh tổng hợp do VibeVoice TTS tạo ra** chỉ nhằm mục đích minh họa. Đây KHÔNG phải là bộ dữ liệu fine-tuning đầy đủ.
>
> Khi dùng dữ liệu của riêng bạn, bạn nên:
> - Chuẩn bị bản ghi âm thật với transcript chính xác
> - Điều chỉnh siêu tham số (learning rate, epochs, LoRA rank) theo kích thước và miền dữ liệu
> - Cân nhắc chất lượng âm thanh và độ đa dạng người nói trong dữ liệu

## Định dạng dữ liệu

Dữ liệu huấn luyện nên được tổ chức thành cặp file âm thanh và nhãn JSON trong cùng một thư mục:

```
toy_dataset/
├── 0.mp3
├── 0.json
├── 1.mp3
├── 1.json
└── ...
```

### Định dạng nhãn JSON

Mỗi file JSON nên có cấu trúc như sau:

```json
{
  "audio_duration": 351.73,
  "audio_path": "0.mp3",
  "segments": [
    {
      "speaker": 0,
      "text": "Hey everyone, welcome back...",
      "start": 0.0,
      "end": 38.68
    },
    {
      "speaker": 1,
      "text": "Thanks for having me...",
      "start": 38.75,
      "end": 77.88
    }
  ],
  "customized_context": ["Tea Brew", "Aiden Host", "The property is near Meter Street."]  // tùy chọn, thuật ngữ theo miền hoặc câu ngữ cảnh
}
```

## Huấn luyện

### Cơ bản

```bash
# 1 GPU
torchrun --nproc_per_node=1 lora_finetune.py \
    --model_path microsoft/VibeVoice-ASR \
    --data_dir ./toy_dataset \
    --output_dir ./output \
    --num_train_epochs 3 \
    --per_device_train_batch_size 1 \
    --learning_rate 1e-4 \
    --bf16 \
    --report_to none

# Specific GPUs (e.g., GPU 0,1,2,3)
CUDA_VISIBLE_DEVICES=0,1,2,3 torchrun --nproc_per_node=4 lora_finetune.py \
    --model_path microsoft/VibeVoice-ASR \
    --data_dir ./toy_dataset \
    --output_dir ./output \
    --num_train_epochs 3 \
    --per_device_train_batch_size 1 \
    --learning_rate 1e-4 \
    --bf16 \
    --report_to none
```

### Tùy chọn đầy đủ

Script sử dụng `TrainingArguments` của HuggingFace, nên toàn bộ tùy chọn chuẩn đều khả dụng:

```bash
torchrun --nproc_per_node=4 lora_finetune.py \
    --model_path microsoft/VibeVoice-ASR \
    --data_dir ./toy_dataset \
    --output_dir ./output \
    --lora_r 16 \
    --lora_alpha 32 \
    --lora_dropout 0.05 \
    --num_train_epochs 3 \
    --per_device_train_batch_size 1 \
    --gradient_accumulation_steps 4 \
    --learning_rate 1e-4 \
    --warmup_ratio 0.1 \
    --weight_decay 0.01 \
    --max_grad_norm 1.0 \
    --logging_steps 10 \
    --save_steps 100 \
    --gradient_checkpointing \
    --bf16 \
    --report_to none
```

### Các tham số chính

| Tham số | Mặc định | Mô tả |
|-----------|---------|-------------|
| `--lora_r` | 16 | Hạng LoRA (thấp hơn = ít tham số hơn, cao hơn = biểu đạt tốt hơn) |
| `--lora_alpha` | 32 | Hệ số scale LoRA (thường bằng 2x rank) |
| `--lora_dropout` | 0.05 | Dropout cho các lớp LoRA |
| `--per_device_train_batch_size` | 8 | Batch size trên mỗi thiết bị |
| `--gradient_accumulation_steps` | 1 | Batch size hiệu dụng = batch_size × grad_accum |
| `--learning_rate` | 5e-5 | Learning rate (1e-4 đến 2e-4 thường dùng cho LoRA) |
| `--gradient_checkpointing` | False | Bật để giảm dùng bộ nhớ |
| `--use_customized_context` | True | Bao gồm `customized_context` từ JSON làm ngữ cảnh bổ sung |
| `--max_audio_length` | None | Bỏ qua audio dài hơn ngưỡng này (giây) |

## Suy luận với mô hình đã fine-tune

```bash
python inference_lora.py \
    --base_model microsoft/VibeVoice-ASR \
    --lora_path ./output \
    --audio_file ./toy_dataset/0.mp3 \
    --context_info "Tea Brew, Aiden Host"
```

## Gộp trọng số LoRA (Tùy chọn)

Để gộp trọng số LoRA vào mô hình gốc nhằm suy luận nhanh hơn:

```python
from peft import PeftModel

# Tải mô hình gốc + LoRA
model = VibeVoiceASRForConditionalGeneration.from_pretrained("microsoft/VibeVoice-ASR", ...)
model = PeftModel.from_pretrained(model, "./output")

# Gộp và lưu
model = model.merge_and_unload()
model.save_pretrained("./merged_model")
```
