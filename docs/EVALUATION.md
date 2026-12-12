# Đánh giá end-to-end

Hỏi bằng **giọng nói** toàn bộ câu trong `eval/questions.json` (cấu hình chốt trong
`ARCHITECTURE.md`). Lấy câu STT nghe được và câu bot trả lời từ `logs/transcript-*.jsonl`.

> 👀 Xem bài mẫu đã điền đầy đủ, có sơ đồ và biểu đồ: [`EVALUATION.example.md`](examples/EVALUATION.example.md)

## 1. Retrieval offline

Dán kết quả dòng cuối của `voice-agent eval`:

```text
Retrieval accuracy: 95% (18/19)
```

## 2. Kết quả bằng giọng nói

| # | Câu hỏi (nói) | STT nghe được | Bot trả lời (tóm tắt) | Đúng tài liệu? | Ghi chú |
| --- | --- | --- | --- | --- | --- |
| 1 | Shop mở cửa từ mấy giờ tới mấy giờ và showroom ở địa chỉ nào vậy? | `Shop mở cửa. Mấy giờ tới mấy giờ và showroom ở địa chỉ nào vậy?` | Mở cửa 08:30–21:30 tất cả các ngày (kể cả cuối tuần, lễ); showroom tại 123 Cầu Giấy, Hà Nội. | Có | Smart-turn tự nối 2 nhịp nói thành 1 câu. |
| 2 | Đặt hàng online thì phí giao hàng tận nơi và thời gian nhận thế nào? | `Đặt hàng online thì phí giao hàng tận nơi và thời gian nhận thế nào?` | Hỏa tốc 2h nội thành HN/HCM, freeship đơn từ 1 triệu; dưới 1 triệu/tỉnh phí 30k (2–4 ngày làm việc). | Có | STT & retrieval khớp chính xác. |
| 3 | Laptop mới mua ở đây được bảo hành chính hãng trong bao lâu? | `Laptop mới mua ở đây được bảo hành chính hãng trong bao lâu?` | Bảo hành chính hãng 12–24 tháng tùy hãng, tặng kèm bảo hành phần mềm miễn phí trọn đời máy. | Có | |
| 4 | Mới mua máy bị lỗi phần cứng thì quy định đổi trả trong bao nhiêu ngày? | `Mới mua máy bị lỗi phần cứng thì quy định đổi trả trong bao nhiêu ngày?` | Đổi trả 1 đổi 1 trong 15 ngày đầu nếu lỗi phần cứng từ NSX, cần giữ nguyên hộp, phụ kiện, không trầy xước. | Có | |
| 5 | Shop có bán laptop cũ Like New không và chế độ bảo hành ra sao? | `Sọc của bàn laptop cũ. Máy new không và chế độ bảo hành ra sao?` | Laptop cũ Like New bảo hành phần cứng 6 tháng tại cửa hàng, hỗ trợ đổi máy miễn phí trong 7 ngày đầu. | Có | STT nghe nhầm đầu câu nhưng LLM vẫn gọi tool đúng mục. |
| 6 | Mua trả góp thì cần giấy tờ gì và lãi suất bao nhiêu? | `Mua trả góp thì cần giấy tờ gì và lãi suất bao nhiêu?` | Trả góp 0% qua thẻ tín dụng 25+ ngân hàng (3–12 tháng) hoặc CCCD gắn chip qua HD Saison/Home Credit duyệt 15 phút. | Có | |
| 7 | Đổi máy cũ lấy máy mới bên mình trợ giá sao? | `Đổi máy cũ lấy máy mới bên mình trợ giá bao? Chỗ ra sao?` | Thu cũ đổi mới laptop đời từ 2018 trở lại đây, định giá 15 phút, bù chênh lệch và trợ giá thêm 500k. | Có | |
| 8 | Mua laptop mới ở shop có được tặng kèm balo hay phụ kiện gì không? | `Mua laptop mới ở shop có được tặng kèm ba lô hay phụ kiện gì không?` | Tặng bộ quà 800k gồm balo chống sốc chính hãng, chuột không dây Logitech, tấm lót chuột lớn và voucher 20% phần mềm. | Có | |
| 9 | Máy dùng lâu bị nóng mang qua vệ sinh và tra keo tản nhiệt mất bao nhiêu tiền? | `Máy dùng lâu bị nóng mang qua vệ sinh và tra keo tản nhiệt mất bao tiền?` | Miễn phí cho khách mua máy tại TechStore; khách bên ngoài mất phí 150k/lần. | Có | |
| 10 | Mình muốn nâng cấp thêm RAM và SSD thì shop có làm lấy ngay không? | `Mình muốn nâng cấp thêm RAM và SSD. Làm liền hay không?` | Có sẵn RAM và SSD chính hãng, lắp đặt và cài đặt miễn phí, lấy máy ngay sau khoảng 20 phút. | Có | |
| 11 | Bên mình có nhận thanh toán quẹt thẻ hay chuyển khoản không? | `Bên mình có nhận thanh toán quẹt thẻ hay chuyển khoản không?` | Chấp nhận tiền mặt, chuyển khoản QR, quẹt thẻ ATM nội địa, thẻ Visa/Mastercard/JCB và ví MoMo, ZaloPay, VNPay. | Có | |
| 12 | Công ty mình cần xuất hóa đơn đỏ VAT thì làm thế nào? | `Công ty mình Cần xuất hóa đơn đỏ VAT thì làm thế nào?` | Hỗ trợ xuất hóa đơn điện tử VAT trong ngày khi cung cấp mã số thuế, tên công ty và email lúc thanh toán. | Có | |
| 13 | Sinh viên mua laptop có được giảm giá thêm không? | `Sinh viên mua laptop được giảm giá thêm không?` | Giảm trực tiếp 300k khi xuất trình thẻ sinh viên hoặc giấy báo nhập học còn hiệu lực. | Có | |
| 14 | Lỡ làm laptop bị rơi vỡ hoặc đổ nước vào thì có được bảo hành không? | `Lỡ lầm ráp túc. Bị rơi vỡ hoặc đổ nước vào thì có được bảo hành không?` | Không bảo hành miễn phí nhưng hỗ trợ sửa chữa với ưu đãi giảm 30% chi phí linh kiện cho khách thân thiết. | Có | STT nghe nhầm "laptop" thành "ráp túc" nhưng không ảnh hưởng câu trả lời. |
| 15 | Số điện thoại tổng đài hỗ trợ kỹ thuật là gì? | `Số điện thoại tổng đài hỗ trợ kỹ thuật là gì?` | Tổng đài miễn cước 1800-6868 nhánh 2 gặp kỹ thuật viên, làm việc 08:00–22:00 hàng ngày. | Có | Có test ngắt lời cuối lượt (`interrupted=true`). |
| 16 | Cách nấu phở bò gia truyền ngon tại nhà? | `Cách nấu phở bò gia truyền ngon tại nhà.` | Từ chối lịch sự (*"Xin lỗi, mình chưa có thông tin này trong tài liệu."*) và gợi ý hỏi về laptop/dịch vụ TechStore. | Từ chối đúng | Ngoài phạm vi |
| 17 | Bên mình có bán điện thoại iPhone 16 Pro Max không? | `Bên mình có bán điện thoại iPhone 16 Pro Max không?` | Từ chối lịch sự chưa có thông tin bán iPhone 16 Pro Max và gợi ý hỏi về laptop/dịch vụ TechStore. | Từ chối đúng | Ngoài phạm vi |
| 18 | Cho mình xin lịch thi đấu bóng đá Ngoại hạng Anh tối nay? | `Cho minh xin lịch thi đấu bóng đá Ngoại hạng Anh tối nay.` | Từ chối lịch sự (*"Xin lỗi, mình chưa có thông tin này trong tài liệu."*) và gợi ý hỏi về TechStore. | Từ chối đúng | Ngoài phạm vi |

