# Lộ trình học Clean Code (Đã hoàn thiện & sắp xếp theo chủ đề)

Bộ tài liệu đã được **rà soát, sửa lỗi và bổ sung đầy đủ 100% nội dung so với bản gốc tiếng Anh** (*Clean Code: A Handbook of Agile Software Craftsmanship — Robert C. Martin*), bao gồm **Phần mở đầu**, **17 chương**, **3 phụ lục (A, B, C)** và **Lời kết**. Toàn bộ tài liệu được sắp xếp thành **9 thư mục chủ đề (`00` → `08`)** đi từ tư duy nền tảng, kỹ thuật viết code sạch hằng ngày, kiểm thử & kiến trúc hệ thống, đa luồng cho tới case study tái cấu trúc thực chiến và bảng tra cứu Code Smells.

> Trong mỗi thư mục chủ đề (`00` → `08`), các bài học nằm trực tiếp dưới dạng **Markdown (`.md`)** để đọc nhanh, kèm sẵn 2 thư mục con **`PDF/`** và **`Word/`** chứa đầy đủ bản xuất in ấn tương ứng cho từng chương.

---

## Thứ tự học khuyến nghị

### 00. Giáo trình gốc, Phần mở đầu & Hướng dẫn đọc sách (`00_Original_Book_and_Guide/`)
* [Clean_Code_Original_English.pdf](./00_Original_Book_and_Guide/Clean_Code_Original_English.pdf) — **Sách gốc tiếng Anh đầy đủ** (462 trang, 17 chương + 3 phụ lục) dùng để đối chiếu thuật ngữ và mã nguồn.
* [READING_GUIDE.md](./00_Original_Book_and_Guide/READING_GUIDE.md) — **Mở file này trước khi học:** lộ trình đọc theo 5 giai đoạn, thứ tự đọc case study và các lưu ý áp dụng trong lập trình hiện đại.
* [00_Foreword_Introduction.md](./00_Original_Book_and_Guide/00_Foreword_Introduction.md) *([PDF](./00_Original_Book_and_Guide/PDF/00_Foreword_Introduction.pdf) · [Word](./00_Original_Book_and_Guide/Word/00_Foreword_Introduction.docx))* — Lời nói đầu (*James O. Coplien*), Giới thiệu (*Robert C. Martin*), Lời cảm ơn & Ảnh bìa.

### 01. Tư duy Clean Code & Quy tắc Đặt tên (`01_Mindset_and_Naming/`)
* [01_Chapter01_Clean_Code.md](./01_Mindset_and_Naming/01_Chapter01_Clean_Code.md) *([PDF](./01_Mindset_and_Naming/PDF/01_Chapter01_Clean_Code.pdf) · [Word](./01_Mindset_and_Naming/Word/01_Chapter01_Clean_Code.docx))* — Cái giá của code xấu, định nghĩa code sạch từ các chuyên gia và *Quy tắc Hướng đạo sinh*.
* [02_Chapter02_Meaningful_Names.md](./01_Mindset_and_Naming/02_Chapter02_Meaningful_Names.md) *([PDF](./01_Mindset_and_Naming/PDF/02_Chapter02_Meaningful_Names.pdf) · [Word](./01_Mindset_and_Naming/Word/02_Chapter02_Meaningful_Names.docx))* — Đặt tên biến, hàm, lớp rõ ý định, tránh gây hiểu nhầm và dùng đúng ngữ cảnh miền bài toán.

### 02. Hàm, Chú thích & Định dạng code (`02_Functions_Comments_and_Formatting/`)
* [01_Chapter03_Functions.md](./02_Functions_Comments_and_Formatting/01_Chapter03_Functions.md) *([PDF](./02_Functions_Comments_and_Formatting/PDF/01_Chapter03_Functions.pdf) · [Word](./02_Functions_Comments_and_Formatting/Word/01_Chapter03_Functions.docx))* — Hàm nhỏ, làm một việc, *Quy tắc Bước xuống*, giảm tham số, tránh tác dụng phụ, DRY và ưu tiên Ngoại lệ.
* [02_Chapter04_Comments.md](./02_Functions_Comments_and_Formatting/02_Chapter04_Comments.md) *([PDF](./02_Functions_Comments_and_Formatting/PDF/02_Chapter04_Comments.pdf) · [Word](./02_Functions_Comments_and_Formatting/Word/02_Chapter04_Comments.docx))* — Phân biệt *Good Comments* vs. *Bad Comments*; diễn đạt ý định bằng chính code thay vì lạm dụng chú thích.
* [03_Chapter05_Formatting.md](./02_Functions_Comments_and_Formatting/03_Chapter05_Formatting.md) *([PDF](./02_Functions_Comments_and_Formatting/PDF/03_Chapter05_Formatting.pdf) · [Word](./02_Functions_Comments_and_Formatting/Word/03_Chapter05_Formatting.docx))* — Bố cục code theo chiều dọc/chiều ngang như bài báo và thống nhất quy tắc định dạng trong nhóm.

