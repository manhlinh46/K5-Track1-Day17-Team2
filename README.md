# Lab ngày 17 — Team2 · Case 2: Săn vé tự động

**Thành viên** — Bùi Mạnh Linh (2A202603539), Vũ Đức Thắng (2A202603601).

---

## 1. Case đã chọn

**Case 2 — Đặt vé du lịch: Săn vé tự động**

> Trong app đặt vé, người dùng chọn một chặng muốn đi, khoảng ngày có thể đi và mức giá mong muốn. AI theo dõi giá vé của chặng đó để: 1. Dự đoán khi nào giá có thể giảm. 2. Báo cho người dùng khi giá chạm mức đã đặt. 3. Tự giữ chỗ ở mức giá đó trong 15 phút. 4. Nhả chỗ nếu người dùng không thanh toán trong 15 phút.

| Thành phần | Mô tả |
|---|---|
| **Trigger** | Giá vé của chặng đang theo dõi chạm mức người dùng đặt. |
| **Input** | Chặng, khoảng ngày có thể đi, mức giá mong muốn và lịch sử giá. |
| **AI action** | Dự đoán xu hướng giá. Khi giá chạm ngưỡng, hệ thống gửi thông báo và giữ chỗ trong 15 phút. |
| **Output** | Thông báo kèm chỗ đã giữ, mức giá và thời hạn thanh toán. |
| **User control** | Người dùng thanh toán để mua vé hoặc để chỗ tự nhả khi hết hạn. |

---

## 2. Problem Hypothesis Brief (kết quả Chặng 1)

[Bản phân tích Chặng 1](Chang1DatGiathuyet.md)

| Thành phần | Nội dung |
|---|---|
| **Capability trung tính** | Giúp người đi cân nhắc mua ngay hay chờ, biết kịp thời khi có vé hợp với chặng, khoảng ngày và ngân sách, và có thời gian quyết định mua ở mức giá đó. |
| **Change** | Theo dõi giá, báo và giữ chỗ → người đi biết kịp thời khi có vé phù hợp → họ xem lại chuyến và thanh toán trong thời gian giữ nếu muốn mua → tăng cơ hội mua trong ngân sách và giảm công dò giá. |
| **Output và outcome** | Output gồm dự báo giá, thông báo và chỗ giữ trong 15 phút. Outcome kỳ vọng là người đi bớt kiểm tra giá thủ công và có thêm cơ hội mua đúng vé. |
| **Actor điều tra trước** | Người đã tự tìm và đặt vé xe, tàu hoặc máy bay cho chuyến đi của mình trong tháng qua. Ưu tiên người linh hoạt được ngày đi và có cân nhắc giá trước khi mua. |
| **Actor liên quan** | Người đi cùng hoặc người nhà có thể cần xác nhận lịch. Người duyệt chi có thể quyết định khi nào mua. Nhà cung cấp vé quản lý giá, số chỗ và thời hạn giữ. |
| **Situation & Job** | Khi chuẩn bị về quê cuối tuần và có thể đi tối thứ Sáu hoặc sáng thứ Bảy, người tự đặt vé cố chọn một chuyến hợp lịch và ngân sách bằng cách so sánh giờ đến và tổng giá của các chuyến trong hai khung giờ. |
| **JTBD** | Khi chuẩn bị về quê cuối tuần và có thể linh hoạt giờ khởi hành, tôi muốn chọn được chuyến xe đến đúng lúc với mức giá mình chi được, để chốt kế hoạch về quê. |
| **Pain A (điều tra trước)** | Phát hiện vé phù hợp quá muộn: người đi đã sẵn sàng mua nhưng chỉ kiểm tra giá vào một vài thời điểm, nên biết đến chuyến phù hợp khi vé đã tăng giá hoặc hết chỗ. |
| **Pain B (cạnh tranh)** | Đã thấy vé nhưng chưa chốt được: người đi thấy vé trong ngân sách nhưng phải chờ người nhà xác nhận giờ đón. Khi xác nhận xong thì vé đã tăng giá hoặc hết chỗ. |
| **Cách phân biệt A và B** | Đối chiếu lúc người đi sẵn sàng mua, lúc họ biết đến vé và khoảng thời gian vé còn bán ở giá phù hợp. Nếu họ đã sẵn sàng trong thời gian vé còn bán nhưng biết đến sau khi giá đổi hoặc hết chỗ, trường hợp đó ủng hộ A. Nếu họ thấy vé khi còn mua được nhưng phải chờ xác nhận, trường hợp đó ủng hộ B. |

**Problem Hypothesis mang sang Chặng 2**

> Khi chuẩn bị về quê cuối tuần, có thể đi tối thứ Sáu hoặc sáng thứ Bảy và đã sẵn sàng mua, người tự đặt vé có thể lỡ chuyến phù hợp vì chỉ kiểm tra giá vào từng thời điểm. Họ có thể phải dò giá nhiều lần, trả thêm tiền hoặc chọn giờ đi kém thuận tiện hơn.

