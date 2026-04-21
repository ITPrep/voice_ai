# VibeVoice-ASR

[![Hugging Face](https://img.shields.io/badge/HuggingFace-Collection-orange?logo=huggingface)](https://huggingface.co/microsoft/VibeVoice-ASR)
[![Live Playground](https://img.shields.io/badge/Live-Playground-green?logo=gradio)](https://aka.ms/vibevoice-asr)

**VibeVoice-ASR** là mô hình chuyển giọng nói thành văn bản hợp nhất, được thiết kế để xử lý **âm thanh dài 60 phút** chỉ trong một lần chạy, tạo bản chép có cấu trúc gồm **Ai (Người nói), Khi nào (Mốc thời gian), và Nội dung gì**, đồng thời hỗ trợ **Hotword tùy chỉnh** và hơn **50 ngôn ngữ**.

**Model:** [VibeVoice-ASR-7B](https://huggingface.co/microsoft/VibeVoice-ASR)<br>
**Demo:** [VibeVoice-ASR-Demo](https://aka.ms/vibevoice-asr)<br>
**Report:** [VibeVoice-ASR-Report](https://arxiv.org/pdf/2601.18184)<br>
**Finetuning:** [finetune-guide](../finetuning-asr/README.md)<br>
**vLLM:** [vLLM-asr](./vibevoice-vllm-asr.md)<br>
**Transformers:** [VibeVoice-ASR-HF](https://huggingface.co/microsoft/VibeVoice-ASR-HF)<br>


## 🔥 Key Features

- **🕒 60-minute Single-Pass Processing**:
  Khác với các mô hình ASR truyền thống thường cắt audio thành đoạn ngắn (dễ mất ngữ cảnh toàn cục), VibeVoice ASR nhận tối đa **60 phút** audio liên tục trong giới hạn 64K token. Điều này giúp theo dõi người nói ổn định và giữ mạch ngữ nghĩa xuyên suốt cả giờ.

- **👤 Customized Hotwords**:
  Người dùng có thể cung cấp hotword tùy chỉnh (ví dụ: tên riêng, thuật ngữ kỹ thuật, hoặc thông tin bối cảnh) để định hướng quá trình nhận dạng, giúp tăng đáng kể độ chính xác cho nội dung chuyên ngành.

- **📝 Rich Transcription (Who, When, What)**:
  Mô hình đồng thời thực hiện ASR, tách người nói (diarization) và gán mốc thời gian, tạo đầu ra có cấu trúc thể hiện *ai* nói *gì* và *khi nào*.
  
- **🌍 Multilingual & Code-Switching Support**:
  Mô hình hỗ trợ hơn 50 ngôn ngữ, không cần thiết lập ngôn ngữ thủ công, và xử lý tự nhiên hiện tượng trộn ngôn ngữ trong/cross câu thoại. Xem [Phân bố ngôn ngữ](#language-distribution).


## 🏗️ Model Architecture

<p align="center">
  <img src="../Figures/VibeVoice_ASR_archi.png" alt="VibeVoice ASR Architecture" width="80%">
</p>

# Demo

<div align="center" id="vibevoice-asr">

https://github.com/user-attachments/assets/acde5602-dc17-4314-9e3b-c630bc84aefa

</div>

## Đánh giá
<p align="center">
  <img src="../Figures/DER.jpg" alt="DER" width="50%"><br>
  <img src="../Figures/cpWER.jpg" alt="cpWER" width="50%"><br>
  <img src="../Figures/tcpWER.jpg" alt="tcpWER" width="50%">
</p>



## Cài đặt
Chúng tôi khuyến nghị dùng NVIDIA Deep Learning Container để quản lý môi trường CUDA. 

1. Launch docker
```bash
# Đã xác minh với NVIDIA PyTorch Container 24.07 ~ 25.12.
# Các phiên bản trước đó cũng tương thích.
sudo docker run --privileged --net=host --ipc=host --ulimit memlock=-1:-1 --ulimit stack=-1:-1 --gpus all --rm -it  nvcr.io/nvidia/pytorch:25.12-py3

## Nếu môi trường docker của bạn chưa có flash attention, cần cài thủ công
## Tham khảo https://github.com/Dao-AILab/flash-attention để xem hướng dẫn cài đặt
# pip install flash-attn --no-build-isolation
```

2. Cài đặt từ GitHub 
```bash
git clone https://github.com/microsoft/VibeVoice.git
cd VibeVoice

pip install -e .
```

## Cách sử dụng

### Cách 1: Chạy demo Gradio
```bash
apt update && apt install ffmpeg -y # cho demo

python demo/vibevoice_asr_gradio_demo.py --model_path microsoft/VibeVoice-ASR --share
```

### Cách 2: Suy luận trực tiếp từ file
```bash
python demo/vibevoice_asr_inference_from_file.py --model_path microsoft/VibeVoice-ASR --audio_files [add an audio path here] 
```


## Fine-tuning
Hỗ trợ fine-tuning LoRA (Low-Rank Adaptation). Xem [Finetuning](../finetuning-asr/README.md) để biết hướng dẫn chi tiết.



## Kết quả

### Đa ngôn ngữ
| Dataset        | Language  | DER  | cpWER | tcpWER | WER  |
|----------------|-----------|------|-------|--------|------|
| MLC-Challenge  | English   | 4.28 | 11.48 | 13.02  | 7.99  |
| MLC-Challenge  | French    | 3.80 | 18.80 | 19.64  | 15.21 |
| MLC-Challenge  | German    | 1.04 | 17.10 | 17.26  | 16.30 |
| MLC-Challenge  | Italian   | 2.08 | 15.76 | 15.91  | 13.91 |
| MLC-Challenge  | Japanese  | 0.82 | 15.33 | 15.41  | 14.69 |
| MLC-Challenge  | Korean    | 4.52 | 15.35 | 16.07  | 9.65  |
| MLC-Challenge  | Portuguese| 7.98 | 29.91 | 31.65  | 21.54 |
| MLC-Challenge  | Russian   | 0.90 | 12.94 | 12.98  | 12.40 |
| MLC-Challenge  | Spanish   | 2.67 | 10.51 | 11.71  | 8.04  |
| MLC-Challenge  | Thai      | 4.09 | 14.91 | 15.57  | 13.61 |
| MLC-Challenge  | Vietnamese| 0.16 | 14.57 | 14.57  | 14.43 |

---

| Dataset        | Language  | DER  | cpWER | tcpWER | WER  |
|----------------|-----------|------|-------|--------|------|
| AISHELL-4      | Chinese   | 6.77 | 24.99 | 25.35  | 21.40 |
| AMI-IHM        | English   | 11.92| 20.41 | 20.82  | 18.81 |
| AMI-SDM        | English   | 13.43| 28.82 | 29.80  | 24.65 |
| AliMeeting     | Chinese   | 10.92| 29.33 | 29.51  | 27.40 |
| MLC-Challenge  | Average   | 3.42 | 14.81 | 15.66  | 12.07|


## Phân bố ngôn ngữ
<p align="center">
  <img src="../Figures/language_distribution_horizontal.png" alt="Language Distribution" width="80%">
</p>

## 📄 Giấy phép

Dự án này được cấp phép theo [MIT License](../LICENSE).



