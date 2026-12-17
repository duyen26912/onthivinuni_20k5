# Day 2 – Discovery & Problem Framing · Phần 4

> Nguồn: `K5-day2.pdf`, **trang PDF 28–36** (tổng 88 trang).
> Phạm vi: nửa sau **Mục 03 "Discovery với Design Thinking"** (ma trận Tác động – Nỗ lực, câu hỏi phỏng vấn, nối Design Thinking với AI, bài mẫu Brief B, stakeholder map, Bài tập 5).
> Phần sau bắt đầu từ **trang 37**: Mục 04 "Defining Success".

**Cả phần này trả lời ba câu hỏi:** Việc nào đáng làm trước? Hỏi người thật thế nào để ra sự thật? Nếu AI sai thì **ai** lãnh đủ?

*Nhắc lại ba brief của LogiX-VN:* **A** = xếp tuyến giao hàng · **B** = đoán đơn COD (giao hàng thu tiền) sẽ bị từ chối · **C** = trả lời câu hỏi của khách.

---

## 1. Ma trận Tác động – Nỗ lực (trang 28)

**Ý chính:** Đặt mỗi việc lên một bảng có hai chiều: làm xong thì **được lợi bao nhiêu**, và **tốn công bao nhiêu**. Nhìn bảng là biết nên làm gì trước.

**Giải thích đời thường:** Nhà bạn có bốn việc muốn làm:
- Thay bóng đèn cháy ở cầu thang: tốn 5 phút, cả nhà hết vấp ngã. **Làm ngay.**
- Xây thêm tầng: rất đáng, nhưng tốn cả đống tiền. **Phải tính kỹ, và biết lúc nào thì dừng.**
- Xếp lại giá sách: dễ, nhưng không xếp cũng chẳng sao. **Rảnh thì làm.**
- Đào hồ cá rồi mỗi tháng thay nước, dù chẳng ai thích cá: **đừng dính vào.**

| | **Nỗ lực thấp** | **Nỗ lực cao** |
|---|---|---|
| **Tác động cao** | **Việc dễ thắng:** làm trước, không cần họp | **Canh bạc lớn:** cần một gate và một kế hoạch dừng |
| **Tác động thấp** | **Cải tiến nhỏ:** làm khi rảnh | **Hố tiền:** nơi phần lớn dự án AI thất bại kết thúc |

**Bốn luật dùng cho đúng:**
1. Chấm điểm **trước** khi tranh luận, không chấm sau.
2. Mỗi người **chấm riêng** rồi mới so, để tránh cả nhóm nghe theo người nói to nhất.
3. Nỗ lực phải tính cả **chi phí vận hành sau bàn giao**, không chỉ chi phí xây.
4. Ô nào cả nhóm chấm **lệch nhau nhiều nhất** là ô đáng bàn nhất.

**Ví dụ minh họa:** *(diễn giải thêm, số tự đặt)* Ba bạn chấm riêng "nỗ lực" của Brief A trên thang 1–5:
- Đầu vào: bạn 1 chấm 2, bạn 2 chấm 5, bạn 3 chấm 2.
- Hỏi ra mới biết bạn 2 tính cả công cập nhật bản đồ và sửa lỗi hằng tháng, hai bạn kia chỉ tính công xây.
- Đầu ra: lộ ra một khoản chi phí cả nhóm suýt quên.

**Thuật ngữ cần nhớ:**
- *Impact (tác động):* Làm xong thì có ích đến đâu.
- *Effort (nỗ lực):* Tổng công sức và tiền bạc, gồm cả xây lẫn nuôi.
- *Gate (cổng kiểm tra):* Điểm dừng để quyết định đi tiếp hay không.

**Điểm dễ nhầm:**
- Chỉ tính tiền xây, quên tiền nuôi. Giống mua xe mà quên tiền xăng, bảo dưỡng, gửi xe.
- Nghĩ điểm chấm lệch nhau là hỏng, phải lấy trung bình cho xong. Thật ra chỗ lệch chính là chỗ cần nói chuyện.

**Chốt ngắn để chép vở:**
- 4 ô: **Dễ thắng** (làm trước) · **Canh bạc lớn** (gate + kế hoạch dừng) · **Cải tiến nhỏ** (khi rảnh) · **Hố tiền** (tránh).
- Chấm **riêng, trước khi cãi**. Nỗ lực = **xây + vận hành**. Lệch nhiều nhất → bàn trước.

