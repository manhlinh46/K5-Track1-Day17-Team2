# Chặng 1 — Đặt giả thuyết

Mình chọn **Case 2 — Săn vé tự động** từ phần trao đổi trước và ưu tiên điều tra **người trực tiếp tìm và đặt vé cho chuyến đi của mình**. Đây là bản giả thuyết để nhóm đối chiếu với các nhánh tự suy luận và kiểm tra ở Chặng 2. Các hành vi bên dưới cần được xác minh qua phỏng vấn.

## 1. Solution - Gỡ solution khỏi hình thức cụ thể
**Case đã chọn** : Case 2 - Săn vé tự động
**Solution directive nguyên văn**

> Trong app đặt vé, người dùng chọn một chặng muốn đi, khoảng ngày có thể đi và mức giá mong muốn. AI theo dõi giá vé của chặng đó để: 1. Dự đoán khi nào giá có thể giảm. 2. Báo cho người dùng khi giá chạm mức đã đặt. 3. Tự giữ chỗ ở mức giá đó trong 15 phút. 4. Nhả chỗ nếu người dùng không thanh toán trong 15 phút.

**Capability trung tính**

Giúp người đi nhận biết kịp thời khi có vé phù hợp với chặng, khoảng ngày và ngân sách của họ, đồng thời có một khoảng thời gian để quyết định có mua vé ở mức giá đó hay không.

## 2. Change

**Theo dõi giá, báo và giữ chỗ → Người đi biết kịp thời khi có vé phù hợp → Họ xem lại chuyến và thanh toán trong thời gian giữ nếu vé đáp ứng nhu cầu → Tăng khả năng mua được vé trong ngân sách và giảm công dò giá.**

1. Biết sớm hơn. Người đi biết khi nào có vé đúng chặng, nằm trong khoảng ngày và mức giá đã đặt. Dự báo giá giúp họ cân nhắc mua ngay hay tiếp tục chờ.
2. Thay đổi cách tìm và mua vé. Người đi giảm số lần tự mở app kiểm tra giá. Khi nhận thông báo, họ xem giờ đi, tổng tiền và điều kiện vé, rồi thanh toán trong 15 phút nếu muốn mua.
3. Có kết quả tốt hơn. Người đi có thể chốt được vé phù hợp trong ngân sách với ít lần kiểm tra hơn, đồng thời giảm khả năng phải trả thêm hoặc đổi chuyến vì bỏ lỡ giá.

**Output nhóm tạo ra** là dự báo giá, thông báo khi giá chạm ngưỡng và chỗ được giữ trong 15 phút. **Outcome nhóm kỳ vọng** là người đi tốn ít công theo dõi hơn và mua được vé phù hợp. Nếu họ vẫn tự kiểm tra với tần suất cũ thì công dò giá giữ nguyên. Nếu họ bỏ qua thông báo thì chỗ hết hạn và giao dịch chưa diễn ra.

## 3. Actor
| Actor | Họ đang làm gì? | Pain hoặc hậu quả có thể có | Họ hưởng lợi thế nào? |
|---|---|---|---|
| **Người tìm và đặt vé** | Chọn chặng, khoảng ngày và ngân sách. Họ theo dõi giá, nhận thông báo và quyết định có chốt vé hay không. | Có thể phải dò giá nhiều lần, phát hiện vé phù hợp quá muộn hoặc phải tìm chuyến khác. | Bớt công theo dõi và có thêm cơ hội mua được vé phù hợp. |
| **Người đi cùng** | Xác nhận ngày, giờ đi hoặc các điều kiện cần thiết trước khi người đặt chốt vé. | Có thể phải thu xếp lịch gấp hoặc đổi kế hoạch nếu cả nhóm lỡ chuyến phù hợp. | Có phương án cụ thể để xác nhận và dễ chốt lịch đi chung hơn. |
| **Người thanh toán hoặc duyệt chi** | Xác nhận tổng tiền và thanh toán trước khi hết thời gian giữ chỗ, nếu vai trò này được giao cho người khác. | Có thể phải quyết định gấp hoặc chịu chi phí cao hơn nếu giá tăng trước khi thanh toán. | Biết rõ số tiền và thời hạn cần quyết định, có cơ hội giữ chi phí trong ngân sách. |
| **Nhà cung cấp vé** | Quản lý số chỗ, giá vé và thời hạn giữ chỗ. | Chỗ tạm giữ có thể hết hạn mà giao dịch chưa hoàn tất. | Có thể hoàn tất thêm giao dịch với khách đã sẵn sàng mua. |

