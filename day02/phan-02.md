# Day 2 – Discovery & Problem Framing · Phần 2

> Nguồn: `K5-day2.pdf`, **trang PDF 13–17** (tổng 88 trang).
> Phạm vi: trọn **Mục 02 "Automate hay augment"** (tiêu chí PAIR, phép thử nhanh, Bài tập 2, baseline).
> Phần sau bắt đầu từ **trang 18**: Mục 03 "Discovery với Design Thinking".

**Câu hỏi của cả mục (trang 13):** Trước khi hỏi "dùng mô hình AI nào?", hãy hỏi 2 câu:
1. AI sẽ **làm thay** người, hay **làm cùng** người?
2. Cách làm **không dùng AI** hiện tại đang tốt đến đâu?

Nguồn của mục này là *Google PAIR* (People + AI Research, nhóm nghiên cứu "con người và AI" của Google), chương *User Needs* (nhu cầu người dùng).

---

## 1. Automate hay augment: tiêu chí PAIR (trang 13–14)

**Ý chính:** Có hai kiểu dùng AI: **automate** (AI làm thay hẳn người) và **augment** (AI làm cùng, người vẫn quyết). Chọn kiểu nào là dựa vào **bản chất công việc**, chứ không dựa vào chuyện AI giỏi đến đâu.

**Giải thích đời thường:**
- **Automate** giống **máy rửa bát**. Rửa bát là việc chán, ai cũng biết thế nào là "sạch", không ai thấy tự hào vì rửa bát. Cứ giao hẳn cho máy.
- **Augment** giống **cái máy tính bỏ túi của kế toán**. Máy tính giúp tính nhanh, nhưng ký tên vào báo cáo là kế toán, và nếu sai thì kế toán chịu trách nhiệm. Máy chỉ là trợ thủ.

**Khi nào chọn kiểu nào (theo slide):**

| | **AUTOMATE (AI làm thay)** | **AUGMENT (AI làm cùng)** |
|---|---|---|
| Dấu hiệu | Việc khó, khó chịu hoặc nguy hiểm | Người dùng **thích tự làm** việc đó |
| | Cần làm ở **quy mô người không kham nổi** | Việc mang lại **uy tín, vị thế** cho họ |
| | Có **một đáp án đúng** mà mọi người cùng đồng ý | Kết quả cần **một người chịu trách nhiệm** |
| Đo thành công bằng | Hiệu quả tăng, an toàn hơn, bớt việc tẻ nhạt | Người dùng **cảm thấy vẫn kiểm soát**, quyết định cuối cùng **tốt hơn** |

**Ví dụ minh họa:**
- *Automate:* Kiểm tra 100.000 địa chỉ giao hàng xem có thiếu số nhà không. Đầu vào: danh sách địa chỉ → Đầu ra: địa chỉ nào thiếu. Người làm không nổi, mà "thiếu số nhà" thì ai nhìn cũng thấy giống nhau.
- *Augment:* Bác sĩ đọc phim X-quang. AI khoanh vùng nghi ngờ → bác sĩ xem lại và kết luận. Bác sĩ muốn tự quyết, và nếu chẩn đoán sai thì phải có người chịu trách nhiệm.

**Quan trọng:** Quyết định theo **từng tác vụ (từng bước việc)**, không phải cho cả hệ thống. Một quy trình có thể **automate bước này** và **augment bước kia**. Ví dụ quy trình xử lý khiếu nại: tự động gắn nhãn loại khiếu nại (automate), còn quyết định bồi thường thì AI chỉ gợi ý, nhân viên duyệt (augment).

**Thuật ngữ cần nhớ:**
- *Automate (tự động hóa):* AI làm trọn việc, không cần người can thiệp từng lần.
- *Augment (tăng cường):* AI hỗ trợ, gợi ý; người vẫn là người quyết.
- *PAIR:* Bộ hướng dẫn của Google về thiết kế sản phẩm có AI sao cho hợp với con người.
- *Workflow (quy trình làm việc):* Chuỗi các bước nối nhau để hoàn thành một việc.