---

## 2. Năm câu nên hỏi người thật (trang 29)

**Ý chính:** Muốn biết vấn đề thật thì phải đi hỏi người đang làm việc đó, và hỏi về **lần gần nhất đã xảy ra**, không hỏi chung chung.

**Giải thích đời thường:** Hỏi bạn bè "Cậu có hay tập thể dục không?", họ sẽ đáp "Cũng thường xuyên". Hỏi "Lần gần nhất cậu tập là hôm nào?", họ gãi đầu: "Ờ… tháng trước". Câu đầu cho bạn hình ảnh họ **muốn có**, câu sau cho bạn **sự thật**.

| # | Câu hỏi | Để biết điều gì *(diễn giải thêm)* |
|---|---|---|
| 1 | Điểm đau là gì, xảy ra bao nhiêu lần một tuần? | Đau thật không, có thường xuyên không |
| 2 | Quy trình hiện tại chạy ra sao, ai làm bước nào? | Tắc ở bước nào |
| 3 | Vấn đề này đang gây thiệt hại bao nhiêu: tiền, giờ, hay khách? | Có đáng bỏ tiền ra giải không |
| 4 | Nếu hệ thống trả lời sai, hậu quả là gì và ai gánh? | Rủi ro lớn cỡ nào |
| 5 | Ai là người có quyền nói "đồng ý triển khai"? | Dự án có bao giờ được bật lên không |

**Câu 5 hay bị quên nhất**, mà lại quyết định số phận dự án.

**Ví dụ minh họa:** *(diễn giải thêm)* Hỏi điều phối viên kho của LogiX:
- Câu yếu: "Anh thường lọc đơn thế nào?" → "Thì cứ theo quy trình thôi."
- Câu tốt: "Tối qua anh lọc đơn ra sao?" → "Tối qua có 12 đơn lạ, tôi gọi được 5 người thì hết giờ, còn lại cho lên xe luôn." → Giờ mới thấy chỗ tắc.

**Thuật ngữ cần nhớ:**
- *Discovery question (câu hỏi khám phá):* Câu hỏi để hiểu công việc và nỗi khổ của người dùng, không phải để chào bán giải pháp.

**Điểm dễ nhầm:** Hỏi người dùng xong là yên tâm, quên hỏi **ai được quyền duyệt**. Làm xong mà người duyệt lắc đầu thì sản phẩm nằm trong ngăn kéo.

**Chốt ngắn để chép vở:**
- 5 câu: **đau gì · quy trình ra sao · thiệt hại bao nhiêu · sai thì ai gánh · ai được duyệt**.
- Hỏi "**lần gần nhất**", không hỏi "anh **thường** làm thế nào".
- Câu 5 (ai duyệt) hay quên nhất.

---

## 3. Bốn kiểu sai đốt tiền (trang 29)

**Ý chính:** Dự án AI hay mất tiền vì **bắt đầu sai chỗ**: từ trào lưu, từ giải pháp, từ bản demo, hoặc không chịu đo đạc gì.

**Giải thích đời thường:** Bốn kiểu này giống bốn cách mua đồ dở:

| Kiểu sai | Nghĩa là | Giống như *(diễn giải thêm)* |
|---|---|---|
| **Trend-first** (chạy theo trào lưu) | Đổi hướng theo từ khoá đang nóng, không theo vấn đề | Mua nồi chiên không dầu vì ai cũng mua |
| **Solution-first** (giải pháp trước) | Mở lời bằng "xây một agent để…" khi chưa rõ ai đau ở đâu | Mua thuốc trước rồi mới tìm xem mình bệnh gì |
| **Demo-first** (bản trình diễn trước) | Demo đẹp quyết định ngân sách, không ai hỏi chạy thật ở quy mô lớn ra sao | Chốt căn hộ chỉ vì nhà mẫu đẹp |
| **Không có chỉ số** | Không ai đo hiện trạng, sau này không chứng minh được gì | Giảm cân mà không cân lúc bắt đầu |

**Ví dụ minh họa:** *(diễn giải thêm)*
- Đầu vào: "Đối thủ vừa có AI agent, mình cũng phải có!" → Trend-first.
- Đầu vào: "Bản thử chạy mượt với 10 câu hỏi, duyệt ngân sách đi!" → Demo-first. Chưa ai hỏi 10.000 câu thật mỗi ngày thì sao.

