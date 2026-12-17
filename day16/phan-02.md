# Day 16 – Advanced Agent Architectures · Phần 2

> Nguồn: `K5-day16.pdf`, **trang PDF 10–18** (tổng 77 trang).
> Phạm vi: trọn **Mục 02 "Reflexion — Dạy Agent tự phản tỉnh"**.
> Phần sau bắt đầu từ **trang 19**: Mục 03 "Bức tranh rộng hơn" (LATS, Voyager và khi nào nên dùng agent phức tạp).

**Cả phần này trả lời ba câu hỏi:** Làm sao để agent biết tự nhận ra mình làm sai và sửa lại? Cần thiết kế bộ chấm điểm và trí nhớ bài học ra sao để nó không sửa càng lúc càng rối? Và Reflexion thực chất nằm ở đâu trong bức tranh tổng thể của một agent?

---

## 1. Reflexion là gì? Vòng lặp 4 bước và 3 vai trò LLM (trang 10–11)

- **Ý chính:** **Reflexion** (tự phản tỉnh) nâng cấp vòng lặp ReAct bằng cách gắn thêm khâu **tự chấm bài** và **tự rút kinh nghiệm** bằng lời, giúp agent sai thì sửa lại chứ không nộp luôn lần đầu.
- **Giải thích đời thường:** Hãy tưởng tượng một học sinh làm bài kiểm tra.
  - Kiểu **ReAct**: làm một mạch từ đầu đến cuối rồi nộp giấy luôn, sai cũng chịu.
  - Kiểu **Reflexion**: làm nháp xong → có người chấm thử xem đúng chưa → nếu sai thì tự ghi chú lại "lần trước nhầm chỗ này, lần sau đổi cách khác" → làm lại bài mới dựa trên ghi chú đó.
- **Ví dụ minh họa:** *(diễn giải thêm)* Nhờ agent viết một đoạn code tính tiền giảm giá:
  - *Đầu vào:* Yêu cầu viết hàm tính giá sau khi giảm 20%.
  - *Bước 1 (Generate – Làm bài):* Actor viết code nhưng quên kiểm tra trường hợp giá bị âm.
  - *Bước 2 (Evaluate – Chấm điểm):* Evaluator chạy kiểm tra, thấy sai với số âm → chấm `score = 0`.
  - *Bước 3 (Reflect – Rút bài học):* Reflector ghi vào sổ tay: *"Lần trước quên chặn giá âm, lần này phải thêm điều kiện kiểm tra giá >= 0."*
  - *Bước 4 (Retry – Làm lại):* Actor đọc sổ tay, viết lại hàm có thêm bước kiểm tra → lần này chấm được `score = 1` → dừng và trả kết quả.
- **Thuật ngữ cần nhớ:**
  - *Reflexion (Tự phản tỉnh):* Kỹ thuật thêm vòng đánh giá và rút kinh nghiệm bằng chữ vào sau mỗi lần agent thử làm việc (Shinn et al., 2023).
  - *Actor (Người thực hiện):* Vai trò LLM trực tiếp suy nghĩ và hành động để làm bài (giống ReAct).
  - *Evaluator (Người chấm điểm):* Vai trò kiểm tra kết quả của Actor và chấm điểm (ví dụ `0` là trượt, `1` là đạt).
  - *Reflector (Người rút kinh nghiệm):* Vai trò LLM phân tích xem lần vừa rồi sai ở đâu và viết bài học lưu vào bộ nhớ.
  - *Reflection Memory (Sổ tay bài học):* Nơi lưu những ghi chú rút kinh nghiệm ngắn gọn từ các lần thử trước.
  - *Text feedback vs. Gradient (Góp ý bằng chữ vs. Cập nhật trọng số):* Thay vì phải huấn luyện lại bộ não AI bằng toán học (gradient), Reflexion chỉ cần "góp ý bằng tiếng người" (text feedback) — đúng sở trường đọc hiểu ngôn ngữ của LLM.
