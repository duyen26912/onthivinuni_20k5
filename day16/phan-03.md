# Day 16 – Advanced Agent Architectures · Phần 3

> Nguồn: `K5-day16.pdf`, **trang PDF 19–24** (tổng 77 trang).
> Phạm vi: trọn **Mục 03 "Bức tranh rộng hơn"** (LATS, PRM/ThinkPRM, Voyager và đường cong chi phí khi "search thêm").
> Phần sau bắt đầu từ **trang 25**: Mục 04 "Tích luỹ kỹ năng" (Voyager sống tiếp năm 2026: skill layer của harness).

**Cả phần này trả lời ba câu hỏi:** Ngoài Reflexion, còn những lớp nâng cấp nào giúp agent tìm đường thông minh hơn, chấm bài kỹ hơn và tích lũy kinh nghiệm lâu dài? Và tại sao không phải lúc nào "cho AI nghĩ kỹ hơn, thử nhiều nhánh hơn" cũng là lựa chọn tốt?

---

## 1. LATS — Khi cần tìm đường tối ưu bằng tìm kiếm dạng cây (trang 19–20)

- **Ý chính:** **LATS** (Language Agent Tree Search) kết hợp **tìm kiếm dạng cây (MCTS)** với **tự phản tỉnh (Reflexion)** để agent thử nhiều hướng đi song song và quay lui khi đi vào ngõ cụt — chính xác hơn Reflexion (**92,7% so với 91%**) nhưng tốn chi phí tính toán gấp **3–5 lần**.
- **Giải thích đời thường:** Hãy tưởng tượng bạn đang đi trong mê cung:
  - **ReAct** giống như đi thẳng một đường, rẽ nhầm là kẹt luôn.
  - **Reflexion** giống như đi tới ngõ cụt thì quay lại vạch xuất phát, ghi chú "rẽ trái bị cụt" rồi đi lại từ đầu.
  - **LATS** giống như người chơi cờ vua: từ một nước đi, bạn thử tưởng tượng ra nhiều nhánh (A1, A2, A3), đi sâu tiếp vào nhánh có vẻ sáng nhất (dùng công thức UCT để chọn nhánh tiềm năng), nhánh nào xấu thì bỏ và quay lại thử nhánh khác.
- **Ví dụ minh họa:** *(diễn giải thêm)* Nhờ agent giải một bài lập trình khó:
  - *Đầu vào:* Đề bài có nhiều thuật toán khác nhau (tham lam, quy hoạch động, đệ quy).
  - *Luồng đi của LATS:* Từ trạng thái ban đầu `S0`, agent mở ra 3 hướng `A1`, `A2`, `A3` → tự chấm điểm xem hướng nào hứa hẹn → mở tiếp nhánh `B1`, `B2`, `B3` từ hướng tốt nhất → chạy thử code, nếu sai thì rút kinh nghiệm và quay lui (rollback) sang nhánh khác cho đến khi ra lời giải đúng.
- **Thuật ngữ cần nhớ:**
  - *LATS (Language Agent Tree Search – Tìm kiếm dạng cây cho tác tử ngôn ngữ):* Kết hợp **MCTS** (tìm kiếm cây Monte Carlo) + **LLM** + **Reflexion**; mỗi nút trên cây là một trạng thái suy luận, còn LLM kiêm luôn 3 việc: đề xuất bước đi (policy), chấm điểm nhánh (value), và mô phỏng kết quả (simulation).
  - *Search layer (Lớp tìm kiếm):* Một lớp trong harness (giống Reflexion là critic layer), chuyên trị lỗi "đi sai một nhánh mà không quay lại được".
  - *UCT (Upper Confidence Bound for Trees):* Thuật toán giúp chọn xem nên đi sâu vào nhánh đang có điểm cao hay thử khám phá nhánh mới ít đi.
  - *ToT (Tree of Thoughts – Cây suy nghĩ):* Kỹ thuật chỉ mở rộng cây nhiều nhánh nhưng không tự phản tỉnh; còn Reflexion chỉ tự phản tỉnh mà không tìm kiếm cây — **LATS gộp cả hai cộng thêm MCTS**.
  - *Rollback / Undo (Hoàn tác):* Khả năng đưa môi trường về trạng thái cũ (như chơi game, chạy code trên máy ảo); những việc như "đã gửi email cho khách" thì không undo được.
