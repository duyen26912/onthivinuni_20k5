# Day 1 – AI & LLM Foundation (toàn bộ bài)

> Nguồn: `K5-day1.pdf`, trang PDF 1–78 (số slide in trên trang = trang PDF − 3, ví dụ trang PDF 20 = slide 16/67).
> Mục 1–10: trang 1–20. Mục 11–15: Self-Attention (trang 21–36). Mục 16–18: Token và cách LLM được tạo ra (trang 37–40). Mục 19–23: Token Economy (trang 41–51). Mục 24–29: Gọi API (trang 52–64). Mục 30–32: Vibe Coding (trang 65–71). Mục 33: Thực hành và tổng kết (trang 72–78).

**Câu hỏi mở đầu (trang 2):** "Bạn dùng AI mỗi ngày, nhưng thực sự bên trong nó làm gì?". Bài hôm nay trả lời câu này.

**Lộ trình buổi học (trang 3):** Bức tranh AI 2026, LLM, Token Economy, Gọi API lần đầu, Vibe Coding, Thực hành.

**Mục tiêu (trang 5):** hiểu LLM hoạt động ra sao (Transformer, token, đoán từ tiếp theo), ước tính chi phí gọi API, dùng LLM của bên thứ ba (OpenAI, Anthropic) hoặc tự host model mở, dùng AI để code mà không lệ thuộc (Vibe Coding), và làm một chatbot có streaming.

---

## 1. Các tầng của AI (trang 6)

**Ý chính:** AI, ML, DL, GenAI, LLM là các vòng tròn lồng vào nhau: cái sau là một phần nhỏ, chuyên sâu hơn của cái trước.

**Giải thích đời thường:** Giống "Động vật > Động vật có vú > Họ mèo > Mèo nhà". Mèo nhà là động vật, nhưng không phải động vật nào cũng là mèo. Tương tự, LLM là AI, nhưng không phải AI nào cũng là LLM.

**Thuật ngữ cần nhớ:**
- **AI:** máy làm được việc mà ta coi là "thông minh".
- **Machine Learning (ML):** máy tự rút quy luật từ dữ liệu thay vì người viết sẵn từng luật.
- **Deep Learning (DL):** ML dùng mạng nơ-ron nhiều tầng.
- **Generative AI:** AI tạo ra nội dung mới (chữ, ảnh, video).
- **LLM (Large Language Model):** mô hình nền tảng chuyên về ngôn ngữ, là "động cơ" của GenAI và Agentic AI. Khóa học xoay quanh LLM để đi tới xây Agent.

**Điểm dễ nhầm:**
- Đừng dùng "AI" và "LLM" như hai từ đồng nghĩa. Bộ lọc spam là AI nhưng không phải LLM.
- Thứ tự lồng nhau đúng là AI ⊃ ML ⊃ DL ⊃ GenAI ⊃ LLM. Đề trắc nghiệm hay đảo thứ tự ML và DL.

---

## 2. Ba nhóm AI theo chức năng (trang 7)

**Ý chính:** Phân loại theo việc AI *làm gì với đầu vào*: gắn nhãn, tạo nội dung, hay tự hành động.

**Giải thích đời thường:**
- Người soát vé kiểm tra vé thật hay giả → **Discriminative AI** (phân loại).
- Người viết thư hộ theo yêu cầu → **Generative AI** (sinh nội dung).
- Trợ lý được giao "đặt cho tôi chuyến đi Đà Nẵng", tự tìm vé, so giá, đặt phòng → **Agentic AI** (tự lên kế hoạch và hành động).

| Nhóm | Đầu vào → Đầu ra | Ví dụ |
|---|---|---|
| Discriminative | Input → Label | Lọc spam, nhận diện ảnh, phát hiện gian lận |
| Generative | Prompt → Content | ChatGPT, Claude, Midjourney, Copilot |
| Agentic | Goal → Plan → Action | Agent viết code, CSKH tự động, agent nghiên cứu |

**Ghi nhớ:** LLM là động cơ chung cho cả Generative lẫn Agentic. Lộ trình khóa: LLM Foundation → Agent → Multi-Agent → Deploy → Evaluate.

**Điểm dễ nhầm:**
- Chatbot hỏi gì đáp nấy là **Generative**, chưa phải Agentic. Chỉ thành Agentic khi nó nhận *mục tiêu* và tự *thực hiện hành động* (gọi công cụ, sửa dữ liệu...).
- Phân loại cảm xúc bình luận là Discriminative, kể cả khi bạn dùng LLM để làm. Nhóm được xác định theo *nhiệm vụ*, không theo công cụ.

---

## 3. Dòng thời gian (trang 8) và vì sao 2024–2026 là bước ngoặt (trang 9)

**Ý chính:** Năm mốc: Perceptron (1957), Deep Learning bùng nổ (2012), **Transformer (2017)**, ChatGPT (2022), AI Agents (2024–26).

Mốc quan trọng nhất cho khóa này là **2017**: kiến trúc Transformer ra đời, mọi LLM hiện nay đều dựa trên nó.

**Vì sao là bước ngoặt:** Trang 9 nêu ba con số: 78% doanh nghiệp dùng AI, dự báo 15.7 nghìn tỷ USD đóng góp vào GDP toàn cầu năm 2030, ROI trung bình 3.7 lần. Thông điệp: doanh nghiệp không còn cần AI chỉ "trả lời hay", mà cần AI **biết hành động, kết nối công cụ và tạo ra lợi nhuận**.

**Điểm dễ nhầm:** Transformer (2017) có trước ChatGPT (2022) 5 năm. ChatGPT là *sản phẩm* dùng kiến trúc Transformer, không phải là nơi phát minh ra nó.

---

## 4. Bốn cấp độ từ LLM đến Agent (trang 10)

**Ý chính:** Càng lên cấp, LLM càng có thêm "tay chân" và khả năng phối hợp.

**Giải thích đời thường:** Hình dung một nhân viên mới:
- **Level 0 – Core reasoning engine:** chỉ trả lời bằng những gì có sẵn trong đầu, không tra cứu gì.
- **Level 1 – Connected Solver:** được cấp máy tính có internet và phần mềm, biết tra cứu, gọi API.
- **Level 2 – Strategic Problem-Solver:** biết tự chia việc lớn thành nhiều bước và dùng nhiều công cụ nối tiếp nhau.
- **Level 3 – Collaborative AI Agents:** cả một phòng ban, mỗi người một chuyên môn, phối hợp với nhau.

**Điểm dễ nhầm:**
- Bắt đầu từ **Level 0**, không phải Level 1.
- Ranh giới Level 0 / Level 1 là **có dùng công cụ bên ngoài hay không**.
- Ranh giới Level 2 / Level 3 là **một agent hay nhiều agent**. Level 2 dùng nhiều công cụ nhưng vẫn là một agent.

