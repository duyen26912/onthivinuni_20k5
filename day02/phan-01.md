# Day 2 – Discovery & Problem Framing · Phần 1

> Nguồn: `K5-day2.pdf`, **trang PDF 1–12** (tổng 88 trang).
> Phạm vi: phần mở đầu buổi học (trang 1–7) + trọn **Mục 01 "Vì sao dự án AI thất bại"** (trang 8–12).
> Phần sau bắt đầu từ trang 13: Mục 02 "Automate hay augment".

**Tên bài dịch nôm na:** *Discovery* (khám phá, tức là đi tìm hiểu vấn đề thật) & *Problem Framing* (đặt đúng khung cho bài toán). Hôm nay **chưa học cách xây AI**, mà học cách **chọn đúng việc để làm** trước khi bỏ tiền ra xây.

---

## 1. Câu hỏi dẫn dắt cả ngày (trang 1–3)

**Ý chính:** Trước khi làm bất kỳ dự án AI nào, phải trả lời được 3 câu: *AI có phải cách giải đúng không? Làm cho ai? Đo thành công bằng gì?* Chỉ cần sai một câu là cả dự án hỏng.

**Giải thích đời thường:** Giống như bố mẹ định mua cho con cái máy tính "để học". Trước khi ra cửa hàng phải hỏi:
- Có thật cần máy tính không, hay chỉ cần một cuốn sách? (AI có phải câu trả lời đúng?)
- Máy cho đứa nào dùng, đứa lớp 3 hay đứa lớp 12? (Cho ai?)
- Mua xong thì lấy gì để biết là "đáng tiền"? Điểm tăng lên? Ít đi học thêm hơn? (Đo bằng gì?)

Không hỏi trước mà mua luôn thì dễ mua về một cái máy… để chơi game.

**Ví dụ minh họa:** Giảng viên (CEO một công ty quảng cáo, trước làm CTO, tức giám đốc công nghệ) kể: trong công ty ông, **số đề xuất AI bị dừng vì "đặt bài toán sai" còn nhiều hơn số bị dừng vì "mô hình AI kém"**. Tức là người ta hỏng ở khâu *chọn việc*, chứ ít khi hỏng ở khâu *xây*.

**Thuật ngữ cần nhớ:**
- *Discovery (khám phá):* Giai đoạn đi tìm hiểu xem vấn đề thật sự là gì, trước khi làm gì cả.
- *Problem framing (đóng khung bài toán):* Diễn đạt lại vấn đề cho rõ ràng, đo được, để biết nên giải hay không.
- *Gate 0 (cổng số 0):* Trạm kiểm tra đầu tiên của dự án: được đi tiếp hay phải dừng. Buổi này nằm đúng ở cổng đó.

**Điểm dễ nhầm:** Nghĩ rằng dự án AI thất bại chủ yếu là do "AI chưa đủ giỏi". Thực tế theo giảng viên, phần lớn chết từ trước, ở khâu chọn sai bài toán.

**Chốt ngắn để chép vở:**
- 3 câu hỏi vàng: **Có nên dùng AI không? · Cho ai? · Đo bằng gì?**
- Việc chính là **chọn đúng việc**, không phải xây cho giỏi.

---

## 2. Tình huống xuyên suốt: LogiX-VN và ba brief (trang 4–5)

**Ý chính:** Cả buổi học xoay quanh một công ty giao hàng có 3 đề xuất AI nghe đều hợp lý, nhưng tiền chỉ đủ làm 1. Nhiệm vụ của bạn: chọn cái nào (hoặc không chọn cái nào).

**Giải thích đời thường:** Bạn có 500 nghìn tiêu vặt cho cả tháng, và 3 món đồ đều "nghe có vẻ cần": giày mới, tai nghe, khóa học online. Món nào cũng có lý do. **Cái khó không phải là tìm lý do để mua, mà là chọn được món đáng nhất**, và đôi khi câu trả lời đúng là "chưa mua gì cả, để dành".

**Ví dụ minh họa:** Ba brief (bản mô tả yêu cầu ngắn), mỗi cái chỉ đúng một câu:

