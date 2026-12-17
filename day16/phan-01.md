# Day 16 – Advanced Agent Architectures · Phần 1

> Nguồn: `K5-day16.pdf`, **trang PDF 1–9** (tổng 77 trang).
> Phạm vi: mở bài và trọn **Mục 01 "Khi nào Single Agent thất bại?"**.
> Phần sau bắt đầu từ **trang 10**: Mục 02 "Reflexion – Dạy Agent tự phản tỉnh".

**Cả phần này trả lời hai câu hỏi:** Một agent làm việc một mình hay hỏng ở đâu? Và khi nào mới đáng xây thứ phức tạp hơn?

---

## 1. Câu hỏi mở bài: cùng bộ não, sao kết quả khác nhau? (trang 1–3)

**Ý chính:** Giữ nguyên model (mô hình AI), chỉ đổi phần **harness** bao quanh nó, điểm của agent tăng từ **52,8% lên 66,5%**. Muốn agent giỏi hơn, không nhất thiết phải đổi model.

**Giải thích đời thường:** Cùng một đầu bếp. Ở bếp bừa bộn, dao cùn, không ai nếm thử, món ăn hay hỏng. Sang bếp gọn gàng, có công thức dán tường và có người nếm trước khi bưng ra, món ngon hơn hẳn. Tay nghề vẫn vậy, chỉ có **căn bếp** thay đổi. Đầu bếp là model, căn bếp là harness.

**Ví dụ minh họa:** *(diễn giải thêm)* Giao AI sửa một lỗi code:
- Harness sơ sài: AI sửa xong, nói "xong rồi" → lỗi vẫn còn.
- Harness tốt: hệ thống bắt chạy bài kiểm tra trước khi được báo xong → AI thấy lỗi và sửa tiếp.

**Thuật ngữ cần nhớ:**
- *Agent (tác tử AI):* AI có thể tự làm nhiều bước và dùng công cụ để hoàn thành một việc.
- *Harness (bộ khung vận hành):* Mọi thứ bao quanh model: công cụ, lời dặn, bước kiểm tra, giới hạn. Slide sẽ học kỹ ở Mục 07.
- *Terminal-Bench 2.0:* Bài thi dùng để chấm agent trong ví dụ này; số liệu do LangChain công bố (2026).

**Điểm dễ nhầm:** Nghĩ "agent kém thì phải mua model xịn hơn". Con số trên cho thấy cùng một model vẫn tăng điểm nhờ đổi harness.

**Chốt ngắn để chép vở:**
- Agent = **model (bộ não) + harness (bộ khung)**.
- Cùng model, đổi harness: **52,8% → 66,5%**.

---

## 2. ReAct: vừa nghĩ vừa làm (trang 4–5)

**Ý chính:** **ReAct** (viết tắt của *Reasoning + Acting*, suy luận + hành động) là cách cho agent làm việc theo vòng lặp: nghĩ một chút, làm một việc, xem kết quả, rồi nghĩ tiếp.

**Giải thích đời thường:** Giống bạn tìm chìa khóa bị mất:
- Nghĩ: "Chắc để trong túi áo." → Làm: lục túi áo → Thấy: không có.
- Nghĩ: "Vậy chắc trên bàn bếp." → Làm: ra bếp xem → Thấy: có rồi. Dừng.

**Luồng đi chính:** Thought → Action → Observation → quay lại Thought, lặp đến khi có câu trả lời.

| Bước | Nghĩa | Làm gì |
|---|---|---|
| **Thought** | Suy nghĩ | Nêu lý do, chọn việc tiếp theo |
| **Action** | Hành động | Gọi một tool (công cụ) |
| **Observation** | Quan sát | Nhận kết quả tool trả về |

**Ví dụ minh họa:** *(diễn giải thêm)* Đầu vào: "Mai Hà Nội có cần mang ô không?"
- Thought: cần xem dự báo → Action: gọi tool thời tiết → Observation: "khả năng mưa 80%".
- Đầu ra: "Có, bạn nên mang ô."