---

## 5. Vì sao cần Agent và Agent gồm những gì (trang 11–12)

**Ý chính:** Prompt thường chỉ giải được *một câu hỏi*. Agent giải được *cả một mục tiêu*.

**Giải thích đời thường:** Hỏi Google Maps "đường nào nhanh nhất?" là một câu hỏi, một câu trả lời. Nhờ trợ lý "lo giúp chuyến công tác tuần sau" là một mục tiêu: cần lên kế hoạch, dùng nhiều ứng dụng, nhớ bạn thích ghế cửa sổ, rồi bấm đặt thật.

| Prompt tĩnh | AI Agent |
|---|---|
| Prompt → Response (1 bước) | Goal → Plan → Action |
| Không có dữ liệu mới | Kết nối API, database, công cụ |
| Không hành động được | Xử lý quy trình nhiều bước, tạo giá trị thật (ROI) |

**Công thức trên slide (nguyên văn trang 12):**
`Agent = Goal + Reasoning + Tools + Memory + Action`

*Diễn giải thêm (không có trên slide):*
- **Goal:** việc cần đạt ("đặt chuyến bay rẻ nhất") thay vì một câu hỏi lẻ.
- **Reasoning:** bộ não lập kế hoạch: bước 1 làm gì, bước 2 làm gì.
- **Tools:** tay chân: tìm kiếm, gọi API, truy vấn database, chạy code.
- **Memory:** sổ tay: nhớ đã làm đến đâu, lịch sử trao đổi.
- **Action:** thực sự thay đổi thứ gì đó trong hệ thống (gửi mail, ghi dữ liệu).

**Điểm dễ nhầm:**
- Có Tools nhưng không có Goal và Reasoning nhiều bước thì mới chỉ là "LLM gọi được công cụ" (Level 1), chưa phải agent hoàn chỉnh.
- **Memory** khác **kiến thức huấn luyện**. Memory là trạng thái của phiên làm việc hiện tại, còn kiến thức huấn luyện là thứ đã "nằm sẵn trong đầu" model.

---

## 6. Tương lai của Agent (trang 13), chỉ cần đọc qua

Năm xu hướng: **Generalist AI** (từ chuyên biệt sang tổng quát, mục tiêu dài hạn), **Deep Personalization** (cá nhân hóa sâu, chủ động gợi ý), **Embodied AI** (AI trong robot, IoT), **Agent-driven Economy** (agent tự vận hành và tham gia kinh tế), **Adaptive Multi-Agent Systems** (hệ nhiều agent tự đánh giá, tự tạo thêm hoặc bớt agent).

Mẹo nhớ: *Embodied* có "body" = AI có thân thể vật lý.

---

## 7. LLM là gì (trang 15)

**Ý chính:** LLM là một Transformer cực lớn, được cho đọc hàng nghìn tỷ token văn bản, và cốt lõi chỉ làm một việc: **đoán token tiếp theo**.

**Giải thích đời thường:** Giống tính năng gợi ý từ trên bàn phím điện thoại, nhưng được "đọc" gần như cả internet. Khi đoán đủ giỏi, nó viết được cả đoạn văn, code, và lập luận.

**Thuật ngữ cần nhớ:**
- **Decoder-only Transformer:** kiểu kiến trúc chỉ đọc từ trái sang phải để sinh chữ (xem mục 8).
- **Self-supervised pre-training:** tự học từ văn bản thô, không cần người gắn nhãn. Chính văn bản là đáp án: che từ tiếp theo rồi bắt đoán.
- **RLHF (Reinforcement Learning from Human Feedback):** tinh chỉnh bằng phản hồi của con người để model trả lời hữu ích và lịch sự hơn.
- **Next-token prediction:** đoán token tiếp theo.
- **Emergent capabilities:** năng lực "tự xuất hiện" khi model đủ lớn mà không ai dạy trực tiếp.

**Điểm dễ nhầm:**
- Pre-training là **self-supervised**, không phải supervised. RLHF là giai đoạn *sau*, không phải giai đoạn học chính.
- Đơn vị LLM đoán là **token**, không hẳn là "từ". Một từ có thể bị cắt thành nhiều token.

---

## 8. Kiến trúc Transformer (trang 16–17)

**Ý chính:** Văn bản đi qua một dây chuyền: biến chữ thành số, gắn thông tin vị trí, cho các token "nhìn nhau" (Self-Attention), xử lý thêm (Feed-Forward), lặp lại N lớp, rồi đoán token tiếp theo.

Luồng chính trên slide: Input Tokens → Embedding + Position → Self-Attention → Feed-Forward → (lặp ×N lớp) → Next Token Prediction.

**Bốn thành phần:**
- **Self-Attention:** mỗi token "nhìn" mọi token khác trong ngữ cảnh để hiểu mình liên quan tới ai. Ví dụ trong "Con mèo nằm trên bàn vì *nó* mệt", attention giúp "nó" liên kết với "mèo".
- **Multi-Head:** nhiều "góc nhìn" song song. Một đầu chú ý ngữ pháp, một đầu chú ý nghĩa...
- **Feed-Forward:** xử lý phi tuyến riêng cho từng vị trí, giống mỗi token tự "suy ngẫm" sau khi đã nghe ngóng xung quanh.
- **Residual connections:** "đường tắt" giúp tín hiệu học (gradient) chảy qua nhiều lớp mà không bị mất.

**Hai kiến trúc (trang 17):** Hình so sánh hai sơ đồ. Bên trái có hai khối Encoder và Decoder. Bên phải chỉ còn phần Decoder (kiểu GPT).
- **Encoder-Decoder:** đọc hiểu cả câu theo hai chiều, hợp với dịch thuật và phân loại.
- **Decoder-only** (GPT, Claude, Gemini): đọc trái sang phải và đoán token tiếp theo, hợp với sinh văn bản. Ngày nay kiến trúc này thắng thế vì **scale tốt hơn**.

**Điểm dễ nhầm (quan trọng cho trắc nghiệm):**
- Slide ghi "Encoder-Decoder (BERT, T5)". Chính xác hơn: **T5 là Encoder-Decoder, còn BERT là Encoder-only** (chỉ có encoder, đọc hai chiều, không sinh văn bản). Nếu đề hỏi kiến trúc của BERT, chọn *Encoder-only*. *(Đây là bổ sung của người ghi chú, không có trên slide.)*
- GPT, Claude, Gemini là **Decoder-only**, không phải Encoder-Decoder.
- "×N layers" nghĩa là cả khối Attention + Feed-Forward được **chồng lặp nhiều lần**, không phải chỉ có một lớp attention.