| Brief | Nội dung | Hiểu nôm na |
|---|---|---|
| **A** | "Dùng AI xếp tuyến cho đội giao hàng để chạy ít cây số hơn." | Xếp đường đi cho shipper sao cho đỡ tốn xăng |
| **B** | "Dùng AI đoán đơn nào sẽ bị từ chối khi giao thu tiền." | Đoán trước khách nào sẽ "bom hàng" đơn COD |
| **C** | "Dùng AI trả lời câu hỏi của khách về đơn hàng." | Chatbot trả lời khách kiểu "đơn tôi đâu rồi?" |

Câu chốt của slide: **"Cả ba đều nghe hợp lý. Đó chính là vấn đề."** Một câu mô tả quá ngắn, nghe xuôi tai, nhưng chưa ai biết đo bằng gì, ai hưởng lợi, sai thì thiệt hại ra sao.

**Bỏ phiếu lần 1 (trang 5):** Cả lớp chọn A, B, C, hoặc **D = không brief nào, trả lại cho giám đốc**, kèm một dòng lý do. Giữ lại câu trả lời này, **cuối buổi sẽ bỏ phiếu lại** để xem mình đổi ý thế nào sau khi học.

**Thuật ngữ cần nhớ:**
- *Brief (bản giao việc ngắn):* Đoạn mô tả ngắn về việc sếp muốn làm.
- *COD – Cash On Delivery (giao hàng thu tiền):* Khách nhận hàng rồi mới trả tiền cho shipper.
- *Ngân sách (budget):* Số tiền có sẵn để chi cho dự án.

**Điểm dễ nhầm:** Nghĩ rằng phải chọn một trong A, B, C. Thực ra **D ("không làm cái nào") cũng là một lựa chọn hợp lệ**, và đôi khi là lựa chọn khôn ngoan nhất.

**Chốt ngắn để chép vở:**
- LogiX-VN: 3 brief (A xếp tuyến · B đoán bom hàng COD · C trả lời ticket), **tiền chỉ đủ 1**.
- "Nghe hợp lý" không có nghĩa là "nên làm". Lựa chọn **D = không làm** luôn có trên bàn.

---

## 3. Hết buổi bạn làm được gì và lịch học (trang 6–7)

**Ý chính:** Buổi học hướng tới 5 kỹ năng cụ thể và một bộ "giấy tờ" phải nộp. Giảng viên chỉ nói khoảng một nửa thời gian, nửa còn lại là bạn làm 8 bài tập.

**Giải thích đời thường:** Giống học nấu ăn: thầy chỉ nói chừng một nửa buổi, còn lại là bạn tự đứng bếp. Cuối buổi phải mang về được món ăn thật, chứ không chỉ mỗi cuốn vở ghi.

**5 việc làm được (trang 6):**
1. Phân biệt **automate** (AI làm thay người) và **augment** (AI làm cùng người) theo tiêu chí PAIR.
2. Viết **problem statement** (câu phát biểu bài toán) có thước đo, có ngưỡng đạt, và có tính **chi phí của hai kiểu sai**.
3. Vẽ **stakeholder map** (bản đồ những người liên quan) gồm 5 vai cho từng brief.
4. Ra quyết định **go / no-go / reframe** (làm / không làm / đặt lại bài toán) có bằng chứng đi kèm.
5. Viết **20 acceptance test** (bài kiểm tra nghiệm thu) ngay cả khi **chưa có hệ thống**.

**Các "hiện vật" phải nộp:** Problem brief · Stakeholder map · PRD v0 · 20 acceptance test + ít nhất 5 failure hypothesis · Memo go/no-go/reframe · Risk register v0.

**Lịch (trang 7):** Ngày 2 có 2 buổi, tổng 8 tiếng. Buổi 1 (4 tiếng) đi lần lượt các chủ đề: vì sao dự án AI thất bại → automate hay augment → Design Thinking → stakeholder → định nghĩa thành công → feasibility triage (chấm sơ bộ tính khả thi) → vòng đời có gate → từ nhu cầu đến test → bỏ phiếu lần 2. Buổi 2 là lab (phòng thực hành) 4 tiếng, nộp 5 hiện vật.

