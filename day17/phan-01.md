# Day 17 – GraphRAG & Knowledge Graphs · Phần 1

> Nguồn: `K5-day17.pdf`, **trang PDF 1–10** (tổng 53 trang).
> Phạm vi: trọn **Mục 01 "Flat RAG có thể thất bại"** (điểm yếu của Flat RAG, hai hướng cải thiện, GraphRAG làm được gì).
> Phần sau bắt đầu từ **trang 11**: Mục 02 "Enrichment Pipeline".

**Cả phần này trả lời một câu hỏi:** Tài liệu cần thiết **đã có sẵn** trong kho, vậy sao AI vẫn trả lời "không có thông tin"?

---

## 1. Nhắc lại: Flat RAG chạy thế nào? (trang 1–3)

**Ý chính:** **RAG** là cách cho AI **tra tài liệu trước khi trả lời**. **Flat RAG** ("flat" là phẳng) là kiểu cơ bản nhất: cắt tài liệu thành các đoạn rời, rồi tìm những đoạn gần nghĩa với câu hỏi.

**Giải thích đời thường:** Giống thi được mở sách. Trước hôm thi, bạn đọc sách và dán giấy nhớ từng đoạn (chuẩn bị). Vào phòng thi, bạn đọc câu hỏi, lật đến đoạn có vẻ liên quan, rồi viết câu trả lời (sử dụng). "Phẳng" nghĩa là các tờ giấy nhớ nằm rời rạc, **không có sợi dây nào nối tờ này với tờ kia**.

**Luồng đi chính, hai giai đoạn:**

| Giai đoạn | Khi nào | Các bước |
|---|---|---|
| **Offline** (chuẩn bị) | Trước khi có ai hỏi | Dữ liệu → Parse (đọc, tách nội dung) → Indexing (lập chỉ mục) → lưu vào VectorDB |
| **Online** (phục vụ) | Khi người dùng hỏi | Câu hỏi → Retrieval (tìm đoạn liên quan) → Augmentation (ghép đoạn đó vào lời nhắc) → Generation (AI viết câu trả lời) |

**Ví dụ minh họa:** *(diễn giải thêm)* Đầu vào: "Công ty cho nghỉ phép mấy ngày?" → tìm được đoạn "Nhân viên có 12 ngày phép một năm" → đầu ra: "12 ngày một năm". Câu trả lời nằm gọn trong **một đoạn**, nên Flat RAG làm rất tốt.

**Thuật ngữ cần nhớ:**
- *RAG (Retrieval-Augmented Generation):* Tìm tài liệu liên quan rồi mới cho AI viết câu trả lời.
- *Vector:* Dãy số đại diện cho ý nghĩa của một đoạn chữ. Nghĩa gần nhau thì dãy số gần nhau.
- *VectorDB (kho vector):* Nơi lưu các vector để tìm nhanh.
- *Context (ngữ cảnh):* Phần tài liệu đưa kèm cho AI đọc khi trả lời.

**Điểm dễ nhầm:** Nghĩ "tài liệu có trong kho thì AI chắc chắn trả lời được". AI chỉ thấy những đoạn **được tìm ra**, không thấy cả kho.

**Chốt ngắn để chép vở:**
- **Offline:** Data → Parse → Index → VectorDB.
- **Online:** Retrieval → Augmentation → Generation.
- Flat = các đoạn **rời rạc, không nối với nhau**.

---

## 2. Điểm yếu 1: một câu hai ý bị "pha loãng" (trang 4)

**Ý chính:** Một đoạn văn chứa hai ý trái ngược nhau, khi đổi thành **một** vector, dễ rơi vào khoảng giữa. Kết quả là nó không thật gần câu hỏi nào.

**Giải thích đời thường:** Pha nước nóng với nước lạnh thì được nước ấm. Người tìm nước nóng không chọn, người tìm nước lạnh cũng không chọn, dù cả hai đều có trong đó.