- **Điểm dễ nhầm (Bẫy trắc nghiệm):** Nhiều người nghĩ Reflexion là phải huấn luyện lại (fine-tune) model để nó khôn hơn. Thực tế **không hề sửa bộ não model** — nó chỉ dùng lời góp ý bằng chữ để nhắc model ở lần thử kế tiếp.
- **Chốt ngắn để chép vở:**
  - Luồng 4 bước: **Generate (Actor) → Evaluate (Evaluator) → Reflect (Reflector) → Retry (Actor)**, lặp đến khi `score = 1` hoặc hết lượt thử.
  - **3 vai trò:** Actor (làm), Evaluator (chấm), Reflector (rút bài học).
  - Học bằng **lời góp ý (text feedback)**, không đụng tới trọng số của model.

---

## 2. Bên trong Reflexion: State và cách chạy trong LangGraph (trang 12–13)

- **Ý chính:** Để chạy được Reflexion bằng code (như trong LangGraph), hệ thống phải quản lý một "hồ sơ trạng thái" gồm 5 món và đặt sẵn giới hạn số lần thử để không bị lặp vô tận.
- **Giải thích đời thường:** Giống như một tờ phiếu theo dõi ở phòng tập bắn cung: trên phiếu ghi rõ bạn vừa bắn phát nào (`trajectory`), bảng điểm đã trúng hồng tâm chưa (`success`), bạn đã bắn mấy lượt rồi (`attempt_count`), và một mảnh giấy nhớ nhỏ ghi mẹo chỉnh hướng gió (`reflection_memory`). Nếu mảnh giấy nhớ viết dài quá thì che mất tầm nhìn, còn ngắn quá thì quên mẹo cũ — nên chỉ giữ vừa đủ vài dòng gần nhất (**sliding window**). Và quy định tối đa chỉ cho bắn 3 lượt (`max attempts`), quá 3 lượt là dừng để không đứng bắn đến sáng.
- **Ví dụ minh họa:** Luồng chạy trong **LangGraph** (khung lập trình luồng agent theo sơ đồ nút):
  - *Đầu vào:* Một yêu cầu cần giải quyết, bắt đầu ở nút `act` (Actor làm việc).
  - *Kiểm tra `success?`:* Nếu **Yes** (đúng rồi) → đi thẳng tới `END` (kết thúc).
  - *Nếu **No** (chưa đúng):* Kiểm tra xem đã chạm `max attempts` (mặc định là 3 lần) chưa. Nếu hết lượt → `END`. Nếu còn lượt → nhảy sang nút `reflect`:
    1. Đọc lại `trajectory` (xem vừa làm những gì).
    2. Gọi Reflector LLM tìm lỗi sai.
    3. Thêm bài học mới vào `reflection_memory`.
    4. Xóa sạch `messages` (cuộc hội thoại nháp cũ cho nhẹ đầu) và tăng `attempt_count` thêm 1 → quay lại `act` làm ván mới.
- **Thuật ngữ cần nhớ:**
  - *State (Trạng thái):* Gói dữ liệu đi xuyên suốt vòng lặp; ở `ReflexionState` gồm 5 phần: `messages` (hội thoại hiện tại), `trajectory` (lịch sử hành động), `reflection_memory` (bài học rút ra), `attempt_count` (số lần đã thử), `success` (đã đúng chưa).
  - *Sliding window (Cửa sổ trượt):* Cách chỉ giữ lại một số lượng bài học gần nhất trong `reflection_memory` — quá nhỏ thì agent "quên" bài cũ, quá lớn thì chật hết bộ nhớ ngữ cảnh (context window).
  - *Termination condition (Điều kiện dừng):* Dừng vòng lặp khi `success = True` **hoặc** `attempt >= max` (mặc định 3), giúp tránh vòng lặp vô tận (infinite loop) mà ReAct hay dính.
- **Điểm dễ nhầm (Bẫy trắc nghiệm):** Khi sang lượt thử mới (retry), hệ thống **xóa (`reset`) `messages` cũ** chứ không giữ cả đoạn chat lê thê của lượt trượt; thứ duy nhất được mang sang ván mới là bài học cô đọng trong `reflection_memory`.
- **Chốt ngắn để chép vở:**
  - **5 món trong `ReflexionState`:** `messages`, `trajectory`, `reflection_memory`, `attempt_count`, `success`.
  - **Nút `reflect`:** đọc `trajectory` → gọi Reflector → thêm vào `reflection_memory` → reset `messages`, tăng `attempt`.
  - **Dừng khi:** làm đúng (`success = True`) **hoặc** hết lượt (`attempt >= max`, mặc định 3).

---

## 3. Hiệu quả của Reflexion và tại sao nó hiệu quả? (trang 14)