**Thuật ngữ cần nhớ** (mới chỉ giới thiệu tên, các phần sau sẽ học kỹ):
- *Metric (thước đo):* Con số dùng để đo thành công, ví dụ "số km chạy mỗi ngày".
- *Stakeholder (người liên quan):* Bất kỳ ai bị ảnh hưởng hoặc có tiếng nói trong dự án.
- *PRD – Product Requirements Document (tài liệu yêu cầu sản phẩm):* Văn bản ghi sản phẩm phải làm được gì. "v0" là bản nháp đầu tiên.
- *Failure hypothesis (giả thuyết thất bại):* Đoán trước "hệ thống có thể hỏng ở chỗ nào".
- *Risk register (sổ rủi ro):* Danh sách các rủi ro và cách đối phó.
- *Memo (bản ghi nhớ):* Văn bản ngắn gửi sếp để đề xuất quyết định.

**Điểm dễ nhầm:** Nghĩ rằng phải có hệ thống AI rồi mới viết test được. Ở đây bạn **viết test trước**, nghĩa là định nghĩa "thế nào là đạt" trước khi xây gì cả.

**Chốt ngắn để chép vở:**
- 5 kỹ năng: **PAIR · problem statement · stakeholder map · go/no-go/reframe · 20 acceptance test**.
- Học ít, làm nhiều: 8 bài tập, nộp 6 hiện vật.

---

## 4. Truy một con số thống kê về tận nguồn (trang 8–9, 11)

**Ý chính:** Khi ai đó dùng một con số (ví dụ "95% dự án AI thất bại") để duyệt hay gạt bỏ dự án, bạn phải lần ngược được con số đó về nguồn gốc. Không lần được thì bạn đang **cãi nhau bằng tin đồn**.

**Giải thích đời thường:** Giống tin nhắn kiểu "nghe nói 90% học sinh trường X trượt đại học" trong nhóm Zalo phụ huynh. Trước khi tin, bạn sẽ hỏi:
1. **Đếm ai?** Cả trường, hay chỉ một lớp, hay chỉ mấy nhà có con trượt mới lên tiếng?
2. **"Trượt" là sao?** Trượt nguyện vọng 1, hay không đỗ trường nào?
3. **Ai tung tin, và để làm gì?** Một trung tâm luyện thi đang muốn bán khóa học?
4. **Tin này qua mấy người rồi?** Truyền qua 3 người thì "trượt nguyện vọng 1" dễ biến thành "trượt hết".

**Bốn câu hỏi, hỏi đúng thứ tự (trang 9):**

| # | Câu hỏi | Ý nghĩa |
|---|---|---|
| 1 | **Sample (mẫu khảo sát) là gì?** | Bao nhiêu tổ chức, bao nhiêu dự án, chọn thế nào? Hay chỉ là những người *chịu* trả lời phỏng vấn? |
| 2 | **"Failure" (thất bại) định nghĩa thế nào?** | Không đạt ROI? Chưa đưa vào dùng thật? Bị dừng? Mỗi định nghĩa cho ra một con số khác hẳn. |
| 3 | **Ai thu thập, và vì sao?** | Viện nghiên cứu, công ty tư vấn, hay một bên **đang bán giải pháp** cho chính vấn đề đó? |
| 4 | **Bản kể lại có khớp bản gốc?** | Con số thường đã qua 2–3 lần kể lại. Mỗi lần kể lại là một lần **rơi mất điều kiện** đi kèm. |

**Ví dụ minh họa:** Câu "Chatbot xử lý được 80% ticket" (gợi ý ở Bài tập 1). Áp 4 câu hỏi:
- Đầu vào: con số "80%".
- Hỏi: 80% của công ty nào? "Xử lý được" là trả lời xong, hay chỉ là trả lời câu đầu rồi vẫn chuyển cho người thật? Số liệu do hãng bán chatbot công bố à?
- Đầu ra: *"Chưa đưa vào memo được, vì chưa rõ định nghĩa 'xử lý được' và nguồn là bên bán hàng."*

**Bài tập 1 (trang 11), làm theo cặp, 8 phút:** Chọn một con số về AI từng nghe, trả lời 4 câu trên, rồi kết luận có đưa vào memo được không. Nộp một dòng theo mẫu:
`con số — nguồn gốc — định nghĩa failure — dùng được hay không`