**Ví dụ minh họa (trên slide):**
- Đoạn văn: "iPhone 18 **dùng tốt** nhưng **đắt quá**" → vector rơi vào khoảng **trung lập**.
- Câu hỏi "iPhone dùng có tốt không?" → nằm về phía **tốt**.
- Câu hỏi "iPhone có đắt không?" → nằm về phía **xấu**.
- Đoạn văn trả lời được **cả hai** câu, nhưng lại cách xa cả hai, nên có thể không được tìm ra.

*(Diễn giải thêm: slide vẽ trên một trục cho dễ hiểu. Vector thật có hàng trăm, hàng nghìn chiều, nên không phải lúc nào cũng hỏng như vậy.)*

**Thuật ngữ cần nhớ:**
- *Embedding / Embedded (nhúng):* Việc đổi chữ thành vector.
- *Không gian vector:* "Tấm bản đồ" ý nghĩa, nơi mỗi đoạn văn là một điểm.

**Điểm dễ nhầm:** Nghĩ tìm không ra là do kho thiếu tài liệu. Ở đây tài liệu **có đủ**, chỉ là vector của nó nằm ở chỗ khó tìm.

**Chốt ngắn để chép vở:**
- Nhiều ý trong một đoạn → **một vector "trung bình"** → khó tìm.

---

## 3. Điểm yếu 2: thông tin nằm rải rác, không ai nối lại (trang 5)

**Ý chính:** Khi đáp án cần **ghép nhiều tài liệu**, Flat RAG thường bó tay, vì nó tìm từng đoạn rời chứ không biết các đoạn liên quan với nhau ra sao.

**Giải thích đời thường:** Thám tử có ba mẩu giấy trong ba ngăn kéo khác nhau. Đọc từng mẩu thì chẳng hiểu gì. Phải có **sợi chỉ đỏ** nối chúng trên bảng thì mới ra vụ án. Flat RAG có các mẩu giấy, nhưng không có sợi chỉ.

**Ví dụ minh họa (ba ví dụ trên slide, nhân vật là giả định):**

| Câu hỏi | Tài liệu đã có | Flat RAG trả lời | Thiếu mối nối nào *(diễn giải thêm)* |
|---|---|---|---|
| Ca sĩ Mê Liu dùng Methamphetamine bị phạt tù bao lâu? | Tin tức: Mê Liu bị bắt vì dùng ma túy. Luật: Điều 256a về sử dụng trái phép chất ma túy | Không có thông tin | Methamphetamine **là một loại** ma túy → thuộc Điều 256a |
| Vì sao linh kiện điện tử, hàng thâm dụng lao động, nông lâm thủy sản là hàng xuất khẩu chủ lực của VN? | Các văn bản lý thuyết thương mại, báo cáo xuất khẩu | Chỉ nêu lý thuyết, chưa giải thích được | Mặt hàng nào **được giải thích bởi** lý thuyết nào |
| Uống kháng sinh cùng rượu ảnh hưởng gan thế nào? | "Rượu hại gan", "Kháng sinh có thể hại gan" | Gây hại cho gan | Hai thứ **cùng lúc** thì tác động cộng dồn ra sao |

**Điều đáng sợ:** ví dụ thứ ba **không sai**, nhưng quá hời hợt. Người hỏi cần biết uống chung có nguy hiểm hơn không, mà câu trả lời không nói.

**Thuật ngữ cần nhớ:**
- *Related document (tài liệu liên quan):* Các đoạn cần dùng để trả lời câu hỏi.

**Điểm dễ nhầm:** Nghĩ Flat RAG hỏng thì lúc nào cũng nói "không biết". Slide cho thấy ba mức: **không trả lời được**, **trả lời nửa vời**, và **trả lời đúng nhưng nông**.

**Chốt ngắn để chép vở:**
- Đáp án nằm rải nhiều tài liệu → Flat RAG thiếu **mối nối**.
- 3 biểu hiện: **không có thông tin · chỉ có lý thuyết · quá chung chung**.