- **Ý chính:** Reflexion giúp tăng mạnh độ chính xác — đạt **91% pass@1 trên bài thi viết code HumanEval** — mà **không cần cập nhật bất kỳ tham số nào** của model.
- **Giải thích đời thường:** Bạn không cần đi học lại đại học để sửa một lỗi nhỏ trong bài thuyết trình; chỉ cần nhớ "lần tập duyệt trước slide 3 nói nhanh quá khiến mọi người không hiểu, lần này nói chậm lại" là buổi thuyết trình sau đã tốt hơn hẳn. Kiểu nhớ gắn với từng tình huống cụ thể như vậy gọi là **trí nhớ theo đợt (episodic memory)**.
- **Ví dụ minh họa:**
  - *Viết code (HumanEval):* Đạt **91% pass@1** (tỷ lệ vượt qua bài kiểm tra ở kết quả đầu ra).
  - *Hỏi đáp nhiều bước (Multi-hop QA) & ra quyết định (decision-making):* Đều tăng điểm (mức tăng cụ thể tùy từng bài toán nên slide ghi định tính, không gán một con số chung).
  - *Số tham số model bị thay đổi:* **0**.
- **Thuật ngữ cần nhớ:**
  - *HumanEval pass@1:* Bài thi chuẩn đánh giá khả năng viết code của AI, đo tỷ lệ bài giải chạy đúng bộ test.
  - *Episodic memory (Trí nhớ theo tình huống/đợt):* Trí nhớ lưu lại trải nghiệm và bài học từ các lần thử trước trong cùng một nhiệm vụ (episode), giúp agent tránh giẫm lại vết xe đổ.
- **Điểm dễ nhầm (Bẫy trắc nghiệm):** Cẩn thận với câu hỏi "Reflexion tăng bao nhiêu % trên Multi-hop QA?" — slide nhấn mạnh **chỉ trích dẫn con số 91% cho HumanEval**, còn các task khác mức tăng tùy benchmark nên chỉ nêu định tính (là "tăng"), không gán bừa một con số cố định.
- **Chốt ngắn để chép vở:**
  - Kết quả nổi bật: **91% HumanEval pass@1**, cải thiện ở Multi-hop QA & decision-making, **0 tham số** model được cập nhật.
  - Bí quyết: dùng **episodic memory** để nhớ "lần trước cách này trượt, lần này đổi cách khác".

---

## 4. Thiết kế Evaluator prompt và quản lý Reflection memory (trang 15–16)

- **Ý chính:** **Evaluator là mắt xích yếu nhất** của Reflexion (nó chấm sai là cả vòng lặp đi sai hướng), còn **Reflection memory** phải lọc thật gắt: chỉ giữ bài học dùng được, bỏ hết rác thô.
- **Giải thích đời thường:**
  - **Về người chấm điểm (Evaluator):** Nếu giám khảo chấm thi mà chỉ hỏi chung chung "bài này ổn không?", lại còn ngồi nghe thí sinh thanh minh "em làm thế là có lý do đấy", thì giám khảo rất dễ mềm lòng chấm sai. Giám khảo chuẩn phải có **bảng điểm rõ từng tiêu chí**, phải **chỉ tận tay dòng nào sai**, ghi điểm vào **phiếu mẫu gọn gàng**, và **chấm độc lập** không nghe thí sinh giải thích.
  - **Về sổ tay bài học (Reflection memory):** Khi ôn thi, bạn chỉ nên ghi vào sổ tay mấy câu chốt kiểu *"gặp dạng X không dùng công thức Y vì bị chia cho 0, phải dùng Z"*, chứ đừng chép lại nguyên cả tờ giấy nháp đầy vết gạch xóa hay chép lại đề bài.
- **Ví dụ minh họa:** *(diễn giải thêm)*
  - *Evaluator output chuẩn (máy đọc được):* `{"score": 0, "reason": "Thiếu cột tổng tiền", "evidence": "Dòng 5 chỉ in đơn giá, không có trường total"}`.
  - *Reflection memory chuẩn (nên lưu):* `"Thử gọi API /v1/users không được vì giới hạn 10 dòng/trang, lần sau phải thêm tham số page để lấy đủ."`