**Điểm dễ nhầm:**
- Nghĩ rằng "AI càng giỏi thì càng nên automate". Sai: tiêu chí là **bản chất công việc**. Dù AI giỏi đến đâu, việc cần người chịu trách nhiệm vẫn nên là augment.
- Nghĩ rằng cả hệ thống chỉ được chọn một kiểu. Sai: chọn **theo từng bước**.

**Chốt ngắn để chép vở:**
- **Automate** = việc chán/nguy hiểm/quá nhiều + có một đáp án đúng chung.
- **Augment** = người thích tự làm / việc mang uy tín / cần người chịu trách nhiệm.
- Chọn **theo từng tác vụ**, không theo năng lực mô hình.

---

## 2. Phép thử nhanh của PAIR (trang 15)

**Ý chính:** Muốn biết nhanh nên automate hay augment, hãy hỏi: **mọi người có đồng ý với nhau đâu là cách làm đúng không?**

**Giải thích đời thường:**
- Hỏi 10 người "2 + 2 bằng mấy?": cả 10 người nói 4 → cho máy làm (**automate**).
- Hỏi 10 người "món phở này có ngon không?": người khen, người chê → không có đáp án chung, cần một người (đầu bếp chính) đứng ra quyết (**augment**).

**Ví dụ minh họa (luồng đi):**
- Mọi người đồng ý một cách làm là đúng → **automate**.
- Người này thấy đúng, người kia thấy sai → **augment**.

Ví dụ ở LogiX: "Ticket này là khiếu nại hay hỏi thông tin?" → nhân viên nào nhìn cũng phân loại giống nhau → automate. "Có nên bồi thường cho khách này không?" → mỗi quản lý một ý → augment.

**Câu then chốt của slide:** Bất đồng **không phải lỗi của dữ liệu**. Nó là **dấu hiệu** cho thấy bài toán này cần một người đứng ra chịu trách nhiệm cho kết quả cuối.

**Thuật ngữ cần nhớ:**
- *Đáp án đồng thuận:* Câu trả lời mà hầu hết mọi người đều công nhận là đúng.

**Điểm dễ nhầm:** Thấy mọi người bất đồng thì nghĩ "dữ liệu bẩn, cần làm sạch thêm rồi cho AI làm thay". Sai: bất đồng là **tín hiệu nên chọn augment**, không phải lỗi cần sửa.

**Chốt ngắn để chép vở:**
- Đồng ý → automate · Bất đồng → augment.
- Bất đồng = cần **người chịu trách nhiệm**, không phải dữ liệu lỗi.

---

## 3. Bài tập 2: sáu tác vụ của LogiX (trang 16)

**Ý chính:** Bài tập luyện tay: xếp 6 tác vụ vào cột automate hoặc augment, mỗi cái kèm một dòng lý do.

| # | Tác vụ |
|---|---|
| 1 | Xếp thứ tự điểm dừng trong một tuyến đã có |
| 2 | Quyết định có giao đơn COD (giao hàng thu tiền) cho một khách mới hay không |
| 3 | Trả lời "đơn của tôi đang ở đâu" |
| 4 | Trả lời khiếu nại mất hàng có yêu cầu bồi thường |
| 5 | Gắn nhãn phân loại cho ticket (phiếu yêu cầu hỗ trợ) vừa vào |
| 6 | Soạn lời xin lỗi gửi khách sau một lần giao hỏng |

**Hai lời nhắc của slide:**
- Nhóm nào xếp **cả sáu vào cùng một cột** thì nên kiểm tra lại.
- **Dòng 2 và dòng 4** là nơi các nhóm hay cãi nhau nhất.