- **Điểm dễ nhầm (Bẫy trắc nghiệm):** Thấy LATS đạt 92,7% (cao hơn 91% của Reflexion) nên nghĩ "cứ bài nào cũng dùng LATS cho xịn". Thực tế LATS **tốn gấp 3–5× compute** và **bắt buộc môi trường phải cho phép undo/rollback** — chỉ đáng dùng cho bài toán giá trị cao như sinh code hoặc chơi game.
- **Chốt ngắn để chép vở:**
  - **ToT + Reflexion + MCTS = LATS** (là *search layer* của harness).
  - Chính xác hơn Reflexion (**92,7% vs 91%**), nhưng tốn **3–5× compute** và cần môi trường **cho phép undo**.
  - Chỉ dùng cho tác vụ giá trị cao, có thể quay lui (code gen, game).

---

## 2. ORM, PRM và Thinking Verifier (ThinkPRM) — Chấm điểm từng bước (trang 21)

- **Ý chính:** Thay vì chỉ chấm đúng/sai ở đáp án cuối (**ORM**), **PRM** chấm điểm **từng bước suy luận** để bắt lỗi ngay lúc nó mới xảy ra; và phiên bản mới **ThinkPRM** còn tự suy luận giải thích trước khi chấm nên tốn ít dữ liệu gán nhãn hơn rất nhiều.
- **Giải thích đời thường:** Giống hai kiểu chấm bài toán tự luận có 3 bước (B1, B2, B3):
  - **ORM (chấm đáp số):** Thầy chỉ liếc kết quả cuối cùng xem khớp đáp án không → nếu sai, học sinh chẳng biết mình tính nhầm ở bước 1, bước 2 hay bước 3.
  - **PRM (chấm từng dòng):** Thầy chấm `B1 ✓`, `B2 ×`, `B3 ✓` → bắt trúng lỗi ngay ở bước 2 trước khi lỗi đó kéo theo sai dây chuyền sang bước 3.
  - **ThinkPRM (thầy viết lời giải thích khi chấm):** Thay vì chỉ gạch chéo cộc lốc ở bước 2, thầy tự nhẩm và viết ra chuỗi suy luận kiểm tra xem bước 2 sai ở đâu.
- **Ví dụ minh họa:** *(diễn giải thêm)* Agent giải bài toán 3 bước:
  - *Đầu vào:* `B1: đổi đơn vị (đúng)` → `B2: nhân nhầm 6 × 7 = 48 (sai)` → `B3: cộng thêm 2 = 50`.
  - *ORM:* Chỉ báo cuối cùng là `×` (sai).
  - *PRM / ThinkPRM:* Bắt ngay lỗi tại `B2` (`×`) để sửa kịp thời mà không cần đi tiếp sang `B3`.
- **Thuật ngữ cần nhớ:**
  - *ORM (Outcome Reward Model – Mô hình thưởng theo kết quả cuối):* Chỉ chấm đáp án cuối đúng hay sai, không biết bước nào ở giữa bị sai.
  - *PRM (Process Reward Model – Mô hình thưởng theo quá trình):* Chấm từng bước suy luận, phát hiện lỗi sớm trước khi lan sang bước sau.
  - *Thinking verifier (ThinkPRM – Bộ kiểm chứng biết suy luận, 2025):* Sinh ra một chuỗi suy luận kiểm chứng (verification chain-of-thought) cho từng bước thay vì chỉ gắn một con số điểm rời rạc.
- **Điểm dễ nhầm (Bẫy trắc nghiệm):** Nghĩ rằng PRM truyền thống (discriminative PRM) luôn rẻ hơn ThinkPRM. Thực tế, **ThinkPRM đạt hiệu năng mạnh với số lượng nhãn huấn luyện ít hơn nhiều bậc độ lớn** (*orders of magnitude fewer*) so với PRM chấm điểm rời rạc truyền thống.
- **Chốt ngắn để chép vở:**
  - **ORM:** chỉ chấm đáp án cuối (biết sai muộn).
  - **PRM:** chấm từng bước (bắt lỗi ngay tại bước sai, ví dụ B2).
  - **ThinkPRM:** tự sinh chuỗi suy luận kiểm chứng cho từng bước → hiệu năng mạnh, tốn **ít hơn nhiều bậc độ lớn** dữ liệu gán nhãn.

---

## 3. Voyager — Agent tự học và tích lũy thư viện kỹ năng (trang 22)

- **Ý chính:** **Voyager** (Wang et al., 2023) là mô hình agent có thể **tự đặt bài tập, tự viết code, tự kiểm tra lỗi**, rồi cất những kỹ năng đã chạy ngon vào một **thư viện kỹ năng (Skill Library)** để dùng lại và xây kỹ năng khó hơn về sau.
- **Giải thích đời thường:** Giống một thợ mộc tự học nghề:
  - Tuần 1 tự học cách bào gỗ, làm ngon rồi thì ghi thành "bí kíp bào gỗ" cất vào tủ.
  - Tuần 2 tự đặt mục tiêu khó hơn là đóng cái ghế — lần này không cần học lại từ đầu mà lôi "bí kíp bào gỗ" ra dùng, rồi ghép thêm thành "bí kíp đóng ghế" cất tiếp vào tủ.
  - Càng làm lâu, tủ bí kíp càng dày — đó gọi là **học tích lũy (compound learning)**.