- **Thuật ngữ cần nhớ:**
  - *Rubric (Thang chấm điểm tường minh):* Danh sách tiêu chí chấm cụ thể (đúng định dạng? đủ bước? khớp điều kiện nào?) thay vì hỏi mơ hồ "tốt không?".
  - *Machine-readable verdict (Kết quả chấm máy đọc được):* Định dạng có cấu trúc như JSON `{score, reason, evidence}` để code điều phối và Reflector tự đọc được, không viết văn xuôi dài dòng.
  - *Context isolation (Tách ngữ cảnh):* Không cho Evaluator nhìn thấy lời giải thích/biện minh của Actor để giữ tính khách quan.
- **Điểm dễ nhầm (Bẫy trắc nghiệm):** Nghĩ rằng "cho Evaluator xem toàn bộ suy nghĩ của Actor thì nó càng hiểu rõ để chấm chính xác hơn". Thực tế **ngược lại**: cho dùng chung context làm Evaluator dễ bị Actor "thuyết phục" đồng ý với câu trả lời sai — đây chính là gốc rễ của lỗi *correlated failure*.
- **Chốt ngắn để chép vở:**
  - **4 nguyên tắc viết Evaluator prompt:** (1) Có **rubric** rõ ràng; (2) Bắt buộc **trích dẫn bằng chứng** từ output; (3) Trả **JSON** `{score, reason, evidence}`; (4) **Tách context** với Actor.

  | Reflection memory: **NÊN LƯU** | Reflection memory: **KHÔNG LƯU** |
  | :--- | :--- |
  | Bài học ngắn gọn dạng *"thử X không được vì Y, lần sau thử Z"* | Toàn bộ lịch sử chat thô của lần thử cũ |
  | Chiến lược đã thử và thất bại (để không lặp lại) | Tool dump đầy đủ (raw JSON, log request/response) |
  | Ràng buộc mới phát hiện ra (định dạng, giới hạn API...) | Diễn giải lại đề bài (Actor vốn đã biết) |

---

## 5. 4 kiểu lỗi trong thực tế (Production) & Nhìn lại Reflexion dưới góc độ Harness (trang 17–18)

- **Ý chính:** Đưa Reflexion ra chạy thật (production) vẫn có **4 kiểu hỏng** quen thuộc; và về bản chất, Reflexion **không phải đối thủ của ReAct**, mà chỉ là một **lớp kiểm duyệt (critic layer)** bọc thêm quanh ReAct.
- **Giải thích đời thường:**
  - **4 kiểu lỗi khi chạy thật:**
    1. *Người chấm với người làm "cùng phe"* (**Correlated failure**): cùng một gu suy nghĩ nên người làm sai, người chấm gật gù khen đúng.
    2. *Góp ý kiểu huề vốn* (**Reflection không đổi chiến lược**): chỉ than "bài này sai vì thiếu ý" mà không chỉ cách sửa cụ thể → làm lại vẫn y chang lần 1.
    3. *Cố đấm ăn xôi không điểm dừng* (**Retry không giới hạn**): quên đặt `max_attempts` → bài không giải được nhưng cứ thử mãi, đốt sạch tiền API.
    4. *Sổ tay tự đá nhau* (**Reflection memory mâu thuẫn**): lần 1 ghi "nên dùng cách A", lần 3 lại ghi "đừng dùng cách A" → agent đọc xong rối trí hơn cả lúc chưa đọc.
  - **Góc nhìn Harness:** Hãy nhớ lại ẩn dụ căn bếp ở Phần 1. **ReAct** là thao tác đầu bếp vừa nấu vừa nếm cơ bản; **Reflexion** không phải là đuổi đầu bếp đi thuê người khác, mà là thêm một **anh bếp phó đứng kiểm tra món ăn ngay trước khi bưng ra bàn** (`critic layer`).
- **Ví dụ minh họa:** *(diễn giải thêm)*
  - *Đầu vào:* Hệ thống agent đang chạy ReAct.
  - *Khi bọc thêm Reflexion:* Sau mỗi lần model sinh ra câu trả lời, hệ thống kích hoạt một "điểm móc" gọi là **`after_model` hook** (sẽ học kỹ ở Mục 07) để chạy Evaluator + Reflector kiểm tra trước khi quyết định trả kết quả hay làm lại.
