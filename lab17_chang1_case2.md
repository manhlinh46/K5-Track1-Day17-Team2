# Lab ngày 17 · Chặng 1 — Đặt giả thuyết

**Case:** Case 2 — Đặt vé du lịch: Săn vé tự động
**Tên nhóm:** Team2 · **Thành viên:** Bùi Mạnh Linh, Vũ Đức Thắng

> Mọi nội dung dưới đây là hypothesis, chưa phải fact về user. Bản nháp có AI hỗ trợ, cần khai báo trong README.

---

## 1. Solution — Gỡ solution khỏi hình thức cụ thể

**Directive nguyên văn:** Trong app đặt vé, người dùng chọn một chặng muốn đi, khoảng ngày có thể đi và mức giá mong muốn. AI theo dõi giá vé của chặng đó để: (1) dự đoán khi nào giá có thể giảm, (2) báo cho người dùng khi giá chạm mức đã đặt, (3) tự giữ chỗ ở mức giá đó trong 15 phút, (4) nhả chỗ nếu người dùng không thanh toán trong 15 phút.

**Phần đang mô tả feature, giao diện hay công nghệ:** "AI theo dõi", "dự đoán giá", "tự giữ chỗ", "15 phút", "nhả chỗ", "thông báo kèm chỗ đã giữ".

**Capability trung tính:** Giúp người sắp đi một chặng nhận ra thời điểm mua vé hợp lý theo mức giá họ chấp nhận, mà không phải tự canh giá liên tục. Khi thời điểm đó đến, họ có đủ thời gian để quyết định mà không mất cơ hội.

**Giả định ngầm cần lưu ý:** cách triển khai được giao không phải cách duy nhất. Giữ chỗ 15 phút còn giả định hãng hoặc nhà xe cho phép giữ giá, và đó là giả định kỹ thuật lớn.

---

## 2. Change — Chuỗi thay đổi được kỳ vọng

**Chuỗi:** Solution → user đặt điều kiện rồi không cần tự canh giá → user nhận thông báo và phản ứng kịp trong 15 phút → user chốt vé ở mức giá họ chấp nhận → **Outcome:** mua vé với giá tốt hơn và ít công sức hơn.

**Các thay đổi được kỳ vọng:**
1. User tự đặt được mức giá mong muốn và chuyển việc canh giá sang app. Họ phải có "mức giá chấp nhận được" trong đầu và tin dự đoán của app.
2. User mở thông báo và quyết định thanh toán trong 15 phút.
3. User mua ở mức giá thấp hơn so với tự mua, hoặc không bỏ lỡ giá tốt.

**Output và outcome:**
- Output nhóm tạo ra: thông báo, dự đoán, chỗ giữ 15 phút.
- Outcome nhóm chỉ ảnh hưởng được: tiền tiết kiệm, công sức giảm, sự yên tâm.

**Nếu user không đổi hành vi?** Nếu họ không đặt mức giá, không mở thông báo, hoặc không thanh toán kịp 15 phút, giữ chỗ bị nhả và outcome không xảy ra.

---

## 3. Actor — Các nhóm người liên quan

| Actor | Họ đang làm gì | Pain / hậu quả có thể có | Hưởng lợi thế nào |
|---|---|---|---|
| **Hành khách linh hoạt ngày** (người đặt vé) | Theo dõi giá, so sánh, cân nhắc chờ hay mua | Không biết mua lúc nào. Tốn công kiểm tra lặp lại. Mua vội giá cao, hoặc chờ rồi giá tăng hay hết chỗ | Tiết kiệm tiền, công và nỗi lo |
| **Người đặt hộ** (cho gia đình, nhóm) | Phải hỏi ý kiến và gom tiền trước khi thanh toán | 15 phút không đủ để thống nhất, nên mất chỗ | Ít phải canh giá hộ cả nhóm |
| **Hãng / nhà xe / tàu** | Bán vé theo giá động | Ghế bị giữ mà không bán, mất cơ hội bán cho người khác | Có thêm đơn nếu user chốt nhanh |
| **Nền tảng (app đặt vé)** | Vận hành tính năng | Chi phí tích hợp giữ chỗ. Bị khiếu nại nếu dự đoán sai | Tăng tỷ lệ chốt vé và giữ chân user |

**Actor điều tra trước:** hành khách đã đặt vé xe, tàu hoặc máy bay trong tháng gần đây.

**Vì sao chọn nhánh này:** họ vừa là người dùng feature vừa là người chịu pain trực tiếp, khớp tiêu chí người phỏng vấn của case, và có thể kể lần đặt vé gần nhất. Hãng và nền tảng khó tiếp cận trong 45 phút. Người đặt hộ là nhánh phụ, sẽ lộ ra nếu user kể chuyến đi nhóm.

---

## 4. Situation & Job

**Tình huống bắt đầu:** user có kế hoạch đi một chặng, ngày còn linh hoạt hoặc chưa gấp. Họ xem giá và chưa chắc nên mua ngay hay chờ.
→ **Muốn hoàn thành:** mua vé cho chuyến đi với mức giá chấp nhận được.
→ **Hiện tại làm thế nào (giả định):** tự mở app hoặc web nhiều lần, so sánh nhiều ngày, nhắc bản thân, hỏi người quen, hoặc mua luôn cho yên tâm.
→ **Điểm bắt đầu vướng:** không biết giá hiện tại cao hay thấp, và không biết giá sẽ lên hay xuống.

**Mô tả Situation & Job:** Khi có một chuyến đi dự định nhưng chưa chốt thời điểm mua vé, hành khách đang cố mua được vé với giá chấp nhận được bằng cách tự kiểm tra giá nhiều lần và so sánh các ngày.