**Actor nhóm chọn để điều tra trước** — Người đã trực tiếp tìm và đặt vé xe, tàu hoặc máy bay cho một chuyến đi trong tháng qua. Ưu tiên người có thể linh hoạt về ngày đi và đã cân nhắc giá trước khi mua.

**Vì sao chọn nhánh này** — Người đặt vé có thể kể lại cả quá trình, từ lúc bắt đầu dò giá đến lúc chốt chuyến. Qua đó, nhóm có thể xác định họ biết giá quá muộn hay đã thấy giá nhưng còn chờ người khác xác nhận hoặc thanh toán. Trong trường hợp thứ hai, người nhận thông báo là người đặt vé, còn người quyết định thời điểm chốt có thể là người đi cùng hoặc người duyệt chi.

## 4. Situation & Job

**Tình huống bắt đầu** → Người tự đặt vé đã lên kế hoạch về quê cuối tuần và có thể đi tối thứ Sáu hoặc sáng thứ Bảy.
**Việc họ muốn hoàn thành** → Chọn và đặt một chuyến xe có giờ đến phù hợp, trong khoản tiền dự tính.
**Cách họ có thể đang làm** → Tìm vé cho cả hai khung giờ, so sánh giờ đến và tổng giá, rồi quay lại xem những chuyến đang cân nhắc.
**Điểm cần tìm hiểu** → Khi thấy một chuyến có thể đi được, họ quyết định chốt vé lúc đó hay tiếp tục tìm. Nhóm cần xác minh điều gì ảnh hưởng đến quyết định ở thời điểm này.

**Mô tả Situation & Job**
Khi chuẩn bị về quê cuối tuần và có thể khởi hành tối thứ Sáu hoặc sáng thứ Bảy, người tự đặt vé đang cố chọn một chuyến xe phù hợp với lịch và ngân sách bằng cách so sánh giờ đến và tổng giá của các chuyến trong hai khung giờ.

**JTBD Hypothesis**

>Khi chuẩn bị về quê cuối tuần và có thể linh hoạt giờ khởi hành, tôi muốn chọn được chuyến xe đến đúng lúc với mức giá mình có thể chi, để chốt kế hoạch về quê.

## 5. Pain

**Pain Hypothesis A — Phát hiện vé phù hợp quá muộn**

Khi chuẩn bị về quê cuối tuần và có thể đi tối thứ Sáu hoặc sáng thứ Bảy, người tự đặt vé gặp khó khăn trong việc mua vé đúng giờ và trong ngân sách vì họ chỉ kiểm tra giá vào một số thời điểm. Họ có thể biết đến một chuyến phù hợp sau khi vé đã tăng giá hoặc hết chỗ, dẫn đến việc phải trả thêm hoặc chọn giờ đi kém thuận tiện hơn.

**Pain Hypothesis B — Đã thấy vé nhưng chưa thể chốt**

Trong cùng tình huống, người tự đặt vé gặp khó khăn trong việc chốt chuyến vì còn chờ người nhà xác nhận giờ đón. Họ đã thấy vé phù hợp với ngân sách nhưng trì hoãn việc mua. Khi xác nhận được giờ đón, vé có thể đã tăng giá hoặc hết chỗ, khiến họ phải trả thêm hoặc chọn chuyến khác.

**Giả thuyết nhóm chọn để điều tra trước — A**

Lý do chọn — Cả hai giả thuyết đều có thể dẫn đến cùng hậu quả là lỡ vé phù hợp. Để phân biệt, nhóm cần xác định hai mốc trong lần đặt gần nhất: lúc người đi sẵn sàng mua và lúc họ thấy vé ở mức giá phù hợp. Nếu họ đã sẵn sàng nhưng phát hiện vé quá muộn, A có thêm căn cứ. Nếu họ đã thấy vé khi còn mua được và phải chờ xác nhận giờ đón, B giải thích tình huống tốt hơn.

## 6. Evidence
Nhóm kiểm tra A — Phát hiện vé phù hợp quá muộn qua những lần đặt vé gần đây. Hai mốc cần xác định là khi người đi đã sẵn sàng mua và khi họ lần đầu biết có vé ở mức giá phù hợp.

