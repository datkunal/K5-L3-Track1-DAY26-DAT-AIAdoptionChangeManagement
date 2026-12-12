# K5 · L3 · Track 1 · Day26 · AI Adoption & Change Management

> **Bài nộp nhóm DAT** · Tình huống: chatbot CSKH (GPT-4o tích hợp qua vendor) tại Công ty A, đã ẩn danh · Quyết định: **SỬA**, đề xuất có điều kiện
>
> - [Dashboard Hành Động v2](report/dashboard-v2.md)
> - [Memo quyết định](report/decision-memo.md)
> - [TEAM.md](TEAM.md)
>
> **Ghi chú nộp muộn:** Em xin phép báo bài được hoàn thành sau hạn 23:59 ngày 12/12/2026. Trong hai ngày vừa qua, buổi sáng em đi thi cuối kỳ ở trường Đại học Kinh tế Quốc dân (NEU), lại bị ốm do thời tiết thay đổi, nên em làm bài sau. Các tệp `report/dashboard-v2.md`, `report/decision-memo.md`, `TEAM.md` và phần link trong README được đẩy lên lúc 01:16 ngày 13/12/2026 (commit `7a16bb4`). Em mong các anh thông cảm và bỏ qua cho em. Em cảm ơn ạ.

**Bài nhóm · 120 phút · mỗi nhóm nộp đúng một repo chung.** Nhóm trưởng fork repo đề bài và nộp link fork của nhóm. Thành viên không tạo repo nộp riêng. Tệp [TEAM.md](TEAM.md) ở thư mục gốc là bắt buộc và phải có đầy đủ danh sách thành viên.

## Bài tập

Có công cụ AI không có nghĩa là cách làm việc đã thay đổi. Chọn **một công cụ AI, một nhóm người dùng, 2–4 workflow và một triệu chứng quan sát được** trong một tình huống thật. Quét năm vùng để chọn 1–2 nguyên nhân gốc, thiết kế workflow mới và đặt thước đo để quyết định **Tiếp tục, Sửa hoặc Dừng**.

**Sản phẩm cuối buổi:** một **Dashboard Hành Động v2** gồm hai khối chẩn đoán–can thiệp và đo lường–quyết định, kèm **memo quyết định ngắn**. Không yêu cầu lập trình, có API key hoặc làm website dashboard.

Sau buổi này, bạn làm được bốn việc:

- Phân biệt đã cấp công cụ, có lượt dùng và đã thay đổi cách làm việc.
- Tách triệu chứng khỏi nguyên nhân gốc, bảo vệ chẩn đoán bằng quan sát hoặc số đo.
- Thiết kế rõ việc người làm, việc AI hỗ trợ, cách bàn giao và kiểm soát đầu ra.
- Xây lộ trình 30–60–90 ngày và nói được điều kiện nào khiến bạn đổi quyết định.

## Trước khi bắt đầu

1. Đọc [đề bài, yêu cầu chuẩn bị và phân vai](docs/01-de-bai-va-chuan-bi.md). Mang một tình huống thật mà nhóm nắm được quy trình và được phép quan sát.
2. Chuẩn bị mô tả cách làm hiện tại và bằng chứng được phép dùng. Chưa có số đo thì ghi rõ chưa đo và lên cách đo; không điền số giả.
3. Cử người điều phối, giữ workflow, rà bằng chứng/QA và tổng hợp quyết định. Có thể kiêm vai; tất cả thành viên phải giải thích được kết luận.
4. Mở [khu vực bài làm](report/README.md) và [checkpoints](CHECKPOINTS.md) để biết đặt phần nào ở đâu, và phải xong gì ở từng mốc.

## Lịch làm việc · 120 phút

| Phút | Nhiệm vụ | Sản phẩm ở cuối bước |
|---|---|---|
| 0–12 | [1 · Khóa phạm vi](docs/02-khoa-pham-vi.md) | Công cụ, người dùng, 2–4 workflow, một triệu chứng và đơn vị quan sát |
| 12–40 | [2 · Chẩn đoán và chọn framework](docs/03-chan-doan.md) | Quét năm vùng; 1–2 nguyên nhân có bằng chứng, lý do chọn công cụ phân tích |
| 40–65 | [3 · Thiết kế can thiệp](docs/04-thiet-ke-can-thiep.md) | AS-IS/TO-BE, phân công người–AI, bàn giao, kiểm soát và lộ trình |
| 65–80 | [4 · Đo lường: dashboard v1](docs/05-do-luong-va-dashboard.md) | Có hai cấp chỉ số, dữ liệu đo và quy tắc quyết định nháp |
| 80–100 | [4 · Hoàn thiện dashboard v2](docs/05-do-luong-va-dashboard.md) | Mỗi can thiệp nối được với chỉ số; chốt ngưỡng và hành động |
| 100–120 | [5 · Memo, phản biện và nộp](docs/06-memo-va-nop-bai.md) | Memo khớp dashboard, kiểm tra hồ sơ trước khi nộp |

**Phút 40:** nguyên nhân có giải thích được triệu chứng không? **Phút 80:** mỗi chỉ số có dẫn đến một hành động không? **Phút 120:** người chấm có đối chiếu được từ bằng chứng đến quyết định không?

## Quy tắc giữ xuyên suốt

- **Bằng chứng trước, framework sau.** Chọn công cụ vì nó giải thích vấn đề hoặc làm thay đổi thiết kế.
- **Bàn giao phải có người nhận.** Chỉ rõ khi giao, giao gì, hạn phản hồi và cách làm nếu AI sai hoặc không trả lời.
- **Chỉ số phải dùng được.** Mỗi dòng có baseline, target, dữ liệu đo, owner và hành động nếu xấu; một chỉ số cấp sản phẩm và một cấp workflow là mức tối thiểu.
- **Không có dữ liệu thì không khẳng định đã đạt.** Vẫn phải viết điều kiện để quyết định và bước đo tiếp theo.

## Trước khi nộp

Repo đề bài: `K5-L3-Track1-Day26-AIAdoptionChangeManagement`.

**Hạn nộp: 23:59 ngày làm lab (UTC+7).** Nhóm trưởng gửi một link fork tại mục nộp bài Day26 trên LMS.

Hoàn thành [TEAM.md](TEAM.md), đối chiếu [rubric 100 điểm và checklist](RUBRIC.md) rồi làm theo [hướng dẫn nộp bài](SUBMISSION.md). Xem [quy định làm bài](RULES.md) về sử dụng AI và bảo mật dữ liệu.