**JTBD Hypothesis:** Khi tôi có kế hoạch đi một chặng nhưng chưa chắc nên mua vé lúc nào, tôi muốn biết thời điểm mua hợp lý mà không phải canh giá liên tục, để có thể chốt vé với mức giá tôi chấp nhận được và yên tâm về kế hoạch.

Job này vẫn còn nếu bỏ AI và bỏ tính năng khỏi bối cảnh.

---

## 5. Pain — Các cách giải thích cạnh tranh

**Pain Hypothesis A (barrier là theo dõi giá):** Khi có chuyến đi ngày còn linh hoạt, hành khách gặp khó khăn trong việc mua vé đúng thời điểm vì giá thay đổi mà họ phải tự kiểm tra lặp lại và không biết xu hướng giá. Hậu quả là mất thời gian, hoặc mua vội với giá cao, hoặc chờ quá lâu rồi giá tăng hay hết vé.

**Pain Hypothesis B (cách giải thích cạnh tranh, barrier là sự bất định về kế hoạch):** Khi có chuyến đi dự định, hành khách gặp khó khăn trong việc chốt vé vì chưa chắc chắn về lịch cá nhân (xin nghỉ, người đi cùng, lịch cố định). Hậu quả là trì hoãn mua và mua muộn với giá cao. Giá chỉ là yếu tố phụ.

Nếu B đúng thì canh giá giỏi mấy cũng không giải quyết được vấn đề. Hai giả thuyết này dẫn đến hai hướng giải pháp khác nhau.

**Giả thuyết nhóm chọn điều tra trước:** A

**Lý do:** A là pain nằm ngay sau solution directive nên cần kiểm tra trước. Câu chuyện "lần gần nhất đặt vé" cũng sẽ làm lộ B nếu B mạnh hơn. Cả hai cùng được khai thác trong một cuộc phỏng vấn, nên chọn A không làm mất cơ hội thấy B.

---

## 6. Evidence — Điều cần tìm trước khi viết câu hỏi

| Cần kiểm tra | Evidence làm nhóm tin hơn | Evidence làm nhóm nghi ngờ hoặc bác bỏ |
|---|---|---|
| **Situation có thật** | User kể được một chuyến gần đây mà họ đã cân nhắc chờ giá hoặc so sánh giá trước khi mua | Họ mua ngay khi biết lịch, không cân nhắc giá. Hoặc lịch cố định, giá không phải yếu tố quyết định |
| **Pain có ý nghĩa** | Kể được lần mua đắt hơn dự tính, bỏ lỡ giá tốt, hoặc tốn đáng kể thời gian canh giá | Họ coi giá chênh là bình thường và sống chung dễ dàng |
| **Workaround tồn tại** | Đã dùng cách nào đó: mở app lặp lại, đặt nhắc, so sánh nhiều trang, nhờ người quen, theo dõi trên app khác | Không làm gì cả, hoặc chưa từng chủ động tìm cách |
| **Consequence tồn tại** | Có hậu quả cụ thể: mất tiền, mất vé, đổi kế hoạch, cãi nhau với người đi cùng | Hậu quả nhỏ hoặc không nhớ được hậu quả cụ thể |
| **Pattern có lặp** | Chuyện xảy ra ở nhiều chuyến, không chỉ một lần | Chỉ một lần, hoặc chỉ khi có điều kiện đặc biệt (dịp lễ) |

---

## Chốt Problem Hypothesis và park solution

**Problem Hypothesis mang sang Chặng 2:** Hành khách có chuyến đi ngày linh hoạt gặp khó khăn trong việc chọn đúng thời điểm mua vé vì phải tự theo dõi giá mà không biết xu hướng. Hậu quả là mất công, mua vội giá cao hoặc bỏ lỡ giá tốt.

**Điều gì phải đúng để giả thuyết đứng vững:**
- User thật sự đã cân nhắc "mua ngay hay chờ" trong các chuyến gần đây.
- Họ đã có workaround chủ động và tốn công.
- Họ kể được hậu quả cụ thể, không chỉ nói chung.
- Việc này lặp lại ở nhiều chuyến.

**Điều gì có thể khiến nhóm sửa hoặc bác bỏ:**
- Phần lớn user mua ngay khi có lịch, giá không phải mối bận tâm chính (hướng Pain B hoặc pain nhỏ).
- Lịch hoặc người đi cùng mới là rào cản chính.
- Họ không có workaround và không thấy bất tiện.
- Họ kể việc đã chọn chờ hay mua mà không lo lắng gì.

### Solution Parking Lot

| # | Hướng giải quyết có thể có | AI / Không AI |
|---|---|---|
| 1 | Cảnh báo giá theo ngưỡng đơn giản, không dự đoán | Không AI |
| 2 | Lịch giá theo ngày, hiển thị ngày rẻ nhất trong khoảng linh hoạt | Không AI |
| 3 | Dự đoán xu hướng giá kèm khuyến nghị "mua ngay hoặc chờ" | AI |
| 4 | Khóa giá có đặt cọc nhỏ trong 24-48 giờ, thay vì giữ chỗ 15 phút | Không AI |
| 5 | Hoàn chênh lệch nếu giá giảm sau khi mua | Không AI |

---

**CHECKPOINT 1:** chuỗi Solution → Change → Actor → Situation & Job → Pain → Evidence đã đủ, có hai cách giải thích cạnh tranh (A và B), và đã nêu điều gì có thể làm giả thuyết sai.