---

## 9. Input Embedding: biến chữ thành vector (trang 18–19)

**Ý chính:** Embedding cho model biết *"đây là từ gì"*, nhưng **không** cho biết *"từ này đứng ở đâu"*.

**Ví dụ trên slide (trang 18):** "[Con] [mèo] [ngồi] [trên] [bàn]" và "[Bàn] [ngồi] [trên] [con] [mèo]". Hai câu nghĩa khác hẳn nhưng có **cùng một bộ từ**. Vì Transformer xử lý **song song** (nhìn mọi token một lúc, không đọc lần lượt), nếu chỉ có embedding thì model thấy hai câu này **giống hệt nhau**.

**Giải thích đời thường:** Đổ năm mảnh chữ vào một cái túi rồi lắc lên. Bạn biết trong túi có những chữ gì, nhưng không biết thứ tự ban đầu.

**Công thức (nguyên văn trang 19):** `E_token = LookupTable(token)`

*Diễn giải thêm:* Model có một "cuốn từ điển" (bảng tra). Mỗi token tra ra một vector số cố định đại diện cho nghĩa của nó, ví dụ trên slide "mèo" = [0.9, 0.1]. Bảng này cũng **được học** trong quá trình huấn luyện, không phải do người điền tay.

**Ý quan trọng trên slide:** Từ "mèo" dù ở vị trí 1 hay vị trí 100 thì embedding **vẫn là [0.9, 0.1]**. Embedding "chỉ mang danh tính, không mang tọa độ". Từ đó slide đặt câu hỏi: *làm sao Transformer biết thứ tự khi đọc cả câu cùng lúc?* Câu trả lời nằm ở mục tiếp theo.

**Điểm dễ nhầm:**
- Embedding **không** chứa thông tin vị trí. Đây là câu hỏi bẫy kinh điển.
- Vấn đề mất thứ tự xuất phát từ việc xử lý **song song**. Mô hình đọc tuần tự kiểu RNN thì tự biết thứ tự.

---

## 10. Positional Encoding: gắn số thứ tự (trang 20)

**Ý chính:** Tạo thêm một vector **vị trí** cho mỗi chỗ đứng (vị trí 0, 1, 2...) rồi **cộng** nó vào vector nghĩa. Kết quả mang cả "là từ gì" lẫn "đứng ở đâu".

**Giải thích đời thường:** Giống đeo số báo danh lên áo thí sinh. Người vẫn là người đó (nghĩa), nhưng giờ ta biết ai đứng thứ mấy (vị trí).

**Công thức (nguyên văn trang 20):** `X = E + P`
- **E (Input Embedding):** nội dung, "từ gì".
- **P (Positional Encoding):** vị trí, "đứng thứ mấy".
- **X:** kết quả cuối cùng, đưa vào Self-Attention.

*Diễn giải thêm:* Với câu "Con mèo ngồi trên bàn": x₀ = e₀ + p₀ (Con ở vị trí 0), x₁ = e₁ + p₁ (mèo ở vị trí 1)... Nhờ vậy "mèo" ở vị trí 1 và "mèo" ở vị trí 4 sẽ ra hai vector X khác nhau, và hai câu "Con mèo ngồi trên bàn" với "Bàn ngồi trên con mèo" không còn bị coi là một.

Slide nhấn mạnh: P là một vector **độc lập** với nội dung, rồi được **cộng trực tiếp** vào E, hợp nhất vị trí vào ngữ nghĩa.

**Điểm dễ nhầm:**
- Phép kết hợp là **cộng** (E + P), không phải nối (concatenate) hay nhân. Vì cộng nên kích thước vector **không đổi**.
- P chỉ phụ thuộc vào **vị trí**, không phụ thuộc vào từ. Vị trí 2 luôn có cùng p₂ dù ở đó là "ngồi" hay "mèo".
- Positional Encoding được cộng vào **trước** Self-Attention, ở ngay đầu vào.

---

## 11. Self-Attention là gì (trang 21)

**Ý chính:** Một từ đứng một mình thường mơ hồ. Attention cho phép mỗi token "chú ý" tới những token khác quan trọng nhất với nó, để hiểu nghĩa theo ngữ cảnh.

**Ví dụ trên slide:** "Con **mèo** ngồi trên bàn. **Nó** rất đáng yêu." Khi xử lý "Nó", attention cho "mèo" trọng số cao (0.9) và "bàn" trọng số thấp (0.2), nên model hiểu "Nó" là con mèo.

**Giải thích đời thường:** Khi đọc chữ "nó", bạn tự động liếc lại câu trước để xem "nó" là ai. Attention làm đúng việc đó, nhưng làm cho **mọi** token cùng một lúc.

**Điểm dễ nhầm:** "Self" nghĩa là các token trong **cùng một chuỗi** chú ý lẫn nhau, kể cả chú ý tới chính nó. Không phải chú ý sang một câu khác.

---

## 12. Q, K, V: ba "vai" của mỗi token (trang 22)

**Ý chính:** Từ vector đầu vào X (đã có nghĩa + vị trí), model tạo ra ba phiên bản khác nhau cho mỗi token: Query, Key, Value. Self-Attention giống một hệ thống "khớp lệnh": lấy Query của token này đối chiếu với Key của mọi token khác, rồi rút ra Value tương ứng.

**Giải thích đời thường:** Giống tìm video trên YouTube:
- **Q (Query, câu hỏi):** thứ bạn gõ vào ô tìm kiếm, "tôi đang tìm thông tin gì?".
- **K (Key, chìa khóa):** tiêu đề và tag của từng video, "tôi có đặc trưng gì để khớp với câu hỏi?".
- **V (Value, giá trị):** nội dung thật của video, thứ bạn nhận được khi Q và K khớp nhau.

**Công thức (nguyên văn trang 22):** `Q = XW^Q`, `K = XW^K`, `V = XW^V`, rồi tính `Q × Kᵀ` (Attention Score).

*Diễn giải thêm:* W^Q, W^K, W^V là ba ma trận trọng số **được học** (thực chất là ba lớp linear). Cùng một X nhưng nhân với ba ma trận khác nhau sẽ ra ba "vai" khác nhau.

**Điểm dễ nhầm:**
- Q, K, V đều sinh ra **từ cùng một X**, chỉ khác ma trận W. Không phải ba nguồn dữ liệu khác nhau.
- W được **học** trong lúc huấn luyện, không do người đặt tay.
- Kết quả cuối lấy từ **V**, không phải từ K. K chỉ dùng để so khớp.

---

## 13. Scaled Dot-Product Attention: công thức 4 bước (trang 23–28)

**Ý chính:** Toàn bộ Self-Attention gói trong một công thức. Đọc nó theo 4 bước từ trong ra ngoài.

