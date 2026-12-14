# PHỤ LỤC C: BẢNG THAM CHIẾU CHÉO CÁC NGUYÊN TẮC (CROSS REFERENCES OF HEURISTICS)

Bảng dưới đây tổng hợp tham chiếu chéo các "mùi" mã nguồn và nguyên tắc kinh nghiệm (*Smells and Heuristics*) xuất hiện xuyên suốt cuốn sách. Mỗi mục tham chiếu có định dạng `Chương-Trang` theo ấn bản gốc tiếng Anh (ví dụ: `16-276` tương ứng với Chương 16, trang 276).

> **Ghi chú:** Một số sai lệch nhỏ từ bản in gốc (chẳng hạn ký hiệu `??-44` ở mục `G23` hay việc số trang tham chiếu trong Chương 17 lệch nhẹ so với mục lục bản in cuối cùng) được giữ nguyên để đảm bảo trung thực 100% với nguyên bản.

## Chú thích (Comments — C)

| Heuristic ID | Tên nguyên tắc (Việt / Anh) | Trang tham chiếu trong sách gốc |
| --- | --- | --- |
| **C1** | Thông tin không phù hợp *(Inappropriate Information)* | 16-276, 16-279, 17-292 |
| **C2** | Chú thích lỗi thời *(Obsolete Comment)* | 16-279, 16-285, 16-295, 17-292 |
| **C3** | Chú thích dư thừa *(Redundant Comment)* | 16-283, 16-285, 16-288, 17-293 |
| **C4** | Chú thích viết kém *(Poorly Written Comment)* | 17-293 |
| **C5** | Mã nguồn bị chú thích hóa *(Commented-Out Code)* | 17-293 |

## Môi trường (Environment — E)

| Heuristic ID | Tên nguyên tắc (Việt / Anh) | Trang tham chiếu trong sách gốc |
| --- | --- | --- |
| **E1** | Build đòi hỏi nhiều hơn một bước *(Build Requires More Than One Step)* | 17-294 |
| **E2** | Kiểm thử đòi hỏi nhiều hơn một bước *(Tests Require More Than One Step)* | 17-294 |

## Hàm (Functions — F)

| Heuristic ID | Tên nguyên tắc (Việt / Anh) | Trang tham chiếu trong sách gốc |
| --- | --- | --- |
| **F1** | Quá nhiều đối số *(Too Many Arguments)* | 14-239, 17-295 |
| **F2** | Đối số đầu ra *(Output Arguments)* | 17-295 |
| **F3** | Đối số cờ *(Flag Arguments)* | 17-295 |
| **F4** | Hàm chết *(Dead Function)* | 14-289, 16-273, 16-285, 16-287, 16-288, 17-295 |

## Tổng quát (General — G)

| Heuristic ID | Tên nguyên tắc (Việt / Anh) | Trang tham chiếu trong sách gốc |
| --- | --- | --- |
| **G1** | Nhiều ngôn ngữ trong cùng một tệp mã nguồn *(Multiple Languages in One Source File)* | 16-276, 17-295 |
| **G2** | Hành vi hiển nhiên không được triển khai *(Obvious Behavior Is Unimplemented)* | 16-273, 16-274, 17-296 |
| **G3** | Hành vi sai lệch tại các điều kiện biên *(Incorrect Behavior at the Boundaries)* | 16-274, 17-296 |
| **G4** | Bỏ qua các cơ chế an toàn *(Overridden Safeties)* | 9-31, 16-279, 16-286, 16-291, 17-297 |
| **G5** | Lặp mã *(Duplication)* | 9-31, 16-279, 16-286, 16-291, 16-296, 17-297 |
| **G6** | Mã nguồn ở sai mức trừu tượng *(Code at Wrong Level of Abstraction)* | 6-106, 16-280, 16-283, 16-284, 16-289, 16-293, 16-294, 16-296, 17-299 |
| **G7** | Lớp cơ sở phụ thuộc vào lớp dẫn xuất *(Base Classes Depending on Their Derivatives)* | 16-281, 16-283, 17-300 |
| **G8** | Quá nhiều thông tin *(Too Much Information)* | 16-283, 17-301 |
| **G9** | Mã chết *(Dead Code)* | 16-283, 16-285, 16-286, 16-287, 17-302 |
| **G10** | Khoảng cách theo chiều dọc *(Vertical Separation)* | 5-86, 15-264, 16-276, 16-284, 17-302 |
| **G11** | Thiếu nhất quán *(Inconsistency)* | 15-264, 16-284, 16-288, 16-292, 17-302 |
| **G12** | Rối rắm, bừa bộn *(Clutter)* | 16-284, 16-285, 16-286, 16-287, 16-288, 16-295, 17-303 |
| **G13** | Liên kết nhân tạo *(Artificial Coupling)* | 16-286, 16-288, 17-303 |
| **G14** | Ghen tị tính năng *(Feature Envy)* | 16-288, 16-292, 17-304 |
| **G15** | Đối số lựa chọn *(Selector Arguments)* | 16-288, 17-305 |
| **G16** | Ý định mờ nhạt *(Obscured Intent)* | 16-289, 17-306 |
| **G17** | Đặt sai trách nhiệm *(Misplaced Responsibility)* | 16-289, 17-307, 17-312 |
| **G18** | Dùng `static` không phù hợp *(Inappropriate Static)* | 16-289, 16-290, 16-291, 17-308 |
| **G19** | Sử dụng biến giải thích *(Use Explanatory Variables)* | 16-290, 16-291, 16-292, 17-309 |
| **G20** | Tên hàm phải nói lên điều nó làm *(Function Names Should Say What They Do)* | 16-290, 17-309 |
| **G21** | Hiểu rõ thuật toán *(Understand the Algorithm)* | 16-291, 17-310 |
| **G22** | Biến phụ thuộc logic thành phụ thuộc vật lý *(Make Logical Dependencies Physical)* | 16-294, 17-322 |
| **G23** | Ưu tiên đa hình thay cho `if/else` hoặc `switch/case` *(Prefer Polymorphism to If/Else or Switch/Case)* | ??-44, 14-239, 16-295, 17-313 |
| **G24** | Tuân thủ các quy ước chuẩn *(Follow Standard Conventions)* | 16-296, 17-313 |
| **G25** | Thay thế con số kỳ diệu bằng hằng số có tên *(Replace Magic Numbers with Named Constants)* | 16-296, 17-314 |
| **G26** | Hãy chính xác *(Be Precise)* | 17-316 |
| **G27** | Ưu tiên cấu trúc hơn quy ước *(Structure over Convention)* | 17-316 |
| **G28** | Đóng gói các điều kiện *(Encapsulate Conditionals)* | 15-262, 17-317 |
| **G29** | Tránh các điều kiện phủ định *(Avoid Negative Conditionals)* | 15-262, 17-317 |
| **G30** | Mỗi hàm chỉ nên làm một việc *(Functions Should Do One Thing)* | 15-263, 17-317 |
| **G31** | Liên kết thời gian ẩn *(Hidden Temporal Couplings)* | 15-264, 17-318 |
| **G32** | Đừng tùy tiện *(Don’t Be Arbitrary)* | 15-265, 17-319 |
| **G33** | Đóng gói các điều kiện biên *(Encapsulate Boundary Conditions)* | 15-265, 15-266, 17-320 |
| **G34** | Hàm chỉ nên đi xuống một mức trừu tượng *(Functions Should Descend Only One Level of Abstraction)* | 1-40, 6-106, 17-321 |
| **G35** | Đặt dữ liệu cấu hình ở tầng cao *(Keep Configurable Data at High Levels)* | 5-90, 17-323 |
| **G36** | Tránh điều hướng bắc cầu *(Avoid Transitive Navigation)* | 6-103, 17-324 |