**Cách tự làm** *(diễn giải thêm, slide không cho đáp án)*: với mỗi dòng, hỏi 3 câu:
1. Mọi người có cùng một đáp án đúng không? (phép thử nhanh ở mục 2)
2. Nếu sai thì thiệt hại có lớn không, có cần ai đứng ra chịu trách nhiệm không?
3. Khối lượng có quá nhiều so với sức người không?

Dòng 2 và 4 gây tranh cãi vì chúng **đụng đến tiền và quan hệ với khách**: từ chối nhầm một khách mới là mất khách, bồi thường sai là mất tiền. Ai chịu trách nhiệm khi sai?

**Điểm dễ nhầm:** Xếp theo cảm giác "việc này AI làm được không". Phải xếp theo **bản chất việc** (đồng thuận? cần người chịu trách nhiệm?).

**Chốt ngắn để chép vở:**
- 6 tác vụ **không** rơi hết vào một cột.
- Tác vụ đụng **tiền + trách nhiệm** (dòng 2, 4) là nơi dễ tranh cãi nhất.

---

## 4. Viết baseline trước, luôn luôn (trang 17)

**Ý chính:** **Baseline** (mức chuẩn để so sánh) là cách làm **không dùng AI** đang có hoặc dễ làm nhất. AI chỉ đáng làm nếu **vượt được** mức này. Phải viết baseline ra **trước** khi nghĩ đến AI.

**Giải thích đời thường:** Trước khi thuê gia sư 5 triệu/tháng cho con, hãy xem con tự học bằng sách giáo khoa + xem video miễn phí thì được mấy điểm. Nếu tự học đã được 8 điểm, gia sư phải giúp lên 9–10 mới đáng tiền. Con số "8 điểm khi tự học" chính là baseline.

**Ví dụ minh họa (baseline của ba brief LogiX):**

| Brief | Cách không-AI đã có / dễ làm | Nhận xét |
|---|---|---|
| **A – Tuyến giao** | Đã có **solver định tuyến** (phần mềm tính đường đi) bán sẵn, chạy được ngay, kết quả kiểm chứng được | Baseline **rất mạnh**, AI khó vượt |
| **B – Từ chối COD** | Vài thông tin đơn giản: lịch sử từ chối của khách, giá trị đơn, khu vực | Có thể đã đoán được **phần lớn** |
| **C – Ticket khách** | Một **trang tra cứu mã vận đơn** | Xử lý được phần lớn câu hỏi, **không cần mô hình ngôn ngữ nào** |

Ví dụ với Brief C: khách hỏi "đơn của tôi đang ở đâu?" → chỉ cần gõ mã vận đơn vào trang tra cứu → ra trạng thái. Không cần chatbot AI.

**Hai câu đáng chép lại (trang 17):**
- **Google, *Rules of Machine Learning*, quy tắc số 1:** Đừng ngại ra mắt một sản phẩm **không có machine learning** (học máy).
- **Anthropic, *Building effective agents*:** Bắt đầu bằng **giải pháp đơn giản nhất chạy được**, chỉ thêm độ phức tạp **khi kết quả đo được tốt lên**.

**Thuật ngữ cần nhớ:**
- *Baseline (mức chuẩn):* Kết quả của cách làm đơn giản/không-AI, dùng làm thước để so.
- *Solver định tuyến:* Phần mềm toán học chuyên tính đường đi ngắn nhất, không cần AI kiểu mới.
- *Machine learning (học máy):* Cách cho máy tự rút quy luật từ dữ liệu thay vì lập trình từng luật.

**Điểm dễ nhầm:**
- Nghĩ rằng "có AI là phải tốt hơn cách cũ". Không chắc: Brief A có baseline rất mạnh, AI có thể không hơn được bao nhiêu.
- So AI với "không làm gì cả". Sai: phải so với **cách đơn giản nhất làm được ngay**.