**Công thức (nguyên văn trang 23):**
`Attention(Q, K, V) = softmax( QKᵀ / √d_k ) · V`

Sơ đồ bên phải slide là cùng công thức đó vẽ thành dây chuyền: MatMul (Q×K) → Scale → Mask (tùy chọn) → SoftMax → MatMul với V.

| Bước | Phần công thức | Ý nghĩa trực giác |
|---|---|---|
| 1. Chấm điểm | `QKᵀ` | Mỗi token "hỏi" mọi token khác (kể cả chính nó). Điểm càng cao thì hai token càng liên quan. Ra ma trận điểm thô. |
| 2. Ổn định | `/ √d_k` | Chia cho căn bậc hai số chiều để điểm không quá lớn, tránh model mất ổn định. |
| 3. Chuẩn hóa | `softmax(...)` | Biến điểm thành trọng số từ 0 đến 1, **mỗi hàng cộng lại bằng 1**. Kết quả gọi là attention map. |
| 4. Trộn thông tin | `· V` | Lấy trung bình có trọng số các Value, để mỗi token gom thông tin từ các token khác theo mức độ quan trọng. |

**Vì sao phải chia √d_k (trang 26):** Slide so sánh hai biểu đồ với d_k = 64.
- **Không chia:** tích QKᵀ ra số rất lớn, softmax trở nên rất "nhọn" (gần như dồn 100% vào một token, kiểu one-hot). Model ngừng học vì gradient biến mất (vanishing gradient).
- **Có chia:** điểm về mức vừa phải, softmax "mềm" và trải đều hơn, gradient ổn định.

*Diễn giải thêm:* Giống chấm thi mà thang điểm bị phóng quá to. Chỉ một bài chênh hơn chút đã "ăn" hết học bổng, các bài khác bằng 0. Chia √d_k là kéo thang điểm về mức hợp lý để vẫn phân biệt được nhưng không cực đoan.

**Điểm dễ nhầm:**
- Chia cho **√d_k** (căn bậc hai), không phải d_k. d_k là **số chiều** của vector Key, không phải số token.
- Softmax chuẩn hóa **theo từng hàng**: tổng trọng số mà *một token* dành cho các token khác bằng 1. Không phải cả ma trận cộng bằng 1.
- Lý do scale là **ổn định gradient**, không phải để chạy nhanh hơn hay tiết kiệm bộ nhớ.
- Trong sơ đồ, bước Mask nằm **sau Scale và trước Softmax**.

---

## 14. Ví dụ tính tay: Single-Head Attention (trang 29–34)

**Ý chính:** Áp công thức với **một bộ trọng số duy nhất** gọi là Single-Head. Một head chỉ học được một kiểu quan hệ.

**Ví dụ trên slide:** chuỗi [Tôi] [yêu] [AI], cho sẵn Q = K = V = [[1,0],[1,1],[0,1]], d_k = 2. (Đây là ví dụ đơn giản hóa để dễ tính; thực tế Q, K, V khác nhau.)

Kết quả các bước (trang 34):
- **Bước 1, QKᵀ:** [[1,1,0],[1,2,1],[0,1,1]]
- **Bước 2, chia √2:** [[0.71,0.71,0],[0.71,1.41,0.71],[0,0.71,0.71]]
- **Bước 3, softmax từng hàng:** [[0.40,0.40,0.20],[0.25,0.50,0.25],[0.20,0.40,0.40]]
- **Bước 4, nhân V:** O ≈ [[0.80,0.60],[0.75,0.75],[0.60,0.80]]

**Cách đọc attention map:** mỗi **hàng** là một token đang "nhìn" cả chuỗi.
- Hàng [Tôi]: chú ý [Tôi] 0.40, [yêu] 0.40, [AI] 0.20. Lấy thông tin nhiều từ chính nó và "yêu", ít từ "AI".
- Hàng [AI]: chú ý [Tôi] 0.20, [yêu] 0.40, [AI] 0.40.
- Hàng [yêu] nằm giữa nên chú ý mạnh nhất vào chính nó (0.50).

**Điểm dễ nhầm:**
- Đọc theo **hàng**, không theo cột. Hàng i = token i chú ý tới ai.
- Sau bước 4, mỗi token vẫn là **một vector cùng kích thước** (ở đây 2 chiều), nhưng giờ đã "trộn" ngữ cảnh. Số token đầu ra bằng số token đầu vào.
- Nếu đề cho số liệu và hỏi kết quả, nhớ làm đủ 4 bước theo thứ tự; hay sót bước chia √d_k.

---

## 15. Masked Self-Attention và Multi-Head Attention (trang 35–36)

### Masked Self-Attention (trang 35)

**Ý chính:** Khi model sinh văn bản (Decoder-only), mỗi token **chỉ được nhìn các token phía trước và chính nó**, không được nhìn "tương lai". Mask là cách che đi tương lai để chống "gian lận".

**Giải thích đời thường:** Giống làm bài điền từ mà phần sau của câu bị che. Nếu được nhìn trước đáp án thì học đoán từ tiếp theo chẳng còn ý nghĩa.

**Cơ chế trên slide:** Cộng một ma trận mask M vào ma trận điểm **trước softmax**. M có giá trị **−∞** ở các ô "tương lai" (phía trên đường chéo) và 0 ở các ô còn lại. Vì softmax(−∞) = 0, trọng số chú ý vào tương lai bị ép về 0%.

Ví dụ trên slide: với [Tôi] [yêu] [AI], sau mask thì [Tôi] chỉ nhìn [Tôi] (trọng số 1); [yêu] nhìn [Tôi] 0.27 và [yêu] 0.73; [AI] nhìn cả ba (0.09, 0.24, 0.67). Ma trận attention thành dạng **tam giác dưới**.

**Điểm dễ nhầm:**
- Giá trị mask là **−∞**, không phải 0. Đặt 0 thì softmax vẫn cho trọng số dương.
- Mask cộng vào **trước** softmax, không phải sau.
- Token **được** nhìn chính nó (đường chéo không bị che).
- Mask thuộc về **decoder**. Encoder (như BERT) đọc hai chiều, không dùng causal mask.

### Multi-Head Attention (trang 36)

**Ý chính:** Thay vì chỉ một kiểu quan hệ, chia attention thành **nhiều head chạy song song**, mỗi head học một góc nhìn. Sau đó **nối (concat)** kết quả lại và đưa qua một lớp linear (W^O) để ra biểu diễn cuối.

**Ví dụ trên slide** với câu "Con mèo ngồi trên bàn. Nó...":
- Head 1, "chuyên gia đại từ": nối "Nó" với "mèo" (đồng tham chiếu).
- Head 2, "chuyên gia không gian": liên kết vị trí và hành động (ngồi, trên bàn).
- Head 3, "chuyên gia cú pháp": chú ý khoảng cách, dấu câu.

