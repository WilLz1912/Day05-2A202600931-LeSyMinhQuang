# Workshop — Mổ App AI Thật

**Thời gian:** 35-45 phút  
**Hình thức:** cá nhân trước, chia sẻ theo nhóm sau  
**Output:** finding note + sketch `as-is / to-be`

Mục tiêu không phải chấm "UI đẹp hay xấu". Mục tiêu là dùng sản phẩm thật như một bài needfinding: tìm chỗ product gãy trong workflow thật, rồi viết finding đó thành quyết định product.

## 1. Chọn một sản phẩm để dùng thử

| Sản phẩm | AI feature | Cách truy cập |
|---|---|---|
| MoMo — Moni | Trợ thủ tài chính, phân tích chi tiêu, chatbot | App MoMo |
| Vietnam Airlines — NEO | Chatbot hỗ trợ vé, hành lý, khiếu nại | Website/Zalo VNA |
| V-App — V-AI | Trợ lý voice/text, gợi ý theo ngữ cảnh | App V-App |

**Chọn sản phẩm:** MoMo — Moni

## 2. Dùng thử: promise vs reality

Ghi nhanh:

- **Product hứa gì?**
    - Hỗ trợ quản lý chi tiêu: tự động theo dõi, phân tích chi tiêu cá nhân, lập ngân sách và giải thích các khái niệm tài chính bằng giao tiếp ngôn ngữ tự nhiên.
- **User nào được hứa sẽ được giúp?**
    - Người dùng MoMo muốn theo dõi và hiểu thói quen chi tiêu của mình thông qua giao tiếp trò chuyện nhanh gọn, không cần tự bấm lọc hoặc tra cứu thủ công trong lịch sử giao dịch.
- **Bạn kỳ vọng AI làm được task nào?**
    - Hiểu được các câu hỏi ngôn ngữ tự nhiên chứa từ chỉ thời gian linh hoạt (ví dụ: "tháng này", "tuần trước", "toàn bộ từ trước đến giờ", "từ đầu năm") để truy vấn cơ sở dữ liệu và đưa ra thống kê chi tiết tương ứng.
- **Khi dùng thật, điểm gãy xuất hiện ở đâu?**
    - Khi hỏi *"toàn bộ từ trước đến giờ thì sao"*, AI hiểu sai mốc thời gian (Time Entity) và chỉ đưa ra thống kê mặc định của tháng hiện tại (từ 01/06/2026 đến 03/06/2026 - chỉ có 3 ngày), trong khi thực tế hệ thống lưu trữ dữ liệu từ lâu hơn thế rất nhiều (từ 01/02/2024).
    - AI không hiển thị cảnh báo cho người dùng biết dữ liệu bị giới hạn hay hỏi lại để làm rõ, mà âm thầm đưa ra kết quả sai lệch so với mong muốn thực sự của người dùng.

**Evidence:**
- *Prompt/Input đã thử:* "toàn bộ từ trước đến giờ thì sao"
- *Hành vi quan sát được:* AI trả về tổng kết chi tiêu chỉ từ 01/06/2026 đến 03/06/2026 với số giao dịch là 1 và số tiền 134.775đ.
- *Prompt/Input chỉnh sửa:* "từ trước đến giờ cơ mà, k phải chỉ tháng này"
- *Hành vi quan sát được:* AI nhận diện lỗi và trả lời: "Hiện tại Moni chỉ hỗ trợ thống kê chi tiêu từ 01/02/2024 đến nay thôi nha Quang!" -> Cho thấy AI thực tế có dữ liệu từ 2024 nhưng trước đó không hiểu để truy vấn.
- *Screenshot minh chứng:* (Sẽ thêm ảnh chụp màn hình tương tác thực tế của user vào thư mục sau)

## 3. Vẽ 4 paths

| Path | Câu hỏi cần trả lời | Phân tích thực tế trên MoMo — Moni |
|---|---|---|
| **Happy** | Khi AI đúng và tự tin, user thấy gì? | User yêu cầu khoảng thời gian cụ thể (ví dụ: "tháng này", "tháng trước"). AI truy vấn đúng DB, trả về tổng số tiền đã chi, số giao dịch và trung bình mỗi ngày kèm lời khuyên tài chính ngắn gọn. |
| **Low-confidence** | Khi AI không chắc, hệ thống có hỏi lại, show options hoặc chuyển người không? | **Gãy:** Khi user hỏi mốc thời gian không chuẩn hóa ("từ trước đến nay", "toàn bộ"), AI không chắc chắn nhưng **không hỏi lại** mà tự động áp đặt khoảng thời gian mặc định (3 ngày đầu tháng hiện tại) mà không cảnh báo. |
| **Failure** | Khi AI sai, user biết bằng cách nào và sửa thế nào? | AI đưa ra thống kê không chính xác với ý định (chỉ hiển thị 3 ngày thay vì toàn bộ lịch sử). User phát hiện bằng cách nhìn vào khoảng ngày báo cáo (01/06 - 03/06) và nhận ra con số chi tiêu quá nhỏ so với thực tế của họ. User phải chủ động nhắn câu chỉnh sửa. |
| **Correction** | Khi user sửa, correction có được lưu/log/học lại không hay biến mất? | Khi user chỉnh sửa bằng câu: *"từ trước đến giờ cơ mà, k phải chỉ tháng này"*, AI phản hồi giải thích giới hạn kỹ thuật (chỉ lưu từ 01/02/2024 đến nay). Tuy nhiên, hệ thống không tự động thực hiện lại truy vấn lịch sử từ 01/02/2024 luôn mà bắt người dùng phải đưa ra câu lệnh cụ thể tiếp theo (biến mất ngữ cảnh). |