**Chốt ngắn để chép vở:**
- **Baseline = cách không-AI** đang có. AI phải **vượt** baseline mới đáng làm.
- A: solver bán sẵn (mạnh) · B: vài trường dữ liệu đơn giản · C: trang tra cứu mã vận đơn.
- Bắt đầu **đơn giản nhất**, chỉ phức tạp hơn khi **đo được** là tốt hơn.

---

## Kiểm tra nhanh

**Câu 1.** Theo PAIR, nên chọn automate hay augment dựa vào điều gì?
- A. Mô hình AI chính xác bao nhiêu phần trăm.
- B. Bản chất của công việc (có đáp án chung không, có cần người chịu trách nhiệm không...).
- C. Ngân sách của công ty còn bao nhiêu.
- D. Đối thủ đang dùng kiểu nào.

**Câu 2.** Hỏi 5 quản lý "khách này có nên được bồi thường không?" thì mỗi người một ý. Theo phép thử nhanh, điều này cho thấy gì?
- A. Dữ liệu bị lỗi, cần làm sạch rồi cho AI làm thay.
- B. Nên automate để tránh cãi nhau.
- C. Nên augment, vì việc này cần một người đứng ra chịu trách nhiệm cho kết quả.
- D. Nên bỏ hẳn tác vụ này.

**Câu 3.** Câu nào **đúng** về cách áp dụng automate/augment?
- A. Cả hệ thống phải chọn một kiểu duy nhất.
- B. Quyết định theo từng tác vụ: một quy trình có thể automate bước này và augment bước kia.
- C. Việc nào AI làm được thì đều nên automate.
- D. Augment chỉ dùng khi AI còn yếu.

**Câu 4.** "Baseline" trong slide nghĩa là gì?
- A. Phiên bản AI đầu tiên của dự án.
- B. Cách làm không-AI hiện có (hoặc đơn giản nhất), là mức mà AI phải vượt.
- C. Số tiền tối thiểu để làm dự án.
- D. Dữ liệu dùng để huấn luyện mô hình.

**Câu 5.** Với Brief C (trả lời ticket khách), slide cho rằng baseline nào đã có thể xử lý phần lớn câu hỏi?
- A. Một chatbot dùng mô hình ngôn ngữ lớn.
- B. Một đội tổng đài viên mới.
- C. Một trang tra cứu mã vận đơn.
- D. Một solver định tuyến bán sẵn.

---

## Đáp án và giải thích

**Bảng nhanh:** 1B · 2C · 3B · 4B · 5C

**Câu 1: B.** PAIR chọn theo **bản chất công việc**, không theo năng lực mô hình. Máy rửa bát được giao hẳn việc vì ai cũng biết thế nào là "sạch"; còn báo cáo tài chính vẫn cần kế toán ký tên, dù máy tính bấm đúng 100%.
- A là bẫy hay gặp nhất: AI chính xác đến đâu cũng không thay được người chịu trách nhiệm.
- C và D có thể ảnh hưởng đến việc có làm dự án hay không, nhưng không phải tiêu chí chọn automate hay augment.

**Câu 2: C.** Mỗi quản lý một ý nghĩa là không có đáp án chung, nên cần **một người đứng ra chịu trách nhiệm** cho kết quả cuối.
- A sai vì slide nói thẳng: bất đồng **không phải lỗi của dữ liệu**. Làm sạch dữ liệu đến mấy thì năm quản lý vẫn có thể nghĩ khác nhau.
- B sai vì automate chỉ giấu cuộc cãi nhau đi: máy chọn đại một ý, và khi sai thì không ai chịu trách nhiệm.
- D sai vì khách vẫn khiếu nại, việc vẫn phải làm. AI có thể gom thông tin và gợi ý, còn người quyết.

**Câu 3: B.** Quyết định theo **từng tác vụ**. Ví dụ xử lý khiếu nại: gắn nhãn loại khiếu nại thì automate, quyết định bồi thường thì augment.
- A sai vì ngược hẳn với slide: không chọn một kiểu cho cả hệ thống.
- C sai vì "AI làm được" là năng lực mô hình, không phải bản chất công việc.
- D sai vì augment không phải giải pháp tạm chờ AI giỏi lên. Việc cần người chịu trách nhiệm thì AI mạnh vẫn nên là augment.