---

## 4. Hai hướng cải thiện: Agent hay GraphRAG? (trang 6–7)

**Ý chính:** Có hai cách chữa. **Agent** tìm đi tìm lại nhiều lần lúc có câu hỏi. **GraphRAG** nối sẵn các mối quan hệ từ trước, lúc hỏi chỉ việc lần theo.

**Giải thích đời thường:** Hai cách đi trong thành phố lạ:
- **Agent** = vừa đi vừa hỏi đường. Đi được ngay, nhưng lần nào cũng phải hỏi lại, mất thời gian.
- **GraphRAG** = bỏ công **vẽ bản đồ** trước. Vẽ rất mệt, nhưng sau đó ai đi cũng nhanh. Nếu vẽ sai thì mọi người cùng lạc.

| | **Dùng Agent** | **GraphRAG** |
|---|---|---|
| Ưu điểm | Dùng ngay dữ liệu có sẵn trong Flat RAG | Giảm số token khi trả lời |
| | Tận dụng model biết suy luận | Chuẩn bị ở Offline, **dùng lại** ở Online |
| Nhược điểm | Tốn token, chậm, độ phức tạp cao | Xử lý dữ liệu phức tạp |
| | Chất lượng phụ thuộc vào model | Cần thiết kế và quản trị tốt |
| | Lặp lại cùng một việc với chủ đề hay được hỏi | **Rất nhạy** với chất lượng dữ liệu |

**Hệ thống sau khi cải thiện (trang 7), khác gì bản Flat?**
- **Online** thêm bước trước và sau khi tìm (pre-Retrieval, post-Retrieval), và bước kiểm tra sau khi viết (post-Generation).
- **Offline** thêm **GraphDB** để lưu các mối quan hệ, cùng hai quy trình *Enrichment* (làm giàu dữ liệu) và *Compilation* (tổng hợp, biên soạn lại). Hai quy trình này học ở Mục 02 và 03.
- Khi tìm, hệ thống lấy từ **cả VectorDB lẫn GraphDB**.

**Ví dụ minh họa:** *(diễn giải thêm)* 1.000 người cùng hỏi về tác dụng phụ của một loại thuốc:
- Agent: suy luận lại 1.000 lần, trả tiền 1.000 lần.
- GraphRAG: nối quan hệ một lần, 1.000 lần sau chỉ tra.

**Thuật ngữ cần nhớ:**
- *Token:* Mẩu chữ nhỏ mà AI đọc và viết. Càng nhiều token càng tốn tiền.
- *Corpus (kho văn bản):* Toàn bộ tài liệu đang có.
- *GraphDB (kho đồ thị):* Nơi lưu các đối tượng và mối quan hệ giữa chúng.

**Điểm dễ nhầm:** "GraphRAG tiết kiệm token nên lúc nào cũng rẻ hơn." Nó rẻ lúc **trả lời**, nhưng tốn công lúc **chuẩn bị**. Kho nhỏ, ít người hỏi thì chưa chắc đáng làm.

**Chốt ngắn để chép vở:**
- **Agent:** dùng ngay được, nhưng chậm và tốn token **mỗi lần hỏi**.
- **GraphRAG:** tốn công **một lần lúc đầu**, trả lời gọn, nhưng dữ liệu bẩn là hỏng.
- Hệ thống mới tìm từ **VectorDB + GraphDB**.

---

## 5. Hướng Agent: Sufficient Context Agent (trang 8)

**Ý chính:** Thay vì vội trả lời, agent tự hỏi: "**Tài liệu mình tìm được đã đủ chưa?**". Chưa đủ thì ghi rõ thiếu gì rồi đi tìm tiếp.

**Giải thích đời thường:** Đi chợ nấu phở. Về nhà kiểm tra giỏ: có bánh phở, có thịt, **thiếu hoa hồi**. Người khéo quay lại mua đúng hoa hồi, không mua lại cả giỏ. Nhưng cũng có giới hạn: hết giờ hoặc hết tiền thì nấu với những gì đang có.