| Cần kiểm tra | Evidence làm nhóm tin hơn vào A | Evidence làm nhóm nghi ngờ hoặc bác bỏ A |
|---|---|---|
| **Situation có thật** | Người đi kể được một lần cụ thể, gồm chặng, các giờ có thể đi, khoản tiền dự tính và các bước từ lúc tìm đến lúc mua. | Khi bắt đầu xem giá, họ vẫn đang quyết định có đi hay đi ngày nào. Việc xem vé lúc đó chủ yếu để lên kế hoạch. |
| **Pain có ý nghĩa** | Họ đã sẵn sàng mua trong khoảng thời gian vé phù hợp còn bán, nhưng chỉ biết đến vé sau khi giá tăng hoặc hết chỗ. Lịch sử giá, ảnh chụp hoặc tin nhắn có thể giúp đối chiếu các mốc nếu có. | Họ đã thấy vé trong ngân sách khi còn mua được nhưng chờ người nhà xác nhận giờ đón. Trình tự này ủng hộ **B — Đã thấy vé nhưng chưa thể chốt**. |
| **Workaround tồn tại** | Họ đã mở app nhiều lần, đặt nhắc hoặc nhờ người khác xem hộ. Họ kể được đã làm gì và mất bao nhiêu công. | Cách họ đang dùng chỉ tốn ít công và thường giúp họ tìm được vé phù hợp kịp lúc. |
| **Consequence tồn tại** | So với vé đã lỡ, họ thực tế trả thêm cho một chuyến tương đương hoặc phải đi vào giờ kém thuận tiện hơn. | Họ vẫn mua được chuyến tương đương trong ngân sách và giữ được kế hoạch ban đầu. |
| **Pattern có lặp** | Trình tự **đã sẵn sàng mua → biết giá muộn → phải đổi phương án** xuất hiện ở nhiều lần đặt hoặc ở nhiều người có hoàn cảnh tương tự. | Việc lỡ vé tập trung vào một dịp đặc biệt, hoặc các lần khác chủ yếu vướng ở việc xác nhận giờ đi sau khi đã thấy giá. |

## Checkpoint 1 — Problem Hypothesis mang sang Chặng 2

**Problem Hypothesis**. Khi chuẩn bị về quê cuối tuần, có thể đi tối thứ Sáu hoặc sáng thứ Bảy và đã sẵn sàng mua, người tự đặt vé có thể lỡ chuyến phù hợp vì chỉ kiểm tra giá vào từng thời điểm. Họ có thể phải dò giá nhiều lần, trả thêm tiền hoặc chọn giờ đi kém thuận tiện hơn.

**Điều phải đúng**. Đã có vé phù hợp về giờ đi và tổng giá trong lúc người đi có thể chốt. Họ biết đến vé sau khi cơ hội mua ở mức giá đó đã qua, và việc phát hiện muộn có hậu quả cụ thể.

**Điều khiến nhóm sửa hoặc bác bỏ**. Nếu người đi thường thấy vé khi còn mua được nhưng phải chờ xác nhận giờ đón, chuyển trọng tâm sang B. Nếu họ thường mua được vé phù hợp sau ít lần kiểm tra, xem lại mức độ đáng giải quyết của vấn đề. Nếu tình huống chỉ lặp vào dịp cao điểm, thu hẹp giả thuyết về những dịp đó.
### Solution Parking Lot

| Hướng giải quyết có thể có | AI / Không sử dụng AI |
|---|---|
| 1. Gửi thông báo khi tổng giá vé đúng chặng và khung giờ chạm mức người đi đặt. | Không sử dụng AI |
| 2. Hiển thị giá và số chỗ còn lại của các chuyến tối thứ Sáu và sáng thứ Bảy trên cùng một màn hình. | Không sử dụng AI |
| 3. Cho người đi chủ động giữ chỗ khi thấy chuyến phù hợp, nếu nhà cung cấp hỗ trợ. | Không sử dụng AI |
| 4. Cho người đi gửi một chuyến cụ thể để người nhà xác nhận giờ đón trước khi mua. | Không sử dụng AI |
| 5. Dự báo xu hướng giá để người đi cân nhắc mua ngay hay chờ. | AI |