- **Thuật ngữ cần nhớ:**
  - *Correlated failure (Lỗi đồng quy / cùng phe):* Khi Actor và Evaluator dùng chung model hoặc chung prompt nền, nên Evaluator mắc đúng "điểm mù" của Actor và đồng ý với câu trả lời sai.
  - *Critic layer (Lớp phê bình / kiểm duyệt):* Lớp gồm Evaluator + Reflector được quấn quanh vòng lặp reasoning sẵn có (như ReAct).
  - *`after_model` hook (Điểm móc sau khi model trả lời):* Cơ chế kỹ thuật trong harness chạy ngay sau khi model sinh output, trước khi hệ thống quyết định bước tiếp theo (sẽ học chi tiết ở §7).
- **Điểm dễ nhầm (Bẫy trắc nghiệm):** Nghĩ rằng "dùng Reflexion nghĩa là bỏ ReAct đi để chọn một kiến trúc thay thế hoàn toàn". Thực tế Reflexion **không thay thế ReAct** — nó là lớp `critic layer` bọc bên ngoài vòng lặp `act–observe` của ReAct.
- **Chốt ngắn để chép vở:**
  - **4 failure modes trong production:** (1) Correlated failure; (2) Reflection không đổi chiến lược; (3) Retry không giới hạn; (4) Reflection memory mâu thuẫn nhau.
  - **Bản chất:** Reflexion = **critic layer** (Evaluator + Reflector) quấn quanh ReAct, về sau sẽ cài đặt như một **`after_model` hook** ở Mục 07.

---

## Kiểm tra nhanh

1. Điểm khác biệt cốt lõi giúp Reflexion sửa được lỗi so với cách huấn luyện truyền thống là gì?
   - A. Tự động cập nhật trọng số (gradient) của model sau mỗi lần sai.
   - B. Dùng phản hồi bằng chữ (text feedback) lưu vào trí nhớ để nhắc model ở lần thử kế tiếp, không sửa tham số model.
   - C. Thay thế hoàn toàn model nhỏ bằng một model lớn hơn ở lần thử thứ 2.
   - D. Gửi toàn bộ dữ liệu lỗi về máy chủ để fine-tune lại trước khi trả lời.

2. Trong LangGraph, khi Actor làm chưa đúng (`success = False`) và chưa vượt quá `max_attempts`, nút `reflect` sẽ làm gì với `messages` cũ trước khi quay lại `act`?
   - A. Giữ nguyên toàn bộ `messages` cũ và nối thêm bài học mới vào cuối.
   - B. Xóa (`reset`) `messages` cũ, thêm bài học vào `reflection_memory` và tăng `attempt_count`.
   - C. Nén `messages` cũ thành file JSON rồi gửi cho Evaluator.
   - D. Không đụng tới `messages`, chỉ dừng luôn chương trình.

3. Vì sao khi thiết kế Evaluator prompt, ta bắt buộc phải **tách context** (không cho Evaluator thấy lời biện minh của Actor)?
   - A. Để tiết kiệm bộ nhớ RAM của máy tính chạy Python.
   - B. Vì Evaluator không đọc được tiếng Việt trong phần biện minh.
   - C. Để Evaluator giữ được tính độc lập, tránh bị Actor "thuyết phục" đồng ý với câu trả lời sai (gây *correlated failure*).
   - D. Vì LangGraph không cho phép hai nút đọc chung dữ liệu.

4. Trong các thông tin sau, thứ nào **KHÔNG NÊN** lưu vào `reflection_memory`?
   - A. Bài học ngắn gọn dạng *"thử X không được vì Y, lần sau thử Z"*.
   - B. Tên chiến lược đã thử và thất bại.
   - C. Ràng buộc mới phát hiện ra (ví dụ giới hạn API).
   - D. Toàn bộ lịch sử chat thô và raw JSON trả về từ tool.

5. Dưới góc nhìn Harness Engineering (trang 18), câu nào mô tả **đúng nhất** về Reflexion?
   - A. Reflexion là một kiến trúc đối thủ sinh ra để thay thế hoàn toàn ReAct.
   - B. Reflexion là một loại LLM mới chuyên dùng để viết code đạt 91% HumanEval.
   - C. Reflexion là một **critic layer** (Evaluator + Reflector) quấn quanh vòng lặp reasoning sẵn có như ReAct.
   - D. Reflexion là công cụ thay thế cho `max_attempts` để agent chạy không giới hạn.