**Luồng đi chính:** Viết lại câu hỏi → Tìm tài liệu → Chấm xem đã đủ chưa, rồi rẽ nhánh:
- **Chưa đủ** và **còn ngân sách** → quay lại viết câu hỏi mới, kèm ghi chú "đang thiếu gì".
- **Đủ rồi** hoặc **hết ngân sách** → tổng hợp câu trả lời → Kết thúc.

**Ví dụ minh họa:** *(diễn giải thêm)* Câu hỏi về ca sĩ Mê Liu:
- Vòng 1: tìm được tin tức bị bắt → chấm: **thiếu** "Methamphetamine có phải ma túy không, theo điều luật nào?".
- Vòng 2: tìm đúng phần thiếu → có Điều 256a → chấm: **đủ** → trả lời.

**Thuật ngữ cần nhớ:**
- *Sufficient context (ngữ cảnh đủ dùng):* Tài liệu tìm được đã đủ để trả lời. Ý tưởng từ Google Research (ICLR 2025).
- *grade_sufficiency:* Bước chấm "đủ" hay "chưa đủ", là trái tim của agent này.
- *Budget (ngân sách):* Giới hạn số vòng hoặc chi phí được phép dùng.

**Điểm dễ nhầm:** Nghĩ agent lặp cho đến khi tìm đủ mới thôi. Sai: **hết ngân sách** cũng phải dừng, nếu không sẽ lặp mãi.

**Chốt ngắn để chép vở:**
- Viết lại câu hỏi → Tìm → **Chấm đủ chưa** → thiếu thì tìm tiếp, đủ thì trả lời.
- Điểm hay: nói rõ **thiếu cái gì** để tìm trúng hơn.
- Dừng khi **đủ** hoặc **hết ngân sách**.

---

## 6. Hướng GraphRAG: nối các mẩu thông tin lại (trang 9–10)

**Ý chính:** GraphRAG lưu tri thức thành **mạng lưới**: mỗi đối tượng là một nút, mỗi quan hệ là một sợi dây. Muốn trả lời thì **lần theo dây** từ nút này sang nút khác.

**Giải thích đời thường:** Hỏi "**Ai là bạn chung của An và Bình?**"
- **Vector RAG** như tìm trong sách: lật các trang có nhắc tên An hoặc Bình, có thể sót trang nói về người bạn chung.
- **Graph RAG** như đọc sơ đồ tư duy: từ An có dây "bạn" nối tới Cường, từ Bình cũng có dây "bạn" nối tới Cường → đáp án: **Cường**.

**Ba việc GraphRAG làm được (trang 10):**

| Khả năng | Nghĩa là |
|---|---|
| **Mạng lưới tri thức** | Nối đối tượng, quan hệ và văn bản nguồn thành ngữ cảnh có cấu trúc |
| **Truy xuất đa bước** | Lần theo các mắt xích, ghép bằng chứng từ nhiều tài liệu |
| **Mở rộng phạm vi trả lời** | Trả lời câu hỏi phụ thuộc nhiều bước, tổng hợp cả kho bằng tóm tắt cộng đồng |

**Ví dụ minh họa (trước và sau, trang 9):**

| Câu hỏi | Trước (Flat RAG) | Sau (GraphRAG) |
|---|---|---|
| Mê Liu bị phạt tù bao lâu? | Không có thông tin | Căn cứ Điều 256a, khoản 1: có thể từ 2 đến 3 năm |
| Vì sao các mặt hàng đó là chủ lực? | Chỉ nêu lý thuyết | Trả lời cụ thể, có trích dẫn lý thuyết |
| Kháng sinh cùng rượu? | Gây hại cho gan | Rất hại gan, có thể dẫn đến suy gan cấp |

Đường đi của câu đầu: Mê Liu → sử dụng Methamphetamine → là chất ma túy → Điều 256a → khoản 1 → mức phạt.