- **Ví dụ minh họa:** Luồng hoạt động của Voyager:
  - *Bước 1 (Auto Curriculum – Tự ra đề):* Agent tự chọn một nhiệm vụ mới vừa sức.
  - *Bước 2 (Code Generator – Viết code):* Lục trong **Skill Library (DB)** xem có kỹ năng cũ nào dùng được không (`retrieve skills`), rồi viết code giải nhiệm vụ mới.
  - *Bước 3 (Verify & Debug – Chạy thử & sửa lỗi):* Chạy kiểm tra; nếu lỗi thì sửa cho đến khi chạy chuẩn.
  - *Bước 4 (Lưu vào Skill Library):* Cất kỹ năng đã kiểm chứng (`verified skill`) vào kho để các nhiệm vụ sau lấy ra dùng lại.
  - *Ứng dụng thực tế:* Tự động sinh code (code generation), tự động hóa vận hành hệ thống (DevOps automation) — bất kỳ lĩnh vực nào cần tích lũy "thư viện kinh nghiệm".
- **Thuật ngữ cần nhớ:**
  - *Auto Curriculum (Chương trình học tự động):* Bộ phận giúp agent tự đặt ra các mục tiêu mới từ dễ đến khó.
  - *Skill Library (Thư viện kỹ năng):* Cơ sở dữ liệu lưu các đoạn code/kỹ năng đã được kiểm chứng là chạy đúng (`verified skill`).
  - *Compound learning (Học tích lũy / lãi kép):* Kỹ năng mới được xây chồng lên các kỹ năng cũ đã lưu, giúp agent giải được việc ngày càng phức tạp.
- **Điểm dễ nhầm (Bẫy trắc nghiệm):** Cẩn thận nếu đề hỏi con số phần trăm hay số lần cụ thể của Voyager — slide ghi rõ **chỉ mô tả định tính** (tích lũy kỹ năng độc nhất nhiều hơn hẳn baseline không có skill library), **không trích dẫn con số cụ thể**.
- **Chốt ngắn để chép vở:**
  - Luồng Voyager: **Auto Curriculum → Code Generator (lấy skill cũ) → Verify & Debug → Lưu `verified skill` vào Skill Library**.
  - Điểm mạnh: **compound learning** (kỹ năng mới xây trên kỹ năng cũ), hợp với code gen và DevOps automation.

---

## 4. Đường cong chi phí — Cái giá của việc "tìm kiếm thêm" (trang 23–24)

- **Ý chính:** Cho agent dùng thêm tài nguyên tính toán lúc chạy (**test-time compute**) để suy nghĩ/tìm kiếm kỹ hơn có giúp tăng độ chính xác, nhưng **hiệu quả tăng thêm giảm rất nhanh (diminishing returns)** trong khi độ trễ thất thường và chi phí hạ tầng phình to.
- **Giải thích đời thường:** Giống việc bạn ôn thi:
  - Đọc thêm 2 tiếng đầu → điểm nhảy vọt từ 5 lên 8.
  - Đọc thêm 2 tiếng nữa → điểm nhích từ 8 lên 8,5.
  - Thức trắng thêm 10 tiếng nữa → điểm chỉ lên 8,6 nhưng người kiệt sức và có hôm ngủ quên luôn.
  - Trong hệ thống AI cũng vậy: cố đốt thêm gấp nhiều lần tiền máy chủ để "search thêm" chỉ nhích được chút xíu độ chính xác, lại khiến thời gian chờ của người dùng lúc nhanh lúc chậm cực kỳ khó chịu (**latency variance nới rộng**).
- **Ví dụ minh họa:** *(diễn giải thêm)* Một hệ thống hỏi đáp dùng search sâu:
  - *Mức compute thấp:* 90% câu trả lời mất 2 giây, độ chính xác 85%.
  - *Ép tăng compute gấp 5 lần:* Độ chính xác chỉ nhích lên 88% (lãi ít dần), trung vị mất 5 giây nhưng những ca khó (outlier) bị kéo dài tới 40–60 giây khiến người dùng bỏ trang, còn hóa đơn hạ tầng tăng vọt không xứng đáng.