**Giải thích đời thường:** Một hội đồng giám khảo nhiều người, mỗi người chấm một tiêu chí. Điểm cuối là tổng hợp ý kiến cả hội đồng.

**Điểm dễ nhầm:**
- Các head chạy **song song**, không nối tiếp nhau.
- Kết quả các head được **concat** rồi qua linear projection. Không phải lấy trung bình hay chỉ chọn head tốt nhất.
- Tên "chuyên gia đại từ"... là cách minh họa. Thực tế không ai gán vai trò cho từng head; mỗi head tự học ra.

---

## 16. Token: đơn vị cơ bản của LLM (trang 37, nhắc lại ở 42–43)

**Ý chính:** LLM không đọc "từ" mà đọc **token**: các mảnh nhỏ (subword). Token là đơn vị để tính tiền, giới hạn ngữ cảnh và đo tốc độ.

**Giải thích đời thường:** Giống lego. Từ thông dụng là một khối nguyên ("Hello"), từ lạ bị ghép từ nhiều khối nhỏ ("anthropic" thành 3 khối).

**Số liệu trên slide:**
- 1 token ≈ 0.75 từ tiếng Anh, ≈ 0.5 từ tiếng Việt.
- "Hello world" → 2 token; "Xin chào" → 3–4 token; "I love Vietnam" → 3 token; "Tôi yêu Việt Nam" → 4+ token; "def func():" → 4 token.
- Có thể thử ở platform.openai.com/tokenizer.

**Thứ tốn nhiều token (trang 43):** tiếng Việt (dấu, Unicode), code (ký tự đặc biệt, khoảng trắng), dữ liệu có cấu trúc (JSON, URL, ID, số dài như user_id: 98347298347). Quy tắc chung: Unicode + ký tự đặc biệt + cấu trúc phức tạp thì tốn token hơn.

**Token được dùng để (trang 42):** tính chi phí API, giới hạn context window, đo độ dài prompt, quyết định độ trễ.

**Điểm dễ nhầm:**
- "1 token ≈ 0.75 từ" nghĩa là **một token ngắn hơn một từ**; 100 từ tiếng Anh ≈ 133 token. Đừng đảo thành 1 từ = 0.75 token.
- Cùng nội dung, **tiếng Việt tốn token hơn tiếng Anh**, nên gọi API bằng tiếng Việt đắt hơn.
- Số token phụ thuộc **tokenizer của từng model**; các con số trên chỉ là ước lượng.

---

## 17. Next-Token Prediction: LLM "suy nghĩ" thế nào (trang 38)

**Ý chính:** LLM không "hiểu" theo kiểu con người; nó chọn token có xác suất cao, rồi lấy chính token đó làm đầu vào cho bước kế tiếp.

**Ví dụ trên slide:** "Hà Nội là thủ đô của" → "Việt Nam" với xác suất p = 0.94.

**Thuật ngữ cần nhớ:**
- **Autoregressive (tự hồi quy):** đầu ra của bước này thành đầu vào của bước sau. Giống chơi nối chữ: nói một từ, rồi dựa vào cả câu đã có để nói từ tiếp.
- **Temperature:** chỉnh độ "sáng tạo". 0 = luôn chọn token xác suất cao nhất (cố định); cao hơn = ngẫu nhiên hơn.
- **Hallucination (ảo giác):** model nói sai một cách rất tự tin, vì nó tối ưu **xác suất**, không phải **sự thật**.

**Điểm dễ nhầm:** Hallucination không phải "lỗi phần mềm" ngẫu nhiên. Nó là hệ quả tự nhiên của cách LLM hoạt động (đoán chữ có khả năng cao, không kiểm chứng đúng sai).

---

## 18. LLM được tạo ra thế nào và giới hạn bẩm sinh (trang 39–40)

### Ba giai đoạn huấn luyện (trang 39)

| Giai đoạn | Làm gì | Cách nhớ trên slide |
|---|---|---|
| 1. Pre-training | Đọc lượng lớn văn bản internet, học ngôn ngữ và kiến thức | "đọc rất nhiều" |
| 2. SFT (Supervised Fine-Tuning) | Học theo ví dụ hỏi–đáp mẫu để trả lời "đúng kiểu" | "được chỉ cách trả lời" |
| 3. RLHF / DPO | Căn chỉnh theo sở thích con người, an toàn hơn | "được uốn nắn để cư xử đúng hơn" |

*Diễn giải thêm:* Giống đào tạo một nhân viên: đọc hết tài liệu công ty (pre-training), xem mẫu email trả lời khách (SFT), rồi được quản lý nhận xét bài nào tốt hơn (RLHF/DPO).

**Điểm dễ nhầm:**
- Thứ tự đúng là **Pre-training → SFT → RLHF/DPO**. Đề hay đảo SFT và RLHF.
- Kiến thức chủ yếu đến từ **pre-training**. SFT và RLHF dạy *cách cư xử*, không nạp thêm nhiều kiến thức.
- **DPO** là một cách khác để làm bước căn chỉnh (thay cho RLHF), không phải giai đoạn thứ tư.
- Lưu ý mục 7 (trang 15) chỉ nhắc "pre-training + RLHF"; trang 39 đầy đủ hơn vì có thêm SFT ở giữa.

### Ba giới hạn bẩm sinh (trang 40)

- **Knowledge cutoff:** không biết chuyện xảy ra sau thời điểm huấn luyện, trừ khi được cấp thêm dữ liệu hoặc công cụ.
- **Hallucination:** trả lời tự tin nhưng sai.
- **Context window:** mỗi lần gọi chỉ "nhìn" được số token có hạn. Quá dài thì tốn tiền và thông tin ở giữa dễ bị quên.

**Hình ảnh trên slide:** LLM giống một "học giả đọc rất nhiều" nhưng sống trong bong bóng thời gian và chỉ nhìn được vài trang trước mặt.

**Vì sao quan trọng:** Chính các giới hạn này là lý do các bài sau cần prompt tốt, quản lý context, **RAG** (cấp tài liệu từ ngoài vào) và **tools**.

---

## 19. Cách tính tiền API (trang 44)

**Ý chính:** Tiền = token đầu vào + token đầu ra, tính theo giá trên **1 triệu token**.

`Input tokens (prompt) + Output tokens (response) = Total Cost ($/call)`

- Giá niêm yết theo 1M token.
- **Output đắt hơn input 3–5 lần.**
- Giá giảm khoảng 10 lần mỗi năm (mức GPT-4: từ $20/M xuống $2/M trong 2 năm).