## Java (J)

| Heuristic ID | Tên nguyên tắc (Việt / Anh) | Trang tham chiếu trong sách gốc |
| --- | --- | --- |
| **J1** | Tránh danh sách `import` dài bằng cách dùng ký tự đại diện *(Avoid Long Import Lists by Using Wildcards)* | 16-276, 17-325 |
| **J2** | Không kế thừa hằng số *(Don’t Inherit Constants)* | 16-278, 16-285, 17-326 |
| **J3** | Hằng số hay `Enum` *(Constants versus Enums)* | 16-283, 16-285, 17-327 |

## Đặt tên (Names — N)

| Heuristic ID | Tên nguyên tắc (Việt / Anh) | Trang tham chiếu trong sách gốc |
| --- | --- | --- |
| **N1** | Chọn tên mang tính mô tả *(Choose Descriptive Names)* | 15-264, 16-277, 16-279, 16-282, 16-287, 16-288, 16-289, 16-290, 16-294, 16-296, 17-328 |
| **N2** | Chọn tên ở mức trừu tượng phù hợp *(Choose Names at the Appropriate Level of Abstraction)* | 16-277, 17-330 |
| **N3** | Dùng danh pháp tiêu chuẩn bất cứ khi nào có thể *(Use Standard Nomenclature Where Possible)* | 16-284, 16-288, 17-331 |
| **N4** | Đặt tên rõ ràng, không mơ hồ *(Unambiguous Names)* | 15-263, 16-291, 17-332 |
| **N5** | Dùng tên dài cho phạm vi rộng *(Use Long Names for Long Scopes)* | 2-26, 14-221, 15-262, 17-332 |
| **N6** | Tránh mã hóa trong tên *(Avoid Encodings)* | 15-261, 17-333 |
| **N7** | Tên phải mô tả các tác dụng phụ *(Names Should Describe Side-Effects)* | 15-263, 17-333 |

## Kiểm thử (Tests — T)

| Heuristic ID | Tên nguyên tắc (Việt / Anh) | Trang tham chiếu trong sách gốc |
| --- | --- | --- |
| **T1** | Kiểm thử chưa đủ *(Insufficient Tests)* | 16-273, 16-274, 17-334 |
| **T2** | Hãy dùng công cụ đo độ phủ! *(Use a Coverage Tool!)* | 16-273, 17-334 |
| **T3** | Đừng bỏ qua các kiểm thử đơn giản *(Don’t Skip Trivial Tests)* | 16-274, 17-334 |
| **T4** | Một bài kiểm thử bị bỏ qua là một câu hỏi về sự mơ hồ *(An Ignored Test Is a Question about an Ambiguity)* | 17-334 |
| **T5** | Kiểm thử các điều kiện biên *(Test Boundary Conditions)* | 16-274, 16-275, 17-335 |
| **T6** | Kiểm thử kỹ lưỡng xung quanh các lỗi *(Exhaustively Test Near Bugs)* | 16-275, 17-335 |
| **T7** | Quy luật thất bại hé lộ nguyên nhân *(Patterns of Failure Are Revealing)* | 16-275, 17-335 |
| **T8** | Quy luật độ phủ kiểm thử cũng hé lộ nhiều điều *(Test Coverage Patterns Can Be Revealing)* | 16-275, 17-335 |
| **T9** | Các bài kiểm thử phải chạy nhanh *(Tests Should Be Fast)* | 17-336 |