**Thuật ngữ cần nhớ:**
- *Agent:* Hệ thống AI có thể tự làm nhiều bước và dùng công cụ để hoàn thành một việc.
- *Demo (bản trình diễn):* Bản chạy thử để khoe, thường chỉ gồm những tình huống đẹp.

**Điểm dễ nhầm:** Lẫn Trend-first với Solution-first. **Trend-first:** lý do là "đang hot". **Solution-first:** lý do có thể nghe nghiêm túc, nhưng nhảy thẳng vào cách làm mà chưa nói ai khổ ở đâu.

**Chốt ngắn để chép vở:**
- 4 kiểu đốt tiền: **Trend-first · Solution-first · Demo-first · Không có chỉ số**.
- Không đo lúc đầu → lúc cuối không chứng minh được gì.

---

## 4. Ghép cả bức tranh: Design Thinking gặp AI (trang 30)

**Ý chính:** Design Thinking (tư duy thiết kế) giúp tìm **đúng bài toán**. PAIR (bộ hướng dẫn của Google đã học ở phần 2) giúp quyết **có nên dùng AI** cho bài toán đó. Hai việc khác nhau, và có thứ tự.

**Giải thích đời thường:** Giống đi khám bệnh. Bác sĩ chẩn đoán trước: "Bạn bị viêm họng" (tìm đúng vấn đề). Sau đó mới xét: "Có cần kháng sinh không?" (chọn công cụ). Kháng sinh tốt đến mấy mà chẩn đoán sai bệnh thì cũng vô ích.

**Luồng đi chính:** Discover → Define → PAIR → Gate 0

| Chặng | Làm gì | Cho ra cái gì |
|---|---|---|
| **Discover** (khám phá) | Quan sát, phỏng vấn, 4 lăng kính | User (người dùng), job (việc họ cần xong), workflow (các bước làm) |
| **Define** (xác định) | 5 Whys, How Might We, ma trận | Bài toán gốc và baseline (mức chuẩn để so) |
| **PAIR** | Xét AI làm thay hay làm cùng | Automate/augment, chỉ số có ngưỡng, chi phí hai kiểu sai |
| **Gate 0** | Ra quyết định | Go, no-go hay reframe, có trích bằng chứng từ ba bước trên |

**Ví dụ minh họa:** Brief B đi qua chuỗi này *(diễn giải thêm)*:
- Discover: điều phối viên lọc đơn bằng tay mỗi tối.
- Define: gốc rễ là không ai xác nhận với khách trước khi xe chạy.
- PAIR: nhắn tin xác nhận có cần AI không? Có thể không.
- Gate 0: có thể chọn **reframe**, đổi từ "dự đoán" sang "xác nhận lịch giao".

**Thuật ngữ cần nhớ:**
- *Gate 0 (cổng số 0):* Lần quyết định đầu tiên, trước khi bỏ tiền ra xây.
- *Go / No-go / Reframe:* Làm / Không làm / Đặt lại bài toán cho đúng.

**Điểm dễ nhầm:** Tưởng làm xong Design Thinking là biết có nên dùng AI. **Không.** Nó chỉ bảo đảm rằng khi bạn hỏi "có nên dùng AI không?", bạn đang hỏi về **đúng bài toán**.

**Chốt ngắn để chép vở:**
- Discover → Define → PAIR → Gate 0.
- Design Thinking = **đúng bài toán**. PAIR = **có nên dùng AI**.
- Gate 0 có 3 kết luận: **go · no-go · reframe**, phải kèm bằng chứng.

---

## 5. Đừng hỏi "Anh muốn tính năng AI nào?" (trang 31)

**Ý chính:** Có hai công cụ giữ ta khỏi nhảy cóc: **Opportunity solution tree** (cây cơ hội – giải pháp) và **Jobs to be done** (việc người dùng cần làm cho xong).

### 5a. Opportunity solution tree

**Giải thích đời thường:** Bạn muốn *khỏe hơn*. Đừng mua ngay máy chạy bộ. Đi từng bậc: muốn khỏe hơn → cản trở là gì? Ngủ ít → thử cách nào? Tắt điện thoại lúc 10 giờ → có hiệu quả không? Thử 3 ngày xem.

**Luồng đi chính:** Outcome → Opportunity → Solution → Assumption test

