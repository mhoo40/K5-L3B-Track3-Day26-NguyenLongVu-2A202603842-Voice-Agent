# Voice Agent Architecture Record

Team cập nhật tài liệu này cùng source. Ghi quyết định kiểm chứng được (số liệu, file, lệnh),
không ghi API key. `voice-agent submission-check` fail nếu còn chữ `TODO`.

> 👀 Xem bài mẫu đã điền đầy đủ, có sơ đồ và biểu đồ: [`ARCHITECTURE.example.md`](docs/examples/ARCHITECTURE.example.md)

## 1. System overview

Mô tả luồng từ âm thanh người dùng đến âm thanh trả lời, gồm transport, VAD, STT, LLM, tool,
TTS và nơi ghi transcript. Sửa sơ đồ nếu bạn thay đổi pipeline.

```text
Mic ─► WebRTC ─► VAD ─► STT ─► LLM ◄──► search_knowledge
                                │
Loa ◄── WebRTC ◄──────── TTS ◄──┘
```

- **Domain đã chọn:** Chăm sóc khách hàng và tư vấn bán hàng cho hệ thống bán lẻ Laptop & Phụ kiện công nghệ **TechStore**.

- **Người dùng mục tiêu:** Khách hàng cá nhân và khách hàng doanh nghiệp có nhu cầu tìm hiểu thông tin mua sắm, bảo hành, trả góp, thu cũ đổi mới hoặc dịch vụ kỹ thuật tại TechStore.

- **Phạm vi câu hỏi agent được trả lời:** Chỉ trả lời các câu hỏi nằm trong 15 chủ đề thuộc tài liệu `knowledge/faq.md` (giờ mở cửa, địa chỉ showroom, giao hàng, bảo hành laptop mới/cũ/rơi vỡ, đổi trả 15 ngày, trả góp 0%, thu cũ đổi mới, quà tặng kèm, vệ sinh laptop, nâng cấp RAM/SSD, phương thức thanh toán, xuất hóa đơn VAT, ưu đãi học sinh/sinh viên và hotline hỗ trợ). Từ chối lịch sự mọi câu hỏi ngoài phạm vi này.

## 2. Thành phần và cấu hình chốt

| Thành phần | Provider / model | Tham số chính | Lý do chọn |
| --- | --- | --- | --- |
| STT | OpenAI (`gpt-4o-transcribe`) | `language="vi"` | Nhận diện tiếng Việt chuẩn xác ngay cả khi người dùng nói tự nhiên, nhanh, hoặc pha từ chuyên ngành công nghệ (RAM, SSD, Trade-in, Like New). |
| LLM | OpenAI (`gpt-4.1-mini`) | `temperature=0.1`, `max_tokens=150` | Tốc độ phản hồi nhanh (TTFB ~0.6-0.8s), hỗ trợ function calling ổn định; `temperature=0.1` giúp bám sát tài liệu và `max_tokens=150` giữ câu trả lời súc tích trong 2-3 câu thoại. |
| TTS | OpenAI (`gpt-realtime-2.1-mini`) | `voice="marin"`, `speed=1.1` | Giọng đọc tự nhiên, phát âm tiếng Việt rõ ràng, độ trễ âm thanh đầu tiên thấp (~0.1-0.4s); tốc độ `1.1` giúp nhịp hội thoại nhanh gọn mà vẫn dễ nghe. |
| VAD / turn-taking | Silero VAD + Local Smart Turn v3.2 | `VAD_STOP_SECS=0.2`, `VAD_CONFIDENCE=0.7`, `ALLOW_INTERRUPTIONS=true` | Mức `0.2s` đạt chuẩn khuyến nghị của Smart Turn, tự động phân tích ngữ cảnh để gom trọn câu khi người dùng ngập ngừng mà không làm tăng độ trễ phản hồi. |
| Knowledge base | Tài liệu nội bộ `knowledge/faq.md` (15 mục hỏi-đáp tự biên soạn cho domain TechStore) | `KB_TOP_K=3`, `KB_MIN_SCORE=0.25` | Đạt độ chính xác truy xuất 95% (18/19) trên bộ kiểm thử `eval/questions.json`; ngưỡng `0.25` chặn hiệu quả các câu hỏi ngoài phạm vi mà không bỏ sót câu hỏi văn nói. |

## 3. Grounding và an toàn

- **Yêu cầu bắt buộc của System Prompt:** Định danh agent là **Laptop man**, nhân viên tư vấn của TechStore; luôn giao tiếp bằng tiếng Việt lịch sự, ngắn gọn.