**Giải thích đời thường:** Như taxi tính cả cước "đón" (input, đọc đề) và cước "chạy" (output, viết câu trả lời), và cước chạy đắt hơn hẳn.

---

## 20. Prompt dài thì tiền cao, và đánh đổi tốc độ–chi phí (trang 45–46)

**Nguồn làm tăng chi phí (trang 45):** system prompt bị gửi lại **mỗi lần gọi**; context RAG dài; lịch sử chat dài dần theo thời gian.

**Ví dụ trên slide:** câu hỏi 50 + system prompt 300 + RAG context 800 + output 200 = **1350 token mỗi lần gọi**. Câu hỏi thật của người dùng chỉ chiếm phần nhỏ.

**Kết luận:** tối ưu chi phí = tối ưu prompt + context.

**Đánh đổi (trang 46):** context dài, output dài, model lớn đều làm **chậm** hơn; nhiều token và model đắt đều làm **tốn** hơn. Ý chính: **nhiều token hơn thì vừa chậm vừa đắt**.

**Điểm dễ nhầm:** Trang 44 nói output đắt hơn *trên mỗi token*, còn trang 45 nói input chiếm phần lớn chi phí. Hai ý không mâu thuẫn: input rẻ hơn mỗi token nhưng **số lượng** nhiều hơn rất nhiều (system prompt, RAG, lịch sử).

---

## 21. Chọn model nào (trang 47–49)

**Bảng giá tham khảo trên slide (tháng 3/2026, USD / 1M token):**

| Model | Input | Output | Context | Loại | Hợp với |
|---|---|---|---|---|---|
| Claude Opus 4.6 | 5.0 | 25 | 1M | Closed | Suy luận, code khó |
| Claude Sonnet 4 | 3.0 | 15 | 1M | Closed | Lựa chọn cân bằng |
| Claude Haiku 4.5 | 0.8 | 4 | 200K | Closed | Nhanh, rẻ, định tuyến |
| GPT-4o | 5.0 | 20 | 128K | Closed | Đa phương thức, hệ sinh thái |
| Gemini 2.5 Pro | 1.25 | 10 | 1M | Closed | Ngữ cảnh dài |
| Llama 4 Scout | Free | Free | 1M | Open | Tự host, dữ liệu riêng tư |

- **Closed:** gọi qua API của nhà cung cấp. **Open:** tải về tự host, kiểm soát nhiều hơn.
- Model "Free" vẫn tốn tiền **máy chủ/GPU** để chạy; chỉ là không trả tiền theo token. *(bổ sung của người ghi chú)*

**Framework chọn nhanh (trang 48):**
- Ưu tiên **chi phí/tốc độ** (FAQ, phân loại, trích xuất đơn giản, batch lớn, trả lời ngắn): Haiku, Gemini Flash, model nhỏ hoặc open-source.
- Ưu tiên **chất lượng/suy luận** (phân tích nhiều bước, code, lập kế hoạch, tài liệu dài, cần độ tin cậy cao): Sonnet, Opus, GPT-4o, Gemini Pro.
- **Quy tắc:** bắt đầu với model đủ tốt và đủ rẻ; chỉ nâng cấp khi chất lượng thật sự chặn use case.

**Phong cách (trang 49):** cùng một prompt, Claude thiên về cấu trúc, cẩn thận; GPT-4o ngắn gọn, linh hoạt; Gemini mạnh khi nhiều tài liệu, ngữ cảnh dài. Chọn model không chỉ vì giá mà còn vì độ hợp với việc.

**Điểm dễ nhầm:** Không phải lúc nào cũng chọn model mạnh nhất. Đáp án "đúng" thường là model **rẻ nhất mà vẫn đạt yêu cầu**.

---

## 22. Context Window: bộ nhớ làm việc (trang 50)

**Ý chính:** Số token tối đa model xử lý trong **một lần gọi**, tính **cả input lẫn output**.

- 128K token ≈ một cuốn sách 300 trang; 1M token ≈ 4–5 cuốn.
- Context càng dài thì càng tốn tiền.
- **Lost in the Middle:** thông tin nằm ở **giữa** context dài dễ bị "quên"; đầu và cuối được nhớ tốt hơn.

**Giải thích đời thường:** Giống mặt bàn làm việc. Bàn càng to thì bày được càng nhiều giấy, nhưng tờ nằm giữa đống thường bị bỏ sót.

**Điểm dễ nhầm:**
- Context window gồm **cả output**. Prompt chiếm gần hết thì chỗ cho câu trả lời còn ít.
- Context window **khác** bộ nhớ dài hạn. Hết lần gọi là model quên; muốn "nhớ" phải gửi lại lịch sử.
- Thông tin quan trọng nên đặt ở **đầu hoặc cuối** prompt, không phải giữa.

---

## 23. Ví dụ tính chi phí thực tế (trang 51)

**Tình huống:** chatbot CSKH, 1000 lượt/ngày, mỗi lượt input 500 token, output 200 token. Một ngày: 500K token input, 200K token output.

| | Claude Sonnet 4 | Claude Haiku 4.5 |
|---|---|---|
| Input | 500K × $3/1M = $1.50 | 500K × $0.80/1M = $0.40 |
| Output | 200K × $15/1M = $3.00 | 200K × $4/1M = $0.80 |
| Mỗi ngày | $4.50 | $1.20 |
| Mỗi tháng (×30) | ≈ $135 | ≈ $36 |

**Cách tính (diễn giải thêm):** (số token ÷ 1.000.000) × giá. Tính riêng input và output **với giá riêng**, rồi cộng lại.

**Điểm dễ nhầm:**
- Phải nhân **số lượt** trước: 500 token × 1000 lượt = 500K token, không phải 500.
- Đừng dùng một giá chung cho cả input và output.
- Ở ví dụ này output chỉ bằng 40% số token nhưng chiếm **2/3 chi phí** (vì đắt gấp 5).

---

## 24. Luồng một lần gọi API (trang 53–54)

**Luồng trên slide:** Prompt → API Call → Token Stream → Response.
- **Prompt:** system + câu của người dùng + context.
- **API Call:** gửi yêu cầu tới nhà cung cấp model.
- **Token Stream:** model sinh câu trả lời từng mảnh.
- **Response:** văn bản hoàn chỉnh + số token đã dùng (usage) + lý do dừng (stop reason).

**Tư duy đúng (trang 53):** mỗi lần gọi luôn phải kiểm soát cùng lúc ba thứ: **chất lượng, độ trễ, chi phí**.

**Chuẩn bị (trang 54):** Python 3.10+, VS Code hoặc Cursor, tài khoản OpenAI có credit, biến môi trường `OPENAI_API_KEY`, tài khoản Google Colab.

---