**Thuật ngữ cần nhớ:**
- *Tool (công cụ):* Chức năng bên ngoài mà agent gọi được, như tìm kiếm web hay máy tính.
- *ReAct:* "Think before you act", tức mỗi bước đều giải thích lý do trước khi làm.

**Điểm dễ nhầm:** Nghĩ người lập trình viết sẵn từng bước cho ReAct. Thật ra **agent tự quyết** gọi tool nào và khi nào dừng.

**Chốt ngắn để chép vở:**
- ReAct = **Thought → Action → Observation**, lặp đến khi xong.
- Agent **tự chọn** tool và **tự quyết** lúc dừng.
- Đây là nền tảng cho các kiểu agent học sau.

---

## 3. Ba kiểu thất bại của ReAct (trang 6)

**Ý chính:** ReAct hỏng vì **không có cơ chế tự đánh giá**. Khi đi sai, không có tín hiệu nào báo "dừng lại, nghĩ lại đi".

**Giải thích đời thường:** Giống người đi đường lạ, rẽ nhầm ngay ngã tư đầu tiên mà không hề biết. Các ngã sau rẽ rất đúng theo bản đồ, nhưng càng đi càng xa, và cuối cùng vẫn tự tin nói: "Tới nơi rồi!".

| Kiểu hỏng | Nghĩa là | Giống như *(diễn giải thêm)* |
|---|---|---|
| **Lỗi lan tỏa** | Sai ở bước 1 → sai cả chuỗi | Cài lệch cúc áo đầu tiên, lệch cả hàng |
| **Infinite loop** (lặp vô tận) | Tool trả về kết quả nhiễu → agent lặp mãi | Gọi mãi một số máy bận, không nghĩ ra cách khác |
| **Không backtrack** (không quay lui) | Đi sai đường nhưng không quay lại | Biết là ngõ cụt vẫn đi tiếp |

**Ví dụ minh họa (luồng trên slide):** Nghĩ "tìm X" → Search trả về kết quả **sai** → nghĩ "dùng X" → tra tiếp, **sai tiếp** → kết luận → trả lời **SAI**, mà không hề phát hiện.

**Thuật ngữ cần nhớ:**
- *Failure mode (kiểu thất bại):* Một cách hỏng thường gặp của hệ thống.
- *Noise (nhiễu):* Thông tin lộn xộn, không giúp ích gì.
- *Backtrack (quay lui):* Trở về bước trước để thử hướng khác.

**Điểm dễ nhầm:** ReAct có bước Observation, nên tưởng nó biết mình sai. **Không.** Nó chỉ *nhận* kết quả, không có ai *chấm* kết quả đó đúng hay sai.

**Chốt ngắn để chép vở:**
- 3 kiểu hỏng: **lỗi lan tỏa · lặp vô tận · không quay lui**.
- Nguyên nhân gốc: **không có cơ chế tự đánh giá**.

---

## 4. Đừng nâng cấp agent quá sớm (trang 7)

**Ý chính:** Bắt đầu bằng **một agent** hoặc một quy trình đơn giản. Chỉ thêm phức tạp khi **có bằng chứng** là cần.

**Giải thích đời thường:** Mở quán cà phê nhỏ, một người vừa pha vừa thu tiền là đủ. Thuê ngay năm người thì tốn lương, dặn dò qua lại lâu, và dễ nhầm đơn hơn. Khi nào khách xếp hàng dài thật thì hãy thuê thêm.

**Nhiều việc thực tế chỉ cần ba thứ:**
- **Retrieval** (truy xuất): tìm thông tin liên quan.
- **Tools** (công cụ): gọi chức năng có sẵn.
- **Structured output** (đầu ra có cấu trúc): trả kết quả đúng khuôn mẫu.

**Chỉ nâng cấp khi gặp một trong ba dấu hiệu:**

