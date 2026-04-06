# Ngày 1 — Bài Tập & Phản Ánh
## Nền Tảng LLM API | Phiếu Thực Hành

**Thời lượng:** 1:30 giờ  
**Cấu trúc:** Lập trình cốt lõi (60 phút) → Bài tập mở rộng (30 phút)

---

## Phần 1 — Lập Trình Cốt Lõi (0:00–1:00)

Chạy các ví dụ trong Google Colab tại: https://colab.research.google.com/drive/172zCiXpLr1FEXMRCAbmZoqTrKiSkUERm?usp=sharing

Triển khai tất cả TODO trong `template.py`. Chạy `pytest tests/` để kiểm tra tiến độ.

**Điểm kiểm tra:** Sau khi hoàn thành 4 nhiệm vụ, chạy:
```bash
python template.py
```
Bạn sẽ thấy output so sánh phản hồi của GPT-4o và GPT-4o-mini.

---

## Phần 2 — Bài Tập Mở Rộng (1:00–1:30)

### Bài tập 2.1 — Độ Nhạy Của Temperature
Gọi `call_openai` với các giá trị temperature 0.0, 0.5, 1.0 và 1.5 sử dụng prompt **"Hãy kể cho tôi một sự thật thú vị về Việt Nam."**

**Bạn nhận thấy quy luật gì qua bốn phản hồi?** (2–3 câu)
> Tempurature cao hơn sẽ cho câu trả lời ngẫu nhiên hơn. Ở 0.0, mọi câu trả lời đều như nhau, từ  0.5 - 1.5 thì những câu trả lời sáng tạo hơn nhưng kém chính xác.

**Bạn sẽ đặt temperature bao nhiêu cho chatbot hỗ trợ khách hàng, và tại sao?**
> Đặt khoảng từ 0.1 - 0.5 để cho câu trả lời theo quy chuẩn, nhưng vừa sáng tạo để tăng trải nghiệm người dùng

---

### Bài tập 2.2 — Đánh Đổi Chi Phí
Xem xét kịch bản: 10.000 người dùng hoạt động mỗi ngày, mỗi người thực hiện 3 lần gọi API, mỗi lần trung bình ~350 token.

**Ước tính xem GPT-4o đắt hơn GPT-4o-mini bao nhiêu lần cho workload này:**
> Tổng gọi API/ ngày: 00.000
=> Tổng token: 10.500.000
=> Chi phí GPT-4o/ngày: 105$, chi phí GPT-4o-mini: 6.30$
=> GPT-4o đắt hơn ~ 17 lần

**Mô tả một trường hợp mà chi phí cao hơn của GPT-4o là xứng đáng, và một trường hợp GPT-4o-mini là lựa chọn tốt hơn:**
> *Câu trả lời của bạn*
- Trường hợp GPT-4o là xứng đáng:
    "Người dùng VIP, có nhu cầu sử dụng những dịch vụ tư vấn chuyên sâu, chi tiết về sản phẩm khách hàng => Ít user nhưng user tương tác nhiều => Lợi nhuận cao"
- Trường hợp GPT-4o-mini là xứng đáng:
    "Hệ thống nhiều người dùng như thương mại điện tử, chatbot đơn giản tư vấn FAQ, ... => ít tác vụ chuyên sâu và phục vụ cho lượng lớn user"

### Bài tập 2.3 — Trải Nghiệm Người Dùng với Streaming
**Streaming quan trọng nhất trong trường hợp nào, và khi nào thì non-streaming lại phù hợp hơn?** (1 đoạn văn)
> Không stream: Phù hợp cho các tác vụ chạy ngầm (background tasks), phân tích dữ liệu hàng loạt, nơi không có người dùng ngồi đợi.
Có stream: Bắt buộc cho các ứng dụng Chatbot để giữ chân người dùng, người dùng thấy kết quả từng chút một, sẽ kiên nhẫn chờ kết quả.

## Danh Sách Kiểm Tra Nộp Bài
- [x] Tất cả tests pass: `pytest tests/ -v`
- [x] `call_openai` đã triển khai và kiểm thử
- [x] `call_openai_mini` đã triển khai và kiểm thử
- [x] `compare_models` đã triển khai và kiểm thử
- [x] `streaming_chatbot` đã triển khai và kiểm thử
- [x] `retry_with_backoff` đã triển khai và kiểm thử
- [x] `batch_compare` đã triển khai và kiểm thử
- [x] `format_comparison_table` đã triển khai và kiểm thử
- [x] `exercises.md` đã điền đầy đủ
- [x] Sao chép bài làm vào folder `solution` và đặt tên theo quy định 