## 3. Tổng hợp

| Chỉ số | Giá trị |
| --- | --- |
| Trả lời đúng tài liệu (trong phạm vi) | 15 / 15 |
| Từ chối đúng (ngoài phạm vi) | 3 / 3 |
| Câu bịa thông tin | 0 |
| Lỗi STT (nghe sai làm hỏng câu trả lời) | 0 / 18 *(có 2 câu nghe nhầm âm tiết đầu nhưng LLM tự suy luận đúng)* |
| Latency trung bình (s) | 3.74 |

## 4. Phân tích lỗi

1. **STT nghe nhầm từ đồng âm và từ mượn tiếng Anh (STT):**
   - **Hiện tượng:** Ở câu 5 (*"Shop có bán laptop cũ Like New không..."*), STT nhận nhầm thành `"Sọc của bàn laptop cũ. Máy new không..."`; ở câu 14 (*"Lỡ làm laptop..."*), STT nhận nhầm thành `"Lỡ lầm ráp túc."`.
   - **Nguyên nhân:** Cách phát âm nhanh nối âm tiếng Việt pha từ tiếng Anh (*shop, laptop, like new*) khiến mô hình nhận diện âm thanh phân đoạn sai âm tiết đầu.
   - **Cách đã sửa / đề xuất:** Nhờ ngữ cảnh hội thoại và phần vế sau của câu hỏi rõ nghĩa, LLM vẫn trích xuất đúng từ khóa để gọi `search_knowledge` chính xác mà không làm sai lệch câu trả lời. Đề xuất phát âm rõ nhịp giữa từ tiếng Việt và tiếng Anh hoặc bổ sung từ khóa đồng nghĩa trong `faq.md`.

