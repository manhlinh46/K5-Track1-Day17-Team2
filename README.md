# Lab ngày 17 — Team2 · Case 2: Săn vé tự động

**Thành viên:** Bùi Mạnh Linh (2A202603539), Vũ Đức Thắng (2A202603601). 


---

## 1. Case đã chọn

**Case 2 — Đặt vé du lịch: Săn vé tự động**

> Trong app đặt vé, người dùng chọn một chặng muốn đi, khoảng ngày có thể đi và mức giá mong muốn. AI theo dõi giá vé của chặng đó để: (1) dự đoán khi nào giá có thể giảm, (2) báo cho người dùng khi giá chạm mức đã đặt, (3) tự giữ chỗ ở mức giá đó trong 15 phút, (4) nhả chỗ nếu người dùng không thanh toán trong 15 phút.

---

## 2. Problem Hypothesis Brief (kết quả Chặng 1)

| Thành phần | Nội dung |
|---|---|
| **Capability trung tính** | Giúp người đi biết kịp thời khi có vé hợp với chặng, khoảng ngày và ngân sách của họ, và cho họ một khoảng thời gian để quyết định có mua ở mức giá đó hay không. |
| **Change** | Theo dõi giá, báo và giữ chỗ → người đi biết kịp thời khi có vé phù hợp → họ xem lại chuyến và thanh toán trong thời gian giữ → mua được vé trong ngân sách và ít phải tự dò giá. Output: dự báo, thông báo, chỗ giữ 15 phút. Outcome: ít công theo dõi hơn, mua được vé phù hợp. |
| **Actor điều tra trước** | Người đã tự tìm và đặt vé xe, tàu hoặc máy bay cho chuyến đi của mình trong tháng qua. Ưu tiên người linh hoạt được ngày đi và có cân nhắc giá trước khi mua. |
| **Situation & Job** | Khi chuẩn bị về quê cuối tuần và có thể đi tối thứ Sáu hoặc sáng thứ Bảy, người tự đặt vé cố chọn một chuyến hợp lịch và ngân sách bằng cách so sánh giờ đến và tổng giá của các chuyến trong hai khung giờ. |
| **JTBD** | Khi chuẩn bị về quê cuối tuần và có thể linh hoạt giờ khởi hành, tôi muốn chọn được chuyến xe đến đúng lúc với mức giá mình chi được, để chốt kế hoạch về quê. |
| **Pain A (điều tra trước)** | Phát hiện vé phù hợp quá muộn: người đi đã sẵn sàng mua nhưng chỉ kiểm tra giá vào một vài thời điểm, nên biết đến chuyến phù hợp khi vé đã tăng giá hoặc hết chỗ. |
| **Pain B (cạnh tranh)** | Đã thấy vé nhưng chưa chốt được: người đi thấy vé trong ngân sách nhưng phải chờ người nhà xác nhận giờ đón. Khi xác nhận xong thì vé đã tăng giá hoặc hết chỗ. |
| **Cách phân biệt A và B** | Xác định hai mốc trong lần đặt gần nhất: lúc người đi sẵn sàng mua và lúc họ lần đầu thấy vé ở mức giá phù hợp. Sẵn sàng trước rồi mới thấy vé thì nghiêng về A. Thấy vé trước rồi phải chờ xác nhận thì nghiêng về B. |

**Problem Hypothesis mang sang Chặng 2**

> Khi chuẩn bị về quê cuối tuần, có thể đi tối thứ Sáu hoặc sáng thứ Bảy và đã sẵn sàng mua, người tự đặt vé có thể lỡ chuyến phù hợp vì chỉ kiểm tra giá vào từng thời điểm. Họ có thể phải dò giá nhiều lần, trả thêm tiền hoặc chọn giờ đi kém thuận tiện hơn.

**Điều phải đúng:** lúc người đi chốt được thì đã có vé hợp giờ và hợp giá, họ biết đến vé sau khi cơ hội mua ở giá đó đã qua, và việc biết muộn gây hậu quả cụ thể.

**Điều khiến nhóm sửa hoặc bác bỏ**
- Người đi thường thấy vé khi còn mua được nhưng phải chờ xác nhận giờ đón → chuyển sang B.
- Họ thường mua được vé phù hợp sau vài lần kiểm tra → xem lại vấn đề này có đáng giải quyết không.
- Tình huống chỉ lặp lại vào dịp cao điểm → thu hẹp giả thuyết về những dịp đó.

**Solution Parking Lot:** (1) báo khi giá chạm ngưỡng, không cần AI; (2) hiện giá và số chỗ còn lại của hai khung giờ trên một màn hình; (3) cho người đi chủ động giữ chỗ; (4) gửi một chuyến cụ thể cho người nhà xác nhận; (5) dự báo xu hướng giá, có dùng AI.

---

## 3. Conversation Guide (phiên bản cuối)

> **TODO nhóm:** thay phần dưới bằng bản đã sửa sau phỏng vấn và điền bảng "Đã sửa gì". Hiện đây là bản dựng từ bảng Evidence của Chặng 1, chưa phản ánh phỏng vấn thật.

**Đối tượng:** người đã tự đặt vé xe, tàu hoặc máy bay cho chuyến đi của mình trong tháng qua. **Thời lượng:** khoảng 30–45 phút.

