# Hướng dẫn đọc sách Clean Code theo từng giai đoạn (Robert C. Martin)

## Giải thích cấu trúc tài liệu trong thư mục này

* **`Clean_Code_Original_English.pdf`** *(bản gốc tiếng Anh đầy đủ 462 trang, 17 chương + 3 phụ lục + Lời kết)*: Dùng để đối chiếu thuật ngữ gốc, đoạn mã nguồn hoặc khi muốn luyện đọc tài liệu kỹ thuật tiếng Anh.
* **`00_Foreword_Introduction.md`** *(+ bản in trong `PDF/` và `Word/`)*: Bản dịch tiếng Việt Lời nói đầu (James O. Coplien — tư duy 5S/TPM trong phần mềm), Giới thiệu cấu trúc 3 phần sách của Robert C. Martin và câu chuyện ảnh bìa thiên hà Sombrero M104.
* Toàn bộ 17 chương, 3 phụ lục và Lời kết đã được dịch đầy đủ, rà soát lỗi biên tập/mã nguồn so với bản gốc và gom vào **9 thư mục chủ đề (`00` → `08`)**, mỗi chủ đề có sẵn 3 định dạng **Markdown**, **PDF** và **Word (`.docx`)**.

> **Nguyên tắc đọc Clean Code hiệu quả:** Đây không phải sách chỉ để đọc một mạch như tiểu thuyết. Sách gồm 3 phần rõ rệt: **Nguyên lý cốt lõi (Ch. 1–13)** → **Case study tái cấu trúc thực chiến (Ch. 14–16)** → **Danh mục Smells & Heuristics để tra cứu (Ch. 17)**. Hãy đọc theo từng giai đoạn gắn trực tiếp với công việc viết code & review PR hằng ngày.

---

## Lộ trình đọc theo từng giai đoạn

### Giai đoạn 1 — Tư duy nền tảng & Viết code sạch ở cấp dòng/hàm *(Ưu tiên đọc kỹ trước tiên)*
* **Thư mục `01_Mindset_and_Naming/`** *(Chương 1, 2)*:
  * **Chương 1 (*Clean Code*):** Đọc để thấm *cái giá thực tế của code xấu* (biểu đồ năng suất giảm về 0), *Quy tắc Hướng đạo sinh (Boy Scout Rule)* và định nghĩa code sạch từ các bậc thầy (Stroustrup, Booch, Feathers, Jeffries, Cunningham).
  * **Chương 2 (*Meaningful Names*):** **Phải đọc kỹ & áp dụng ngay từ ngày đầu.** Cách đặt tên biến/hàm/lớp thể hiện ý định, tránh gây sai lệch, dùng thuật ngữ miền giải pháp/miền bài toán, tránh ngữ cảnh thừa.
* **Thư mục `02_Functions_Comments_and_Formatting/`** *(Chương 3, 4, 5)*:
  * **Chương 3 (*Functions*):** **Cực kỳ quan trọng.** Hàm nhỏ, làm một việc ở cùng một cấp độ trừu tượng, Quy tắc Bước xuống (*Stepdown Rule*), hạn chế tham số, tránh flag argument & tác dụng phụ, tách Command/Query, ưu tiên Exception thay mã lỗi.
  * **Chương 4 (*Comments*):** Biết phân biệt *Good Comments* (cảnh báo hậu quả, giải thích ý định, TODO hợp lý) và *Bad Comments* (comment thừa, comment sai sự thật, code bị comment-out).
  * **Chương 5 (*Formatting*):** Đọc nhanh để nắm nguyên tắc *bài báo* (vertical openness/density, khoảng cách khai báo biến và hàm phụ thuộc); trong dự án thực tế kết hợp thêm formatter tự động (Prettier, Spotless, Checkstyle...).

### Giai đoạn 2 — Cấu trúc dữ liệu, Xử lý lỗi & Tích hợp thư viện ngoài
* **Thư mục `03_Data_Errors_and_Boundaries/`** *(Chương 6, 7, 8)*:
  * **Chương 6 (*Objects and Data Structures*):** **Đọc kỹ sự khác biệt giữa Object và Data Structure** (DTO/Entity vs. đối tượng ẩn dữ liệu, *Law of Demeter* / tránh *Train Wrecks*). Rất hay gặp khi thiết kế Service/DTO trong Backend.
  * **Chương 7 (*Error Handling*):** Cách viết `try-catch-finally` sạch, bọc exception thư viện ngoài, **Special Case Pattern**, nguyên tắc không trả về `null` và không truyền `null`.
  * **Chương 8 (*Boundaries*):** Cách bọc thư viện bên thứ ba (`Map`, `log4j`...), viết **Learning Tests** để kiểm chứng thư viện mới và dùng **Adapter** để tách khỏi API chưa hoàn thiện.

### Giai đoạn 3 — Kiểm thử đơn vị, Thiết kế Lớp & Kiến trúc Hệ thống
* **Thư mục `04_Unit_Testing_and_Classes/`** *(Chương 9, 10)*:
  * **Chương 9 (*Unit Tests*):** **Phải đọc kỹ.** Ba định luật TDD, vì sao test code quan trọng ngang production code, tiêu chuẩn **F.I.R.S.T.** (Fast, Independent, Repeatable, Self-Validating, Timely), mỗi test kiểm thử một khái niệm.
  * **Chương 10 (*Classes*):** Nguyên tắc **Trách nhiệm đơn nhất (SRP)**, **Tính gắn kết (Cohesion)**, tổ chức lớp để sẵn sàng mở rộng (**OCP**) và tách biệt phụ thuộc (**DIP**).