### 03. Dữ liệu, Xử lý lỗi & Ranh giới hệ thống (`03_Data_Errors_and_Boundaries/`)
* [01_Chapter06_Objects_and_Data_Structures.md](./03_Data_Errors_and_Boundaries/01_Chapter06_Objects_and_Data_Structures.md) *([PDF](./03_Data_Errors_and_Boundaries/PDF/01_Chapter06_Objects_and_Data_Structures.pdf) · [Word](./03_Data_Errors_and_Boundaries/Word/01_Chapter06_Objects_and_Data_Structures.docx))* — Trừu tượng hóa dữ liệu, Object vs. Data Structure (DTO/Active Record) và *Law of Demeter*.
* [02_Chapter07_Error_Handling.md](./03_Data_Errors_and_Boundaries/02_Chapter07_Error_Handling.md) *([PDF](./03_Data_Errors_and_Boundaries/PDF/02_Chapter07_Error_Handling.pdf) · [Word](./03_Data_Errors_and_Boundaries/Word/02_Chapter07_Error_Handling.docx))* — Ngoại lệ thay mã lỗi, Unchecked Exception, bọc API lỗi, *Special Case Pattern*, không trả/truyền `null`.
* [03_Chapter08_Boundaries.md](./03_Data_Errors_and_Boundaries/03_Chapter08_Boundaries.md) *([PDF](./03_Data_Errors_and_Boundaries/PDF/03_Chapter08_Boundaries.pdf) · [Word](./03_Data_Errors_and_Boundaries/Word/03_Chapter08_Boundaries.docx))* — Cách ly thư viện bên thứ ba, *Learning Tests* và dùng *Adapter* cho phần mã chưa tồn tại.

### 04. Kiểm thử đơn vị & Thiết kế Lớp (`04_Unit_Testing_and_Classes/`)
* [01_Chapter09_Unit_Tests.md](./04_Unit_Testing_and_Classes/01_Chapter09_Unit_Tests.md) *([PDF](./04_Unit_Testing_and_Classes/PDF/01_Chapter09_Unit_Tests.pdf) · [Word](./04_Unit_Testing_and_Classes/Word/01_Chapter09_Unit_Tests.docx))* — Ba định luật TDD, viết mã kiểm thử sạch, ngôn ngữ kiểm thử theo miền và bộ tiêu chuẩn **F.I.R.S.T.**
* [02_Chapter10_Classes.md](./04_Unit_Testing_and_Classes/02_Chapter10_Classes.md) *([PDF](./04_Unit_Testing_and_Classes/PDF/02_Chapter10_Classes.pdf) · [Word](./04_Unit_Testing_and_Classes/Word/02_Chapter10_Classes.docx))* — Tổ chức lớp, lớp nhỏ, nguyên tắc **SRP**, duy trì tính gắn kết (*Cohesion*), **OCP** và **DIP**.

### 05. Kiến trúc Hệ thống & Thiết kế Hình thành Tự nhiên (`05_Systems_and_Emergent_Design/`)
* [01_Chapter11_Systems.md](./05_Systems_and_Emergent_Design/01_Chapter11_Systems.md) *([PDF](./05_Systems_and_Emergent_Design/PDF/01_Chapter11_Systems.pdf) · [Word](./05_Systems_and_Emergent_Design/Word/01_Chapter11_Systems.docx))* — Tách khâu xây dựng khỏi sử dụng (`Main`, `Factory`, **Dependency Injection**), AOP/Proxy, kiểm thử kiến trúc và DSL.
* [02_Chapter12_Emergence.md](./05_Systems_and_Emergent_Design/02_Chapter12_Emergence.md) *([PDF](./05_Systems_and_Emergent_Design/PDF/02_Chapter12_Emergence.pdf) · [Word](./05_Systems_and_Emergent_Design/Word/02_Chapter12_Emergence.docx))* — 4 Quy tắc Thiết kế Đơn giản của Kent Beck (Chạy hết test, Không trùng lặp, Tính biểu đạt, Tối giản lớp/hàm).

### 06. Lập trình Đồng thời & Đa luồng (`06_Concurrency_and_Multithreading/`)
* [01_Chapter13_Concurrency.md](./06_Concurrency_and_Multithreading/01_Chapter13_Concurrency.md) *([PDF](./06_Concurrency_and_Multithreading/PDF/01_Chapter13_Concurrency.pdf) · [Word](./06_Concurrency_and_Multithreading/Word/01_Chapter13_Concurrency.docx))* — Bản chất concurrency, nguyên tắc phòng vệ, mô hình thực thi (*Deadlock, Starvation, Livelock*) và kiểm thử đa luồng.
* [02_AppendixA_Concurrency_II.md](./06_Concurrency_and_Multithreading/02_AppendixA_Concurrency_II.md) *([PDF](./06_Concurrency_and_Multithreading/PDF/02_AppendixA_Concurrency_II.pdf) · [Word](./06_Concurrency_and_Multithreading/Word/02_AppendixA_Concurrency_II.docx))* — Phân tích sâu ở mức bytecode, tính thông lượng (kèm Hình A-1, A-2), phá vỡ Deadlock (Hình A-3) và mã nguồn Client/Server hoàn chỉnh.