**Thuật ngữ cần nhớ:**
- *Sample (mẫu):* Nhóm đối tượng thực sự được khảo sát để rút ra con số.
- *ROI – Return On Investment (lợi nhuận trên vốn bỏ ra):* Bỏ 1 đồng vào thì thu về bao nhiêu.
- *Production (chạy thật):* Hệ thống đã được người dùng thật sử dụng hằng ngày, không còn là bản thử.

**Điểm dễ nhầm:** Nghĩ rằng con số có tên tổ chức lớn đi kèm thì cứ thế mà dùng. Cùng một con số nhưng **định nghĩa "thất bại" khác đi là ý nghĩa khác hẳn**, và bản kể lại thường đã mất điều kiện.

**Chốt ngắn để chép vở:**
- 4 câu hỏi theo thứ tự: **Mẫu là ai? → "Thất bại" là gì? → Ai thu, vì sao? → Bản kể lại có khớp gốc?**
- Không truy được nguồn = **tranh luận bằng tin đồn**.

---

## 5. Ví dụ thật: con số "95% pilot thất bại" (trang 10)

**Ý chính:** Ngay cả một con số nổi tiếng như "95% dự án AI thử nghiệm thất bại" cũng có cách đếm khác nhau giữa bản gốc và bản báo chí kể lại. **Vẫn dùng được, nhưng phải kèm điều kiện**, không được coi như sự thật tuyệt đối.

**Giải thích đời thường:** Giống câu "lớp mình 95% không làm bài tập về nhà". Cô giáo đếm "không nộp đúng hạn", còn bạn lớp trưởng kể lại thành "không làm". Cùng một chuyện, cùng con số 95%, nhưng nghĩa khác hẳn.

**Ví dụ minh họa (so sánh hai nguồn trên slide):**

| | Bản gốc: MIT NANDA, *The GenAI Divide: State of AI in Business 2025* | Bản kể lại: báo Fortune, 18/8/2025 |
|---|---|---|
| Cách đếm mẫu | Hơn 300 initiative (sáng kiến/dự án), 52 tổ chức, 153 lãnh đạo | 150 phỏng vấn, 350 nhân viên, 300 lần triển khai |
| Định nghĩa | | Thất bại = "**không tạo tác động đo được lên P&L**"; thành công = "**tăng doanh thu nhanh**" |

Slide nêu 3 điều phải nói ra khi trích con số này:
1. Hai cách đếm mẫu khác nhau xuất hiện trong cùng một câu chuyện.
2. Định nghĩa thành công/thất bại khá hẹp (chỉ nhìn vào lãi lỗ, doanh thu).
3. Một con số khác cũng hay được nhắc kèm (của S&P, **từ 17% lên 42%**) chỉ đến tay chúng ta **qua nguồn thứ cấp** (nghe kể lại, không phải đọc bản gốc).

*(Diễn giải thêm)* Theo định nghĩa này, một dự án AI giúp nhân viên đỡ mệt nhưng chưa làm tăng doanh thu vẫn bị tính là "thất bại". Vì thế con số 95% nói lên một điều hẹp hơn nhiều so với cảm giác "AI vô dụng".

**Thuật ngữ cần nhớ:**
- *Pilot (dự án thí điểm):* Làm thử ở quy mô nhỏ trước khi triển khai rộng.
- *P&L – Profit and Loss (báo cáo lãi lỗ):* Bảng cho biết công ty lời hay lỗ.
- *Nguồn thứ cấp:* Nguồn kể lại từ nguồn khác, không phải tài liệu gốc.

**Điểm dễ nhầm:** Đọc "95% pilot AI thất bại" rồi kết luận "AI không đáng làm". Thực ra "thất bại" ở đây chỉ có nghĩa là **chưa thấy tác động đo được lên lãi lỗ**, một định nghĩa rất cụ thể.

**Chốt ngắn để chép vở:**
- "95% thất bại" = **chưa tác động đo được lên P&L** (theo cách Fortune kể lại), không phải "AI vô dụng".
- Dùng con số **kèm điều kiện**, đừng dùng như chân lý.

---