## 25. Code "Hello World" và giải phẫu một lần gọi (trang 55–56)

**Ý chính đoạn code (trang 55):** đọc API key từ file `.env` (dùng `load_dotenv`) thay vì viết thẳng vào code, tạo `client`, gọi `client.chat.completions.create(model=..., messages=[...])`, rồi in `response.choices[0].message.content`.

**Gửi đi (request):**
- `model`: tên model (vd `gpt-4o`).
- `messages`: danh sách hội thoại, mỗi tin có `role` là `system`, `user` hoặc `assistant`.
- `max_tokens`: giới hạn độ dài **output**.
- `temperature`: độ sáng tạo (tùy chọn).

**Nhận về (response):**
- `choices[0].message.content`: nội dung trả lời.
- `model`: model thực tế đã chạy.
- `usage.prompt_tokens` (input), `usage.completion_tokens` (output), `usage.total_tokens` (tổng).
- `finish_reason`: `stop` (dừng tự nhiên), `length` (bị cắt vì chạm max_tokens), `tool_calls` (model muốn gọi công cụ).

**Ba role (diễn giải thêm):** `system` = luật chơi/vai trò cho model ("Bạn là trợ lý CSKH..."); `user` = câu người dùng; `assistant` = câu trả lời trước đó của model (dùng khi gửi lại lịch sử).

**Điểm dễ nhầm:**
- `finish_reason = "length"` nghĩa là câu trả lời **bị cắt dở**, không phải hoàn thành. Cần tăng `max_tokens` hoặc rút ngắn yêu cầu.
- `max_tokens` giới hạn **output**, không giới hạn input.
- `prompt_tokens` = input, `completion_tokens` = output. Dễ đảo tên.
- Không viết API key trực tiếp trong code; dùng biến môi trường.

---

## 26. Tham số điều khiển output: temperature, top_p, stop (trang 57–58)

**Ý chính:** Đây là các "núm vặn" quyết định model chọn token tiếp theo ổn định hay đa dạng.

- **temperature:** độ sáng tạo. Thấp = ổn định, cao = đa dạng. Dùng thấp cho code và phân tích, cao hơn cho viết sáng tạo.
- **top_p (nucleus sampling):** chỉ chọn trong nhóm token đứng đầu mà tổng xác suất đạt p%. Thường dùng 0.9–0.95.
- **stop_sequences:** gặp chuỗi chỉ định thì dừng. Hữu ích khi cần đầu ra có cấu trúc cố định.

**Hình trang 58:**
- **Temperature:** với câu "A cup of ___", T = 0 luôn chọn "coffee" (xác suất cao nhất); T ≈ 1 bắt đầu cho các lựa chọn khác như "courage"; T = 2 làm phân phối gần như phẳng, ra cả lựa chọn lạ như "stars".
- **Top-p:** phân phối gốc coffee 0.6, courage 0.2, dreams 0.13, stars 0.07. Với p khoảng 0.8, chỉ giữ coffee + courage, rồi chia lại tỷ lệ thành 0.75 và 0.25.

**Lời khuyên trên slide:** bắt đầu với `temperature = 0` cho tác vụ cần ổn định; chỉ tăng khi thật sự cần đa dạng.

**Giải thích đời thường:** temperature giống độ "liều" khi gọi món. T = 0 là lúc nào cũng gọi món quen; T cao là sẵn sàng thử món lạ. Top-p là chỉ xem phần thực đơn được nhiều người gọi nhất rồi chọn trong đó.

**Điểm dễ nhầm:**
- Trang 57 ghi temperature 0–1, nhưng hình trang 58 (và OpenAI API thực tế) cho phép tới **2**. Nếu đề hỏi phạm vi của OpenAI, đáp án là **0–2**. *(bổ sung của người ghi chú)*
- Temperature = 0 **không** làm model hết hallucination; nó chỉ làm câu trả lời **ổn định** hơn.
- top_p **cắt bớt** lựa chọn ít khả năng; temperature **làm phẳng hoặc nhọn** phân phối. Thường chỉ chỉnh một trong hai.

---

## 27. Anthropic và OpenAI khác cú pháp thế nào (trang 59)

| | OpenAI | Anthropic (Claude) |
|---|---|---|
| Thư viện | `from openai import OpenAI` | `import anthropic` |
| Hàm gọi | `client.chat.completions.create(...)` | `client.messages.create(...)` |
| `max_tokens` | Tùy chọn | **Bắt buộc** (slide đặt 1024) |
| Lấy nội dung | `resp.choices[0].message.content` | `resp.content[0].text` |

**Điểm dễ nhầm:** Đề code hay hỏi cách lấy văn bản trả lời. OpenAI: `.choices[0].message.content`; Anthropic: `.content[0].text`. Quên `max_tokens` với Anthropic sẽ báo lỗi.

---

## 28. Các mẫu code thực hành (trang 60–63)

- **Hàm wrapper (trang 60):** gói lời gọi vào hàm `call_llm(prompt)` để tái sử dụng. Có tham số `base_url` để trỏ tới endpoint khác (ví dụ một máy chủ tương thích chuẩn OpenAI).
- **Đọc token usage (trang 61):** in `prompt_tokens`, `completion_tokens`, `total_tokens`, `finish_reason`, nền tảng để theo dõi chi phí.
- **Chatbot loop (trang 62):** vòng `while True` nhận input, gõ `exit`/`quit` để thoát, mỗi vòng gọi API và in câu trả lời.
- **Tự host (trang 63):** dùng thư viện `transformers` tải model mở nhỏ `Qwen/Qwen3-0.6B-Base`, gồm tokenizer (chữ thành token) và model, rồi `model.generate(..., max_new_tokens=100)` và `decode` ngược lại thành chữ. Không cần API key, chạy trên máy mình.

**Điểm dễ nhầm (quan trọng):** Chatbot loop ở trang 62 **không có trí nhớ**. Mỗi vòng chỉ gửi đúng câu hiện tại trong `messages`, nên bot không nhớ câu trước. Muốn bot nhớ phải **giữ một danh sách messages và nối thêm** cả câu user lẫn câu trả lời (role `assistant`) sau mỗi lượt, đúng như yêu cầu "conversation memory" trong prompt tốt ở trang 71. Đổi lại, lịch sử dài thì mỗi lần gọi càng tốn token (mục 20).

---

## 29. Streaming: trả lời theo từng mảnh (trang 64)

**Ý chính:** Thêm `stream=True` để nhận câu trả lời **từng mảnh (chunk)** ngay khi model sinh ra, thay vì chờ xong cả câu.

**Giải thích đời thường:** Như xem video trực tuyến: phát ngay khi tải được một đoạn, không đợi tải xong cả file. ChatGPT hiện chữ dần dần chính là streaming.