## 4. Viết finding thành quyết định

```text
Khi user hỏi truy vấn chi tiêu với cụm từ thời gian rộng/mơ hồ như "toàn bộ từ trước đến giờ",
AI hiểu sai mốc thời gian mong muốn và tự động fallback về tháng hiện hành mà không thông báo,
hậu quả là user nhận được thống kê thiếu hụt dữ liệu nghiêm trọng mà không biết nguyên nhân.
Lỗi thuộc layer Intent / Entity Extraction + UX Recovery.
Nên sửa bằng:
1. UX Fallback: Nếu không chắc chắn mốc thời gian, hiển thị câu hỏi làm rõ (Low-confidence path): "Bạn muốn xem chi tiêu từ trước đến nay (từ 01/02/2024) hay khoảng thời gian nào khác?"
2. System Prompt: Cấu hình Time Entity Parser nhận diện các từ khóa "toàn bộ", "từ trước đến giờ", "lịch sử" thành mốc thời gian từ ngày khởi tạo tài khoản (hoặc giới hạn hệ thống 01/02/2024) đến hiện tại.
3. UI Transparency: Luôn ghi chú rõ ràng khoảng thời gian lấy dữ liệu bên dưới con số tổng kết để tránh hiểu lầm.
```

## 5. Sketch as-is / to-be

### AS-IS Flow (Hiện tại - Có điểm gãy)
```text
[User] "toàn bộ từ trước đến giờ thì sao"
   │
   ▼
[AI Parser] ──► Không nhận diện được thực thể "toàn bộ từ trước đến giờ"
   │
   ├─► (Silent Fallback) Tự chọn khoảng thời gian mặc định: Tháng hiện tại (01/06 - 03/06)
   ▼
[AI Response] "đây là tổng kết chi tiêu từ 01/06/2026 đến 03/06/2026: 134.775đ" (Thiếu dữ liệu nghiêm trọng)
   │
   ▼
[User phát hiện lỗi và phản hồi] "từ trước đến giờ cơ mà, k phải chỉ tháng này"
   │
   ▼
[AI Response] "Hiện tại Moni chỉ hỗ trợ thống kê chi tiêu từ 01/02/2024..." (Giải thích muộn, bắt user hỏi lại)
```

### TO-BE Flow (Đề xuất tối ưu)
```text
[User] "toàn bộ từ trước đến giờ thì sao"
   │
   ▼
[AI Parser] ──► Nhận diện cụm "toàn bộ từ trước đến giờ" -> Intent: Xem lịch sử tối đa
   │
   ├─► Hệ thống xác định biên giới hạn dữ liệu tối đa là từ 01/02/2024
   ▼
[AI Response]
"Quang ơi, đây là tổng kết chi tiêu của bạn từ mốc xa nhất Moni hỗ trợ (01/02/2024) đến nay nhé:
- Tổng số tiền: X.XXX.XXX đ
(Lưu ý: Moni hỗ trợ dữ liệu từ 01/02/2024)"
   │
   ▼
(Nếu AI vẫn không tự tin về mốc thời gian):
[AI Response - Low-confidence Path Option]
"Bạn muốn xem toàn bộ chi tiêu từ trước đến nay (tính từ 01/02/2024) hay chỉ trong tháng này?"
 └──► [Button 1: Xem từ 01/02/2024]
 └──► [Button 2: Xem tháng này]
```

## 6. Tự kiểm trước khi nộp

- [x] Có ít nhất 1 screenshot hoặc observation cụ thể (Sẽ đính kèm ảnh của Quang gửi).
- [x] Có đủ 4 paths hoặc nói rõ path nào chưa có trong product.
- [x] Finding được viết thành product decision, không chỉ là nhận xét.
- [x] Sketch có as-is và to-be.
- [x] Có một câu nói rõ finding này sẽ đổi gì trong SPEC.

*Thay đổi này trong SPEC: Cần thêm phần mô tả các Rule xử lý Time Entity mơ hồ và thiết kế thêm UI cho low-confidence path dạng nút chọn nhanh các khoảng thời gian thay thế.*