## 6. Năm nguyên nhân gốc khiến dự án AI thất bại, theo RAND (trang 12)

**Ý chính:** Tổ chức nghiên cứu RAND liệt kê 5 nguyên nhân chính khiến dự án AI thất bại, và **chỉ một nguyên nhân liên quan đến bản thân công nghệ/mô hình**. Bốn nguyên nhân còn lại nằm ở bài toán, dữ liệu và hạ tầng.

**Giải thích đời thường:** Mở quán phở mà ế. Ai cũng nghĩ ngay "do nấu dở", nhưng thường lý do lại là:
1. **Hiểu sai khách:** khu đó toàn dân văn phòng muốn ăn nhanh, mình lại bán phở ninh cầu kỳ. → *Hiểu sai bài toán*
2. **Thiếu nguyên liệu:** không có nguồn xương, thịt ổn định. → *Thiếu dữ liệu*
3. **Mua nồi xịn vì thấy hay**, chứ không vì khách cần. → *Chạy theo công nghệ thay vì vấn đề của người dùng*
4. **Không có bếp, điện nước, chỗ ngồi tử tế.** → *Thiếu hạ tầng dữ liệu và triển khai*
5. **Định bán món mà đầu bếp chưa đủ trình nấu.** → *Bài toán quá khó so với công nghệ hiện tại*

Chỉ có số 5 là chuyện "tay nghề". Bốn cái kia hỏng từ trước khi nấu.

**Ví dụ minh họa:** Áp vào Brief B (đoán đơn COD bị bom):
- Đầu vào: "Dùng AI đoán đơn nào bị từ chối."
- Soi theo checklist: Công ty có lưu lịch sử đơn bị bom không? (thiếu dữ liệu?) · Đoán ra rồi thì shipper/nhân viên làm gì với kết quả đó? (hiểu sai bài toán?) · Hệ thống đặt đơn có chỗ nào để chèn kết quả dự đoán vào không? (hạ tầng?)
- Đầu ra: ít nhất **3 evidence item** (bằng chứng) để đưa vào memo.

**Cách dùng (theo slide):** Dùng danh sách này làm **checklist cho memo**. Mỗi brief cần **ít nhất 3 bằng chứng** soi theo các nguyên nhân trên.

**Thuật ngữ cần nhớ:**
- *RAND:* Một tổ chức nghiên cứu chính sách lớn của Mỹ.
- *Evidence item (bằng chứng):* Một dữ kiện cụ thể dùng để ủng hộ hoặc phản bác quyết định.
- *Hạ tầng dữ liệu (data infrastructure):* Hệ thống lưu trữ, chuyển, xử lý dữ liệu để AI dùng được.

**Điểm dễ nhầm:** Nghĩ "dự án AI thất bại vì mô hình chưa đủ chính xác". Slide nói rõ: **trong bốn nguyên nhân đầu, không có cái nào là "mô hình chưa đủ chính xác"**.

**Chốt ngắn để chép vở:**

| Nhóm | Nguyên nhân |
|---|---|
| Bài toán | Hiểu sai bài toán · Chạy theo công nghệ thay vì vấn đề của user |
| Dữ liệu và hạ tầng | Thiếu dữ liệu · Thiếu hạ tầng dữ liệu và triển khai |
| Công nghệ | Bài toán quá khó so với công nghệ hiện tại (**chỉ có cái này**) |

- Mỗi brief cần **≥ 3 bằng chứng** soi theo 5 nguyên nhân này.

---

## Kiểm tra nhanh

**Câu 1.** Một bài báo viết "80% doanh nghiệp dùng AI thất bại". Theo slide, câu hỏi **đầu tiên** nên đặt ra là gì?
- A. Bài báo đăng ngày nào?
- B. Mẫu khảo sát là ai, bao nhiêu tổ chức, chọn ra sao?
- C. AI được dùng là mô hình nào?
- D. Con số này có đúng 80% không, hay là 79%?

**Câu 2.** Theo danh sách 5 nguyên nhân của RAND, câu nào **đúng**?
- A. Phần lớn dự án AI thất bại vì mô hình chưa đủ chính xác.
- B. Chỉ có một nguyên nhân liên quan đến giới hạn của công nghệ, bốn nguyên nhân còn lại nằm ở bài toán, dữ liệu và hạ tầng.
- C. Thiếu dữ liệu không nằm trong danh sách.
- D. Cứ chọn mô hình mạnh nhất là tránh được cả 5 nguyên nhân.

