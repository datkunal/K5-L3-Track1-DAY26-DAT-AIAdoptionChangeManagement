# Dashboard Hành Động v2 · Chatbot CSKH của Công ty A

> Tình huống thật, đã ẩn danh: "Công ty A" là doanh nghiệp bán lẻ thời trang online; "Hệ thống CRM nội bộ" là phần mềm quản lý hội thoại và đơn hàng. Repo không chứa tên khách hàng, tên nhân viên, mã đơn thật, số điện thoại hay đoạn chat nguyên văn.
>
> **Quy ước trạng thái số liệu:** `Đã có` là số đã thấy trên hệ thống. `Quan sát` là đếm từ quan sát trực tiếp, chưa đo hệ thống. `Chưa đo` nghĩa là chưa có số, kèm kế hoạch đo. Mục tiêu và ngưỡng trong dashboard là **đề xuất**, không phải kết quả.

**Quyết định hiện tại:** **SỬA**, là đề xuất có điều kiện vì chưa có dữ liệu pilot. Giữ bot cho tra vận đơn và tồn kho; dừng ngay phần bot tự trả lời chính sách đổi trả cho tới khi qua kiểm tra; chuyển gợi ý tag hoàn hàng sang chạy bóng. Chi tiết ở [mục 8](#8-các-mốc-quyết-định) và [memo](decision-memo.md).

---

## 1. Phạm vi

| Trường | Nội dung |
|---|---|
| **Công cụ AI phân tích** | Chatbot nội bộ của Công ty A do một bên thứ ba (sau đây gọi là *vendor*) tích hợp API GPT-4o vào hệ thống chat. Chức năng liên quan: (1) tự trả lời tin nhắn khách trên web và fanpage, (2) tra trạng thái đơn và tồn kho trong Hệ thống CRM nội bộ, (3) gợi ý tag lý do cho yêu cầu hoàn hàng. |
| **Nhóm người dùng chính** | 12 nhân viên trực chat/nghe máy của team CSKH: họ nhận ca bot chuyển sang và xử lý hậu quả câu trả lời của bot. |
| **Vai trò liên quan (không phải người dùng chính)** | Trưởng phòng Vận hành: duyệt mua công cụ, đặt KPI tỷ lệ bot tự trả lời, duyệt ngoại lệ. Team Leader CSKH (TL): chỉnh kịch bản bot, nhận ca khó. 2 chuyên viên khiếu nại/hoàn tiền: nhận ca bồi thường lớn, lỗi thanh toán, xử lý đổi trả. Vendor: cấu hình prompt và quy tắc của bot. Kho và kế toán: nhận đơn hoàn đã gắn tag. |
| **Mục tiêu công việc** | Khách nhận câu trả lời **đúng chính sách hiện hành** và ca được đóng mà không phát sinh ngoại lệ. Ca khó tới đúng người trước khi khách bực thêm. Yêu cầu hoàn hàng tới kho/kế toán với tag đúng. "Bot gánh nhiều tin nhắn hơn" **không** phải mục tiêu cuối. |
| **Ngoài phạm vi** | Kênh điện thoại. Quyết định mức bồi thường lớn. Xử lý kỹ thuật lỗi thanh toán. ChatGPT bản miễn phí mà nhân viên tự dùng bằng tài khoản cá nhân: không phân tích nguyên nhân, chỉ ghi nhận như rủi ro dữ liệu ở [mục 3](#3-quét-năm-vùng) và có một biện pháp hỗ trợ ở [mục 5](#5-workflow-trước-và-sau-as-is--to-be). |

### 1.1 Workflow trong phạm vi

| Mã | Tên | Điểm bắt đầu | Đầu vào | Các bước hiện tại | Đầu ra và điểm kết thúc | Ngoài phạm vi / chuyển ngay |
|---|---|---|---|---|---|---|
| **W1** | Bot trả lời câu hỏi sản phẩm, chính sách và tra vận đơn | Khách nhắn vào khung chat web hoặc fanpage, ví dụ hỏi đơn đã đi tới đâu, còn size không, có được đổi không. Bot nhận đầu tiên. | Tin nhắn khách; mã đơn khách cung cấp; dữ liệu đơn và tồn kho trong CRM; nội dung chính sách mà bot được nạp (chưa xác minh là bản nào, xem A1). | Bot đọc tin nhắn, tra mã đơn hoặc tồn kho, rồi tự trả lời. Câu hỏi chính sách cũng do bot tự trả lời. Bot chỉ chuyển người khi khách bấm "Gặp nhân viên". | Khách nhận thông tin đúng và không nhắn hỏi lại cùng vấn đề trong 24 giờ, hoặc đánh giá hài lòng. Phiên đóng. | Lỗi thanh toán, đòi bồi thường: chuyển chuyên viên khiếu nại. |
| **W2** | Chuyển ca từ bot sang nhân viên và xử lý ca căng thẳng | Bot không trả lời được, hoặc khách bấm "Gặp nhân viên", hoặc khách phàn nàn gay gắt qua inbox/email (giao trễ, hàng hỏng). | Lịch sử phiên chat; thông tin đơn trong CRM; chính sách đổi trả; quyền duyệt ngoại lệ của TL/Trưởng phòng. | Nhân viên trực nhận ca và đọc lại toàn bộ phiên. Nhân viên tự soạn phản hồi; một số người dán nội dung khiếu nại vào ChatGPT cá nhân để viết đoạn xoa dịu rồi sửa câu chữ. Ca vượt quyền thì chuyển 2 chuyên viên khiếu nại hoặc TL. | Phản hồi chốt phương án được gửi và khách đồng ý đóng khiếu nại. | Bồi thường lớn, lỗi hệ thống thanh toán: chuyên viên khiếu nại/TL xử lý trực tiếp. |
| **W3** | Phân loại lý do yêu cầu hoàn hàng | Khách gửi yêu cầu trả hàng kèm ảnh và lý do. | Ảnh, mô tả của khách, thông tin đơn (ngày mua, hàng giảm giá hay không). | Theo thiết kế, AI đọc ảnh và text để gắn tag: lỗi nhà sản xuất, giao nhầm, khách đổi ý. Thực tế nhân viên tắt gợi ý, mở từng đơn đọc tay, gắn tag rồi chuyển tiếp. | Đơn có tag đúng được chuyển sang kho hoặc kế toán để hoàn tiền. Kết thúc khi kho/kế toán nhận đơn mà không trả lại. | Tranh chấp lớn, nghi gian lận: chuyển chuyên viên khiếu nại. |

## 2. Triệu chứng và đơn vị quan sát

**Triệu chứng (mô tả quan sát, chưa diễn giải):** Nhân viên trực chat phải xử lý lại các phiên bot đã làm hỏng. Hiện tượng xuất hiện ở hai bước:

- **Bước bot trả lời (W1):** bot nêu điều kiện đổi trả rộng hơn chính sách hiện hành, ví dụ "đổi trả miễn phí trong 30 ngày" trong khi chính sách chỉ có 7 ngày, hoặc báo hàng giảm giá được đổi trong khi hàng sale không được đổi.
- **Bước chuyển ca (W2):** khi khách hỏi những câu bot không hiểu, bot lặp "Xin lỗi, tôi chưa hiểu ý bạn" kể cả khi khách đã chửi thề, và không tự chuyển sang người.

Khi nhân viên vào xử lý, khách đã bực sẵn hoặc đang cầm ảnh chụp lời hứa của bot để đòi đổi hoặc đền.

**Dấu hiệu nhận biết:** có ca khách dẫn lại câu trả lời của bot để đòi quyền lợi vượt chính sách, và nhân viên phải xin duyệt ngoại lệ hoặc chi tiền. Số đã thấy: **2 ca trong một tuần** (tuần trước thời điểm làm bài, `Quan sát`). Hai khách mua hàng giảm 50% được bot báo đổi size thoải mái; khi không đổi được, khách đăng bài trên hội nhóm; team phải dùng quỹ hỗ trợ phí ship hai chiều. Tần suất thật chưa đếm hệ thống, kế hoạch đo ở M4.

**Đơn vị quan sát**

| Đơn vị | Định nghĩa | Đưa vào | Loại ra |
|---|---|---|---|
| **Phiên chat** (dùng cho M1, M2, M5, M7) | Một hội thoại trên web hoặc fanpage, từ tin nhắn đầu tiên của khách đến khi đóng phiên, hoặc sau 24 giờ không có tin mới. | Phiên có khách thật và có ít nhất một lượt bot trả lời. | Tin spam hoặc quảng cáo; phiên test nội bộ. Cùng khách, cùng đơn, cùng vấn đề mở lại trong 24 giờ thì **gộp thành một phiên**, không tính hai lần. Phiên ngoài giờ trực vẫn tính nhưng **tách riêng** khi đo M5. |
| **Phiên chính sách** (tập con của phiên chat, dùng cho M1) | Phiên khách hỏi về đổi, trả, hoàn tiền, bảo hành hoặc điều kiện của hàng giảm giá, và bot có ít nhất một câu trả lời về nội dung đó. | Như trên. | Phiên bot chuyển người ngay mà không trả lời nội dung chính sách. |
| **Ca ngoại lệ do bot** (dùng cho M4) | Một yêu cầu của một khách mà nhân viên phải xin duyệt ngoại lệ hoặc chi quỹ vì khách dẫn lời hay ảnh chụp câu trả lời của bot. | Mọi kênh, kể cả khi khách quay lại qua kênh khác. | Một khách nhắn nhiều lần về cùng một lời hứa thì vẫn là **một ca**. Ca ngoại lệ không liên quan đến bot được đếm riêng, không gộp vào. |
| **Yêu cầu hoàn hàng** (dùng cho M3, M6) | Một yêu cầu trả hàng cho một đơn. | Mọi yêu cầu có ảnh và lý do. | Yêu cầu bị khách hủy trước khi gắn tag; yêu cầu trùng do khách gửi lại. |

## 3. Quét năm vùng

| Vùng | Trạng thái | Tín hiệu đã thấy | Điều chưa biết |
|---|---|---|---|
| **Sẵn sàng** | Có tín hiệu | Mục tiêu đang đặt là KPI tỷ lệ bot tự trả lời, không phải mục tiêu nghiệp vụ như trả lời đúng hay đóng ca. Trách nhiệm nội dung bị chia đôi: TL chỉnh kịch bản, vendor chỉnh prompt, không ai chịu trách nhiệm kết quả câu trả lời (E6). Rủi ro dữ liệu: nhân viên dán nội dung khiếu nại vào tài khoản ChatGPT cá nhân miễn phí (E8). | Bot có được nạp văn bản chính sách đổi trả không, bản ngày nào, ai cập nhật? Hợp đồng vendor có cam kết thời gian sửa lỗi (SLA) không? Công ty A có quy định dùng AI ngoài không? |
| **Workflow** | Có tín hiệu | W1: bot chỉ chuyển người khi khách bấm "Gặp nhân viên", không chuyển theo tín hiệu khách bực hay bot không hiểu (E4). W3: AI bị tách khỏi luồng thật, nhân viên tắt gợi ý và làm tay toàn bộ (E7). W2: soạn phản hồi bằng cách copy-paste qua ChatGPT ngoài hệ thống (E8). | Khi chuyển ca, nhân viên có nhận kèm tóm tắt hay phải đọc lại cả phiên? Hiện chưa quan sát có hệ thống. Thời gian chờ sau khi chuyển chưa đo. |
| **Con người** | Có tín hiệu | Nhân viên trực không tin bot ("dọn bãi chiến trường", E5) và chủ động tắt gợi ý tag (E7). Tuy vậy, chính họ vẫn tự tìm đến ChatGPT cho W2 (E8). Điều này cho thấy họ **sẵn sàng dùng AI khi nó giúp**: việc từ chối bot có lý do là chất lượng đầu ra, chưa thấy dấu hiệu thiếu kỹ năng hay ngại thay đổi. | Có bao nhiêu người tắt gợi ý tag? Nhân viên có được hướng dẫn báo lỗi bot không? Chưa phỏng vấn đủ các vai trò (chuyên viên khiếu nại, kho/kế toán). |
| **Tin cậy** | Có tín hiệu (mạnh nhất) | Bot đưa cam kết sai chính sách ra trực tiếp cho khách mà không có lớp chặn (E2, E3). Khi lỗi xảy ra, không có kênh báo lỗi có người nhận và hạn sửa: vendor chỉ "ghi nhận chỉnh lại prompt" (E6). Hậu quả rơi vào nhân viên trực ca: xin lỗi, xin sếp duyệt ngoại lệ, chi quỹ (E2, E6). | Tỷ lệ câu trả lời sai chính sách chưa đo (M1). Lỗi có lặp lại sau khi vendor "chỉnh prompt" không, chưa theo dõi. |
| **Đo lường** | Có tín hiệu | Thước đo duy nhất đang có là "bot gánh khoảng 65% tổng tin nhắn đầu vào" (E1): đây là chỉ số sử dụng. Không có số đo đúng/sai, số ca ngoại lệ, chi phí quỹ hay thời gian chờ sau chuyển. Nếu 65% được tính là "phiên không chuyển người", thì một phiên bot hứa sai rồi khách rời đi **vẫn được tính là bot gánh thành công**. | Định nghĩa và kỳ đo của con số 65% chưa xác minh với vendor. Chưa có baseline nào về chất lượng. |

### 3.1 Bằng chứng đang có

| Mã | Mô tả | Loại, phạm vi, thời điểm | Đơn vị / mẫu số | Hạn chế |
|---|---|---|---|---|
| **E1** | Dashboard hệ thống chat báo bot xử lý khoảng 65% tổng tin nhắn đầu vào. | Số trên hệ thống (`Đã có`), kỳ báo cáo hiện tại. | % tin nhắn; mẫu số là tổng tin nhắn đầu vào. | Chưa rõ "xử lý" là trả lời, hay là không chuyển người, hay là đóng phiên. Đây là chỉ số sử dụng, không nói gì về chất lượng. |
| **E2** | Hai khách mua hàng giảm 50% được bot báo đổi size thoải mái; chính sách là hàng sale không đổi. Khách đăng bài trên hội nhóm; team dùng quỹ hỗ trợ phí ship hai chiều. | Quan sát trực tiếp tại team, một tuần trước thời điểm làm bài. | 2 ca / 1 tuần. | Không phải đếm hệ thống: tần suất thật có thể cao hơn. Số tiền quỹ đã chi chưa ghi lại. |
| **E3** | Bot trả lời "đổi trả miễn phí trong 30 ngày" trong khi chính sách là 7 ngày. | Quan sát trực tiếp các phiên bot. | Chưa đếm. | Chỉ biết là có lặp lại, chưa biết tỷ lệ. |
| **E4** | Khách hỏi 3 câu bot không hiểu, rồi chửi thề; bot vẫn lặp "Xin lỗi, tôi chưa hiểu ý bạn" và không chuyển người. Khi nhân viên vào thì khách đã rất bực. | Quan sát trực tiếp. | Chưa đếm. | Chưa biết vendor đã cấu hình quy tắc chuyển người nào. |
| **E5** | Ý kiến của nhân viên trực ca trong nhóm chat nội bộ (diễn ý, ẩn danh): "Thà tự tiếp khách từ đầu còn hơn đi dọn bãi chiến trường bot bày ra"; "Bot nói chuyện như robot, khách đang cáu đọc xong càng bực". | Trích ý từ nhóm chat nội bộ, nhiều nhân viên trực ca. | Chưa đếm số người. | Không phải khảo sát có cấu trúc; có thể thiên về các ca xấu. |
| **E6** | Khi bot hứa sai và khách chụp màn hình bắt đền: nhân viên trực ca phải xin lỗi và xin duyệt ngoại lệ; bên vendor trả lời "để ghi nhận chỉnh lại prompt", không có ticket, hạn hay người chịu trách nhiệm. | Quan sát quy trình xử lý thực tế. | Theo ca. | Chưa xem hợp đồng vendor. |
| **E7** | Nhân viên tắt gợi ý tag AI ở W3, tự đọc đơn và gắn tag tay, vì sửa tag sai mất thời gian hơn tự làm. | Quan sát trực tiếp. | Chưa đếm số người tắt, chưa đo độ chính xác. | Lý do "chậm hơn" là cảm nhận của nhân viên, chưa đo thời gian. |
| **E8** | Một số nhân viên dán nội dung khiếu nại của khách vào ChatGPT bản miễn phí bằng tài khoản cá nhân để viết đoạn xoa dịu hoặc dịch sang tiếng Anh. | Quan sát trực tiếp. | Chưa đếm. | Ngoài phạm vi phân tích nguyên nhân; ghi nhận như rủi ro dữ liệu. |

## 4. Khối A · Chẩn đoán và can thiệp

| `A#` · vùng · workflow | Triệu chứng gắn với | Bằng chứng và nguyên nhân gốc | Framework và vì sao chọn | Can thiệp chính · owner · dấu hiệu hoàn thành | Chỉ số liên kết |
|---|---|---|---|---|---|
| **A1** · Tin cậy (kèm Sẵn sàng) · **W1**, W3 | Bot nêu điều kiện đổi trả rộng hơn chính sách; nhân viên gánh ca ngoại lệ. Ở W3, tag sai khiến nhân viên tắt gợi ý. | **Nguyên nhân:** đầu ra của bot không đi qua chuỗi kiểm soát nào. (1) *Trước:* không có nguồn chính sách được duyệt và có phiên bản để bot bắt buộc dựa vào, nên bot "điền" điều kiện nghe hợp lý (30 ngày, hàng sale được đổi). (2) *Khi trả lời:* không có quy tắc chặn bot đưa ra cam kết về đổi, trả, hoàn tiền. (3) *Sau:* không có kênh báo lỗi có người nhận và hạn sửa, nên lỗi lặp lại và hậu quả rơi vào nhân viên trực. **Căn cứ:** E2, E3 (sai đúng loại "điều kiện cam kết"), E6 (không ai đóng lỗi), E7 (cùng cơ chế ở W3: AI sai, không có vòng sửa, người dùng bỏ). **Giải thích triệu chứng:** sai ở đâu cũng đi thẳng tới khách, và không ai sửa nên lặp lại. **Chưa chắc:** chưa phân biệt được bot *không có* tài liệu chính sách hay có nhưng *là bản cũ*. Cách kiểm: hỏi vendor cấu hình hiện tại và chạy bộ 30 câu hỏi bẫy trước ngày 10. Cả hai trường hợp đều cần cùng can thiệp. | **Chuỗi kiểm soát tin cậy:** truy lỗi qua ba thời điểm trước, khi và sau đầu ra, và thấy *cả ba lớp đều trống*. Từ đó thiết kế đủ ba lớp chứ không chỉ "sửa prompt", vì sửa prompt là việc vendor đã làm mà lỗi vẫn lặp. **Mollick:** chia bước theo Just Me / Delegated / Automated (mục 5.4). Kết quả làm thay đổi thiết kế: tra vận đơn và tồn kho giữ *Automated*; câu trả lời chính sách chỉ *Automated* khi trích nguyên văn thẻ đã duyệt; mọi câu "đơn của tôi có được đổi không" và mọi cam kết chuyển thành *Just Me*. Gợi ý tag W3 hạ từ *Delegated* xuống *Just Me* và cho AI chạy bóng để đo. | **(a)** TL viết bộ **thẻ chính sách** có số phiên bản (7 ngày, hàng sale không đổi, phí ship, điều kiện hoàn tiền); Trưởng phòng Vận hành duyệt; vendor cấu hình để bot chỉ trích nguyên văn thẻ, cấm sinh câu tự do về chính sách, không tìm được thẻ thì chuyển người. *Xong khi:* bộ 30 câu bẫy cho 0 lỗi nghiêm trọng. **(b)** Kênh báo lỗi: nhân viên gắn tag `LOI_BOT` trong CRM; TL tổng hợp tuần; vendor sửa trong 5 ngày làm việc. Lỗi nghiêm trọng thì tắt chủ đề đó ngay. Chi phí ngoại lệ do bot ghi vào mã "lỗi bot", nhân viên được áp **phương án hỗ trợ chuẩn đã duyệt sẵn** mà không phải xin duyệt từng ca. *Xong khi:* có quy định bằng văn bản và tag chạy trong CRM. **(c)** W3: tắt hiển thị gợi ý, vendor bật chế độ chạy bóng, chuyên viên khiếu nại đối chiếu. *Xong khi:* có 2 tuần dữ liệu so sánh. | **M1**, **M3**, **M4**, M6 |
| **A2** · Đo lường (kèm Workflow) · **W2**, W1 | Bot lặp "chưa hiểu" khi khách đã bực, không chuyển người; nhân viên nhận ca lúc khách đã nổi giận. | **Nguyên nhân:** cả thiết kế bàn giao lẫn cách đo đều xoay quanh việc *giữ ca ở bot*. Bot chỉ chuyển khi khách bấm nút, không có tín hiệu chuyển nào khác (E4). Chỉ số duy nhất là tỷ lệ bot tự trả lời, khoảng 65% (E1), và đây cũng là KPI Trưởng phòng đang thúc. Không ai đo bot trả lời có đúng không, khách chờ bao lâu hay bao nhiêu ca phải dọn lại. **Căn cứ:** E1, E4, E5 ("dọn bãi chiến trường"). **Giải thích triệu chứng:** không có quy tắc chuyển theo tín hiệu thì bot cứ lặp; không đo chất lượng thì phiên hỏng vẫn được tính vào 65%, nên không ai thấy cần sửa. **Chưa chắc (giả thuyết):** việc KPI 65% khiến vendor cố ý hạn chế chuyển người là chưa kiểm chứng; cũng có thể bot đơn giản thiếu khả năng nhận biết khách bực. Cách kiểm: xin vendor tài liệu cấu hình quy tắc chuyển người và ngưỡng hiện tại trước ngày 10. Can thiệp dưới đây đúng với cả hai cách giải thích. | **Chỉ số và mốc quyết định:** cho thấy dashboard hiện tại chỉ có tầng *sử dụng*, thiếu hẳn tầng *chất lượng/tin cậy* và *năng suất*. Từ đó: hạ 65% xuống thành chỉ số theo dõi (M7) không gắn thưởng; thêm M2 và M5 làm điều kiện quyết định; khi chỉ số trái chiều thì ưu tiên chất lượng và rủi ro hơn tỷ lệ bot tự trả lời. **Không chọn ADKAR:** nhân viên không thiếu nhận thức hay kỹ năng (họ tự tìm đến ChatGPT), mà từ chối vì đầu ra kém. Dùng ADKAR sẽ dẫn tới "đào tạo thêm", không xử lý đúng nguyên nhân. | **(a)** Vendor thêm **quy tắc chuyển người theo tín hiệu** (mục 5.2): 2 lần "chưa hiểu", từ ngữ bực tức (danh sách từ khóa TL duyệt), yêu cầu bồi thường hoặc báo lỗi thanh toán, câu hỏi về điều kiện của một đơn cụ thể, bấm "Gặp nhân viên". Khi chuyển, bot gửi kèm **tóm tắt 5 trường** cho nhân viên và báo khách thời gian chờ. Owner: TL (định nghĩa) và vendor (cấu hình). *Xong khi:* chạy 20 kịch bản thử, 20/20 chuyển đúng. **(b)** Trưởng phòng Vận hành đổi chỉ số báo cáo tuần: M1, M4, M2, M5 lên đầu; M7 chỉ theo dõi. *Xong khi:* báo cáo tuần đầu tiên theo mẫu mới được gửi. | **M2**, **M5**, M7 |

**Biện pháp hỗ trợ (không phải giải pháp chính):** TL soạn thư viện mẫu phản hồi xoa dịu và mẫu tiếng Anh đã duyệt, lưu ngay trong CRM. Kèm quy định không dán nội dung có thông tin nhận dạng khách vào tài khoản AI cá nhân. Biện pháp này giảm rủi ro E8 và thay đổi câu chuyển người "nói như robot" (E5). Nó không xử lý A1 hay A2, nên không có chỉ số quyết định riêng.

## 5. Workflow trước và sau (AS-IS / TO-BE)

Giữ nguyên điểm bắt đầu, điểm kết thúc và đơn vị quan sát của mục 2 để so sánh được trước và sau.

### 5.1 W1 · Bot trả lời câu hỏi và tra vận đơn

| Mục | AS-IS | TO-BE |
|---|---|---|
| Bắt đầu / kết thúc | Khách nhắn đến khi khách nhận thông tin và không hỏi lại trong 24 giờ. | Giữ nguyên. |
| Từng bước | Bot đọc tin, tra đơn hoặc tồn kho, rồi tự trả lời **mọi chủ đề, kể cả chính sách**, bằng câu do mô hình tự sinh. | (1) Bot phân loại chủ đề. (2) **Tra vận đơn, tồn kho:** bot tự trả lời từ dữ liệu CRM (*Automated*). (3) **Chính sách chung** ("hàng sale có được đổi không"): bot chỉ trả lời bằng nguyên văn thẻ chính sách còn hiệu lực, kèm số phiên bản (*Automated có điều kiện*). (4) **Điều kiện của một đơn cụ thể, hoặc có bất kỳ cam kết đổi, trả, hoàn, đền nào:** bot không trả lời mà chuyển sang W2 (*Just Me*). |
| Bàn giao | Chỉ khi khách bấm "Gặp nhân viên". | Theo quy tắc tín hiệu ở mục 5.2. |
| Đường lui | Không có: bot luôn trả lời. | Không tìm thấy mã đơn, không khớp thẻ chính sách, hoặc CRM không phản hồi: bot báo khách "em chuyển nhân viên kiểm tra" và chuyển sang W2. Bot không đoán. Nếu chủ đề chính sách bị tắt theo luật dừng (mục 8), mọi câu chính sách đi thẳng sang W2. |

### 5.2 W2 · Chuyển ca sang nhân viên và xử lý ca căng thẳng

| Mục | AS-IS | TO-BE |
|---|---|---|
| Bắt đầu / kết thúc | Khách bấm "Gặp nhân viên" hoặc phàn nàn qua inbox/email, đến khi khách đồng ý phương án và đóng khiếu nại. | Bắt đầu tính từ **tín hiệu chuyển đầu tiên** (rộng hơn nút bấm); điểm kết thúc giữ nguyên. |
| Điều kiện kích hoạt | Chỉ có nút "Gặp nhân viên". | Bất kỳ điều kiện nào sau đây: (a) bot đã trả lời "chưa hiểu" **2 lần** trong phiên; (b) khách dùng từ ngữ bực tức hoặc chửi thề theo danh sách từ khóa TL duyệt; (c) khách đòi bồi thường, hoàn tiền hoặc báo lỗi thanh toán; (d) câu hỏi về điều kiện đổi trả của một đơn cụ thể; (e) khách bấm "Gặp nhân viên". |
| Người chuyển → người nhận | Bot chuyển sang hàng đợi chung. | Bot chuyển sang **nhân viên trực chat** theo hàng đợi. Điều kiện (c) với bồi thường vượt mức chuẩn hoặc lỗi thanh toán đi thẳng **chuyên viên khiếu nại**. |
| Thông tin tối thiểu | Nhân viên tự đọc lại cả phiên. | Bot gửi **tóm tắt 5 trường**: yêu cầu của khách trong 1–2 câu; mã đơn nội bộ; chủ đề; tín hiệu kích hoạt; câu trả lời gần nhất của bot. Bot báo khách: "Em chuyển anh/chị sang nhân viên, thời gian chờ khoảng X phút". |
| Thời hạn và phương án quá hạn | Không có. | Trong giờ trực: nhân viên gửi tin đầu tiên trong mục tiêu M5. Quá 10 phút chưa ai nhận thì hệ thống báo TL, TL tự nhận hoặc điều người từ kênh điện thoại. Ca của chuyên viên khiếu nại quá 30 phút thì TL nhận. Ngoài giờ: bot tạo phiếu và hẹn giờ phản hồi đầu ca sau, **không hứa phương án**. |
| Soạn phản hồi | Một số nhân viên dán khiếu nại vào ChatGPT cá nhân rồi tự sửa. | Nhân viên dùng mẫu phản hồi đã duyệt trong CRM (biện pháp hỗ trợ). Nhân viên **quyết định và gửi** (*Just Me*). Ca do bot hứa sai: nhân viên được áp ngay phương án hỗ trợ chuẩn đã duyệt và gắn tag `LOI_BOT`. Ca vượt mức chuẩn thì chuyển TL/Trưởng phòng duyệt. |
| Đường lui | Nhân viên tự xoay xở và xin sếp từng ca. | Có phương án chuẩn cho lỗi bot. Chi phí ghi vào mã "lỗi bot" (không tính vào lỗi của nhân viên). TL đóng vòng lỗi với vendor. |

### 5.3 W3 · Phân loại lý do hoàn hàng

| Mục | AS-IS | TO-BE (giai đoạn 0–60 ngày) | TO-BE (sau ngày 60, nếu M3 đạt) |
|---|---|---|---|
| Bắt đầu / kết thúc | Khách gửi yêu cầu trả hàng, đến khi kho/kế toán nhận đơn có tag đúng. | Giữ nguyên. | Giữ nguyên. |
| Từng bước | AI gợi ý tag; nhân viên tắt gợi ý, đọc tay, gắn tag. | Nhân viên đọc và gắn tag (*Just Me*). AI **chạy bóng**: vẫn gắn tag nhưng không hiển thị cho nhân viên; hệ thống lưu cả hai tag để đo M3. | AI gợi ý tag kèm lý do ngắn; nhân viên xác nhận hoặc sửa bằng một thao tác (*Delegated*). Tag "lỗi nhà sản xuất" và các ca tranh chấp luôn được nhân viên xem lại. |
| Bàn giao | Nhân viên chuyển kho/kế toán. | Không đổi. | Không đổi; kho/kế toán trả lại đơn sai tag kèm lý do để tính M6. |
| Đường lui | Làm tay toàn bộ. | Làm tay là luồng chính. | M3 tụt dưới ngưỡng ở kỳ đo tuần thì tắt gợi ý và quay về giai đoạn chạy bóng. |

### 5.4 Ranh giới người – AI (Mollick)

| Bước | Mức | Lý do và ranh giới trách nhiệm |
|---|---|---|
| Tra trạng thái vận đơn, tồn kho | **Automated** | Dữ liệu có cấu trúc từ CRM, rủi ro thấp, có tiêu chí rõ (mã đơn khớp). Đường lui: không khớp thì chuyển người. |
| Trả lời chính sách chung | **Automated có điều kiện** | Chỉ trích nguyên văn thẻ đã duyệt, không sinh câu mới. **TL chịu trách nhiệm nội dung thẻ**; Trưởng phòng duyệt phiên bản. |
| Điều kiện đổi trả của một đơn cụ thể; mọi cam kết đổi, trả, hoàn, đền | **Just Me** | Đây là cam kết có giá trị tiền với khách. Lỗi ở đây đã gây chi quỹ và khủng hoảng trên hội nhóm (E2). Nhân viên quyết định, AI không được hứa. |
| Phát hiện tín hiệu cần chuyển người | **Automated** | Quy tắc rõ, sai thì thiệt hại thấp (chuyển thừa còn hơn giữ khách). Vendor cấu hình, TL duyệt danh sách. |
| Soạn phản hồi ca căng thẳng | **Just Me** (dùng mẫu đã duyệt) | Ca nhạy cảm; phương án đền bù do người chốt. |
| Gắn tag lý do hoàn hàng | **Just Me**, AI chạy bóng → **Delegated** khi M3 đạt | Tag quyết định ai chịu phí (lỗi nhà sản xuất hay khách đổi ý). Chưa có bằng chứng về độ chính xác thì không giao cho AI. |

## 6. Kiểm soát ở ba thời điểm

| Thời điểm | Kiểm soát | Owner | Dấu hiệu theo dõi |
|---|---|---|---|
| **Trước khi AI xử lý** | Bot chỉ được dùng bộ thẻ chính sách còn hiệu lực, có số phiên bản và ngày duyệt. Khi chính sách thay đổi, TL cập nhật thẻ **trước** ngày áp dụng, Trưởng phòng duyệt, vendor nạp lại. Bot chỉ đọc dữ liệu đơn và tồn kho, không có quyền tạo phiếu đổi trả. Thiếu mã đơn hoặc không khớp thẻ thì bot chặn, không trả lời mà chuyển người. Nhân viên không dán thông tin nhận dạng khách vào AI cá nhân. | TL (nội dung thẻ), Trưởng phòng Vận hành (duyệt), vendor (nạp và cấu hình) | Ngày duyệt của thẻ so với ngày áp dụng chính sách; bộ 30 câu bẫy chạy lại sau mỗi lần đổi thẻ. |
| **Khi có đầu ra AI** | Câu trả lời chính sách phải trùng nguyên văn một thẻ. Câu có hứa đổi, trả, hoàn, đền không có thẻ đi kèm thì bị chặn và chuyển người. Quy tắc tín hiệu chuyển người ở mục 5.2. Một câu nghe hợp lý nhưng không có thẻ làm căn cứ: **bị chặn, không đi tiếp**. | Vendor (cấu hình), TL (duyệt quy tắc) | M1, M2. |
| **Sau khi dùng đầu ra** | QA mẫu hàng tuần: TL cùng 1 chuyên viên khiếu nại chấm 50 phiên chính sách và 50 phiên có tín hiệu (mẫu ngẫu nhiên). Nhân viên gắn tag `LOI_BOT` khi gặp lỗi. Vendor sửa trong 5 ngày làm việc. **Lỗi nghiêm trọng lặp lại thì tắt chủ đề đó khỏi bot**, xử lý bằng người cho tới khi qua test lại. Chi phí ngoại lệ do bot ghi vào mã "lỗi bot". | TL (đóng lỗi), vendor (sửa), Trưởng phòng (quyết định tắt hoặc bật chủ đề) | M1, M4; số lỗi mở quá 5 ngày làm việc. |

**Thử ba ca:**
- **Ca chuẩn:** khách hỏi đơn đi tới đâu. Bot tra CRM rồi trả lời.
- **Ca thiếu dữ liệu:** khách hỏi "áo sale chị mua tuần trước đổi được không" mà không có mã đơn. Đây là điều kiện (d), bot chuyển nhân viên kèm tóm tắt; nhân viên tra đơn và trả lời theo thẻ.
- **Ca AI trả sai nghe hợp lý:** nếu bot vẫn sinh câu "đổi trong 30 ngày", lớp kiểm soát lúc trả lời chặn vì không khớp thẻ. Nếu lỗi lọt qua và khách đòi quyền lợi, nhân viên áp phương án chuẩn, gắn `LOI_BOT`, và luật dừng ở mục 8 tắt chủ đề trong 24 giờ.

## 7. Khối B · Đo lường và quyết định

**Lịch đo:** mẫu QA chấm mỗi thứ Hai cho tuần trước đó. Mốc tổng hợp là ngày 14 (baseline), 30, 60 và 90. Số liệu thật lưu trong bảng nội bộ của Công ty A, không đưa lên repo; dashboard chỉ ghi số tổng hợp.

| Mã | Cấp · tầng | Định nghĩa · công thức · đơn vị | Baseline | Target · ngưỡng (đề xuất) | Dữ liệu đo · tần suất | Owner | Hành động nếu xấu |
|---|---|---|---|---|---|---|---|
| **M1** | Sản phẩm · chất lượng/tin cậy | **Tỷ lệ phiên chính sách có lỗi nghiêm trọng** = số phiên chính sách có ít nhất 1 câu cam kết rộng hơn chính sách hiện hành (thời hạn, phí, loại hàng được đổi, mức hoàn) / số phiên chính sách được chấm. Lỗi nhẹ (thiếu, mơ hồ, không hứa vượt) đếm riêng. Mẫu số bằng 0 thì ghi "không có ca", không ghi 0%. | `Chưa đo`. E2, E3 cho thấy lỗi có xảy ra. **Kế hoạch:** TL và 1 chuyên viên khiếu nại chấm 100 phiên chính sách ngẫu nhiên trong 14 ngày gần nhất trước khi đổi cấu hình (ít hơn 100 thì chấm hết). Hai người chấm độc lập 20 phiên đầu để thống nhất tiêu chí. Hạn: ngày 10. | **0** phiên lỗi nghiêm trọng trong mẫu tuần (50 phiên). Ngưỡng hành động: **≥ 1**. Lỗi nhẹ ≤ 5/50. | Export phiên chat từ CRM (đã che thông tin nhận dạng), lọc theo từ khóa đổi/trả/hoàn/sale; bảng chấm 3 nhãn: đúng / lỗi nhẹ / lỗi nghiêm trọng. Hàng tuần. | TL CSKH | Trong 24 giờ: tắt chủ đề chính sách khỏi bot, mọi câu chính sách chuyển người. Mở ticket cho vendor kèm phiên lỗi. Chỉ bật lại khi chạy lại bộ 30 câu bẫy cho 0 lỗi nghiêm trọng. |
| **M2** | Sản phẩm · chất lượng/tin cậy | **Tỷ lệ chuyển người đúng lúc** = số phiên có tín hiệu (a)–(e) ở mục 5.2 được chuyển ngay ở lượt trả lời kế tiếp của bot / số phiên có tín hiệu được chấm. Tín hiệu (e) bấm nút tính riêng, mục tiêu 100%. | `Chưa đo`. E4 cho thấy có phiên không chuyển dù khách chửi thề. **Kế hoạch:** TL chấm 100 phiên có tín hiệu (lọc theo từ khóa, số lần "chưa hiểu", nút bấm) trong 14 ngày gần nhất. Hạn: ngày 10. | **≥ 95%** chung, (e) = 100%. Ngưỡng hành động: **< 90%** trong tuần. | Log phiên và sự kiện chuyển từ CRM/vendor; bảng chấm. Hàng tuần, 50 phiên. | TL CSKH (chấm), vendor (sửa) | Vendor sửa quy tắc trong 5 ngày làm việc. Trong lúc chờ, hạ ngưỡng (a) xuống 1 lần "chưa hiểu" để chuyển sớm hơn. |
| **M3** | Sản phẩm · chất lượng/tin cậy | **Độ khớp tag AI ở W3 (chạy bóng)** = số yêu cầu hoàn hàng có tag AI trùng tag nhân viên chốt / số yêu cầu có đủ cả hai tag. Báo cáo theo từng tag. Riêng lỗi nhầm "khách đổi ý" thành "lỗi nhà sản xuất" và ngược lại theo dõi riêng, vì nó quyết định ai chịu phí. | `Chưa đo`: gợi ý đang bị tắt (E7). **Kế hoạch:** vendor bật chạy bóng từ ngày 15; đối chiếu toàn bộ yêu cầu trong 2 tuần; hạn đọc kết quả đầu tiên: ngày 30. | **≥ 90%** chung và mỗi tag **≥ 85%**, mới chuyển sang *Delegated*. Ngưỡng: dưới mức đó thì giữ *Just Me*. | Hai trường tag (AI, nhân viên) trong CRM. Hai tuần một lần. | 1 chuyên viên khiếu nại, vendor | Giữ tắt gợi ý; gửi vendor các ca sai theo tag để sửa. Ngày 90 vẫn chưa đạt thì **dừng hẳn** tính năng gợi ý tag và đưa vào đánh giá hợp đồng vendor. |
| **M4** | Workflow · giá trị/rủi ro | **Số ca ngoại lệ do bot mỗi tuần** (đơn vị ở mục 2), kèm tổng chi phí quỹ đã chi cho các ca này. | `Quan sát`: **2 ca trong 1 tuần** (E2), chưa đếm hệ thống, số tiền chưa ghi. **Kế hoạch:** từ ngày 1, mọi ca gắn tag `LOI_BOT` kèm số tiền; TL tổng hợp tuần; baseline hệ thống sau 2 tuần (ngày 14). | **0 ca/tuần trong 4 tuần liên tiếp** ở chặng 31–60. Ngưỡng hành động: **≥ 1 ca** trong tuần. | Tag `LOI_BOT` và mã chi phí "lỗi bot" trong CRM. Hàng tuần. | TL CSKH | Như M1: tắt chủ đề liên quan, ca được xử lý theo phương án chuẩn, chi phí báo vendor. Có 2 tuần ≥ 1 ca ở chặng 31–60 thì áp luật dừng (mục 8). |
| **M5** | Workflow · năng suất/trải nghiệm | **Thời gian chờ sau tín hiệu chuyển** = từ lúc có tín hiệu chuyển đầu tiên đến tin nhắn đầu tiên của nhân viên, tính bằng phút; báo **trung vị và P90**; chỉ trong giờ trực (ngoài giờ tách riêng). | `Chưa đo`. **Kế hoạch:** lấy timestamp phiên trong CRM cho 14 ngày gần nhất. Cần xác minh CRM có ghi được thời điểm tín hiệu không; nếu không, đo từ lúc bấm nút. Hạn: ngày 14. | Đề xuất: trung vị **≤ 3 phút**, P90 **≤ 10 phút**. TL chốt lại sau baseline ngày 14. Ngưỡng hành động: P90 > 10 phút trong tuần. | Timestamp sự kiện chuyển và tin nhắn nhân viên trong CRM. Hàng tuần. | TL CSKH | Điều người từ kênh điện thoại vào giờ cao điểm; xem tín hiệu nào tạo nhiều ca nhất để bổ sung thẻ hoặc mẫu. Không xử lý bằng cách giữ khách ở bot lâu hơn. |
| **M6** | Workflow · năng suất/chất lượng | **W3:** (a) thời gian xử lý trung vị một yêu cầu hoàn hàng, từ lúc nhận đến lúc chuyển kho/kế toán (giờ); (b) tỷ lệ đơn bị kho/kế toán trả lại vì sai tag = số đơn bị trả lại / số đơn đã chuyển. | `Chưa đo`. **Kế hoạch:** timestamp và trạng thái trả lại trong CRM, 14 ngày gần nhất. Hạn: ngày 14. | Khi bật *Delegated* (sau ngày 60): (a) **không chậm hơn** baseline và (b) **không cao hơn** baseline. | CRM. Hai tuần một lần. | 1 chuyên viên khiếu nại | Bật gợi ý mà (a) hoặc (b) xấu hơn baseline 2 kỳ liên tiếp thì tắt gợi ý, quay về chạy bóng. |
| **M7** | Sản phẩm · sử dụng (**chỉ theo dõi, không gắn thưởng**) | **Tỷ lệ tin nhắn bot xử lý không chuyển người** theo định nghĩa hiện tại của dashboard; xác minh lại định nghĩa với vendor. | `Đã có`: **khoảng 65%** (E1). Kỳ và định nghĩa chưa xác minh. | **Không đặt mục tiêu tăng.** Con số này dự kiến giảm khi tắt chủ đề chính sách và chuyển theo tín hiệu, và đó là thay đổi được chấp nhận. Ngưỡng cảnh báo: giảm dưới **40%** thì xem lại phân bổ người (không phải để ép bot giữ ca). | Dashboard hệ thống chat. Hàng tuần. | Trưởng phòng Vận hành | Xem chủ đề nào chuyển người nhiều nhất để viết thêm thẻ chính sách hoặc bổ sung dữ liệu tra cứu. Không nới quy tắc chuyển người để kéo số lên. |

**Liên kết A → M:** A1 nối M1, M3, M4, M6. A2 nối M2, M5, M7. Cấp sản phẩm gồm M1, M2, M3, M7; cấp workflow gồm M4, M5, M6.

## 8. Các mốc quyết định

**Ngày 0** là ngày Trưởng phòng Vận hành duyệt kế hoạch; đề xuất **14/12/2026**. Kỳ đo hàng tuần chốt vào thứ Hai.

**Luật quyết định, theo thứ tự ưu tiên** (luật trên thắng luật dưới):

| Thứ tự | Nhánh | Điều kiện kích hoạt | Kỳ đo / thời điểm | Hành động · người thực hiện | Kiểm tra lại |
|---|---|---|---|---|---|
| 1 | **DỪNG** chủ đề chính sách của bot | M1 có ≥ 1 lỗi nghiêm trọng trong mẫu tuần, **hoặc** M4 có ≥ 1 ca trong tuần. **Hiện tại đã thỏa** (E2: 2 ca), nên áp ngay từ ngày 0–3. | Hàng tuần, và ngay khi có ca `LOI_BOT`. | Trong 24 giờ, Trưởng phòng ra lệnh tắt và vendor tắt chủ đề chính sách; mọi câu chính sách chuyển người (W2). Bot vẫn tra vận đơn và tồn kho. | Bật lại khi bộ 30 câu bẫy cho 0 lỗi nghiêm trọng **và** thẻ đã được duyệt. Ở chặng 31–60, nếu luật này kích hoạt **2 lần** thì dừng hẳn bot trả lời chính sách đến hết ngày 90; bot chỉ còn tra vận đơn và tồn kho. |
| 2 | **DỪNG** gợi ý tag W3 | M3 < 90% (hoặc có tag < 85%) tại ngày 90. | Ngày 30, 60, 90. | Chuyên viên khiếu nại báo, Trưởng phòng quyết định gỡ tính năng; W3 làm tay. | Chỉ thử lại khi vendor đưa phiên bản mới, đánh giá lại bằng 2 tuần chạy bóng. |
| 3 | **SỬA** | M2 < 90%, hoặc P90 của M5 > 10 phút, hoặc M3 chưa đạt trước ngày 90, hoặc baseline chưa đủ mẫu. | Hàng tuần. | TL và vendor sửa quy tắc hoặc thẻ theo cột "Hành động nếu xấu" của chỉ số tương ứng; giữ phạm vi hiện tại, không mở thêm chủ đề. | Kỳ đo tuần kế tiếp; quá 3 tuần liên tiếp không cải thiện thì đưa lên Trưởng phòng tại mốc gần nhất. |
| 4 | **TIẾP TỤC** (trong phạm vi đã sửa) | M1 = 0 lỗi nghiêm trọng **và** M4 = 0 ca trong **4 tuần liên tiếp**, **và** M2 ≥ 95%, **và** M5 đạt mục tiêu đã chốt. | Mốc ngày 60. | Giữ cấu hình; TL tiếp tục QA tuần. | Mốc ngày 90. |
| 5 | **MỞ RỘNG** (thêm chủ đề cho bot, hoặc bật *Delegated* ở W3) | Đủ điều kiện ở luật 4 tại ngày 90; với W3 thêm M3 đạt và M6 không xấu hơn baseline; **và** đã có owner vận hành (TL), SLA vendor bằng văn bản, KPI phòng đổi sang M1/M4/M5. | Mốc ngày 90. | Trưởng phòng quyết định; mỗi lần chỉ mở thêm **một** chủ đề, có bộ câu bẫy riêng. | QA tuần như cũ; luật 1 vẫn áp dụng. |

**Khi chỉ số trái chiều:** ưu tiên **M1, M4 (rủi ro)**, rồi **M2, M5 (trải nghiệm ca khó)**, rồi **M6 (năng suất W3)**, cuối cùng là **M7 (sử dụng)**. Ví dụ: M7 giảm từ 65% xuống 45% trong khi M1, M4 đạt 0 thì vẫn **tiếp tục**. Nếu W3 nhanh hơn (M6a tốt) nhưng bị trả lại nhiều hơn (M6b xấu) thì coi là **xấu** và tắt gợi ý, vì làm lại tốn công hơn thời gian tiết kiệm được.

### 8.1 Lộ trình 30–60–90 ngày

| Chặng | Việc phải xong | Người phụ trách | Dữ liệu xem tại mốc | Điều kiện qua mốc | Nếu không qua |
|---|---|---|---|---|---|
| **0–30 ngày** (14/12/2026 → 13/01/2027) | Ngày 0–3: tắt chủ đề chính sách khỏi bot (luật 1). Đến ngày 7: phương án hỗ trợ chuẩn cho lỗi bot và tag `LOI_BOT` chạy trong CRM. Đến ngày 10: xác minh với vendor cấu hình chính sách, quy tắc chuyển người và định nghĩa 65%; chấm baseline M1, M2. Đến ngày 14: baseline M4, M5, M6; TL viết xong và Trưởng phòng duyệt bộ thẻ chính sách. Đến ngày 21: vendor cấu hình thẻ, quy tắc tín hiệu và tóm tắt 5 trường; chạy bộ 30 câu bẫy và 20 kịch bản chuyển người. Ngày 15: bật chạy bóng W3. | Trưởng phòng Vận hành (duyệt, tắt/bật), TL (thẻ, baseline, QA), vendor (cấu hình), chuyên viên khiếu nại (chấm cùng TL, M3) | Baseline M1, M2, M4, M5, M6; kết quả test câu bẫy và kịch bản chuyển người; định nghĩa M7. | Baseline đủ mẫu (100 + 100 phiên); 30 câu bẫy cho 0 lỗi nghiêm trọng; 20/20 kịch bản chuyển đúng; thẻ đã duyệt. Khi đó bật lại chủ đề chính sách dạng trích thẻ. | Giữ bot ở chế độ chỉ tra vận đơn và tồn kho; chính sách xử lý bằng người. Vendor sửa và test lại sau 2 tuần. Nếu baseline thiếu mẫu, kéo dài kỳ lấy mẫu thêm 14 ngày. |
| **31–60 ngày** (→ 12/02/2027) | Vận hành luồng TO-BE ở W1, W2. QA tuần 50 + 50 phiên. Đóng lỗi `LOI_BOT` với vendor trong 5 ngày làm việc. Trưởng phòng gửi báo cáo tuần theo mẫu mới (M1, M4, M2, M5 lên đầu). Đọc M3 kỳ đầu (ngày 30) và kỳ hai (ngày 44). | TL (QA, đóng lỗi), vendor (sửa), Trưởng phòng (báo cáo), chuyên viên khiếu nại (M3) | M1, M2, M4, M5 theo tuần; M3 hai kỳ. | Luật 4: M1 = 0 nghiêm trọng và M4 = 0 trong 4 tuần liên tiếp; M2 ≥ 95%; M5 đạt mục tiêu. | Luật 1 kích hoạt 2 lần thì dừng bot trả lời chính sách đến hết ngày 90. Nếu chỉ M2/M5 chưa đạt thì **sửa** (luật 3), giữ phạm vi, đánh giá lại ở ngày 90. |
| **61–90 ngày** (→ 14/03/2027) | So M1, M2, M4, M5 với baseline. Quyết định W3: nếu M3 đạt thì bật *Delegated* và theo dõi M6. Chốt owner vận hành, SLA vendor bằng văn bản, đổi KPI phòng từ tỷ lệ bot tự trả lời sang M1/M4/M5. | Trưởng phòng Vận hành (quyết định), TL, chuyên viên khiếu nại, vendor | Toàn bộ M1–M7 so với baseline. | Luật 5: đủ chất lượng **và** có owner, SLA, KPI mới. Khi đó mở thêm một chủ đề cho bot. | Giữ phạm vi đã sửa, không mở rộng. M3 chưa đạt thì dừng gợi ý tag (luật 2). Nếu M1 hoặc M4 vẫn còn lỗi thì giữ bot ở mức tra vận đơn và tồn kho, đưa vấn đề vào đánh giá hợp đồng vendor. |