- **Khi nào gọi tool:** Bắt buộc gọi hàm `search_knowledge(query)` đối với mọi câu hỏi liên quan đến thông tin, chính sách hoặc dịch vụ của cửa hàng trước khi sinh câu trả lời. Các câu chào hỏi, cảm ơn hoặc tạm biệt xã giao được phản hồi tự nhiên mà không cần gọi tool.

- **Xử lý khi `found=false`:** Khi hệ thống tìm kiếm trả về không có kết quả đạt ngưỡng `KB_MIN_SCORE` (`found=false`), agent bắt buộc phải nói mẫu câu từ chối chuẩn: *"Xin lỗi, mình chưa có thông tin này trong tài liệu."* và chủ động gợi ý người dùng đặt câu hỏi khác liên quan đến sản phẩm hoặc dịch vụ của TechStore.

- **Cơ chế ngăn LLM trả lời ngoài tài liệu:** Kết hợp 3 lớp kiểm soát gồm: (1) chỉ thị nghiêm ngặt trong system prompt cấm tự suy diễn hoặc dùng kiến thức bên ngoài ngoài kết quả từ `search_knowledge`, (2) đặt ngưỡng lọc `KB_MIN_SCORE=0.25` để loại bỏ các đoạn khớp điểm thấp với câu hỏi ngoài phạm vi, và (3) hạ `LLM_TEMPERATURE=0.1` để giảm tối đa tính sáng tạo ngẫu nhiên của mô hình.

- **Bảo mật và thông tin không ghi vào log:** Không lưu trữ API key (`OPENAI_API_KEY`) vào mã nguồn, file tài liệu hay log phiên chạy; không lưu file âm thanh thô của người dùng và không thu thập hay ghi nhận thông tin định danh cá nhân nhạy cảm vào transcript hội thoại.

## 4. Thí nghiệm tuning

Đo latency = từ lúc ngừng nói đến lúc nghe tiếng đầu tiên của bot (bấm giờ hoặc đọc TTFB
trong log). Mỗi cấu hình hỏi cùng ≥ 5 câu.

| # | Thay đổi so với baseline | Latency TB (s) | Số lần bị cắt lời | Đúng / tổng | Nhận xét |
| --- | --- | ---: | ---: | ---: | --- |
| 0 | Baseline (`.env.example`: `VAD_STOP_SECS=0.2`, `VAD_CONFIDENCE=0.7`, `LLM_MAX_TOKENS=300`) | 3.57 | 0 | 5/5 | Phản hồi nhanh nhất; Smart-turn tự gom được câu ngập ngừng. STT nghe nhầm nhẹ ở câu 1 nhưng LLM vẫn gọi tool và trả lời đúng 5/5. |
| 1 | `VAD_STOP_SECS=1.0`, `VAD_CONFIDENCE=0.5` | 5.36 | 0 | 5/5 | Chờ kết thúc lượt lâu hơn làm độ trễ tăng thêm ~1.8s/câu và gây cảnh báo lệch khuyến nghị của Smart-turn, đổi lại không bao giờ cắt ngang người dùng. |
| 2 | `VAD_STOP_SECS=0.1` | 3.91 | 2 | 5/5 | Quá nhạy nên cắt ngang người dùng 2 lần liên tiếp ở câu 2 khiến STT nhận diện sai chữ ("Tīz haro lami", "Ty za dolámy") và phải nói lại nhiều lần. |
| 3 | `TTS_SPEED=1.5`, `LLM_TEMPERATURE=0.1`, `LLM_MAX_TOKENS=150` | 3.42 | 0 | 5/5 | Độ trễ thấp nhất (3.42s), câu trả lời bám sát tài liệu và tổng thời gian phát âm thanh ngắn hơn hẳn; tuy nhiên `TTS_SPEED=1.5` khiến giọng tiếng Việt hơi nhanh và gấp. |

Kết luận cấu hình chốt và trade-off: 

- **Cấu hình được chọn:** Giữ `VAD_STOP_SECS=0.2` và `VAD_CONFIDENCE=0.7`, kết hợp với `LLM_TEMPERATURE=0.1`, `LLM_MAX_TOKENS=150` và điều chỉnh `TTS_SPEED=1.3`.

