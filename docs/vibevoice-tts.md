# VibeVoice-TTS

[![Hugging Face](https://img.shields.io/badge/HuggingFace-Collection-orange?logo=huggingface)](https://huggingface.co/microsoft/VibeVoice-1.5B)
[![Technical Report](https://img.shields.io/badge/Technical-Report-red?logo=arxiv)](https://arxiv.org/pdf/2508.19205)

**VibeVoice-TTS** là mô hình chuyển văn bản thành giọng nói **dạng dài**, **đa người nói**, được thiết kế để tạo **âm thanh hội thoại giàu biểu cảm** như podcast từ văn bản. Mô hình có thể tổng hợp giọng nói dài tới **90 phút** với tối đa **4 người nói khác nhau**, vượt giới hạn phổ biến 1–2 người nói của nhiều mô hình trước đây.


**Model:** [VibeVoice-1.5B](https://huggingface.co/microsoft/VibeVoice-1.5B)<br>
**Report:** [Technical Report](https://arxiv.org/pdf/2508.19205)<br>


<div align="center">

| Model | Context Length | Generation Length | Weight |
|-------|----------------|-------------------|--------|
| VibeVoice-1.5B | 64K | ~90 min | [HF link](https://huggingface.co/microsoft/VibeVoice-1.5B) |
| VibeVoice-Large | 32K | ~45 min | Disabled |

</div>

## 🔥 Key Features

- **⏱️ 90-minute Long-form Generation**:
  Tổng hợp giọng nói hội thoại/đơn người nói dài tới **90 phút** trong một lần chạy, duy trì độ nhất quán người nói và mạch ngữ nghĩa xuyên suốt.

- **👥 Multi-speaker Support**:
  Hỗ trợ tối đa **4 người nói khác nhau** trong một cuộc hội thoại, với luân phiên lượt nói tự nhiên và độ nhất quán người nói trên hội thoại dài.

- **🎭 Expressive Speech**:
  Tạo giọng nói giàu biểu cảm, tự nhiên, thể hiện được nhịp điệu hội thoại và sắc thái cảm xúc.

- **🌐 Multi-lingual Support**:
  Hỗ trợ tiếng Anh, tiếng Trung và các ngôn ngữ khác.

## 🏗️ Model Architecture

VibeVoice-TTS employs a [next-token diffusion](https://arxiv.org/pdf/2508.19205) framework that combines:
VibeVoice-TTS sử dụng kiến trúc [next-token diffusion](https://arxiv.org/pdf/2508.19205) kết hợp:

- **Mô hình ngôn ngữ lớn (LLM)**: Dựa trên Qwen2.5, hiểu ngữ cảnh văn bản và luồng hội thoại
- **Speech tokenizer liên tục**: Acoustic và Semantic tokenizer hoạt động ở tốc độ khung cực thấp **7.5 Hz**, vừa giữ chất lượng âm thanh vừa tăng hiệu quả tính toán
- **Diffusion Head**: Sinh chi tiết âm học chất lượng cao thông qua cơ chế diffusion

<div align="center">
  <img src="../Figures/VibeVoice.jpg" alt="VibeVoice Overview" width="80%">
</div>


## 🎵 Demo Examples
## 🎵 Ví dụ demo

**English**
<div align="center">

https://github.com/user-attachments/assets/0967027c-141e-4909-bec8-091558b1b784

</div>

**Chinese**
<div align="center">

https://github.com/user-attachments/assets/322280b7-3093-4c67-86e3-10be4746c88f

</div>

**Cross-Lingual**
<div align="center">

https://github.com/user-attachments/assets/838d8ad9-a201-4dde-bb45-8cd3f59ce722

</div>

**Spontaneous Singing**
<div align="center">

https://github.com/user-attachments/assets/6f27a8a5-0c60-4f57-87f3-7dea2e11c730

</div>

**Long Conversation with 4 people**
<div align="center">

https://github.com/user-attachments/assets/a357c4b6-9768-495c-a576-1618f6275727

</div>

Để xem thêm ví dụ, truy cập [Project Page](https://microsoft.github.io/VibeVoice).

## Installation and Usage
Đã vô hiệu do bị lạm dụng trên diện rộng.

## Results
## Kết quả

Mô hình đạt hiệu năng tiên tiến (state-of-the-art) trên bài toán sinh giọng nói đa người nói dạng dài. Để xem kết quả đánh giá chi tiết, vui lòng tham khảo [bài báo](https://arxiv.org/pdf/2508.19205).
<div align="center">
  <img src="../Figures/VibeVoice-TTS-results.jpg" alt="VibeVoice Results" width="80%">
</div>



## 🚨 Tips
Chúng tôi ghi nhận người dùng có thể gặp hiện tượng thiếu ổn định khi tổng hợp tiếng Trung. Khuyến nghị:

- Dùng dấu câu tiếng Anh ngay cả với văn bản tiếng Trung, ưu tiên chỉ dùng dấu phẩy và dấu chấm.
- Dùng biến thể mô hình Large vì ổn định hơn đáng kể.
- Nếu giọng tạo ra nói quá nhanh, hãy chia văn bản thành nhiều lượt nói với cùng nhãn người nói.

Xin cảm ơn [PsiPi](https://huggingface.co/PsiPi) đã chia sẻ một cách điều khiển cảm xúc thú vị. Xem chi tiết tại [discussion12](https://huggingface.co/microsoft/VibeVoice-1.5B/discussions/12).


## FAQ
#### Q1: Is this a pretrained model?
**A:** Có. Đây là mô hình pretrained, không có hậu huấn luyện hoặc tối ưu riêng cho benchmark cụ thể. Theo một nghĩa nào đó, điều này khiến VibeVoice linh hoạt và thú vị khi sử dụng.

#### Q2: Randomly trigger Sounds / Music / BGM.
**A:** Như bạn thấy trên trang demo, nhạc nền hoặc âm thanh có thể xuất hiện tự phát. Điều này có nghĩa chúng tôi không thể điều khiển trực tiếp việc chúng có được tạo hay không. Mô hình có tính nhận biết nội dung, và các âm thanh này được kích hoạt dựa trên văn bản đầu vào cùng voice prompt được chọn.

Một vài quan sát của chúng tôi:
*   Nếu voice prompt bạn dùng có nhạc nền, giọng nói sinh ra cũng dễ có nhạc nền hơn. (Mô hình Large khá ổn định và hiệu quả ở điểm này—hãy thử trên demo!)
*   Nếu voice prompt sạch (không BGM), nhưng văn bản đầu vào có các cụm mở đầu như "Welcome to," "Hello," hoặc "However," nhạc nền vẫn có thể xuất hiện.
*   Liên quan giọng người nói, dùng "Alice" từng tạo BGM ngẫu nhiên nhiều hơn các giọng khác (đã sửa).
*   Ở các tình huống khác, mô hình Large ổn định hơn và có xác suất tạo nhạc nền ngoài ý muốn thấp hơn.

Thực tế, chúng tôi chủ đích không khử nhiễu dữ liệu huấn luyện vì cho rằng việc BGM xuất hiện đúng thời điểm là một tính năng thú vị. Bạn có thể xem đó như một “easter egg” nhỏ chúng tôi để lại.

#### Q3: Text normalization?
**A:** Chúng tôi không thực hiện chuẩn hóa văn bản khi huấn luyện hoặc suy luận. Triết lý của chúng tôi là mô hình ngôn ngữ lớn nên có khả năng tự xử lý đầu vào người dùng phức tạp. Tuy nhiên, do bản chất dữ liệu huấn luyện, bạn vẫn có thể gặp một số trường hợp biên.

#### Q4: Singing Capability.
**A:** Dữ liệu huấn luyện của chúng tôi **không chứa dữ liệu âm nhạc**. Khả năng hát là năng lực nổi lên (emergent) của mô hình (nên đôi khi có thể lệch tông, kể cả với bài nổi tiếng như 'See You Again'). (Mô hình Large có xu hướng thể hiện điều này nhiều hơn bản 1.5B).

#### Q5: Some Chinese pronunciation errors.
**A:** Khối lượng dữ liệu tiếng Trung trong tập huấn luyện nhỏ hơn đáng kể so với tiếng Anh. Ngoài ra, một số ký tự đặc biệt (ví dụ dấu ngoặc kép tiếng Trung) đôi khi có thể gây lỗi phát âm.

#### Q6: Instability of cross-lingual transfer.
**A:** Mô hình có thể hiện khả năng chuyển giao liên ngôn ngữ mạnh, bao gồm giữ được accent, nhưng hiệu năng có thể chưa ổn định. Đây là năng lực nổi lên mà chúng tôi chưa tối ưu chuyên biệt. Có thể đạt kết quả tốt bằng cách lấy mẫu lặp lại nhiều lần.

## Risks and Limitations
## Rủi ro và giới hạn

Dù đã được tối ưu bằng nhiều kỹ thuật, mô hình vẫn có thể tạo đầu ra bất ngờ, thiên lệch, hoặc thiếu chính xác. VibeVoice kế thừa các thiên lệch, lỗi, hoặc thiếu sót từ mô hình nền của nó (cụ thể là Qwen2.5 1.5b trong bản phát hành này). Nguy cơ Deepfake và Thông tin sai lệch: Giọng nói tổng hợp chất lượng cao có thể bị lạm dụng để tạo nội dung âm thanh giả mạo thuyết phục nhằm mạo danh, lừa đảo, hoặc phát tán thông tin sai lệch. Người dùng cần bảo đảm transcript đáng tin cậy, kiểm tra độ chính xác nội dung, và tránh dùng nội dung sinh ra theo cách gây hiểu nhầm. Người dùng có trách nhiệm sử dụng nội dung sinh ra và triển khai mô hình một cách hợp pháp, tuân thủ đầy đủ mọi luật/quy định áp dụng tại khu vực liên quan. Khuyến nghị luôn công khai việc sử dụng AI khi chia sẻ nội dung do AI tạo.

Chỉ tiếng Anh và tiếng Trung: Transcript bằng ngôn ngữ khác có thể tạo đầu ra âm thanh không mong đợi.

Âm thanh không phải lời nói: Mô hình chỉ tập trung tổng hợp giọng nói, không xử lý nhiễu nền, nhạc, hoặc hiệu ứng âm thanh khác.

Giọng nói chồng lấn: Mô hình hiện tại không mô hình hóa hoặc sinh rõ ràng các đoạn lời nói chồng lấn trong hội thoại.

Chúng tôi không khuyến nghị dùng VibeVoice trong ứng dụng thương mại hoặc thực tế nếu chưa kiểm thử/phát triển thêm. Mô hình này chỉ dành cho mục đích nghiên cứu và phát triển. Vui lòng sử dụng có trách nhiệm.