| Tầng | Nghĩa | Ví dụ ở LogiX *(diễn giải thêm)* |
|---|---|---|
| **Outcome** | Kết quả muốn đạt | Giảm đơn bị trả về |
| **Opportunity** | Cơ hội, tức nỗi khổ đang cản đường | Khách không biết trước giờ giao |
| **Solution** | Giải pháp | Nhắn tin xác nhận trước khi xe chạy |
| **Assumption test** | Phép thử giả định | Nhắn tay cho 50 khách xem bao nhiêu người trả lời |

Phần lớn brief nhảy thẳng từ **Outcome** xuống **Solution**. Slide nhấn mạnh: hai tầng giữa là nơi dự án **được cứu hoặc bị giết**.

### 5b. Jobs to be done

**Giải thích đời thường:** Người mua mũi khoan không thèm cái mũi khoan. Họ cần **cái lỗ trên tường**, mà thật ra là cần **treo được bức tranh**. Biết vậy thì miếng dán tường cũng là một lời giải.

**Ví dụ minh họa:**
- Câu hỏng: "Anh muốn AI làm được gì?" → "Cho tôi con chatbot." → Bạn nhận được tên một tính năng và mất cơ hội biết vấn đề thật.
- Câu tốt: "**Lần gần nhất việc này khó, chuyện gì đã xảy ra?**" → Bạn nghe được quy trình **thật**, không phải quy trình viết trong tài liệu.

**Thuật ngữ cần nhớ:**
- *Job to be done:* Việc người dùng đang cố hoàn thành, không phải công cụ họ dùng.
- *Assumption (giả định):* Điều mình tin là đúng nhưng chưa kiểm tra.

**Điểm dễ nhầm:** Tưởng hỏi thẳng "Anh muốn gì?" là lắng nghe người dùng. Thật ra câu đó bắt người dùng đi nghĩ giải pháp thay mình. Việc của họ là kể chuyện khó, việc của mình là nghĩ giải pháp.

**Chốt ngắn để chép vở:**
- Cây 4 tầng: **Outcome → Opportunity → Solution → Assumption test**, không nhảy cóc.
- Hỏi **việc họ cần xong**, không hỏi **công cụ họ muốn**.
- Câu vàng: "Lần gần nhất việc này khó, chuyện gì đã xảy ra?"

---

## 6. Bài mẫu: Brief B viết ra đầy đủ (trang 32)

**Ý chính:** Đây là mẫu cho thấy một brief cần viết kỹ đến đâu. Nó có 6 trường, và dòng quan trọng nhất là dòng nói rõ **mình chưa biết gì**.

**Giải thích đời thường:** Giống tờ khai khi đi khám: ai bệnh, đau chỗ nào, đang uống thuốc gì. Người khai thật "tôi không nhớ đã uống thuốc gì" giúp bác sĩ hơn nhiều so với người khai bừa cho kín tờ giấy.

**Ví dụ minh họa (nguyên bài mẫu trên slide):**

| Trường | Trả lời câu hỏi | Nội dung của Brief B |
|---|---|---|
| **User** | Ai dùng? | Điều phối viên kho vùng, người quyết định đơn nào lên xe sáng mai |
| **Job** | Họ cần xong việc gì? | Xếp đủ đơn để xe không chạy rỗng, mà không ôm quá nhiều đơn sẽ bị trả |
| **Workflow** | Làm theo các bước nào? | Nhận danh sách tối hôm trước → lọc tay theo kinh nghiệm → chia cho tài xế → cuối ngày ghi đơn bị từ chối vào file → họp tuần rút kinh nghiệm |
| **Điểm nghẽn** | Tắc ở đâu? | Bước lọc tay: mỗi tối một người làm khoảng 40 phút, chỉ dựa vào trí nhớ về khách quen |
| **Baseline** | Cách không-AI hiện tại? | Khách mới + đơn trên 2 triệu thì gọi xác nhận trước. Bắt được một phần, chưa ai đo là bao nhiêu |
| **Lỗ hổng** | Chưa biết gì? | Chưa ai biết tỷ lệ từ chối hiện tại là bao nhiêu |

Vì sao "Lỗ hổng" quan trọng nhất? Nếu chưa biết hiện nay bao nhiêu phần trăm đơn bị từ chối, thì lời hứa "AI sẽ giảm một nửa" không có nghĩa gì: giảm một nửa **của cái gì**?

**Thuật ngữ cần nhớ:**
- *Bottleneck (điểm nghẽn):* Bước làm chậm hoặc làm tắc cả quy trình, như cổ chai.
- *Workflow (quy trình làm việc):* Chuỗi các bước từ đầu đến cuối.