**Điều phải đúng** — Vé hợp giờ và tổng giá từng còn bán trong lúc người đi đã sẵn sàng mua. Họ biết đến vé sau khi cơ hội mua ở giá đó đã qua, và việc phát hiện muộn gây hậu quả cụ thể.

**Điều khiến nhóm sửa hoặc bác bỏ**

- Người đi thường thấy vé khi còn mua được nhưng phải chờ xác nhận giờ đón → chuyển sang B.
- Họ thường mua được vé phù hợp sau vài lần kiểm tra → xem lại vấn đề này có đáng giải quyết không.
- Tình huống chỉ lặp lại vào dịp cao điểm → thu hẹp giả thuyết về những dịp đó.

**Evidence Map**

| Cần kiểm tra | Bằng chứng cần tìm |
|---|---|
| Tình huống và trở ngại | Một lần đặt cụ thể với chặng, giờ có thể đi, ngân sách và trình tự thấy giá, sẵn sàng mua, đặt vé. |
| Cách đang xử lý | Các lần quay lại xem giá, cách so sánh, việc đặt nhắc hoặc nhờ người khác theo dõi nếu đã từng làm. |
| Hậu quả | Tổng tiền thực trả, mức chênh với vé tương đương hoặc thay đổi về giờ đi và kế hoạch. |
| Mức độ lặp lại | Một lần đặt khác có diễn biến tương tự, hoặc dấu hiệu cho thấy khó khăn chỉ xuất hiện vào dịp đặc biệt. |

**Solution Parking Lot**

| Hướng có thể thử | Cách triển khai |
|---|---|
| Báo khi tổng giá chạm ngưỡng đã chọn. | Không sử dụng AI |
| Hiển thị giá và số chỗ còn lại của nhiều khung giờ cùng lúc. | Không sử dụng AI |
| Cho người đi chủ động giữ chỗ, nếu nhà cung cấp hỗ trợ. | Không sử dụng AI |
| Gửi lựa chọn vé để người nhà xác nhận giờ đón. | Không sử dụng AI |
| Dự báo xu hướng giá để hỗ trợ quyết định mua hay chờ. | AI |

---

## 3. Conversation Guide (Chặng 2, phiên bản cuối)

[Bản chuẩn bị Chặng 2 và Big 3](Chang2ChuanBiPV.md)

**Đối tượng** — Người đã tự tìm và đặt vé xe, tàu hoặc máy bay cho chuyến đi của mình trong 30 ngày qua và có thể chọn giữa ít nhất hai giờ hoặc ngày khởi hành.  
**Thời lượng dự kiến** — Khoảng 30–45 phút.

**Câu tuyển người**

> Trong 30 ngày qua, chuyến nào anh/chị đã tự đặt vé và có thể chọn giữa vài giờ hoặc ngày đi?

**Lời mở đầu**

> Em muốn nghe anh/chị kể về một lần tự tìm và đặt vé gần đây. Anh/chị cứ kể từ lúc bắt đầu tìm đến lúc mua vé.

Xin phép trước khi ghi âm.

**Câu mở chuyện**

> Với chuyến vừa nhắc tới, lúc đầu anh/chị định đi khi nào và đã bắt đầu tìm vé ra sao?

**Ba câu hỏi chính**

| Điều cần học | Câu hỏi chính | Hỏi thêm khi cần |
|---|---|---|
| **1. Khi nào thấy vé và khi nào có thể mua?** | Trong lần đó, có chuyến nào anh/chị tính đặt không? Nếu có, sau khi thấy chuyến đó, anh/chị làm gì tiếp? | Anh/chị thấy chuyến đó lúc nào và giá bao nhiêu? Đến lúc nào anh/chị đã có thể mua? Trước đó còn điều gì cần xác nhận không? Lúc định mua, vé còn ở mức giá đã thấy không? |
| **2. Kết quả thực tế ảnh hưởng thế nào đến chi phí và kế hoạch?** | Cuối cùng anh/chị mua vé chuyến nào? So với lúc đầu anh/chị tính đi, có gì thay đổi? | Tổng cộng anh/chị trả bao nhiêu? Anh/chị chọn chuyến đó vì điều gì? |
| **3. Cách tìm vé có lặp lại và tốn bao nhiêu công?** | Trước chuyến này, lần gần nhất anh/chị tự đặt vé là chuyến nào? Lần đó anh/chị tìm vé ra sao? | Anh/chị đã xem giá bằng cách nào? Nếu có quay lại xem, khoảng bao nhiêu lần và mất bao lâu? |

**Khi cần quay lại câu chuyện**