| Dấu hiệu | Nghĩa là | Ví dụ *(diễn giải thêm)* |
|---|---|---|
| **Tool overload** | Quá nhiều tool, một agent không quản nổi | 60 tool, agent hay chọn nhầm |
| **Branching logic** | Prompt phải rẽ nhánh phức tạp | "Nếu khách VIP thì…, nếu đơn quốc tế thì…, nếu cả hai thì…" |
| **Specialist ownership** | Cần một agent riêng phụ trách một mảng | Một agent chuyên pháp lý, một agent chuyên kế toán |

**Thuật ngữ cần nhớ:**
- *Latency (độ trễ):* Thời gian chờ đến khi có kết quả.
- *Escalate (nâng cấp):* Ở đây là chuyển sang kiến trúc phức tạp hơn.
- *Domain (mảng chuyên môn):* Một lĩnh vực cụ thể, như pháp lý hay kế toán.

**Điểm dễ nhầm:** "Càng nhiều agent càng tốt." Slide gọi đây là **ngộ nhận**: mỗi agent thêm vào là thêm **độ trễ, chi phí và điểm lỗi mới**.

**Chốt ngắn để chép vở:**
- Bắt đầu đơn giản, thêm phức tạp khi có **bằng chứng**.
- 3 dấu hiệu: **quá nhiều tool · rẽ nhánh phức tạp · cần chuyên gia riêng**.
- Thêm agent = thêm **chậm + tốn + chỗ hỏng**.

---

## 5. Ví dụ thật: agent review code sai mà vẫn tự tin (trang 8)

**Ý chính:** Sai một chỗ ở bước đầu, agent tiếp tục làm "đúng quy trình" trên cái sai đó và cho ra kết luận sai rất tự tin. Cách chữa là thêm một **evaluator** (người chấm).

**Giải thích đời thường:** Học sinh chép nhầm đề, rồi giải rất cẩn thận, trình bày rất đẹp. Bài vẫn sai. Chỉ cần một người so bài với **đề gốc** là phát hiện ngay.

**Ví dụ minh họa (luồng trên slide):**
1. Agent đọc nhầm module trong diff, hiểu sai file nào thực sự bị đổi.
2. Chạy kiểm tra, tìm kiếm trên các file **không liên quan**.
3. Gom bằng chứng sai, nhưng trình bày với **độ tự tin cao**.
4. Không có tín hiệu dừng, vì không ai chấm điểm bước giữa chừng.

**Evaluator chữa bằng cách hỏi:** "Kết luận này có dựa trên **diff thật** và **test log thật** không?". Nếu không thì chặn lại trước khi agent đưa câu trả lời sai ra ngoài.

**Thuật ngữ cần nhớ:**
- *Pull request, PR (yêu cầu gộp code):* Đề nghị đưa phần code mới sửa vào dự án chung, thường có người xem lại trước.
- *Diff:* Bản so sánh code trước và sau, cho biết dòng nào đổi.
- *Test log:* Nhật ký kết quả khi chạy các bài kiểm tra code.
- *Grounded (có căn cứ):* Dựa trên bằng chứng thật, không tự suy diễn.

**Điểm dễ nhầm:** Thấy AI trả lời tự tin thì tin là đúng. **Tự tin không phải là bằng chứng.** Phải so với nguồn thật.

**Chốt ngắn để chép vở:**
- Sai bước 1 → bằng chứng sai → kết luận sai **mà vẫn tự tin**.
- **Evaluator** hỏi: kết luận có **căn cứ thật** không?

---

## 6. Bằng chứng: ReAct yếu ở câu hỏi nhiều bước (trang 9)

**Ý chính:** Với câu hỏi phải nối nhiều mẩu thông tin (**multi-hop**), ReAct hay sai. Slide ghi ReAct chỉ trả lời khớp hoàn toàn **35,1%** câu trên bộ đề HotpotQA.