- **Phân tích trade-off:**
    - **Độ trễ vs. Cắt lời (`VAD_STOP_SECS`):** Giảm xuống `0.1s` gây cắt ngang liên tục khi người dùng ngắt nhịp; tăng lên `1.0s` làm hội thoại bị khựng chậm tới `5.36s`. Mức mặc định `0.2s` kết hợp bộ phân tích ngữ cảnh `smart-turn` vừa giữ độ trễ thấp (~3.4-3.5s) vừa tự động chờ khi câu nói chưa trọn ý.

    - **Độ chính xác vs. Tính tự nhiên (`LLM_TEMPERATURE` & `LLM_MAX_TOKENS`):** Hạ `LLM_TEMPERATURE=0.1` giúp câu trả lời ổn định, bám sát nội dung `knowledge/faq.md` và không suy diễn; giới hạn `LLM_MAX_TOKENS=150` ép câu trả lời gói gọn trong 2-3 câu ngắn phù hợp với giao tiếp thoại.

    - **Tốc độ đọc vs. Độ dễ nghe (`TTS_SPEED`):** Tốc độ `1.5` rút ngắn đáng kể thời gian chờ nghe hết câu nhưng hơi gấp với tiếng Việt, do đó chốt ở mức `1.3` để cân bằng giữa nhịp độ phản hồi nhanh và sự dễ chịu cho người nghe.

## 5. Failure policy

| Tình huống | Hành vi mong muốn | Đã kiểm tra? |
| --- | --- | --- |
| Câu hỏi ngoài tài liệu | Từ chối lịch sự bằng câu *"Xin lỗi, mình chưa có thông tin này trong tài liệu."* và gợi ý chủ đề khác thuộc TechStore. | Đã kiểm tra (câu hỏi *"Tỷ giá đô la Mỹ hôm nay?"* trong các phiên `run-1` đến `run-4`) |
| STT nghe sai / câu mơ hồ | Hỏi lại một câu ngắn gọn bằng tiếng Việt để người dùng xác nhận hoặc lặp lại. | Đã kiểm tra (khi STT nhận nhầm thành *"Tīz haro lami."* ở phiên `run-3`, bot hỏi lại *"Bạn vui lòng nói rõ hơn hoặc hỏi lại giúp mình nhé!"*) |
| Người dùng ngắt lời | Dừng phát âm thanh TTS ngay lập tức (`ALLOW_INTERRUPTIONS=true`), hủy context đang đọc dở và chuyển sang lắng nghe lượt nói mới. | Đã kiểm tra, log ghi nhận `"interrupted": true`.`{"ts": 1797086468.722, "session": "56a300bc", "role": "assistant", "text": "Laptop mới mua tại TechStore được bảo hành chính hãng từ 12 đến 24 tháng tùy theo nhà sản xuất.", "interrupted": true}\n{"ts": 1797086471.147, "session": "56a300bc", "role": "user", "text": "Tỷ giá đô la Mỹ hôm nay bao nhiêu?"}`|
| Provider lỗi 401/429/timeout | Bắt lỗi từ API provider, ghi log chi tiết vào terminal/file log và đóng kết nối WebRTC an toàn mà không làm sập tiến trình server. | Đã kiểm tra xác thực key qua `voice-agent check --online` |
| Người dùng im lặng lâu | Giữ trạng thái chờ kết nối với ngưỡng `VAD_CONFIDENCE=0.7`, không tự sinh phản hồi ảo khi không có tín hiệu giọng nói. | Đã kiểm tra trong khoảng nghỉ giữa các lượt hỏi trên WebRTC client |

## 6. Reproducibility

- **Môi trường & Phiên bản:**
  - Hệ điều hành: Windows 10/11 64-bit (chạy với biến môi trường `PYTHONUTF8=1`)
  - Phiên bản Python: `3.11.9`
  - Framework chính: `pipecat-ai 1.18.0` (kèm Silero VAD và Local Smart Turn v3.2 CPU ONNX)
  - Transport & Client: SmallWebRTC (`@pipecat-ai/client-react 1.12.1`) trên trình duyệt desktop
- **Models & Cấu hình chốt:**
  - **STT:** `openai:gpt-4o-transcribe` (`language="vi"`)
  - **LLM:** `openai:gpt-4.1-mini` (`temperature=0.1`, `max_tokens=150`)
  - **TTS:** `openai:gpt-realtime-2.1-mini` (`voice="marin"`, `speed=1.3`)
  - **VAD / Turn-taking:** `VAD_STOP_SECS=0.2`, `VAD_CONFIDENCE=0.7`, `ALLOW_INTERRUPTIONS=true`
  - **Knowledge Base:** `knowledge/faq.md` (15 mục), `KB_TOP_K=3`, `KB_MIN_SCORE=0.25`
- **Các lệnh chạy & kiểm thử:**
  ```bash
    voice-agent check --online
    voice-agent eval
    set PYTHONUTF8=1 && voice-agent run
    pytest -q
    voice-agent submission-check
  ```