- **Deflect — Khi người tham gia khen.** “Cảm ơn anh/chị. Quay lại chuyến vừa kể, lúc đó anh/chị đã làm gì tiếp?”
- **Anchor — Khi câu trả lời nói về thói quen hoặc dự định.** “Lần gần nhất chuyện đó xảy ra là khi nào? Lúc đó anh/chị làm gì?”
- **Dig — Khi người tham gia đề xuất cách xử lý.** “Cách đó giúp anh/chị làm được việc gì? Lần gần nhất cần làm việc đó, anh/chị đã xử lý thế nào?”

**Kết thúc** — “Còn điều gì về lần đặt vé này mà em chưa hỏi nhưng anh/chị thấy quan trọng không?” Cảm ơn người tham gia và xin phép liên hệ lại nếu cần.

**Đã sửa gì sau phỏng vấn**

| Bản trước | Bản cuối | Vì sao sửa |
|---|---|---|
| Mở đầu bằng câu hỏi chung về việc đặt vé. | “Với chuyến vừa nhắc tới, lúc đầu anh/chị định đi khi nào và đã bắt đầu tìm vé ra sao?” | P01 hỏi lại vì câu hỏi mở đầu còn rộng. Nhắc đúng chuyến giúp người tham gia bắt đầu từ một lần cụ thể. |
| “Khi lần đầu thấy một chuyến mà anh có dự định cân nhắc mua thì anh sẽ làm gì tiếp theo?” | “Sau khi thấy chuyến đó, anh/chị làm gì tiếp?” | P03 trả lời về cách thường so sánh giữa các hãng. Hỏi theo dòng thời gian giúp tìm được hành động đã xảy ra và hai mốc cần để phân biệt Pain A với Pain B. |
| “Chuyến đó có khác với kế hoạch ban đầu của anh không?” | “Cuối cùng anh/chị mua vé chuyến nào?” Hỏi thêm “Tổng cộng anh/chị trả bao nhiêu?” và hỏi riêng về thay đổi lịch đi. | P03 kể chuyến bay trễ 15 phút, còn giá thực trả và lý do chọn vé chưa rõ. Hỏi cụ thể giúp xác định hậu quả của việc chọn vé. |
| “Anh đã xử lý tình huống tương tự như thế bao giờ chưa?” | “Trước chuyến này, lần gần nhất anh/chị tự đặt vé là chuyến nào? Lần đó anh/chị tìm vé ra sao?” | P03 kể tiêu chí chọn vé thường dùng. Hỏi về một chuyến trước đó giúp kiểm tra hành vi có lặp lại và tốn bao nhiêu công. |

---

## 4. Kết quả phỏng vấn (Chặng 3)

| Người ghi | Bản ghi | Liên kết ghi âm |
|---|---|---|
| Bùi Mạnh Linh (2A202603539) | [P01 và P02](interview/2A202603539-notes.md) | [Tệp liên kết](interview/2A202603539-recording-link.md) |
| Vũ Đức Thắng (2A202603601) | [P03](interview/2A202603601-nodes.md) | [Tệp liên kết](interview/2A202603601-recording-l%E1%BB%8Bnk.md) |

| Người tham gia | Hành vi hoặc kết quả được kể | Dữ liệu còn thiếu |
|---|---|---|
| **P01** | Mô tả cách xem giá và ghế trên Traveloka hoặc website hãng, tham khảo các hãng khác và thường giữ chuyến đã nhắm. | Trình tự của lần đặt gần nhất, ngày đặt, số lần kiểm tra và hậu quả cụ thể. |
| **P02** | Mở app Vietjet và đặt chuyến 19 giờ. Việc chọn giờ bay phải tính đến thời gian di chuyển từ quê lên thành phố. | Ngày đặt, lý do chọn 19 giờ thay cho giờ trưa hoặc chiều dự tính, và mức giá thực trả. |
| **P03** | Có thể chọn giữa hai ngày bay để đi thi. Nhớ chuyến muốn bay nhất có giá khoảng 1,6 triệu đồng. Cuối cùng bay Vietjet và chuyến bay trễ khoảng 15 phút. | Thời điểm thấy vé và sẵn sàng mua, vé đã mua có phải vé khoảng 1,6 triệu đồng hay không, giá thực trả và các lần so sánh trong giao dịch cụ thể. |

**Đối chiếu giả thuyết** — Ba bản ghi hiện chưa xác nhận trường hợp phát hiện vé quá muộn sau khi đã sẵn sàng mua (Pain A), hoặc đã thấy vé nhưng phải chờ người khác xác nhận (Pain B). P02 cho thấy lịch di chuyển có thể chi phối giờ bay. P03 cho thấy khả năng chọn giữa hai ngày có thể giúp người đi cân nhắc giá. Mức độ phổ biến và hậu quả của hai trở ngại vẫn chưa rõ.

