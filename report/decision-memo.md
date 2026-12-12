# Memo quyết định · Chatbot CSKH của Công ty A

**Gửi:** Trưởng phòng Vận hành, Công ty A · **Phạm vi:** chatbot nội bộ (GPT-4o, do vendor tích hợp) trên web và fanpage; 12 nhân viên trực chat; workflow W1, W2, W3. Chi tiết ở [dashboard v2](dashboard-v2.md).

## Quyết định: SỬA (đề xuất có điều kiện, chưa có dữ liệu pilot)

- Giữ bot cho **tra vận đơn và tồn kho**.
- **Dừng ngay** phần bot tự trả lời chính sách đổi trả, cho tới khi bot chỉ được trích nguyên văn thẻ chính sách đã duyệt và qua bộ 30 câu bẫy với 0 lỗi nghiêm trọng.
- **Tạm dừng hiển thị gợi ý tag hoàn hàng**, chuyển sang chạy bóng để đo.

Đây là đề xuất dựa trên quan sát. Chưa có kết quả đo chất lượng nào, nên memo không tuyên bố bot đạt hay không đạt. Riêng phần dừng chủ đề chính sách đã thỏa luật dừng số 1 của dashboard: M4 có ≥ 1 ca trong tuần, và đã quan sát được 2 ca.

## 1 · Triệu chứng và nguyên nhân

Nhân viên trực chat đang phải dọn hậu quả của các phiên bot làm hỏng. Ở W1, bot hứa điều kiện đổi trả rộng hơn chính sách (30 ngày thay vì 7 ngày; hàng sale được đổi). Ở W2, bot lặp "Xin lỗi, tôi chưa hiểu ý bạn" khi khách đã chửi thề mà không chuyển người. Hai nguyên nhân gốc:

- **A1 · Đầu ra bot không qua chuỗi kiểm soát nào.** Không có nguồn chính sách được duyệt, không có lớp chặn cam kết, không có vòng sửa lỗi có người nhận. Lỗi đi thẳng tới khách và lặp lại; hậu quả rơi vào nhân viên trực ca. Cùng cơ chế này khiến nhân viên bỏ hẳn tính năng gợi ý tag ở W3.
- **A2 · Bàn giao và thước đo xoay quanh tỷ lệ bot tự trả lời.** Bot chỉ chuyển khi khách bấm nút. Chỉ số duy nhất là "bot gánh khoảng 65% tin nhắn", và phiên bot làm hỏng vẫn có thể được tính vào con số đó.

## 2 · Bằng chứng và framework

**Bằng chứng:**
- Trong một tuần, có 2 ca khách mua hàng giảm 50% được bot báo đổi size thoải mái. Khi không đổi được, khách đăng bài trên hội nhóm và team phải chi quỹ hỗ trợ ship hai chiều (E2, quan sát, chưa đếm hệ thống).
- Bot trả lời "30 ngày" (E3).
- Bot không chuyển người dù khách chửi thề (E4).
- Vendor chỉ "ghi nhận chỉnh prompt", không có hạn hay người chịu trách nhiệm (E6).
- Nhân viên tắt gợi ý tag (E7).
- Ý kiến của nhân viên trực ca: "dọn bãi chiến trường bot bày ra" (E5).
- Dashboard hệ thống: khoảng 65% (E1). Đây là chỉ số sử dụng, định nghĩa chưa xác minh.

**Framework:**
- **Chuỗi kiểm soát tin cậy** cho thấy cả ba lớp trước, khi và sau đầu ra đều trống. Vì thế can thiệp là dựng đủ ba lớp, không chỉ "sửa prompt", việc mà vendor đã làm nhưng lỗi vẫn lặp.
- **Mollick** đổi ranh giới người–AI: mọi cam kết đổi, trả, hoàn, đền chuyển thành *Just Me*; tag W3 hạ xuống *Just Me* cho đến khi có số đo độ chính xác.
- **Không dùng ADKAR**, vì nhân viên vẫn tự tìm đến ChatGPT. Họ từ chối bot vì đầu ra kém, không phải vì thiếu kỹ năng, nên "đào tạo thêm" không xử lý được nguyên nhân.

## 3 · Can thiệp chính

| Gắn với | Thay đổi tại bước nào | Owner | Xong khi |
|---|---|---|---|
| A1 | W1: bot chỉ trả lời chính sách bằng **thẻ chính sách** có phiên bản; câu cam kết không có thẻ thì bị chặn và chuyển người. Nhân viên có **phương án hỗ trợ chuẩn** cho lỗi bot và tag `LOI_BOT`; vendor sửa trong 5 ngày làm việc. W3 chuyển sang chạy bóng. | TL (thẻ, QA), Trưởng phòng (duyệt), vendor (cấu hình) | 30 câu bẫy cho 0 lỗi nghiêm trọng; tag `LOI_BOT` chạy trong CRM |
| A2 | W2: bot **chuyển người theo tín hiệu** (2 lần "chưa hiểu", khách bực, đòi bồi thường hoặc báo lỗi thanh toán, hỏi điều kiện của một đơn cụ thể, bấm nút), kèm tóm tắt 5 trường. Báo cáo tuần đưa M1, M4, M2, M5 lên đầu; 65% (M7) chỉ để theo dõi. | TL (định nghĩa), vendor (cấu hình), Trưởng phòng (báo cáo) | 20/20 kịch bản chuyển đúng; báo cáo tuần đầu tiên theo mẫu mới |