**Code chính:** lặp `for chunk in stream:`, lấy `chunk.choices[0].delta.content`, kiểm tra khác `None` rồi in với `end=""` và `flush=True` để chữ hiện liền mạch.

**Điểm dễ nhầm:**
- Khi stream, nội dung nằm ở **`delta.content`**, không phải `message.content`.
- Streaming **không làm tổng thời gian ngắn đi** hay rẻ hơn. Nó làm người dùng **thấy chữ sớm hơn** (cảm giác nhanh hơn).
- Một số chunk có `delta.content` là `None` (ví dụ chunk cuối), nên phải kiểm tra trước khi in.

---

## 30. Vibe Coding là gì và vì sao cần (trang 66–67)

**Ý chính:** Viết phần mềm bằng cách **mô tả ý tưởng bằng ngôn ngữ tự nhiên**, để AI sinh code, còn lập trình viên review và chỉnh sửa.

**Vì sao cần (trang 67):** viết tay chậm, code khuôn mẫu (boilerplate) lặp lại nhiều, AI viết nhanh hơn, giúp tập trung vào logic thay vì cú pháp. Thông điệp: viết phần mềm nhanh hơn chứ không phải viết nhiều code hơn.

**Giải thích đời thường:** Giống kiến trúc sư làm việc với đội thợ. Kiến trúc sư không tự xây từng viên gạch, nhưng phải mô tả rõ bản vẽ và đi kiểm tra công trình.

---

## 31. Quy trình và thay đổi tư duy (trang 68–69)

**Quy trình (trang 68):** Idea → Prompt → Code → Test → Refine, lặp lại nhiều vòng đến khi chốt. Cụ thể: mô tả bài toán, để AI sinh code, chạy thử nhanh, chỉnh lại prompt, lặp lại, chốt kết quả.

**Thay đổi tư duy (trang 69):**

| Lập trình truyền thống | Tư duy Vibe Coding |
|---|---|
| Nghĩ thuật toán trước | Mô tả mục tiêu rõ ràng |
| Viết code từng bước | AI sinh code |
| Debug thủ công | Chỉnh sửa bằng prompt |
| Tự tối ưu hiệu năng | Review phần logic quan trọng |
| Nhiều boilerplate | Lặp nhanh nhiều vòng |

**Ý chính:** lập trình viên chuyển từ **người viết code** sang **người thiết kế, review và điều phối AI**.

---

## 32. Ba nguyên tắc và prompt tốt/kém (trang 70–71)

**Ba nguyên tắc (trang 70):**
1. **Intent-driven:** nói rõ mục tiêu và đầu ra mong muốn.
2. **Context-first:** cung cấp bối cảnh: file, ví dụ, ràng buộc.
3. **Human review:** AI viết nhanh, con người kiểm tra và chốt.

**Prompt kém vs tốt (trang 71):**
- Kém: "Write a chatbot using OpenAI". Mục tiêu mơ hồ, thiếu yêu cầu cụ thể, không có tiêu chí đầu ra, nên AI dễ trả code chung chung.
- Tốt: "Build a CLI chatbot using OpenAI" kèm yêu cầu: có trí nhớ hội thoại, streaming, gõ "quit" để thoát, hiển thị token usage. Kết quả rõ hơn, dễ dùng hơn, ít phải sửa hơn.

**Điểm dễ nhầm:**
- Vibe Coding **không** có nghĩa là bỏ qua review. Mục tiêu bài học ghi rõ "dùng AI đúng cách, **không lệ thuộc**"; human review là nguyên tắc bắt buộc.
- Prompt tốt **không** phải prompt dài, mà là prompt có **mục tiêu, bối cảnh và tiêu chí đầu ra** cụ thể.

---

## 33. Thực hành, tổng kết và bài tập (trang 72–78)

**Lab #1 (trang 73, 90 phút):** gọi API thật, so sánh **GPT-4o** và **GPT-4o-mini** về độ trễ, chi phí và chất lượng. Nộp: script Python gọi cả hai model, một chatbot có streaming, và bảng so sánh kết quả.

**5 ý chính cần nhớ (trang 74):**
1. LLM = Transformer đoán token tiếp theo dựa trên context.
2. Để dùng được, LLM đi qua Pre-training → SFT → căn chỉnh (alignment).
3. Chọn model theo đánh đổi chất lượng, độ trễ, chi phí.
4. Một lần gọi API luôn có prompt, response, usage và stop reason.
5. Vibe Coding tốt = ý định rõ + context đủ + review kỹ.

**Bài tập trước Ngày 2 (trang 75, 78):** đọc bài báo "Attention Is All You Need" (2017); thử gọi API với 3 prompt khác nhau. Ngày 2 học **Prompt Engineering**.

**Tài liệu tham khảo (trang 76):** Vaswani 2017 (Transformer), Ouyang 2022 (InstructGPT/RLHF), Rafailov 2023 (DPO), Karpathy 2023 ("State of GPT"), quickstart của Anthropic/OpenAI/Google.

---

## Tóm tắt nhanh để ôn

- AI ⊃ ML ⊃ DL ⊃ GenAI ⊃ LLM.
- Discriminative (gắn nhãn), Generative (tạo nội dung), Agentic (Goal → Plan → Action).
- Agent = Goal + Reasoning + Tools + Memory + Action. Có 4 level (0–3), ranh giới là có dùng công cụ không, nhiều bước hay không, một hay nhiều agent.
- LLM = Decoder-only Transformer, đoán token tiếp theo theo kiểu autoregressive. Huấn luyện: Pre-training → SFT → RLHF/DPO.
- Transformer xử lý song song nên embedding thôi là chưa đủ, phải cộng thêm Positional Encoding: X = E + P.
- Attention = softmax(QKᵀ/√d_k)·V: chấm điểm, chia √d_k để ổn định gradient, softmax theo hàng, trộn V.
- Masked attention: cộng −∞ vào ô tương lai trước softmax. Multi-Head: nhiều head song song, concat rồi qua linear.
- Giới hạn của LLM: knowledge cutoff, hallucination, context window (Lost in the Middle).
- Chi phí = input + output, theo giá mỗi 1M token; output đắt hơn 3–5 lần. Tiếng Việt, code, JSON tốn token hơn.
- Chọn model đủ tốt và đủ rẻ trước, chỉ nâng cấp khi chất lượng chặn use case.
- OpenAI: `.choices[0].message.content`; Anthropic: `.content[0].text`, bắt buộc `max_tokens`. Streaming: `stream=True`, đọc `delta.content`.
- `finish_reason = length` là bị cắt dở. Chatbot muốn nhớ phải tự gửi lại lịch sử messages.
- Vibe Coding: Intent-driven, Context-first, Human review.