**Giới hạn và bước kiểm tra tiếp** — Cả ba người kể về vé máy bay. P01 và P02 chưa xác nhận lần đặt nằm trong 30 ngày. Để kiểm tra giả thuyết về chuyến xe về quê cuối tuần, cần phỏng vấn thêm người vừa đặt vé cho tình huống đó. Ghi đủ thời điểm thấy giá, thời điểm có thể mua, giá thực trả và các lần xem lại trước khi cân nhắc một hướng trong Parking Lot.

---

## 5. Practice Reflection (Chặng 4)

Ba câu tự rà soát dưới đây được soạn dựa trên bản ghi của từng thành viên.

### Bùi Mạnh Linh — 2A202603539

1. **Điều gì từ bản ghi khiến nhóm xem lại giả thuyết?**  
   P01 mô tả việc tham khảo thêm nhưng thường giữ chuyến đã nhắm. P02 đặt trực tiếp trên app Vietjet và cân nhắc giờ đến sân bay. Hai bản ghi gợi ý rằng một số người có thể chọn vé ngay khi thấy phương án phù hợp, và lịch di chuyển cũng có thể quyết định giờ bay.
2. **Câu hỏi nào cần sửa và sẽ hỏi lại thế nào?**  
   P01 hỏi lại vì câu mở đầu về đặt vé còn rộng. Câu mở mới là “Với chuyến vừa nhắc tới, lúc đầu anh/chị định đi khi nào và đã bắt đầu tìm vé ra sao?”
3. **Cần làm gì khác ở buổi phỏng vấn tiếp theo?**  
   Xác nhận lần đặt nằm trong 30 ngày, rồi ghi theo thứ tự lúc thấy vé, lúc có thể mua và lúc đặt. Nếu người tham gia đổi giờ so với dự tính, hỏi điều gì khiến họ đổi và họ đã trả bao nhiêu.

### Vũ Đức Thắng — 2A202603601

1. **Điều gì từ bản ghi khiến nhóm xem lại giả thuyết?**  
   P03 linh hoạt giữa hai ngày và nói thường ưu tiên chi phí trước giờ bay. Mức khoảng 1,6 triệu đồng là giá của chuyến P03 muốn bay nhất theo trí nhớ. Giá đã trả và việc P03 có lỡ mức giá đó hay không vẫn chưa xác định được.
2. **Câu hỏi nào cần sửa và sẽ hỏi lại thế nào?**  
   Câu “anh sẽ làm gì tiếp theo?” nhận được lời kể về cách thường so sánh giữa các hãng. Câu hỏi sửa lại là “Lúc thấy chuyến giá khoảng 1,6 triệu đồng, anh đã làm gì tiếp theo?”
3. **Cần làm gì khác ở buổi phỏng vấn tiếp theo?**  
   Hỏi lần lượt thời điểm thấy giá, lúc có thể mua, chuyến cuối cùng đã đặt, tổng giá và lý do chọn. Nếu người tham gia kể chuyến bay bị trễ, hỏi riêng xem việc tìm và chọn vé đã làm thay đổi kế hoạch ra sao.

---

## 6. AI Support Log

| AI giúp gì | Ai dùng | Điểm sai hoặc hời hợt | Nhóm đã sửa thế nào |
|---|---|---|---|
| Soạn bản nháp Chặng 1 gồm capability, actor, Pain A/B và Evidence Map | Vũ Đức Thắng (Codex) | Situation và JTBD ban đầu còn rộng, khó gắn với một lần đặt vé cụ thể. Pain B cần một lý do trì hoãn rõ hơn. | Đặt bối cảnh về quê cuối tuần với hai khung giờ. Cụ thể hóa Pain B bằng việc chờ người nhà xác nhận giờ đón. Đối chiếu lúc thấy vé với lúc có thể mua. |
| Dựng khung Conversation Guide từ bảng Evidence và tổng hợp README | Bùi Mạnh Linh (Claude Code) | Guide dựng trước phỏng vấn nên chưa được thử với người thật. | Đổi sang câu hỏi về một lần đặt vé cụ thể và hỏi theo thứ tự từ lúc thấy vé đến lúc mua. Các thay đổi nằm trong bảng **Đã sửa gì sau phỏng vấn**. |
| Viết lại câu hỏi bằng lời dễ hiểu, định dạng bản ghi P03 và soạn phần phản tư từ ghi chú | Vũ Đức Thắng (Codex) | Bản câu hỏi đầu còn dài. Bản chép P03 thiếu giá thanh toán, mốc thời gian và chi tiết về lần đặt cụ thể. | Dùng ba câu chính và các câu hỏi ngắn để đào sâu. Ghi rõ đâu là giá P03 nhớ, đâu là dữ liệu còn thiếu, rồi đối chiếu với hai giả thuyết. |

