<div align="center">

## 🎙️ VibeVoice-Realtime: Chuyển văn bản thành giọng nói thời gian thực cho nội dung dài với đầu vào streaming
[![Hugging Face](https://img.shields.io/badge/HuggingFace-Collection-orange?logo=huggingface)](https://huggingface.co/microsoft/VibeVoice-Realtime-0.5B)
[![Colab](https://img.shields.io/badge/Run-Colab-orange?logo=googlecolab)](https://colab.research.google.com/github/microsoft/VibeVoice/blob/main/demo/vibevoice_realtime_colab.ipynb)
</div>

VibeVoice-Realtime là mô hình text-to-speech **nhẹ, thời gian thực** hỗ trợ **đầu vào văn bản dạng streaming** và **tạo giọng nói dài ổn định**. Mô hình có thể dùng để xây dịch vụ TTS thời gian thực, đọc luồng dữ liệu trực tiếp, và cho phép nhiều LLM bắt đầu phát tiếng ngay từ các token đầu tiên (cắm mô hình bạn muốn) trước khi có câu trả lời hoàn chỉnh. Mô hình tạo âm thanh nghe được đầu tiên trong khoảng **~200 mili giây** (phụ thuộc phần cứng).


**Model:** [VibeVoice Realtime 0.5B (on Hugging Face)](https://huggingface.co/microsoft/VibeVoice-Realtime-0.5B)<br>
**Colab:** [VibeVoice Realtime Colab (Jupyter Notebook)](https://colab.research.google.com/github/microsoft/VibeVoice/blob/main/demo/vibevoice_realtime_colab.ipynb)<br>


> Lưu ý (khám phá đa ngôn ngữ): Dù mô hình chủ yếu được xây cho tiếng Anh, chúng tôi nhận thấy mô hình vẫn thể hiện một mức năng lực đa ngôn ngữ nhất định—thậm chí hoạt động khá tốt ở một số ngôn ngữ. Chúng tôi cung cấp thêm chín ngôn ngữ (Đức, Pháp, Ý, Nhật, Hàn, Hà Lan, Ba Lan, Bồ Đào Nha và Tây Ban Nha) để người dùng khám phá. Các hành vi đa ngôn ngữ này chưa được kiểm thử sâu; vui lòng dùng thận trọng và chia sẻ quan sát.

Mô hình dùng thiết kế xen kẽ theo cửa sổ: mã hóa tăng dần các đoạn văn bản đầu vào đồng thời tiếp tục sinh acoustic latent dựa trên diffusion từ ngữ cảnh trước đó. Khác với các biến thể đầy đủ đa người nói cho nội dung dài, mô hình streaming này bỏ semantic tokenizer và chỉ dùng acoustic tokenizer hiệu quả hoạt động ở tốc độ khung cực thấp (7.5 Hz).

<div align="center">
	<picture>
		<source media="(prefers-color-scheme: dark)" srcset="../Figures/VibeVoice_logo_white.png">
		<img src="../Figures/VibeVoice_Realtime.png" alt="VibeVoice Realtime Overview" width="800" />
	</picture>
	<br>
	<em>Tổng quan mô hình VibeVoice Realtime.</em>
</div>

Các tính năng chính:
- Số tham số: 0.5B (thân thiện khi triển khai)
- TTS thời gian thực (~200 mili giây độ trễ âm thanh đầu tiên)
- Đầu vào văn bản dạng streaming
- Sinh giọng nói dài ổn định
- Cửa sổ ngữ cảnh 8k (~10 phút sinh audio)

Biến thể thời gian thực này chỉ hỗ trợ một người nói. Với bài toán hội thoại đa người nói, vui lòng dùng các mô hình VibeVoice khác (biến thể đa người nói cho nội dung dài). Hiện tại mô hình chủ đích cho tiếng Anh; các ngôn ngữ khác có thể cho kết quả khó đoán.

Để giảm rủi ro deepfake và đảm bảo độ trễ thấp cho đoạn âm thanh đầu tiên, voice prompt được cung cấp theo định dạng nhúng. Nếu bạn cần tùy biến giọng nói, vui lòng liên hệ nhóm phát triển. Chúng tôi cũng sẽ mở rộng dải giọng có sẵn.


### 📋 TODO

- [√] Thêm nhiều giọng hơn (mở rộng người nói/màu giọng có sẵn)
- [ ] Triển khai chức năng đầu vào văn bản streaming để nạp token mới trong khi audio vẫn đang được tạo
- [ ] Gộp mô hình vào kho `transformers` chính thức của HuggingFace


### 🎵 Ví dụ demo

<div align="center" id="generated-example-audio-vibevoice-realtime">

https://github.com/user-attachments/assets/9aa8ab3c-681d-4a02-b9ea-3f54ffd180b2

</div>


## Kết quả

Mô hình đạt hiệu năng tốt trên các benchmark câu ngắn, nhưng trọng tâm chính vẫn là sinh giọng nói dạng dài.

### Hiệu năng Zero-shot TTS trên bộ LibriSpeech test-clean

| Model | WER (%) ↓ | Speaker Similarity ↑ |
|:--------------------|:---------:|:----------------:|
| VALL-E 2            | 2.40      | 0.643            |
| Voicebox            | 1.90      | 0.662            |
| MELLE               | 2.10      | 0.625            |
| **VibeVoice-Realtime-0.5B** | 2.00 | 0.695            |

### Hiệu năng Zero-shot TTS trên bộ SEED test-en

| Model | WER (%) ↓ | Speaker Similarity ↑ |
|:--------------------|:---------:|:----------------:|
| MaskGCT             | 2.62      | 0.714            |
| Seed-TTS            | 2.25      | 0.762            |
| FireRedTTS          | 3.82      | 0.460            |
| SparkTTS            | 1.98      | 0.584            |
| CosyVoice2          | 2.57      | 0.652            |
| **VibeVoice-Realtime-0.5B** | 2.05 | 0.633            | 


## Cài đặt
Chúng tôi khuyến nghị dùng NVIDIA Deep Learning Container để quản lý môi trường CUDA.

1. Launch docker
```bash
# Đã xác minh với NVIDIA PyTorch Container 24.07 / 24.10 / 24.12.
# Các phiên bản mới hơn cũng tương thích.
sudo docker run --privileged --net=host --ipc=host --ulimit memlock=-1:-1 --ulimit stack=-1:-1 --gpus all --rm -it  nvcr.io/nvidia/pytorch:24.07-py3

## Nếu môi trường docker của bạn chưa có flash attention, cần cài thủ công
## Tham khảo https://github.com/Dao-AILab/flash-attention để xem hướng dẫn cài đặt
# pip install flash-attn --no-build-isolation
```

2. Cài đặt từ GitHub
```bash
git clone https://github.com/microsoft/VibeVoice.git
cd VibeVoice/

pip install -e .[streamingtts]
```


## Cách sử dụng


### Cách 1: Chạy demo websocket thời gian thực
Lưu ý: NVIDIA T4 / Mac M4 Pro đạt hiệu năng thời gian thực trong thử nghiệm của chúng tôi; các thiết bị có năng lực suy luận yếu hơn có thể cần kiểm thử thêm và tối ưu tốc độ.

Do độ trễ mạng, thời điểm bạn nghe được audio phát ra có thể lớn hơn mức ~300 ms tạo đoạn giọng đầu tiên.
```bash
python demo/vibevoice_realtime_demo.py --model_path microsoft/VibeVoice-Realtime-0.5B
```

Mẹo: Bạn có thể thử nhanh trên [Colab](https://colab.research.google.com/github/microsoft/VibeVoice/blob/main/demo/vibevoice_realtime_colab.ipynb).

### Cách 2: Suy luận trực tiếp từ file
```bash
# Chúng tôi cung cấp một số script mẫu trong demo/text_examples/ cho mục đích minh họa
python demo/realtime_model_inference_from_file.py --model_path microsoft/VibeVoice-Realtime-0.5B --txt_path demo/text_examples/1p_vibevoice.txt --speaker_name Carter
```

### [Tùy chọn] Thêm giọng thử nghiệm
Tải thêm các giọng đa ngôn ngữ thử nghiệm trước khi chạy demo hoặc suy luận từ file.
```bash
bash demo/download_experimental_voices.sh
```
## Rủi ro và giới hạn

Dù đã được tối ưu bằng nhiều kỹ thuật, mô hình vẫn có thể tạo đầu ra bất ngờ, thiên lệch, hoặc thiếu chính xác. VibeVoice kế thừa các thiên lệch, lỗi, hoặc thiếu sót từ mô hình nền của nó (cụ thể là Qwen2.5 0.5b trong bản phát hành này).

Nguy cơ Deepfake và Thông tin sai lệch: Giọng nói tổng hợp chất lượng cao có thể bị lạm dụng để tạo nội dung âm thanh giả mạo thuyết phục nhằm mạo danh, lừa đảo, hoặc phát tán thông tin sai lệch. Người dùng cần bảo đảm transcript đáng tin cậy, kiểm tra độ chính xác nội dung, và tránh dùng nội dung sinh ra theo cách gây hiểu nhầm. Người dùng có trách nhiệm sử dụng nội dung sinh ra và triển khai mô hình một cách hợp pháp, tuân thủ đầy đủ mọi luật/quy định áp dụng tại khu vực liên quan. Khuyến nghị luôn công khai việc sử dụng AI khi chia sẻ nội dung do AI tạo.

Chỉ tiếng Anh: Transcript bằng ngôn ngữ khác tiếng Anh có thể dẫn tới đầu ra âm thanh không mong đợi.

Âm thanh không phải lời nói: Mô hình chỉ tập trung tổng hợp giọng nói, không xử lý nhiễu nền, nhạc, hoặc hiệu ứng âm thanh khác.

Mã, công thức và ký hiệu đặc biệt: Mô hình hiện chưa hỗ trợ đọc mã nguồn, công thức toán, hoặc ký hiệu hiếm. Vui lòng tiền xử lý văn bản đầu vào để loại bỏ/chuẩn hóa các nội dung này nhằm tránh kết quả khó đoán.

Đầu vào quá ngắn: Khi văn bản đầu vào quá ngắn (3 từ trở xuống), độ ổn định của mô hình có thể giảm.

Chúng tôi không khuyến nghị dùng VibeVoice trong ứng dụng thương mại hoặc thực tế nếu chưa kiểm thử/phát triển thêm. Mô hình này chỉ dành cho mục đích nghiên cứu và phát triển. Vui lòng sử dụng có trách nhiệm.
