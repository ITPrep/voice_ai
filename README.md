<div align="center">

# 🎙️ VibeVoice by ITPrep Team
## Nền tảng Voice AI mã nguồn mở cho **Text-to-Speech (TTS)** và **Automatic Speech Recognition (ASR)**

[![Project Page](https://img.shields.io/badge/Project-Page-blue?logo=githubpages)](https://microsoft.github.io/VibeVoice)
[![Hugging Face](https://img.shields.io/badge/HuggingFace-Models-orange?logo=huggingface)](https://huggingface.co/collections/microsoft/vibevoice-68a2ef24a875c44be47b034f)
[![ASR Playground](https://img.shields.io/badge/ASR-Playground-6F42C1?logo=gradio)](https://aka.ms/vibevoice-asr)
[![ITPrep Website](https://img.shields.io/badge/ITPrep-Website-0A66C2?logo=googlechrome)](https://itprep.com.vn/)

**✅ Dự án hiện được phát triển và vận hành bởi ITPrep Team**  
🌐 Website chính thức: **https://itprep.com.vn/**

</div>

---

## 📌 VibeVoice là gì?

**VibeVoice** là hệ sinh thái **Voice AI mã nguồn mở** cho các bài toán:

- **Nhận dạng giọng nói (ASR)** với audio dài, đa người nói, đa ngôn ngữ
- **Chuyển văn bản thành giọng nói (TTS)** chất lượng cao, hỗ trợ ngữ cảnh dài
- **Streaming Realtime TTS** cho chatbot, trợ lý ảo, callbot, voice app

Nếu bạn đang tìm một giải pháp **AI giọng nói**, **speech-to-text**, **text-to-speech**, **voice bot**, hoặc **voice assistant** có thể tùy biến cho sản phẩm thực tế, VibeVoice là lựa chọn rất đáng thử.

👉 Tìm hiểu thêm tại: **https://itprep.com.vn/**

---

## 🚀 Vì sao README này quan trọng cho bạn?

- **Cho developer**: Có tài liệu rõ ràng để chạy nhanh, fine-tune và triển khai API
- **Cho startup/doanh nghiệp**: Nắm nhanh năng lực mô hình để ứng dụng vào sản phẩm
- **Cho researcher**: Truy cập kiến trúc, báo cáo kỹ thuật và benchmark liên quan
- **Cho cộng đồng Việt Nam**: Tài liệu tiếng Việt dễ tiếp cận, tối ưu onboarding

---

## 🧭 Mục lục

- [Tổng quan mô hình](#-tổng-quan-mô-hình)
- [Use case nổi bật](#-use-case-nổi-bật)
- [Dùng thử nhanh](#-dùng-thử-nhanh)
- [Tài liệu chi tiết](#-tài-liệu-chi-tiết)
- [Lộ trình triển khai đề xuất](#-lộ-trình-triển-khai-đề-xuất)
- [Đóng góp](#-đóng-góp)
- [Rủi ro và giới hạn](#-rủi-ro-và-giới-hạn)
- [Liên hệ ITPrep Team](#-liên-hệ-itprep-team)

---

## 🧠 Tổng quan mô hình

<div align="center">

| Mô hình | Quy mô | Năng lực chính | Dùng thử nhanh |
|---|---:|---|---|
| **VibeVoice-ASR-7B** | 7B | ASR dài 60 phút, diarization, timestamp | [Playground](https://aka.ms/vibevoice-asr) |
| **VibeVoice-TTS-1.5B** | 1.5B | TTS dài 90 phút, đa người nói | [HF](https://huggingface.co/microsoft/VibeVoice-1.5B) |
| **VibeVoice-Realtime-0.5B** | 0.5B | Realtime streaming TTS, độ trễ thấp | [Colab](https://colab.research.google.com/github/microsoft/VibeVoice/blob/main/demo/vibevoice_realtime_colab.ipynb) |

</div>

### 1) VibeVoice-ASR — Nhận dạng tiếng nói dạng dài

- Xử lý **audio tới 60 phút** trong một lần chạy
- Hỗ trợ **Who / When / What** (người nói, thời gian, nội dung)
- Có **custom hotword/context** cho bài toán theo domain
- Hỗ trợ **đa ngôn ngữ** và code-switching

📖 Tài liệu: [`docs/vibevoice-asr.md`](docs/vibevoice-asr.md)  
🛠️ Fine-tuning: [`finetuning-asr/README.md`](finetuning-asr/README.md)

### 2) VibeVoice-TTS — Text-to-Speech đa người nói dạng dài

- Tạo audio dài tới **~90 phút**
- Hỗ trợ tới **4 người nói** trong cùng hội thoại
- Chất giọng tự nhiên, biểu cảm cao

📖 Tài liệu: [`docs/vibevoice-tts.md`](docs/vibevoice-tts.md)

### 3) VibeVoice-Realtime — Streaming TTS thời gian thực

- Thiết kế nhẹ, phù hợp triển khai dịch vụ online
- Hỗ trợ **streaming text input**
- Độ trễ phát tiếng đầu tiên thấp (phụ thuộc phần cứng)

📖 Tài liệu: [`docs/vibevoice-realtime-0.5b.md`](docs/vibevoice-realtime-0.5b.md)

---

## 💡 Use case nổi bật

- **Call Center AI**: ghi âm + ASR + tóm tắt cuộc gọi + phân tích hội thoại
- **Meeting Assistant**: nhận dạng đa người nói, tạo transcript có timestamp
- **Voicebot/Chatbot**: kết hợp LLM + Realtime TTS để phản hồi bằng giọng nói
- **Podcast/Media Automation**: tạo giọng đọc dài, đa vai, nhất quán ngữ điệu
- **E-learning/EdTech**: tạo bài giảng audio tự động, hỗ trợ cá nhân hóa giọng đọc

---

## ⚡ Dùng thử nhanh

### ASR Playground

- Link: https://aka.ms/vibevoice-asr

### Realtime Colab

- Link: https://colab.research.google.com/github/microsoft/VibeVoice/blob/main/demo/vibevoice_realtime_colab.ipynb

### Website ITPrep Team

- Link: https://itprep.com.vn/

---

## 📚 Tài liệu chi tiết

- Hướng dẫn Gradio demo: [`docs/setup_gradio_demo.md`](docs/setup_gradio_demo.md)
- VibeVoice ASR: [`docs/vibevoice-asr.md`](docs/vibevoice-asr.md)
- VibeVoice Realtime: [`docs/vibevoice-realtime-0.5b.md`](docs/vibevoice-realtime-0.5b.md)
- VibeVoice TTS: [`docs/vibevoice-tts.md`](docs/vibevoice-tts.md)
- vLLM deployment cho ASR: [`docs/vibevoice-vllm-asr.md`](docs/vibevoice-vllm-asr.md)
- Fine-tuning LoRA: [`finetuning-asr/README.md`](finetuning-asr/README.md)

---

## 🛠 Lộ trình triển khai đề xuất

1. **PoC nhanh (1–3 ngày)**: chạy demo + test dữ liệu thực tế
2. **Tối ưu domain (1–2 tuần)**: thêm hotword/context, đo WER/DER
3. **Scale production**: deploy vLLM, giám sát hiệu năng và chi phí
4. **Nâng trải nghiệm**: thêm prompt strategy, hậu xử lý transcript, UI realtime

Nếu bạn cần roadmap chi tiết theo nghiệp vụ cụ thể, liên hệ ITPrep để được tư vấn.

---

## 🤝 Đóng góp

Chúng tôi hoan nghênh mọi đóng góp chất lượng cho dự án.

- Quy tắc đóng góp: [`CONTRIBUTING.md`](CONTRIBUTING.md)
- Quy định bảo mật: [`SECURITY.md`](SECURITY.md)

---

## ⚠️ Rủi ro và giới hạn

- Mô hình có thể tạo ra kết quả sai lệch, thiếu chính xác hoặc thiên lệch trong một số ngữ cảnh.
- Giọng nói tổng hợp có thể bị lạm dụng cho deepfake/disinformation nếu dùng sai mục đích.
- Cần kiểm thử kỹ trước khi dùng trong môi trường production hoặc nghiệp vụ nhạy cảm.
- Khuyến nghị công khai việc sử dụng AI khi phát hành nội dung do AI tạo.

> VibeVoice phù hợp cho nghiên cứu, thử nghiệm sản phẩm, và phát triển hệ thống Voice AI có trách nhiệm.

---

## 📣 Liên hệ ITPrep Team

Bạn muốn triển khai Voice AI cho doanh nghiệp, sản phẩm SaaS, call center, hay trợ lý giọng nói?

- 🌐 Website: **https://itprep.com.vn/**
- 📬 Vui lòng truy cập website để gửi yêu cầu tư vấn/hợp tác.

---

## ⭐ Star & ủng hộ dự án

Nếu dự án hữu ích, hãy cho repository một **Star** để ủng hộ đội ngũ phát triển và cộng đồng.

![Star History Chart](https://api.star-history.com/svg?repos=Microsoft/vibevoice&type=date&legend=top-left)