**Điểm dễ nhầm:** Nghĩ để lộ chỗ chưa biết là bài yếu, nên viết chữ lấp đi. Slide nói ngược lại: brief tốt **nói rõ nó chưa biết gì**.

**Chốt ngắn để chép vở:**
- 6 trường: **User · Job · Workflow · Điểm nghẽn · Baseline · Lỗ hổng**.
- **Lỗ hổng** quan trọng nhất: phải hỏi cho ra trước khi hứa cải thiện.

*(Trang 33 là trang nghỉ giải lao.)*

---

## 7. Stakeholder map: năm vai quanh một hệ thống AI (trang 34)

**Ý chính:** Quanh một hệ thống AI không chỉ có người dùng. Có **năm vai**, và phải điền được một người cụ thể vào từng vai.

**Giải thích đời thường:** Hãy nghĩ đến bếp ăn trường học:
- Cô cấp dưỡng dùng bếp mỗi ngày → **ai dùng**.
- Người nếm, kiểm suất ăn trước khi bưng ra → **ai duyệt output**.
- Học sinh đau bụng nếu đồ ăn hỏng → **ai chịu rủi ro**.
- Hiệu trưởng có quyền cho bếp chạy hoặc đóng cửa → **ai approve**.
- Người ký chi tiền cho bếp → **ai trả tiền**.

| Vai | Là ai | Ví dụ cho Brief B *(diễn giải thêm)* |
|---|---|---|
| **Ai dùng** | Mở công cụ ra mỗi ngày | Điều phối viên kho vùng |
| **Ai duyệt output** | Kiểm trước khi kết quả đi ra ngoài | Trưởng ca kho |
| **Ai chịu rủi ro** | Lãnh hậu quả khi hệ thống sai | Người mua bị chấm nhầm là hay bom hàng |
| **Ai approve** | Có quyền cho chạy hoặc bắt dừng | Giám đốc vận hành |
| **Ai trả tiền** | Ký ngân sách và hỏi về lợi ích | Giám đốc tài chính |

**Hai luật:** mỗi brief một map riêng. Ô nào **không điền được tên một người cụ thể** thì đó là **một rủi ro**, ghi vào risk register.

**Thuật ngữ cần nhớ:**
- *Stakeholder (bên liên quan):* Người ảnh hưởng đến hệ thống, hoặc bị hệ thống ảnh hưởng.
- *Output (kết quả đầu ra):* Thứ hệ thống trả về.
- *Risk register (sổ rủi ro):* Danh sách các chuyện có thể hỏng, để theo dõi.

**Điểm dễ nhầm:** Lẫn **duyệt output** với **approve**. Duyệt output là kiểm **từng kết quả** trước khi gửi đi. Approve là quyết **cả hệ thống** được chạy hay phải dừng.

**Chốt ngắn để chép vở:**
- 5 vai: **dùng · duyệt output · chịu rủi ro · approve · trả tiền**.
- Duyệt output = từng kết quả. Approve = cả hệ thống.
- Ô trống = **rủi ro** → ghi risk register.

---

## 8. Chỗ lệch nguy hiểm nhất (trang 35)

**Ý chính:** Nguy hiểm nhất là khi **người được lợi** và **người lãnh hậu quả** là hai người khác nhau. Người được lợi thấy mọi thứ đều ổn, nên không ai kêu.

**Giải thích đời thường:** Nhà hàng xóm mở karaoke lúc nửa đêm. Họ vui, còn bạn mất ngủ. Hỏi họ "loa tốt không?", họ khen hết lời. Chỉ hỏi người hát thì không bao giờ biết có vấn đề.

**Ví dụ minh họa (Brief B trên slide):**

| Người nhận giá trị | Người chịu hậu quả |
|---|---|
| Điều phối viên dùng điểm rủi ro COD để bớt đơn trả về | Khách bị chấm điểm rủi ro cao và bị từ chối phục vụ |
| Việc nhẹ đi, chỉ số đẹp lên | Không bao giờ chạm vào công cụ, và không biết vì sao bị từ chối |

PAIR nói đây là lý do phải đưa ý kiến của **nhiều bộ phận** vào *reward function*. Nếu chỉ tối ưu cho người dùng công cụ, hệ thống sẽ **đẩy chi phí sang người không có tiếng nói**.