- **Thuật ngữ cần nhớ:**
  - *Test-time compute (Tài nguyên tính toán lúc suy luận):* Lượng sức mạnh máy tính/token bỏ thêm ra *khi agent đang chạy trả lời* (ví dụ mở nhiều nhánh search, lặp nhiều vòng reflect).
  - *Diminishing returns (Hiệu suất giảm dần):* Càng đổ thêm nhiều compute thì mức tăng độ chính xác thu về càng nhỏ dần.
  - *Latency variance (Độ biến động thời gian phản hồi):* Mức chênh lệch thời gian chờ giữa các lượt chạy; khi search sâu, các ca ngoại lệ (*outlier*) bị kéo ngày càng xa mức trung vị.
  - *Compute-efficient reasoning (Suy luận tiết kiệm tài nguyên):* Hướng đi đúng của nghiên cứu hiện nay — làm sao suy luận thông minh, gọn gàng chứ không phải cứ "search nhiều hơn" một cách mù quáng.
- **Điểm dễ nhầm (Bẫy trắc nghiệm):** Nhìn đồ thị đường cong chi phí ở trang 23 rồi tưởng đó là số liệu đo đạc thực nghiệm cụ thể — slide chú thích rõ đây là **trục định tính, xu hướng minh họa**, không phải số liệu đo được. Ngoài ra, hướng đi đúng **không phải "search nhiều hơn"** mà là **compute-efficient reasoning**.
- **Chốt ngắn để chép vở:**
  - Tăng test-time compute → accuracy tăng nhưng **diminishing returns** đến rất nhanh.
  - Hệ lụy: **latency variance nới rộng** (outlier xa trung vị) và **chi phí hạ tầng** không còn xứng đáng với mức tăng accuracy nhỏ dần.
  - Hướng đi đúng: **compute-efficient reasoning** (không phải "search nhiều hơn").

---

## Kiểm tra nhanh

1. So với Reflexion và ToT (Tree of Thoughts), điểm đặc biệt của **LATS** là gì?
   - A. LATS bỏ hoàn toàn bước phản tỉnh (reflection) để chạy nhanh hơn ReAct.
   - B. LATS kết hợp cả mở rộng cây (ToT), tự phản tỉnh (Reflexion) và tìm kiếm MCTS, nhưng tốn gấp 3–5× compute và cần môi trường cho phép undo.
   - C. LATS dùng được cho mọi tác vụ, kể cả các hành động không thể hoàn tác như gửi email hay chuyển tiền.
   - D. LATS rẻ hơn Reflexion vì chỉ thử đúng 1 nhánh duy nhất.

2. Điểm khác nhau cốt lõi giữa **ORM** và **PRM** là gì?
   - A. ORM chấm từng bước suy luận, còn PRM chỉ chấm đáp án cuối cùng.
   - B. ORM chỉ biết đáp án cuối đúng hay sai, còn PRM chấm từng bước để bắt lỗi ngay khi lỗi xảy ra.
   - C. ORM dùng cho bài toán viết code, còn PRM chỉ dùng cho bài toán dịch thuật.
   - D. Cả ORM và PRM đều giống hệt nhau, chỉ khác tên gọi.

3. Vì sao **ThinkPRM (Thinking verifier)** được đánh giá cao hơn PRM phân loại (discriminative PRM) truyền thống về mặt dữ liệu huấn luyện?
   - A. Vì ThinkPRM không cần đọc câu trả lời của agent.
   - B. Vì ThinkPRM tự sinh chuỗi suy luận kiểm chứng cho mỗi bước, đạt hiệu năng mạnh với ít hơn nhiều bậc độ lớn nhãn huấn luyện.
   - C. Vì ThinkPRM luôn chỉ trả về điểm 0 hoặc 1 mà không giải thích gì.
   - D. Vì ThinkPRM tự động xóa hết dữ liệu cũ sau mỗi bước.

4. Trong kiến trúc **Voyager**, thứ gì giúp agent thực hiện được *compound learning* (kỹ năng mới xây chồng lên kỹ năng cũ)?
   - A. Xóa sạch lịch sử sau mỗi lần làm sai.
   - B. Dùng chung một prompt cố định cho mọi nhiệm vụ mà không lưu lại gì.
   - C. Lưu các kỹ năng đã kiểm chứng (`verified skill`) vào **Skill Library** để truy xuất và ghép dùng lại cho nhiệm vụ sau.
   - D. Tăng số lần thử `max_attempts` lên vô hạn.

5. Theo phân tích về **đường cong chi phí** khi tăng test-time compute (trang 23), đâu là kết luận đúng?
   - A. Cứ tăng gấp đôi compute thì độ chính xác sẽ luôn tăng gấp đôi theo tỷ lệ thuận.
   - B. Độ chính xác bị *diminishing returns* rất nhanh, *latency variance* nới rộng, nên hướng đi đúng là *compute-efficient reasoning* chứ không phải "search nhiều hơn".
   - C. Tăng compute luôn giúp giảm độ biến động thời gian phản hồi (latency variance).
   - D. Chi phí hạ tầng không bao giờ ảnh hưởng đến quyết định chọn kiến trúc agent.