### 07. Thực chiến Tái cấu trúc Code — Case Studies (`07_Refactoring_Case_Studies/`)
*(Gợi ý thứ tự đọc dễ tiếp cận nhất: Chương 15 → Chương 14 → Chương 16 + Phụ lục B)*
* [01_Chapter14_Successive_Refinement.md](./07_Refactoring_Case_Studies/01_Chapter14_Successive_Refinement.md) *([PDF](./07_Refactoring_Case_Studies/PDF/01_Chapter14_Successive_Refinement.pdf) · [Word](./07_Refactoring_Case_Studies/Word/01_Chapter14_Successive_Refinement.docx))* — Tái cấu trúc từng bước công cụ phân tích tham số dòng lệnh `Args` (đủ 16 Listing).
* [02_Chapter15_JUnit_Internals.md](./07_Refactoring_Case_Studies/02_Chapter15_JUnit_Internals.md) *([PDF](./07_Refactoring_Case_Studies/PDF/02_Chapter15_JUnit_Internals.pdf) · [Word](./07_Refactoring_Case_Studies/Word/02_Chapter15_JUnit_Internals.docx))* — Mổ xẻ & tinh chỉnh lớp `ComparisonCompactor` trong lõi JUnit.
* [03_Chapter16_Refactoring_SerialDate.md](./07_Refactoring_Case_Studies/03_Chapter16_Refactoring_SerialDate.md) *([PDF](./07_Refactoring_Case_Studies/PDF/03_Chapter16_Refactoring_SerialDate.pdf) · [Word](./07_Refactoring_Case_Studies/Word/03_Chapter16_Refactoring_SerialDate.docx))* — Review & refactor thư viện mã nguồn mở `SerialDate` (*First, Make It Work → Then Make It Right*).
* [04_AppendixB_SerialDate_Source.md](./07_Refactoring_Case_Studies/04_AppendixB_SerialDate_Source.md) *([PDF](./07_Refactoring_Case_Studies/PDF/04_AppendixB_SerialDate_Source.pdf) · [Word](./07_Refactoring_Case_Studies/Word/04_AppendixB_SerialDate_Source.docx))* — Toàn bộ 16 tệp mã nguồn Java (`Listing B-1` → `B-16`) đối chiếu trực tiếp khi đọc Chương 16.

### 08. Danh mục Code Smells, Bảng tra cứu & Lời kết (`08_Smells_Heuristics_and_Cheatsheet/`)
* **Tra cứu nhanh khi Code Review hằng ngày:**
  * [01_Chapter17_Smells_and_Heuristics.md](./08_Smells_Heuristics_and_Cheatsheet/01_Chapter17_Smells_and_Heuristics.md) *([PDF](./08_Smells_Heuristics_and_Cheatsheet/PDF/01_Chapter17_Smells_and_Heuristics.pdf) · [Word](./08_Smells_Heuristics_and_Cheatsheet/Word/01_Chapter17_Smells_and_Heuristics.docx))* — Toàn bộ **66 dấu hiệu code xấu & nguyên tắc kinh nghiệm** (`C1–C5`, `E1–E2`, `F1–F4`, `G1–G36`, `J1–J3`, `N1–N7`, `T1–T9`).
  * [02_AppendixC_Cross_References.md](./08_Smells_Heuristics_and_Cheatsheet/02_AppendixC_Cross_References.md) *([PDF](./08_Smells_Heuristics_and_Cheatsheet/PDF/02_AppendixC_Cross_References.pdf) · [Word](./08_Smells_Heuristics_and_Cheatsheet/Word/02_AppendixC_Cross_References.docx))* — Bảng tham chiếu chéo 66 nguyên tắc theo số trang sách gốc.
* [03_Epilogue.md](./08_Smells_Heuristics_and_Cheatsheet/03_Epilogue.md) *([PDF](./08_Smells_Heuristics_and_Cheatsheet/PDF/03_Epilogue.pdf) · [Word](./08_Smells_Heuristics_and_Cheatsheet/Word/03_Epilogue.docx))* — Lời kết về kỷ luật kiểm thử và tinh thần người thợ phần mềm.

---

## Nguồn cộng đồng & Ghi chú bản quyền

* Thư mục `image/` ở gốc repo lưu toàn bộ hình minh họa dùng chung cho các tệp Markdown.
* Nguồn bản dịch cộng đồng ban đầu:
  * Chương 01 ~ 06: [quoctinnguyen8](https://github.com/quoctinnguyen8/Clean-Code---Tieng-Viet)
  * Chương 07 ~ 11: [chukimmuoi](https://github.com/chukimmuoi/Clean-Code---Tieng-Viet)
  * Trang web đọc trực tuyến: [https://cleancode.tinnq.com/](https://cleancode.tinnq.com/)
* Bản dịch phục vụ mục đích học tập cộng đồng; vui lòng ghi nguồn khi chia sẻ và không sử dụng cho mục đích thương mại.