*(Lưu ý: trang 5 ghi "BLHS năm 2015", trang 9 ghi "BLHS 2025", slide không thống nhất. Các ví dụ luật và y tế ở đây chỉ để minh họa kỹ thuật, không dùng làm tư vấn thật.)*

**Slide cũng nói công bằng:**
- Vector RAG **vẫn có thể** trả lời được nếu lấy đủ bằng chứng hoặc tìm nhiều lượt.
- Graph RAG chỉ tốt khi quan hệ **đúng, đầy đủ** và nguồn **đáng tin**.

**Thuật ngữ cần nhớ:**
- *Knowledge graph (đồ thị tri thức):* Mạng lưới gồm các đối tượng và quan hệ giữa chúng.
- *Multi-hop (đa bước):* Phải đi qua nhiều mắt xích mới tới đáp án.
- *Top-k:* Chỉ lấy k đoạn giống câu hỏi nhất, ví dụ 5 đoạn. Đoạn thứ 6 có quan trọng cũng bị bỏ.
- *Tóm tắt cộng đồng:* Gom các nút liên quan chặt thành nhóm rồi viết tóm tắt cho từng nhóm.

**Điểm dễ nhầm:** "GraphRAG luôn thay thế được Vector RAG." Không. Hỏi một ý nằm gọn trong một đoạn thì Vector RAG đã đủ. Graph mạnh khi câu hỏi nói về **mối quan hệ**.

**Chốt ngắn để chép vở:**
- Vector RAG = tìm **đoạn gần nghĩa**. Graph RAG = lần theo **quan hệ đã lưu**.
- 3 khả năng: **mạng tri thức · truy xuất đa bước · mở rộng phạm vi**.
- Graph sai hoặc thiếu quan hệ → trả lời sai.

---

## Kiểm tra nhanh

**Câu 1.** Đoạn "iPhone 18 dùng tốt nhưng đắt quá" trả lời được cả hai câu hỏi, sao Flat RAG vẫn có thể không tìm ra?
- A. Vì đoạn văn quá ngắn để lưu vào kho.
- B. Vì vector của đoạn bị trung hòa giữa hai ý, không gần hẳn câu hỏi nào.
- C. Vì VectorDB không lưu được tiếng Việt.
- D. Vì AI không biết iPhone là gì.

**Câu 2.** Kho có cả tin tức về ca sĩ lẫn điều luật, nhưng Flat RAG trả lời "Không có thông tin". Nguyên nhân chính là gì?
- A. Kho thiếu tài liệu luật.
- B. Câu hỏi sai chính tả.
- C. Model hết token.
- D. Các tài liệu không được nối với nhau bằng quan hệ.

**Câu 3.** Điểm nào là ưu điểm của GraphRAG so với dùng Agent?
- A. Quan hệ được chuẩn bị từ trước và dùng lại, nên giảm token khi trả lời.
- B. Không cần xử lý dữ liệu gì thêm.
- C. Dữ liệu bẩn cũng không ảnh hưởng.
- D. Dùng được ngay dữ liệu của Flat RAG mà không phải chuẩn bị gì.

**Câu 4.** Sufficient Context Agent thấy tài liệu **chưa đủ** và **vẫn còn ngân sách**. Nó làm gì tiếp?
- A. Trả lời luôn bằng những gì đang có.
- B. Báo lỗi và dừng.
- C. Ghi rõ đang thiếu gì, viết lại câu hỏi rồi tìm tiếp.
- D. Xóa tài liệu cũ và huấn luyện lại model.

**Câu 5.** Câu hỏi nào hợp với Graph RAG nhất?
- A. "Công ty cho nghỉ phép mấy ngày một năm?"
- B. "Những nhân viên nào từng làm chung dự án với cả Lan và Minh?"
- C. "Số điện thoại tổng đài là gì?"
- D. "Hãy viết một bài thơ về mùa thu."