**Mở đầu (2–3 phút)**
- Giới thiệu mục đích: nhóm muốn hiểu cách mọi người đặt vé, không giới thiệu hay bán sản phẩm nào.
- Xin phép ghi âm. Nói rõ không có câu trả lời đúng hay sai.

**Phần 1 — Bối cảnh lần đặt vé gần nhất** (kiểm tra *Situation có thật*)
1. Lần gần nhất anh/chị tự đặt vé là cho chuyến nào? Đi từ đâu đến đâu, vào dịp gì?
2. Lúc đó anh/chị có thể đi vào những ngày hoặc giờ nào?
3. Anh/chị dự tính chi khoảng bao nhiêu cho vé?

**Phần 2 — Dòng thời gian từ lúc tìm đến lúc mua** (phân biệt *Pain A và B*)
4. Anh/chị bắt đầu xem giá từ khi nào? Lúc đó đã chắc chắn sẽ đi chưa?
5. Từ lúc bắt đầu xem đến lúc mua, anh/chị đã làm những gì? Kể lần lượt giúp em.
6. Lúc nào anh/chị thấy mình đã sẵn sàng mua?
7. Lần đầu anh/chị thấy một chuyến hợp giờ và hợp giá là lúc nào? Khi đó anh/chị làm gì?
8. Có ai khác cần xác nhận hoặc trả tiền trước khi anh/chị chốt không?

**Phần 3 — Cách đang xử lý** (kiểm tra *Workaround*)
9. Anh/chị đã kiểm tra giá bao nhiêu lần, bằng cách nào (mở app, đặt nhắc, nhờ người xem hộ…)?
10. Việc đó tốn của anh/chị bao nhiêu thời gian hoặc công sức?

**Phần 4 — Hậu quả** (kiểm tra *Consequence*)
11. Cuối cùng anh/chị mua vé nào, giá bao nhiêu? So với chuyến anh/chị muốn lúc đầu thì sao?
12. Có lần nào anh/chị phải trả thêm, đổi giờ hoặc đổi kế hoạch vì vé không? Chuyện đó diễn ra thế nào?

**Phần 5 — Mức độ lặp lại** (kiểm tra *Pattern*)
13. Chuyện như vậy có xảy ra ở những lần đặt vé khác không? Gần nhất là khi nào?
14. Nó chỉ xảy ra vào dịp lễ hay cao điểm, hay cả những cuối tuần bình thường?

**Kết thúc**
- "Còn điều gì về việc đặt vé mà em chưa hỏi nhưng anh/chị thấy quan trọng không?"
- Xin phép liên hệ lại nếu cần. Cảm ơn người được phỏng vấn.

**Nguyên tắc khi hỏi:** hỏi về chuyện đã xảy ra, không hỏi "nếu có tính năng X thì anh/chị có dùng không". Không nhắc đến solution. Đào sâu bằng "lúc đó cụ thể thế nào?" và "sau đó anh/chị làm gì?".

**Đã sửa gì sau phỏng vấn**

| Bản trước | Bản cuối | Vì sao sửa |
|---|---|---|
| `<câu hỏi cũ>` | `<câu hỏi mới>` | `<điều nhóm thấy khi phỏng vấn>` |

---

## 4. Practice Reflection (Chặng 4)

### Bùi Mạnh Linh — 2A202603539

1. **`<Câu hỏi 1 của Chặng 4>`**
   `<Trả lời>`
2. **`<Câu hỏi 2 của Chặng 4>`**
   `<Trả lời>`
3. **`<Câu hỏi 3 của Chặng 4>`**
   `<Trả lời>`

### Vũ Đức Thắng — `<mã học viên>`

1. **`<Câu hỏi 1 của Chặng 4>`**
   `<Trả lời>`
2. **`<Câu hỏi 2 của Chặng 4>`**
   `<Trả lời>`
3. **`<Câu hỏi 3 của Chặng 4>`**
   `<Trả lời>`

---

## 5. AI Support Log

| AI giúp gì | Ai dùng | Điểm sai hoặc hời hợt | Nhóm đã sửa thế nào |
|---|---|---|---|
| Soạn bản nháp Chặng 1 ([lab17_chang1_case2.md](lab17_chang1_case2.md)): gỡ solution thành capability, liệt kê actor, viết Pain A/B, bảng Evidence | `<tên>` | Situation và JTBD còn chung chung ("có kế hoạch đi một chặng, ngày còn linh hoạt"), khó dùng để hỏi về một lần đặt vé cụ thể. Pain B ("bất định về kế hoạch") quá rộng nên khó tách khỏi A khi phỏng vấn. | Viết lại thành tình huống cụ thể: về quê cuối tuần, đi tối thứ Sáu hoặc sáng thứ Bảy. Thu hẹp Pain B thành "đã thấy vé nhưng chờ người nhà xác nhận giờ đón". Thêm cách phân biệt A và B bằng hai mốc thời gian ([Chang1DatGiathuyet.md](Chang1DatGiathuyet.md)). |
| Dựng khung Conversation Guide từ bảng Evidence và tổng hợp README | Bùi Mạnh Linh (Claude Code) | Guide dựng trước phỏng vấn nên chưa được thử với người thật. | `<Ghi lại các câu nhóm đã sửa sau phỏng vấn>` |
| `<Lần dùng AI khác, nếu có>` | `<tên>` | `<…>` | `<…>` |