**Câu 4: B.** Baseline là cách làm **không-AI** đang có hoặc dễ làm nhất, tức mức mà AI phải vượt. Giống con số "8 điểm khi tự học" trước khi quyết định thuê gia sư.
- A sai vì baseline ở đây là mức **trước khi** có AI, không phải bản AI đầu tiên.
- C và D là chuyện chi phí và dữ liệu huấn luyện, không phải thước để so sánh.

**Câu 5: C.** Phần lớn khách chỉ hỏi "đơn của tôi đang ở đâu?", nên một **trang tra cứu mã vận đơn** là đủ, không cần mô hình ngôn ngữ nào.
- A sai vì chatbot chính là giải pháp AI, tức thứ phải **vượt** baseline chứ không phải baseline.
- B là cách không-AI, nhưng tốn người và slide không nhắc đến.
- D là baseline của **Brief A** (tuyến giao), không phải Brief C.

---

## Gợi ý đáp án Bài tập 2 (trang 16)

> *Diễn giải thêm: slide **không** cho đáp án. Đây là một cách xếp hợp lý theo tiêu chí PAIR; nhóm bạn xếp khác vẫn được, miễn là nêu được lý do.*

| # | Tác vụ | Mức chọn | Một dòng lý do |
|---|---|---|---|
| 1 | Xếp thứ tự điểm dừng | **Automate** | Thống nhất tiêu chí (ngắn nhất, đúng giờ) là so được tuyến nào tốt hơn; solver có sẵn đã làm được, chưa chắc cần AI. |
| 2 | Giao đơn COD cho khách mới hay không | **Augment** | Người này thấy nên giao, người kia thấy rủi ro; từ chối nhầm là mất khách, nên cần người chịu trách nhiệm. |
| 3 | Trả lời "đơn của tôi đang ở đâu" | **Automate** | Chỉ có một đáp án đúng, nằm sẵn trong hệ thống, và số lượng câu hỏi rất nhiều. |
| 4 | Khiếu nại mất hàng có đòi bồi thường | **Augment** | Đụng đến tiền và lòng tin của khách; AI gom hồ sơ, soạn nháp, còn nhân viên quyết. |
| 5 | Gắn nhãn ticket vừa vào | **Automate** | Phần lớn nhân viên sẽ gắn nhãn giống nhau, việc lặp lại và tẻ nhạt; gắn sai thì sửa lại dễ. |
| 6 | Soạn lời xin lỗi sau lần giao hỏng | **Augment** | Không có một câu xin lỗi "đúng" duy nhất; AI viết nháp, người sửa giọng văn và chịu trách nhiệm về lời hứa với khách. |

**Vì sao dòng 2 và 4 hay gây tranh cãi?** Vì mỗi dòng gộp **nhiều bước**. Tách nhỏ ra thì dễ thống nhất hơn:
- **Dòng 2:** tính điểm rủi ro của đơn (automate) → quyết định giao hay từ chối khi rủi ro cao (augment).
- **Dòng 4:** tra lịch sử đơn, gom chứng từ (automate) → quyết định có bồi thường không, bao nhiêu (augment).

**Dòng nào có thể xếp khác?**
- **Dòng 2:** nếu công ty đã có luật rõ ràng, ai cũng đồng ý (ví dụ "khách mới, đơn dưới một mức tiền nhất định thì luôn giao"), phần nằm trong luật có thể automate.
- **Dòng 6:** nếu chỉ là tin nhắn mẫu "Xin lỗi, đơn của bạn sẽ được giao lại ngày mai", có thể automate. Khách đang giận hoặc đơn giá trị lớn thì nên có người xem.