## 4 · Căn cứ quyết định và điều kiện đổi quyết định

Các chỉ số từ M1 đến M6 đều `Chưa đo`, có kế hoạch lấy baseline trước ngày 14. M4 hiện là `Quan sát`, 2 ca/tuần. M7 là `Đã có`, khoảng 65%.

- **Dừng bot trả lời chính sách đến hết ngày 90** nếu ở chặng 31–60 luật dừng (M1 ≥ 1 lỗi nghiêm trọng/50 phiên, hoặc M4 ≥ 1 ca/tuần) kích hoạt 2 lần.
- **Dừng hẳn gợi ý tag** nếu tại ngày 90 M3 vẫn < 90% (hoặc có tag < 85%).
- **Tiếp tục** tại ngày 60 nếu M1 = 0 và M4 = 0 trong 4 tuần liên tiếp, M2 ≥ 95% và M5 đạt mục tiêu (đề xuất trung vị ≤ 3 phút, P90 ≤ 10 phút, chốt lại sau baseline).
- **Mở rộng** tại ngày 90 chỉ khi đủ điều kiện tiếp tục, đồng thời có SLA vendor bằng văn bản và KPI phòng đã đổi sang M1/M4/M5. Mỗi lần mở thêm một chủ đề.
- **Khi chỉ số trái chiều:** rủi ro (M1, M4) thắng tốc độ (M5, M6) và thắng tỷ lệ sử dụng (M7). Nếu 65% giảm xuống vì bot chuyển người nhiều hơn trong khi M1 và M4 đạt, đó vẫn là kết quả tốt.

## 5 · Việc tiếp theo

Ngày 0 đề xuất là 14/12/2026.

| Việc | Người làm | Hạn | Kiểm lại bằng |
|---|---|---|---|
| Tắt chủ đề chính sách khỏi bot; mọi câu đổi trả chuyển người | Trưởng phòng Vận hành ra lệnh, vendor thực hiện | 17/12/2026 | TL hỏi thử 5 câu chính sách trên web và fanpage, cả 5 đều chuyển người |
| Duyệt phương án hỗ trợ chuẩn cho lỗi bot; bật tag `LOI_BOT` và mã chi phí "lỗi bot" | Trưởng phòng Vận hành, TL | 21/12/2026 | Tag xuất hiện trong CRM; ca `LOI_BOT` đầu tiên xử lý không cần xin duyệt riêng |
| Xin vendor tài liệu cấu hình chính sách, quy tắc chuyển người và định nghĩa 65%; chấm baseline M1, M2 (100 + 100 phiên) | TL, 1 chuyên viên khiếu nại | 24/12/2026 | Bảng chấm đủ mẫu; hai người chấm thống nhất trên 20 phiên đầu |
| Viết và duyệt bộ thẻ chính sách; lấy baseline M4, M5, M6 | TL, Trưởng phòng duyệt | 28/12/2026 | Thẻ có số phiên bản và ngày duyệt; baseline ghi vào dashboard |
| Cấu hình thẻ, quy tắc tín hiệu, tóm tắt 5 trường; chạy 30 câu bẫy và 20 kịch bản chuyển người | Vendor, TL nghiệm thu | 04/01/2027 | 0 lỗi nghiêm trọng và 20/20 chuyển đúng. Không đạt thì giữ bot ở mức tra vận đơn và tồn kho |
| Rà mốc ngày 30 theo luật quyết định của dashboard | Trưởng phòng Vận hành | 13/01/2027 | So baseline với kết quả tuần theo mục 8 dashboard |

---

### Ghi chú sử dụng AI

- **Ai cung cấp gì:** người làm bài cung cấp toàn bộ tình huống, mô tả quy trình, quan sát và trích ý của đồng nghiệp (đã ẩn danh).
- **AI làm gì:** Claude Code (Claude Opus 5.5) dùng các nội dung trên để soạn cấu trúc dashboard và memo, chọn framework, đề xuất cách đo, ngưỡng và lộ trình.
- **AI không làm gì:** AI không tạo thêm số liệu, phỏng vấn hay log nào. Mọi số trong bài (15 người, 12 nhân viên trực, 65%, 2 ca/tuần, hàng giảm 50%, 7 và 30 ngày) đều lấy từ mô tả của người làm bài. Mọi mục tiêu và ngưỡng được ghi là đề xuất.
- **Đã kiểm lại:** mỗi `A#` có `M#` tương ứng trong Khối B; mỗi `M#` nhắc trong memo đều có trong dashboard; ngày tháng của lộ trình tính từ ngày 0 đã cộng đúng.
- **Người làm bài đã đọc lại:** đọc toàn bộ dashboard và memo, giữ nguyên chẩn đoán, các mục tiêu và ngưỡng đề xuất, và ngày 0.