**Thuật ngữ cần nhớ:**
- *Reward function (hàm thưởng):* Cách ta quy định cho AI thế nào là "tốt" để nó cố đạt. Giống luật chấm điểm: chấm theo cái gì thì học trò chạy theo cái đó.

**Điểm dễ nhầm:** "Người dùng hài lòng nghĩa là hệ thống tốt." Chưa chắc. Phải hỏi thêm: **ai bị ảnh hưởng mà không bao giờ mở công cụ này?**

**Chốt ngắn để chép vở:**
- Người hưởng lợi ≠ người chịu hậu quả = **chỗ lệch nguy hiểm nhất**.
- Chỉ tối ưu cho người dùng → đẩy thiệt hại sang **người không có tiếng nói**.
- Cách phòng: lấy ý kiến **nhiều bộ phận** khi định nghĩa "thế nào là tốt".

---

## 9. Bài tập 5: vẽ stakeholder map (trang 36)

**Đề bài (nhóm, 10 phút):** Với brief của nhóm, điền vào bảng 5 vai. Mỗi vai ghi hai thứ: **ai** (chức danh cụ thể) và **họ mất gì nếu hệ thống sai**.

**Luật:**
- Không được ghi "khách hàng" hay "bộ phận vận hành". Phải là **một chức danh cụ thể**.
- Ô nào không điền được thì **để trống**, rồi ghi ngay một dòng vào risk register.

**Vì sao cấm ghi chung chung?** *(diễn giải thêm)* Giống lớp bẩn mà ghi "cả lớp trực nhật" thì chẳng ai quét. Ghi "bạn Nam, tổ 2" mới có người làm. "Bộ phận vận hành" thì không ai nhấc máy được, "trưởng ca kho vùng" thì gọi được ngay.

**Ví dụ điền hai dòng cho Brief C (trả lời câu hỏi của khách):** *(diễn giải thêm, không phải đáp án của slide)*

| Vai | Ai | Họ mất gì nếu hệ thống sai |
|---|---|---|
| Ai dùng | Nhân viên chăm sóc khách hàng ca tối | Phải xin lỗi và trả lời lại từ đầu, tốn gấp đôi thời gian |
| Ai approve | *(chưa biết, để trống)* | → Ghi risk register: "Chưa rõ ai có quyền dừng hệ thống khi trả lời sai" |

**Điểm dễ nhầm:** Bịa đại một chức danh để khỏi trống ô. Ô trống mà ghi nhận là **thông tin có ích**, ô điền bừa là **rủi ro bị giấu**.

**Chốt ngắn để chép vở:**
- Mỗi vai: **chức danh cụ thể + họ mất gì nếu sai**.
- Không biết thì để trống + ghi risk register. Không điền bừa.

---

## Kiểm tra nhanh

**Câu 1.** Nhóm dùng ma trận Tác động – Nỗ lực cho ba brief. Cách làm nào đúng theo slide?
- A. Cả nhóm thảo luận cho thống nhất rồi mới chấm điểm.
- B. Người có kinh nghiệm nhất chấm trước để cả nhóm tham khảo.
- C. Mỗi người chấm riêng trước, rồi bàn kỹ ô bị chấm lệch nhiều nhất.
- D. Chỉ tính chi phí xây, vì chi phí vận hành chưa biết trước được.

**Câu 2.** Câu nào là câu hỏi discovery tốt nhất để hỏi điều phối viên kho?
- A. "Lần gần nhất đơn bị trả về nhiều, chuyện gì đã xảy ra?"
- B. "Anh muốn AI giúp anh làm được gì?"
- C. "Anh thường xử lý đơn bị trả về như thế nào?"
- D. "Nếu có công cụ dự đoán thì anh có dùng không?"

**Câu 3.** Trong bài mẫu Brief B, vì sao dòng "Lỗ hổng" là dòng quan trọng nhất?
- A. Vì nó chứng minh dự án chắc chắn không nên làm.
- B. Vì nó mô tả bước tốn nhiều thời gian nhất trong quy trình.
- C. Vì nó nêu giải pháp AI sẽ dùng để lấp chỗ trống.
- D. Vì nó nói rõ điều chưa biết, cần hỏi cho ra trước khi hứa cải thiện.

**Câu 4.** Chị Lan đọc từng câu trả lời AI soạn và bấm "gửi" hoặc "sửa" trước khi nó đến tay khách. Chị Lan đóng vai nào?
- A. Ai approve
- B. Ai duyệt output
- C. Ai trả tiền
- D. Ai chịu rủi ro