* **Thư mục `05_Systems_and_Emergent_Design/`** *(Chương 11, 12)*:
  * **Chương 11 (*Systems*):** Tách biệt khâu khởi tạo (`Main`, `Factory`, **Dependency Injection**) khỏi khâu sử dụng; hiểu AOP/Proxy (Spring, AspectJ) và tư duy mở rộng kiến trúc từng bước thay vì *Big Design Up Front*.
  * **Chương 12 (*Emergence*):** **Ngắn nhưng rất đắt giá** — 4 Quy tắc Thiết kế Đơn giản của Kent Beck (Chạy hết test → Không trùng lặp → Diễn đạt rõ ý định → Tối giản lớp/hàm).

### Giai đoạn 4 — Lập trình Đồng thời & Đa luồng *(Nâng cao — bắt buộc cho Backend)*
* **Thư mục `06_Concurrency_and_Multithreading/`** *(Chương 13 + Phụ lục A)*:
  * **Chương 13 (*Concurrency*):** Lầm tưởng về đa luồng, nguyên tắc phòng vệ (tách code concurrency, giới hạn phạm vi dữ liệu chia sẻ), các mô hình *Producer-Consumer / Readers-Writers / Dining Philosophers*, bẫy *Deadlock / Livelock / Starvation* và cách test code đa luồng.
  * **Phụ lục A (*Concurrency II*):** Đọc nối tiếp ngay sau Chương 13 để hiểu sâu hơn ở mức bytecode (`++lastIdUsed`), tính toán thông lượng (Hình A-1, A-2), 4 điều kiện gây Deadlock (Hình A-3) và bộ mã Client/Server hoàn chỉnh.

### Giai đoạn 5 — Thực chiến Tái cấu trúc (Case Studies) & Tra cứu hằng ngày
* **Thư mục `07_Refactoring_Case_Studies/`** *(Chương 14, 15, 16 + Phụ lục B)*:
  * **Cách đọc đúng (tránh bị ngộp code dài):** Không cần đọc thuộc lòng từng dòng Java. Hãy mở 2 cửa sổ song song — một bên đọc lập luận từng bước refactor, một bên đối chiếu code trước/sau:
    1. **Chương 15 (*JUnit Internals* — ngắn nhất, ~16 trang):** Nên đọc **trước tiên** trong 3 case study để làm quen nhịp refactor từng bước nhỏ với `ComparisonCompactor`.
    2. **Chương 14 (*Successive Refinement* — dài nhất, ~58 trang):** Xem cách Uncle Bob biến một bản nháp `Args` rối rắm thành kiến trúc `ArgumentMarshaler` sạch bằng *tinh chỉnh tăng dần* (giữ test luôn xanh ở mọi bước).
    3. **Chương 16 (*Refactoring SerialDate*) + Phụ lục B (`04_AppendixB_SerialDate_Source.md`):** Trải nghiệm cảm giác review & refactor một thư viện thực tế của người khác (JCommon): viết test bao phủ trước (*First, Make It Work*) rồi mới refactor (*Then Make It Right*).
* **Thư mục `08_Smells_Heuristics_and_Cheatsheet/`** *(Chương 17 + Phụ lục C + Lời kết)*:
  * **Chương 17 (*Smells and Heuristics*):** **Cẩm nang gối đầu giường khi Code Review.** 66 quy tắc chia 7 nhóm (`C1–C5`, `E1–E2`, `F1–F4`, `G1–G36`, `J1–J3`, `N1–N7`, `T1–T9`).
  * **Phụ lục C (*Cross References*):** Bảng tra cứu nhanh 66 quy tắc và trang xuất hiện trong sách.
  * **Lời kết (*Epilogue*):** Bài học ngắn về kỷ luật kiểm thử và nghề thủ công phần mềm.

---

## Lưu ý áp dụng thực tế trong lập trình hiện đại (đọc có chọn lọc)

Sách xuất bản năm 2008 trên nền Java 5/6, nên đa số nguyên lý nền tảng vẫn còn nguyên giá trị, nhưng có vài chi tiết bạn nên **vận dụng linh hoạt theo ngôn ngữ/dự án hiện đại**:
1. **Độ dài hàm (Chương 3):** Tinh thần đúng là *hàm ngắn, rõ ý định, một mức trừu tượng* — nhưng đừng tách hàm máy móc xuống 2–3 dòng nếu việc đó làm người đọc phải nhảy qua lại quá nhiều chỗ (như chính một số đoạn cực đoan ở Chương 3/15).
2. **Checked Exception & Null (Chương 7):** Với Java hiện đại, TypeScript, Kotlin, Rust hay Go, hãy tận dụng hệ thống kiểu hiện đại (`Optional`, union types, nullable types, `Result`) thay vì chỉ dùng ngoại lệ cho mọi trường hợp.
3. **EJB2/XML Spring (Chương 11):** Các ví dụ EJB2 và XML cấu hình Spring đã cũ; hãy tập trung vào **nguyên lý DI, tách khởi tạo khỏi sử dụng, và Proxy/AOP** (vẫn là cốt lõi của Spring Boot, NestJS, ASP.NET Core ngày nay).
4. **Formatter & Linter (Chương 5):** Luôn tự động hóa quy tắc định dạng của nhóm bằng công cụ (`Prettier`, `ESLint`, `Spotless`, `Checkstyle`, `EditorConfig`) thay vì tranh luận thủ công khi review PR.