**Giải thích đời thường:** Hỏi "Thủ đô nước Pháp là gì?" thì tra một lần là xong. Hỏi "Đạo diễn phim A sinh ở thành phố nào?" thì phải tìm đạo diễn trước, rồi mới tìm nơi sinh. Sai tên đạo diễn là sai luôn câu cuối.

**Ba ô trên slide:**

| Ô | Nội dung | Loại thông tin |
|---|---|---|
| 35,1% | EM của ReAct trên HotpotQA | Số đo |
| Cao | Tỷ lệ hỏng ở câu hỏi nhiều bước | Mô tả định tính, **không phải số đo** |
| 0 | Số lần agent tự sửa lỗi | Mô tả định tính, **không phải số đo** |

> **Lưu ý về con số** *(diễn giải thêm, theo trí nhớ của người ghi, nên đối chiếu bài báo gốc):* trong bài báo ReAct, 35,1 là điểm của cách **kết hợp** ReAct với CoT-SC (một kỹ thuật cho AI nghĩ nhiều lần rồi bỏ phiếu). ReAct chạy riêng chỉ khoảng 27,4. Làm bài theo slide thì nhớ 35,1%; trích dẫn chỗ khác thì hãy kiểm tra lại.

**Câu hỏi dẫn sang phần sau:** Nếu cho agent khả năng **tự chấm điểm** và **rút bài học** từ lỗi sai thì sao? Đó chính là ý tưởng của **Reflexion**.

**Thuật ngữ cần nhớ:**
- *Multi-hop reasoning (suy luận nhiều bước):* Phải nối nhiều mẩu thông tin mới ra đáp án.
- *EM, Exact Match (khớp hoàn toàn):* Chỉ tính đúng khi câu trả lời trùng với đáp án mẫu.
- *HotpotQA:* Bộ đề gồm các câu hỏi cần suy luận nhiều bước.

**Điểm dễ nhầm:** Đọc cả ba ô như ba số đo. Slide ghi rõ: chỉ **35,1%** là số trích dẫn, hai ô kia là mô tả.

**Chốt ngắn để chép vở:**
- ReAct yếu ở **multi-hop**: 35,1% EM trên HotpotQA (theo slide).
- Thiếu tự đánh giá → thêm vào thành **Reflexion**.

---

## Kiểm tra nhanh

**Câu 1.** Thứ tự đúng của một vòng lặp ReAct là gì?
- A. Action → Thought → Observation
- B. Observation → Action → Thought
- C. Thought → Action → Observation
- D. Thought → Observation → Action

**Câu 2.** Theo slide, nguyên nhân gốc khiến ReAct thất bại là gì?
- A. Không có cơ chế tự đánh giá.
- B. Không gọi được công cụ bên ngoài.
- C. Model quá nhỏ.
- D. Người dùng đặt câu hỏi quá ngắn.

**Câu 3.** Trường hợp nào là lý do hợp lý để nâng từ một agent lên kiến trúc phức tạp hơn?
- A. Đối thủ vừa ra mắt hệ thống nhiều agent.
- B. Nhóm muốn bản demo trông hiện đại hơn.
- C. Agent hiện tại chạy ổn, nhưng thêm agent chắc sẽ tốt hơn.
- D. Agent có quá nhiều tool và liên tục chọn nhầm.

**Câu 4.** Agent review PR đọc nhầm file ở bước đầu, rồi kết luận sai rất tự tin. Evaluator giúp được bằng cách nào?
- A. Làm cho agent trả lời nhanh hơn.
- B. Kiểm tra kết luận có dựa trên diff và test log thật không.
- C. Thêm nhiều file hơn để agent đọc.
- D. Yêu cầu agent viết giọng bớt tự tin.

**Câu 5.** Cùng một model, điểm của agent tăng từ 52,8% lên 66,5%. Điều gì đã thay đổi?
- A. Dữ liệu huấn luyện của model.
- B. Bộ đề thi dễ hơn.
- C. Số tham số của model.
- D. Phần harness bao quanh model.