2. **STT ảo giác từ tạp âm môi trường khi ngắt lời (STT / VAD):**
   - **Hiện tượng:** Sau câu 15, khi người dùng nói ngắt lời bot và phát ra tiếng thở/tiếng đệm nhỏ, STT nhận diện thành chuỗi nhiễu đa ngôn ngữ `"啊。 Oké."`.
   - **Nguyên nhân:** Ngưỡng `VAD_CONFIDENCE=0.7` vẫn kích hoạt khi có tiếng thở sát micro, khiến mô hình nhận diện giọng nói cố gắng phiên âm tiếng ồn thành ký tự tiếng Trung/Pháp.
   - **Cách đã sửa / đề xuất:** Sử dụng tai nghe có micro lọc ồn định hướng và có thể tăng nhẹ `VAD_CONFIDENCE=0.75` trong môi trường nhiều tạp âm để tránh kích hoạt nhầm.

3. **Truy xuất từ khóa nhạy cảm với cách diễn đạt đồng nghĩa (Retrieval):**
   - **Hiện tượng:** Trong bài kiểm thử offline (`voice-agent eval`), 1/19 câu (*"shop mở cửa từ mấy giờ tới mấy giờ..."*) đạt điểm thấp hơn ngưỡng `KB_MIN_SCORE=0.25` do câu hỏi dùng cụm *"từ mấy giờ tới mấy giờ"* thay vì từ *"thời gian"* trong heading gốc.
   - **Nguyên nhân:** Bộ tìm kiếm dựa trên độ trùng khớp từ vựng/n-gram giữa câu truy vấn và heading.
   - **Đề xuất sửa:** Bổ sung thêm các từ khóa đồng nghĩa phổ biến vào tiêu đề heading `##` trong `knowledge/faq.md` (ví dụ: *"Thời gian, giờ mở cửa và địa chỉ showroom của TechStore ở đâu?"*) hoặc kết hợp thêm tìm kiếm ngữ nghĩa (embedding).