**Câu 3.** Ở tình huống LogiX-VN, giám đốc đưa 3 brief nhưng chỉ đủ tiền làm 1. Theo slide, câu nào **đúng**?
- A. Bắt buộc phải chọn một trong A, B, C, vì giám đốc đã duyệt ngân sách.
- B. Nên chọn brief nghe hợp lý nhất.
- C. "Không làm brief nào, trả lại cho giám đốc" cũng là một lựa chọn hợp lệ.
- D. Nên chia nhỏ ngân sách để làm cả ba cùng lúc.

**Câu 4.** Trong ví dụ "95% pilot thất bại", bài báo Fortune định nghĩa "thất bại" là gì?
- A. Dự án bị hủy giữa chừng.
- B. Mô hình AI trả lời sai quá nhiều.
- C. Không tạo được tác động đo được lên P&L (lãi lỗ).
- D. Nhân viên không chịu dùng AI.

**Câu 5.** Một hãng bán phần mềm chatbot công bố: "Chatbot của chúng tôi xử lý được 80% ticket". Trong 4 câu hỏi truy nguồn, câu nào chỉ thẳng vào điểm đáng nghi nhất của con số này?
- A. Sample là gì?
- B. "Failure" định nghĩa thế nào?
- C. Ai thu thập, và vì sao?
- D. Bản kể lại có khớp bản gốc?

---

## Đáp án và giải thích

**Bảng nhanh:** 1B · 2B · 3C · 4C · 5C

**Câu 1: B.** Con số chỉ có nghĩa khi biết **đếm trên ai**. Hỏi 10 công ty quen khác hẳn hỏi 1.000 công ty chọn ngẫu nhiên. Slide xếp câu "Sample là gì?" ở vị trí số 1.
- A và C có thể hỏi thêm, nhưng không nằm trong 4 câu hỏi truy nguồn.
- D sai chỗ: lệch 1% không đáng lo bằng việc không biết 80% **của cái gì**.

**Câu 2: B.** Trong 5 nguyên nhân, chỉ "bài toán quá khó so với công nghệ hiện tại" là chuyện của công nghệ. Giống quán phở ế: phần lớn lý do có từ trước khi đầu bếp bật bếp.
- A là hiểu lầm phổ biến nhất mà slide muốn gỡ bỏ.
- C sai vì "thiếu dữ liệu" có trong danh sách.
- D sai vì mô hình mạnh không sửa được chuyện hiểu sai bài toán hay thiếu dữ liệu.

**Câu 3: C.** Phiếu bầu có lựa chọn D là "không làm cái nào". Không mua gì cũng là một quyết định, nhất là khi chưa món nào đáng tiền.
- A sai vì có ngân sách không có nghĩa là bắt buộc phải tiêu.
- B sai vì cả ba brief **đều** nghe hợp lý, và slide nói đó chính là vấn đề.
- D sai vì giám đốc đã nói rõ: tiền chỉ đủ làm **một**.

**Câu 4: C.** Fortune tính "thất bại" là không tạo tác động **đo được** lên P&L (báo cáo lãi lỗ). Dự án vẫn có thể đang chạy và được nhân viên thích, nhưng chưa thấy tiền thì vẫn bị tính là thất bại.
- A, B, D đều là cách hiểu "thất bại" nghe quen tai, nhưng không phải định nghĩa trong bài báo. Vì vậy luôn phải hỏi định nghĩa trước.

**Câu 5: C.** Người công bố chính là **người bán chatbot**, nên họ có lợi khi con số đẹp. Giống hỏi người bán dưa "dưa có ngọt không?".
- A và B vẫn nên hỏi (80% của công ty nào, "xử lý được" nghĩa là gì), nhưng đề hỏi điểm **đáng nghi nhất** mà tình huống đã lộ ra: bên bán tự khen hàng của mình.
- D chưa phải điểm chính, vì đây là lời công bố trực tiếp từ hãng, không phải bản kể lại.