**Câu 5.** Điều phối viên rất thích công cụ chấm điểm rủi ro COD vì việc nhẹ hẳn. Theo slide, điều gì đáng lo nhất?
- A. Điều phối viên sẽ phụ thuộc vào công cụ và quên cách lọc tay.
- B. Công cụ có thể tốn nhiều tiền vận hành hơn dự tính.
- C. Khách bị chấm điểm cao bị từ chối phục vụ mà không biết vì sao.
- D. Ban giám đốc chưa thấy được lợi ích của công cụ.

---

## Đáp án và giải thích

**Bảng nhanh:** 1C · 2A · 3D · 4B · 5C

**Câu 1: C.** Chấm riêng trước để không ai bị cuốn theo người nói to nhất. Ô lệch nhiều nhất là ô đáng bàn nhất, vì thường có người thấy điều người khác bỏ sót.
- A sai thứ tự: slide yêu cầu chấm **trước** khi tranh luận.
- B khiến cả nhóm chấm theo người có kinh nghiệm, coi như chỉ có một ý kiến.
- D sai vì nỗ lực phải gồm cả chi phí vận hành. Chưa biết chính xác thì ước lượng, không được bỏ qua.

**Câu 2: A.** Hỏi về **lần gần nhất** thì người ta kể chuyện đã xảy ra thật.
- B bắt người dùng nghĩ giải pháp thay mình, và chỉ thu về tên một tính năng.
- C có chữ "thường", nên dễ nhận được câu trả lời theo tài liệu: "thì cứ theo quy trình thôi".
- D hỏi chuyện tương lai và gợi sẵn giải pháp. Nói "có" chẳng mất gì, nên câu trả lời không đáng tin.

**Câu 3: D.** Chưa biết tỷ lệ từ chối hiện tại thì lời hứa "giảm một nửa" vô nghĩa: một nửa **của cái gì**?
- A sai vì chưa biết không có nghĩa là không nên làm, chỉ là phải đi hỏi trước.
- B là dòng **Điểm nghẽn** (lọc tay khoảng 40 phút mỗi tối).
- C sai vì lỗ hổng ở đây là thiếu **thông tin**, không phải chỗ để nhét AI vào.

**Câu 4: B.** Chị Lan kiểm **từng câu trả lời** trước khi gửi đi, đó là duyệt output.
- A là bẫy chính: approve là quyết **cả hệ thống** được chạy hay phải dừng.
- C là người ký ngân sách.
- D là người lãnh hậu quả khi hệ thống sai, ví dụ người khách nhận câu trả lời sai.

**Câu 5: C.** Người được lợi là điều phối viên, người lãnh hậu quả là khách. Khách không chạm vào công cụ, không biết vì sao bị từ chối, nên chẳng ai kêu. Đây là **chỗ lệch nguy hiểm nhất**.
- A, B, D đều có thể xảy ra, nhưng những người đó ở trong công ty và còn lên tiếng được.

---

## Gợi ý đáp án Bài tập 5 (trang 36)

> *Diễn giải thêm: slide **không** cho đáp án. Đây là một cách điền cho **Brief C**; chức danh là giả định, khi làm thật phải hỏi lại công ty.*

| Vai | Ai | Họ mất gì nếu hệ thống sai |
|---|---|---|
| **Ai dùng** | Nhân viên chăm sóc khách hàng ca tối | Phải xin lỗi và trả lời lại từ đầu |
| **Ai duyệt output** | Trưởng ca chăm sóc khách hàng | Bị quy trách nhiệm vì để lọt câu trả lời sai |
| **Ai chịu rủi ro** | Người nhận hàng đang khiếu nại mất đơn | Mất tiền, mất thời gian, có thể lỡ hạn đòi bồi thường |
| **Ai approve** | *(chưa biết, để trống)* | → Ghi risk register |
| **Ai trả tiền** | Giám đốc tài chính | Mất ngân sách mà không chứng minh được lợi ích |

**Dòng ghi vào risk register:** "Chưa rõ ai có quyền dừng hệ thống khi trả lời sai. Cần hỏi giám đốc trước Gate 0."

**Chỗ lệch cần để ý:** nhân viên được nhẹ việc, còn người nhận hàng lãnh hậu quả khi AI trả lời sai.
