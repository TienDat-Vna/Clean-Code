# CHƯƠNG 17: CÁC DẤU HIỆU CODE XẤU VÀ NGUYÊN TẮC KINH NGHIỆM (SMELLS AND HEURISTICS)

Trong cuốn sách tuyệt vời *Refactoring*[^1], Martin Fowler đã chỉ ra rất nhiều "Dấu hiệu Code xấu" (*Code Smells*) khác nhau. Danh sách dưới đây bao gồm nhiều dấu hiệu của Martin cùng với rất nhiều dấu hiệu do chính tôi bổ sung thêm. Nó cũng bao gồm cả những kinh nghiệm quý giá và các nguyên tắc kinh nghiệm (*heuristics*) mà tôi áp dụng trong quá trình hành nghề của mình.

Tôi đã tổng hợp danh sách này bằng cách đi qua nhiều chương trình khác nhau và tiến hành tái cấu trúc (*refactoring*) chúng. Mỗi khi thực hiện một thay đổi, tôi tự hỏi *tại sao* mình lại làm thay đổi đó rồi ghi lại lý do vào đây. Kết quả là một danh sách khá dài những điều khiến tôi cảm thấy "có mùi" khi đọc mã nguồn.

Danh sách này được thiết kế vừa để đọc từ trên xuống dưới, vừa để dùng như một tài liệu tra cứu. Có một bảng tham chiếu chéo cho từng nguyên tắc kinh nghiệm nhằm chỉ ra vị trí nó được nhắc đến trong phần còn lại của cuốn sách tại "Phụ lục C" (trang 409 trong bản gốc).

---

## Bình luận (Comments)

### C1: Thông tin không phù hợp (Inappropriate Information)

Sẽ không phù hợp nếu một bình luận chứa những thông tin vốn nên được lưu trữ trong một loại hệ thống khác, chẳng hạn như hệ thống quản lý mã nguồn (*source code control system*), hệ thống theo dõi lỗi (*issue tracking system*), hay bất kỳ hệ thống lưu trữ hồ sơ nào khác. Ví dụ, nhật ký thay đổi (*change histories*) chỉ làm tệp mã nguồn trở nên lộn xộn với hàng đống văn bản lịch sử nhàm chán. Nói chung, siêu dữ liệu (*meta-data*) như tác giả, ngày chỉnh sửa cuối cùng, mã số yêu cầu/lỗi (SPR number), v.v. không nên xuất hiện trong bình luận. Bình luận chỉ nên dành riêng cho các ghi chú kỹ thuật về mã nguồn và thiết kế.

### C2: Bình luận lỗi thời (Obsolete Comment)

Một bình luận đã trở nên cũ kỹ, không còn liên quan và không còn chính xác là một bình luận lỗi thời. Bình luận cũ đi rất nhanh. Tốt nhất là đừng viết những bình luận có nguy cơ sớm trở nên lỗi thời. Nếu bạn bắt gặp một bình luận lỗi thời, tốt nhất hãy cập nhật nó hoặc xóa bỏ nó càng nhanh càng tốt. Những bình luận lỗi thời có xu hướng trôi dạt tách rời khỏi đoạn mã mà chúng từng mô tả. Chúng trở thành những hòn đảo trôi nổi vô nghĩa và gây hiểu nhầm ngay bên trong mã nguồn.

### C3: Bình luận dư thừa (Redundant Comment)

Một bình luận là dư thừa nếu nó mô tả thứ mà bản thân mã nguồn đã tự diễn giải đầy đủ rồi. Ví dụ:

```java
i++; // increment i
```

Một ví dụ khác là đoạn Javadoc chẳng nói thêm được gì (thậm chí còn nói ít thông tin hơn) so với chữ ký của hàm (*function signature*):

```java
/**
 * @param sellRequest
 * @return
 * @throws ManagedComponentException
 */
public SellResponse beginSellItem(SellRequest sellRequest)
  throws ManagedComponentException
```

Bình luận chỉ nên nói những điều mà bản thân mã nguồn không thể tự nói ra.

### C4: Bình luận viết kém (Poorly Written Comment)

Một bình luận đã đáng viết thì cũng đáng được viết cho tử tế. Nếu bạn định viết một bình luận, hãy dành thời gian để chắc chắn rằng đó là bình luận tốt nhất mà bạn có thể viết. Hãy chọn lọc từ ngữ cẩn thận. Sử dụng đúng ngữ pháp và dấu câu. Đừng lan man. Đừng nói những điều hiển nhiên. Hãy ngắn gọn.

### C5: Mã nguồn bị chú thích hóa (Commented-Out Code)

Tôi phát điên mỗi khi nhìn thấy những đoạn mã nguồn dài dằng dặc bị biến thành bình luận. Ai mà biết nó đã cũ đến mức nào? Ai biết nó còn có ý nghĩa hay không? Vậy mà chẳng ai chịu xóa nó đi vì ai cũng cho rằng có người khác đang cần nó hoặc có kế hoạch dùng đến nó.

Đoạn mã đó nằm ì ra đó và mục nát dần, ngày càng trở nên lạc lõng theo từng ngày trôi qua. Nó gọi những hàm không còn tồn tại. Nó sử dụng những biến đã đổi tên. Nó tuân theo những quy ước đã lỗi thời từ lâu. Nó làm ô nhiễm các mô-đun chứa nó và làm xao nhãng những người cố gắng đọc hiểu mã nguồn. Mã nguồn bị chú thích hóa là một sự ghê tởm.

Khi bạn thấy mã nguồn bị chú thích hóa, *hãy xóa nó đi!* Đừng lo lắng, hệ thống quản lý mã nguồn vẫn ghi nhớ nó. Nếu ai đó thực sự cần đến nó, họ hoàn toàn có thể quay lại và lấy ra phiên bản trước đó. Đừng bao giờ dung thứ cho mã nguồn bị chú thích hóa tồn tại.

---

## Môi trường (Environment)

### E1: Biên dịch đòi hỏi nhiều hơn một bước (Build Requires More Than One Step)

Việc biên dịch (*build*) một dự án phải là một thao tác đơn lẻ, cực kỳ đơn giản. Bạn không nên phải tải về (*check out*) hàng loạt mảnh ghép nhỏ lẻ từ hệ thống quản lý mã nguồn. Bạn không nên phải chạy một chuỗi các câu lệnh bí hiểm hay các kịch bản phụ thuộc ngữ cảnh chỉ để biên dịch từng thành phần riêng lẻ. Bạn không nên phải lục tìm khắp nơi mọi tệp JAR, tệp XML nhỏ nhặt cùng các tài nguyên khác mà hệ thống yêu cầu. Bạn phải có thể tải toàn bộ hệ thống về chỉ bằng một câu lệnh đơn giản, rồi gõ thêm một câu lệnh đơn giản nữa để biên dịch nó:

```bash
svn get mySystem
cd mySystem
ant all
```

### E2: Chạy kiểm thử đòi hỏi nhiều hơn một bước (Tests Require More Than One Step)

Bạn phải có thể chạy *toàn bộ* các bài kiểm thử đơn vị (*unit tests*) chỉ bằng một câu lệnh duy nhất. Trong trường hợp tốt nhất, bạn có thể chạy tất cả bài kiểm thử bằng cách nhấn một nút duy nhất trong IDE của mình. Trong trường hợp tệ nhất, bạn vẫn phải có thể gõ một câu lệnh đơn giản duy nhất trong shell. Khả năng chạy toàn bộ kiểm thử mang tính nền tảng và quan trọng đến mức nó phải thật nhanh chóng, dễ dàng và hiển nhiên để thực hiện.

---

## Hàm (Functions)

### F1: Quá nhiều tham số (Too Many Arguments)

Hàm chỉ nên có một số lượng nhỏ tham số. Không có tham số nào là tốt nhất, tiếp theo là một, hai và ba tham số. Nhiều hơn ba tham số là điều rất đáng nghi ngại và cần tránh bằng mọi giá. (Xem mục "Tham số của hàm" / *"Function Arguments"* ở trang 40 trong bản gốc.)

### F2: Tham số đầu ra (Output Arguments)

Tham số đầu ra đi ngược lại trực giác. Người đọc kỳ vọng các tham số là dữ liệu đầu vào (*inputs*), chứ không phải đầu ra (*outputs*). Nếu hàm của bạn buộc phải thay đổi trạng thái của một thứ gì đó, hãy để nó thay đổi trạng thái của chính đối tượng mà hàm đó được gọi trên đó. (Xem mục "Tham số đầu ra" / *"Output Arguments"* ở trang 45 trong bản gốc.)

### F3: Tham số cờ (Flag Arguments)

Các tham số kiểu `boolean` tuyên bố thẳng thừng rằng hàm đang làm nhiều hơn một việc. Chúng gây khó hiểu và cần được loại bỏ. (Xem mục "Tham số cờ" / *"Flag Arguments"* ở trang 41 trong bản gốc.)

### F4: Hàm chết (Dead Function)

Những phương thức không bao giờ được gọi nên bị loại bỏ. Giữ lại mã chết là một sự lãng phí. Đừng ngại xóa hàm đó đi. Hãy nhớ rằng hệ thống quản lý mã nguồn của bạn vẫn còn lưu giữ nó.

---

## Nguyên tắc chung (General)

### G1: Nhiều ngôn ngữ trong cùng một tệp nguồn (Multiple Languages in One Source File)

Các môi trường lập trình hiện đại ngày nay cho phép nhồi nhét nhiều ngôn ngữ khác nhau vào trong cùng một tệp mã nguồn. Chẳng hạn, một tệp mã nguồn Java có thể chứa các đoạn XML, HTML, YAML, JavaDoc, tiếng Anh, JavaScript, v.v. Một ví dụ khác là một tệp JSP ngoài HTML ra còn có thể chứa Java, cú pháp thư viện thẻ (*tag library*), bình luận tiếng Anh, Javadoc, XML, JavaScript, v.v. Ở mức nhẹ nhất điều này gây rối rắm, còn tệ nhất là sự cẩu thả vô trách nhiệm.

Lý tưởng nhất là một tệp nguồn chỉ chứa duy nhất một ngôn ngữ. Trên thực tế, có lẽ chúng ta vẫn phải dùng nhiều hơn một ngôn ngữ. Nhưng chúng ta nên nỗ lực hết sức để giảm thiểu cả số lượng lẫn mức độ hiện diện của các ngôn ngữ phụ trong tệp mã nguồn của mình.

### G2: Hành vi hiển nhiên không được cài đặt (Obvious Behavior Is Unimplemented)

Tuân theo "Nguyên lý Ít gây ngạc nhiên nhất" (*The Principle of Least Surprise*)[^2], bất kỳ hàm hay lớp nào cũng cần cài đặt những hành vi mà một lập trình viên khác có thể kỳ vọng một cách hợp lý. Chẳng hạn, hãy xét một hàm chuyển đổi tên một ngày trong tuần thành một giá trị `enum` đại diện cho ngày đó:

```java
Day day = DayDate.StringToDay(String dayName);
```

Chúng ta sẽ kỳ vọng chuỗi `"Monday"` được chuyển thành `Day.MONDAY`. Chúng ta cũng kỳ vọng các cách viết tắt phổ biến được chuyển đổi tương ứng, và kỳ vọng hàm không phân biệt chữ hoa chữ thường.

Khi một hành vi hiển nhiên không được cài đặt, người đọc và người sử dụng mã nguồn không còn có thể dựa vào trực giác của họ về tên hàm nữa. Họ đánh mất niềm tin vào tác giả ban đầu và buộc phải quay lại đọc từng chi tiết bên trong mã nguồn.

### G3: Hành vi sai tại các biên (Incorrect Behavior at the Boundaries)

Nói rằng mã nguồn cần hoạt động đúng đắn nghe có vẻ hiển nhiên. Vấn đề là chúng ta hiếm khi nhận ra hành vi đúng đắn thực sự phức tạp đến nhường nào. Các lập trình viên thường viết ra những hàm mà họ nghĩ rằng sẽ chạy được, rồi tin vào trực giác của mình thay vì bỏ công chứng minh rằng mã của họ hoạt động đúng trong mọi trường hợp đặc biệt (*corner cases*) và trường hợp biên (*boundary cases*).

Không gì có thể thay thế được sự cẩn trọng thấu đáo (*due diligence*). Mọi điều kiện biên, mọi trường hợp góc khuất, mọi điểm dị biệt và ngoại lệ đều là những thứ có thể đánh bại một thuật toán trông tưởng chừng tao nhã và trực quan. *Đừng dựa vào trực giác của bạn.* Hãy tìm kiếm mọi điều kiện biên và viết bài kiểm thử cho từng điều kiện đó.

### G4: Vô hiệu hóa các cơ chế an toàn (Overridden Safeties)

Nhà máy điện hạt nhân Chernobyl đã gặp sự cố tan chảy lõi vì người quản lý nhà máy lần lượt vô hiệu hóa từng cơ chế an toàn một. Các cơ chế an toàn đó gây bất tiện cho việc tiến hành một thí nghiệm. Kết quả là thí nghiệm chẳng bao giờ hoàn thành được, và thế giới chứng kiến thảm họa hạt nhân dân sự nghiêm trọng đầu tiên.

Việc vô hiệu hóa các cơ chế an toàn luôn ẩn chứa rủi ro. Tự tay kiểm soát `serialVersionUID` đôi khi có thể cần thiết, nhưng lúc nào cũng đầy rủi ro. Tắt một số cảnh báo của trình biên dịch (hoặc tắt *toàn bộ* cảnh báo!) có thể giúp bản build thành công, nhưng đổi lại là nguy cơ rơi vào những phiên gỡ lỗi (*debugging*) bất tận. Tắt các bài kiểm thử đang thất bại rồi tự nhủ rằng bạn sẽ sửa cho chúng chạy qua sau này cũng tệ hại chẳng khác nào tự huyễn hoặc rằng thẻ tín dụng là tiền miễn phí.

### G5: Lặp mã nguồn (Duplication)

Đây là một trong những quy tắc quan trọng nhất trong cuốn sách này, và bạn cần thực hiện nó một cách cực kỳ nghiêm túc. Hầu như mọi tác giả viết về thiết kế phần mềm đều đề cập đến quy tắc này. Dave Thomas và Andy Hunt gọi đó là nguyên lý DRY (*Don't Repeat Yourself* — Đừng lặp lại chính mình)[^3]. Kent Beck đưa nó thành một trong những nguyên lý cốt lõi của Lập trình Cực đoan (*Extreme Programming*) và gọi là: "Một lần, và chỉ một lần duy nhất" (*Once, and only once*). Ron Jeffries xếp quy tắc này ở vị trí thứ hai, chỉ sau việc làm cho tất cả các bài kiểm thử đều vượt qua.

Mỗi khi bạn thấy sự trùng lặp trong mã nguồn, đó là một cơ hội bị bỏ lỡ để tạo ra sự trừu tượng hóa (*abstraction*). Đoạn mã lặp đó có thể trở thành một hàm con hoặc thậm chí là hẳn một lớp riêng biệt. Bằng cách gói gọn sự trùng lặp vào một lớp trừu tượng như vậy, bạn đang mở rộng vốn từ vựng cho ngôn ngữ thiết kế của mình. Các lập trình viên khác có thể sử dụng những thành phần trừu tượng mà bạn tạo ra. Việc lập trình trở nên nhanh hơn và ít phát sinh lỗi hơn bởi bạn đã nâng cao được mức độ trừu tượng.

Dạng trùng lặp dễ thấy nhất là khi bạn có những cụm mã giống hệt nhau, trông như thể một lập trình viên nào đó đã lạm dụng thao tác sao chép-dán lặp đi lặp lại khắp nơi. Những đoạn này cần được thay thế bằng các phương thức đơn giản.

Một dạng tinh vi hơn là các chuỗi `switch/case` hoặc `if/else` xuất hiện lặp đi lặp lại ở nhiều mô-đun khác nhau, luôn kiểm tra cùng một tập điều kiện. Chúng nên được thay thế bằng tính đa hình (*polymorphism*).

Tinh vi hơn nữa là các mô-đun có thuật toán tương tự nhau, nhưng lại không có các dòng mã giống hệt nhau. Đây vẫn là sự trùng lặp và cần được xử lý bằng cách sử dụng mẫu thiết kế **TEMPLATE METHOD**[^4] hoặc **STRATEGY**[^5].

Thực vậy, phần lớn các mẫu thiết kế (*design patterns*) xuất hiện trong mười lăm năm qua đơn giản chỉ là những cách thức đã được biết đến rộng rãi nhằm loại bỏ sự trùng lặp. Tương tự, các Dạng chuẩn Codd (*Codd Normal Forms*) cũng là chiến lược để loại bỏ sự trùng lặp trong lược đồ cơ sở dữ liệu. Bản thân lập trình hướng đối tượng (OO) là một chiến lược tổ chức mô-đun và loại bỏ sự trùng lặp. Không có gì đáng ngạc nhiên khi lập trình cấu trúc (*structured programming*) cũng vậy.

Tôi nghĩ thông điệp đã quá rõ ràng. Hãy tìm kiếm và loại bỏ sự trùng lặp ở bất cứ đâu bạn có thể.

### G6: Mã nguồn ở sai mức độ trừu tượng (Code at Wrong Level of Abstraction)

Điều quan trọng là phải tạo ra các lớp trừu tượng tách biệt những khái niệm tổng quát ở mức cao khỏi những khái niệm chi tiết ở mức thấp. Đôi khi chúng ta làm điều này bằng cách tạo ra các lớp trừu tượng (*abstract classes*) để chứa các khái niệm mức cao và các lớp dẫn xuất (*derivatives*) để chứa các khái niệm mức thấp. Khi làm vậy, ta cần đảm bảo sự phân tách này phải triệt để. Chúng ta muốn mọi khái niệm mức thấp đều nằm trong lớp dẫn xuất và mọi khái niệm mức cao đều nằm trong lớp cơ sở.

Ví dụ, các hằng số, biến hay hàm tiện ích chỉ phục vụ riêng cho phần cài đặt chi tiết không được phép xuất hiện trong lớp cơ sở. Lớp cơ sở không nên biết bất cứ điều gì về chúng.

Quy tắc này cũng áp dụng cho tệp nguồn, thành phần (*components*) và mô-đun (*modules*). Thiết kế phần mềm tốt đòi hỏi chúng ta phải phân tách các khái niệm ở những mức độ khác nhau và đặt chúng vào các đơn vị chứa khác nhau. Đôi khi các đơn vị chứa đó là lớp cơ sở và lớp dẫn xuất, đôi khi lại là tệp nguồn, mô-đun hoặc thành phần. Dù trong trường hợp nào, sự phân tách cũng phải triệt để. Chúng ta không muốn các khái niệm mức thấp và mức cao bị trộn lẫn vào nhau.

Hãy xem xét đoạn mã sau:

```java
public interface Stack {
  Object pop() throws EmptyException;
  void push(Object o) throws FullException;
  double percentFull();
  class EmptyException extends Exception {}
  class FullException extends Exception {}
}
```

Hàm `percentFull` đang nằm ở sai mức độ trừu tượng. Mặc dù có nhiều bản cài đặt của `Stack` mà khái niệm "độ đầy" hoàn toàn hợp lý, nhưng cũng có những bản cài đặt khác đơn giản là *không thể biết* chúng đã đầy bao nhiêu phần trăm. Vì vậy, hàm này nên được đặt trong một giao diện dẫn xuất như `BoundedStack`.

Có lẽ bạn đang nghĩ rằng bản cài đặt có thể cứ trả về `0` nếu ngăn xếp không có giới hạn (*boundless*). Vấn đề nằm ở chỗ không có ngăn xếp nào thực sự vô hạn cả. Bạn không thể ngăn chặn `OutOfMemoryException` bằng cách kiểm tra:

```java
stack.percentFull() < 50.0
```

Cài đặt hàm để nó trả về `0` chính là đang nói dối.

Điểm mấu chốt là bạn không thể nói dối hay lách luật để che đậy một sự trừu tượng hóa đặt sai chỗ. Cô lập các mức độ trừu tượng là một trong những việc khó nhất mà người phát triển phần mềm phải làm, và không có cách sửa nhanh nào một khi bạn đã thiết kế sai ngay từ đầu.

### G7: Lớp cơ sở phụ thuộc vào lớp dẫn xuất (Base Classes Depending on Their Derivatives)

Lý do phổ biến nhất để phân chia các khái niệm thành lớp cơ sở (*base classes*) và lớp dẫn xuất (*derivative classes*) là để các khái niệm mức cao ở lớp cơ sở có thể độc lập với các khái niệm mức thấp ở lớp dẫn xuất. Do đó, khi thấy lớp cơ sở nhắc tới tên của các lớp dẫn xuất, ta lập tức nghi ngờ có vấn đề. Nói chung, lớp cơ sở không nên biết bất cứ gì về các lớp dẫn xuất của nó.

Tất nhiên quy tắc này vẫn có ngoại lệ. Đôi khi số lượng lớp dẫn xuất là cố định nghiêm ngặt và lớp cơ sở có mã nguồn lựa chọn giữa các lớp dẫn xuất đó. Chúng ta thường thấy điều này trong các cài đặt máy trạng thái hữu hạn (*finite state machine*). Tuy nhiên, trong trường hợp đó, lớp dẫn xuất và lớp cơ sở gắn kết chặt chẽ với nhau và luôn được triển khai cùng nhau trong cùng một tệp JAR. Trong trường hợp tổng quát, chúng ta muốn có thể triển khai lớp dẫn xuất và lớp cơ sở trong các tệp JAR khác nhau.

Việc triển khai lớp dẫn xuất và lớp cơ sở trong các tệp JAR riêng biệt, đồng thời đảm bảo tệp JAR cơ sở không biết gì về nội dung bên trong tệp JAR dẫn xuất, cho phép chúng ta triển khai hệ thống thành các thành phần tách biệt và độc lập. Khi các thành phần đó bị chỉnh sửa, ta có thể triển khai lại chúng mà không cần phải triển khai lại các thành phần cơ sở. Điều này làm giảm đáng kể phạm vi ảnh hưởng của thay đổi và khiến việc bảo trì hệ thống ngoài thực tế trở nên đơn giản hơn nhiều.

### G8: Quá nhiều thông tin (Too Much Information)

Những mô-đun được định nghĩa tốt có giao diện rất nhỏ gọn, cho phép bạn làm được nhiều việc chỉ với ít thao tác. Những mô-đun được định nghĩa kém có giao diện rộng và sâu, buộc bạn phải thực hiện rất nhiều thao tác khác nhau mới hoàn thành được những việc đơn giản. Một giao diện được thiết kế tốt không phơi bày quá nhiều hàm để các thành phần khác phụ thuộc vào, nhờ vậy độ kết dính (*coupling*) ở mức thấp. Một giao diện thiết kế kém cung cấp hàng loạt hàm mà bạn buộc phải gọi, dẫn đến độ kết dính rất cao.

Các lập trình viên giỏi học cách giới hạn những gì họ phơi bày trên giao diện của các lớp và mô-đun. Một lớp có càng ít phương thức càng tốt. Một hàm biết về càng ít biến càng tốt. Một lớp có càng ít biến thực thể (*instance variables*) càng tốt.

Hãy che giấu dữ liệu của bạn. Hãy che giấu các hàm tiện ích của bạn. Hãy che giấu các hằng số và biến tạm của bạn. Đừng tạo ra những lớp có quá nhiều phương thức hay quá nhiều biến thực thể. Đừng tạo ra hàng đống biến và hàm `protected` cho các lớp con. Hãy tập trung giữ cho giao diện thật chặt chẽ và nhỏ gọn. Giữ độ kết dính ở mức thấp bằng cách giới hạn thông tin phơi bày.

### G9: Mã nguồn chết (Dead Code)

Mã nguồn chết là đoạn mã không bao giờ được thực thi. Bạn bắt gặp nó trong phần thân của một câu lệnh `if` kiểm tra điều kiện không thể xảy ra. Bạn thấy nó trong khối `catch` của một lệnh `try` không bao giờ ném ngoại lệ. Bạn thấy nó trong những phương thức tiện ích nhỏ không bao giờ được gọi, hoặc trong các nhánh `switch/case` chẳng bao giờ xảy ra.

Vấn đề của mã chết là sau một thời gian, nó bắt đầu bốc mùi. Càng cũ kỹ, mùi của nó càng nồng nặc và khó chịu hơn. Đó là vì mã chết không được cập nhật đầy đủ khi thiết kế thay đổi. Nó vẫn biên dịch được, nhưng không còn tuân theo các quy ước hay quy tắc mới nữa. Nó được viết vào một thời điểm mà hệ thống hoàn toàn khác. Khi bạn tìm thấy mã chết, hãy làm điều đúng đắn: cho nó một lễ an táng đàng hoàng. Hãy xóa nó khỏi hệ thống.

### G10: Phân tách theo chiều dọc (Vertical Separation)

Các biến và hàm nên được định nghĩa gần với nơi chúng được sử dụng. Biến cục bộ nên được khai báo ngay phía trên lần sử dụng đầu tiên và có phạm vi theo chiều dọc thật nhỏ. Chúng ta không muốn các biến cục bộ được khai báo cách nơi dùng nó hàng trăm dòng.

Các hàm `private` nên được định nghĩa ngay bên dưới lần gọi đầu tiên của chúng. Dù hàm `private` thuộc phạm vi toàn bộ lớp, chúng ta vẫn muốn giới hạn khoảng cách theo chiều dọc giữa lời gọi và phần định nghĩa. Việc tìm kiếm một hàm `private` chỉ nên đơn giản là lướt mắt xuống phía dưới từ vị trí nó được gọi lần đầu tiên.

### G11: Thiếu nhất quán (Inconsistency)

Nếu bạn làm một việc theo một cách nào đó, hãy làm tất cả các việc tương tự theo cùng một cách. Điều này quay trở lại với Nguyên lý Ít gây ngạc nhiên nhất. Hãy cẩn thận với các quy ước mà bạn lựa chọn, và một khi đã chọn, hãy cẩn trọng tiếp tục tuân theo chúng.

Nếu trong một hàm cụ thể bạn dùng tên biến `response` để lưu đối tượng `HttpServletResponse`, thì hãy dùng nhất quán tên biến đó trong các hàm khác cũng sử dụng đối tượng `HttpServletResponse`. Nếu bạn đặt tên một phương thức là `processVerificationRequest`, hãy dùng tên tương tự như `processDeletionRequest` cho các phương thức xử lý các loại yêu cầu khác.

Sự nhất quán đơn giản như thế này, khi được áp dụng bền bỉ, sẽ giúp mã nguồn trở nên dễ đọc và dễ chỉnh sửa hơn rất nhiều.

### G12: Rác mã nguồn (Clutter)

Một hàm khởi tạo mặc định (*default constructor*) không có phần cài đặt nào bên trong thì có ích gì? Thứ duy nhất nó làm là làm rác mã nguồn bằng những chi tiết vô nghĩa. Các biến không dùng đến, các hàm không bao giờ được gọi, các bình luận chẳng bổ sung thông tin gì, v.v. Tất cả những thứ đó đều là rác và cần phải loại bỏ. Hãy giữ cho tệp mã nguồn của bạn luôn sạch sẽ, ngăn nắp và không có rác.

### G13: Sự kết dính nhân tạo (Artificial Coupling)

Những thứ không phụ thuộc vào nhau thì không nên bị gắn kết một cách nhân tạo. Chẳng hạn, các `enum` dùng chung không nên được đặt bên trong các lớp mang tính đặc thù, vì làm vậy sẽ ép toàn bộ ứng dụng phải biết về những lớp đặc thù đó. Điều tương tự cũng áp dụng với các hàm `static` dùng chung nhưng lại được khai báo trong các lớp đặc thù.

Nói chung, sự kết dính nhân tạo là mối liên kết giữa hai mô-đun mà không phục vụ bất kỳ mục đích trực tiếp nào. Nó là hệ quả của việc đặt một biến, hằng số hoặc hàm vào một vị trí tạm thời thuận tay nhưng không phù hợp. Đó là sự lười biếng và cẩu thả.

Hãy dành thời gian suy nghĩ xem các hàm, hằng số và biến thực sự nên được khai báo ở đâu. Đừng chỉ ném chúng vào chỗ tiện tay nhất trước mắt rồi bỏ mặc chúng ở đó.

### G14: Đố kỵ tính năng (Feature Envy)

Đây là một trong những dấu hiệu code xấu của Martin Fowler[^6]. Các phương thức của một lớp nên quan tâm tới các biến và hàm của chính lớp mà chúng thuộc về, chứ không phải các biến và hàm của các lớp khác. Khi một phương thức sử dụng các hàm truy cập (*accessors*) và hàm thay đổi (*mutators*) của một đối tượng khác để thao tác trên dữ liệu bên trong đối tượng đó, nghĩa là nó đang *đố kỵ* phạm vi của lớp kia. Nó ước rằng mình đang nằm bên trong lớp kia để có thể truy cập trực tiếp vào các biến mà nó đang thao tác. Ví dụ:

```java
public class HourlyPayCalculator {
  public Money calculateWeeklyPay(HourlyEmployee e) {
    int tenthRate = e.getTenthRate().getPennies();
    int tenthsWorked = e.getTenthsWorked();
    int straightTime = Math.min(400, tenthsWorked);
    int overTime = Math.max(0, tenthsWorked - straightTime);
    int straightPay = straightTime * tenthRate;
    int overtimePay = (int)Math.round(overTime*tenthRate*1.5);
    return new Money(straightPay + overtimePay);
  }
}
```

Phương thức `calculateWeeklyPay` vươn tay vào bên trong đối tượng `HourlyEmployee` để lấy dữ liệu mà nó cần tính toán. Phương thức `calculateWeeklyPay` đang *đố kỵ* phạm vi của `HourlyEmployee`. Nó "ao ước" được nằm bên trong `HourlyEmployee`.

Khi mọi yếu tố khác đều ngang nhau, chúng ta muốn loại bỏ Feature Envy vì nó làm lộ các chi tiết nội bộ của một lớp sang lớp khác. Tuy nhiên, đôi khi Feature Envy lại là một "điều xấu cần thiết". Hãy xét ví dụ sau:

```java
public class HourlyEmployeeReport {
  private HourlyEmployee employee;

  public HourlyEmployeeReport(HourlyEmployee e) {
    this.employee = e;
  }

  String reportHours() {
    return String.format(
      "Name: %s\tHours:%d.%1d\n",
      employee.getName(),
      employee.getTenthsWorked()/10,
      employee.getTenthsWorked()%10);
  }
}
```

Rõ ràng, phương thức `reportHours` đang đố kỵ lớp `HourlyEmployee`. Nhưng mặt khác, chúng ta không muốn `HourlyEmployee` phải biết về định dạng của bản báo cáo. Việc chuyển chuỗi định dạng đó vào bên trong lớp `HourlyEmployee` sẽ vi phạm nhiều nguyên lý thiết kế hướng đối tượng[^7]. Nó sẽ gắn chặt `HourlyEmployee` vào định dạng báo cáo, khiến lớp này phải chịu ảnh hưởng mỗi khi định dạng báo cáo thay đổi.

### G15: Tham số chọn hành vi (Selector Arguments)

Hiếm có thứ gì tệ hại hơn một tham số `false` lơ lửng ở cuối một lời gọi hàm. Nó có nghĩa là gì? Điều gì sẽ thay đổi nếu giá trị đó là `true`? Mục đích của một tham số chọn hành vi (*selector argument*) không chỉ khó nhớ, mà mỗi tham số chọn hành vi còn gộp nhiều hàm khác nhau thành một. Tham số chọn hành vi chẳng qua chỉ là cách làm lười biếng để né tránh việc tách một hàm lớn thành nhiều hàm nhỏ hơn. Hãy xem xét:

```java
public int calculateWeeklyPay(boolean overtime) {
  int tenthRate = getTenthRate();
  int tenthsWorked = getTenthsWorked();
  int straightTime = Math.min(400, tenthsWorked);
  int overTime = Math.max(0, tenthsWorked - straightTime);
  int straightPay = straightTime * tenthRate;
  double overtimeRate = overtime ? 1.5 : 1.0 * tenthRate;
  int overtimePay = (int)Math.round(overTime*overtimeRate);
  return straightPay + overtimePay;
}
```

Bạn gọi hàm này với `true` nếu làm thêm giờ được tính lương gấp rưỡi, và gọi với `false` nếu làm thêm giờ được tính theo mức lương thông thường. Việc phải nhớ `calculateWeeklyPay(false)` có nghĩa là gì mỗi khi tình cờ bắt gặp nó đã đủ tệ rồi. Nhưng điều đáng tiếc thực sự ở một hàm như thế này là tác giả đã bỏ lỡ cơ hội viết nó theo cách sau:

```java
public int straightPay() {
  return getTenthsWorked() * getTenthRate();
}

public int overTimePay() {
  int overTimeTenths = Math.max(0, getTenthsWorked() - 400);
  int overTimePay = overTimeBonus(overTimeTenths);
  return straightPay() + overTimePay;
}

private int overTimeBonus(int overTimeTenths) {
  double bonus = 0.5 * getTenthRate() * overTimeTenths;
  return (int) Math.round(bonus);
}
```

Tất nhiên, tham số chọn hành vi không nhất thiết phải là kiểu `boolean`. Chúng có thể là `enum`, số nguyên (`int`), hoặc bất kỳ kiểu tham số nào khác dùng để chọn nhánh hành vi của hàm. Nói chung, có nhiều hàm riêng biệt vẫn tốt hơn là truyền một mã lựa chọn vào một hàm để chọn hành vi.

### G16: Ý định bị che khuất (Obscured Intent)

Chúng ta muốn mã nguồn có tính biểu đạt cao nhất có thể. Những biểu thức nối dài lê thê, ký pháp Hungary (*Hungarian notation*) và các con số ma thuật (*magic numbers*) đều che khuất ý định của tác giả. Ví dụ, đây là cách hàm `overTimePay` có thể đã trông như thế nào nếu bị viết kém:

```java
public int m_otCalc() {
  return iThsWkd * iThsRte +
    (int) Math.round(0.5 * iThsRte *
      Math.max(0, iThsWkd - 400)
    );
}
```

Dù trông có vẻ ngắn gọn và súc tích, đoạn mã này gần như bất khả xâm phạm đối với người đọc. Rất đáng để dành thời gian làm cho ý định của mã nguồn trở nên rõ ràng trước mắt người đọc.

### G17: Đặt sai trách nhiệm (Misplaced Responsibility)

Một trong những quyết định quan trọng nhất mà lập trình viên phải đưa ra là đặt mã nguồn ở đâu. Chẳng hạn, hằng số `PI` nên nằm ở đâu? Nó nên nằm trong lớp `Math`? Có lẽ nó thuộc về lớp `Trigonometry`? Hay trong lớp `Circle`?

Nguyên lý Ít gây ngạc nhiên nhất phát huy vai trò ở đây. Mã nguồn nên được đặt ở nơi mà người đọc kỳ vọng một cách tự nhiên rằng nó sẽ ở đó. Hằng số `PI` nên nằm cùng nơi khai báo các hàm lượng giác. Hằng số `OVERTIME_RATE` nên được khai báo trong lớp `HourlyPayCalculator`.

Đôi khi chúng ta tỏ ra "khôn lỏi" về việc đặt một chức năng nào đó ở đâu. Chúng ta đặt nó vào một hàm thuận tiện cho bản thân mình, nhưng lại không trực quan đối với người đọc. Ví dụ, giả sử ta cần in một báo cáo về tổng số giờ làm việc của nhân viên. Chúng ta có thể cộng dồn số giờ đó ngay trong đoạn mã in báo cáo, hoặc cố gắng duy trì một tổng tích lũy (*running total*) ngay trong đoạn mã tiếp nhận thẻ chấm công (*time cards*).

Một cách để đưa ra quyết định này là nhìn vào tên của các hàm. Giả sử mô-đun báo cáo có hàm tên là `getTotalHours`. Giả sử mô-đun tiếp nhận thẻ chấm công có hàm `saveTimeCard`. Xét theo tên gọi, hàm nào trong hai hàm này hàm ý rằng nó tính tổng số giờ? Câu trả lời hẳn là quá hiển nhiên.

Rõ ràng, đôi khi vì lý do hiệu năng mà tổng số giờ cần được tính ngay khi tiếp nhận thẻ chấm công thay vì đợi lúc in báo cáo. Điều đó hoàn toàn ổn, nhưng tên các hàm cần phản ánh điều này. Chẳng hạn, nên có một hàm `computeRunningTotalOfHours` trong mô-đun thẻ chấm công.

### G18: Dùng static không phù hợp (Inappropriate Static)

`Math.max(double a, double b)` là một phương thức `static` tốt. Nó không thao tác trên một thực thể đơn lẻ nào; quả thật sẽ rất ngớ ngẩn nếu phải viết `new Math().max(a,b)` hay thậm chí `a.max(b)`. Toàn bộ dữ liệu mà `max` sử dụng đều đến từ hai tham số của nó, chứ không phải từ bất kỳ đối tượng "chủ sở hữu" nào. Quan trọng hơn, hầu như *không có khả năng nào* khiến chúng ta muốn `Math.max` mang tính đa hình (*polymorphic*).

Tuy nhiên, đôi khi chúng ta lại viết các hàm `static` đáng lẽ không nên là `static`. Chẳng hạn, hãy xét:

```java
HourlyPayCalculator.calculatePay(employee, overtimeRate);
```

Thoạt nhìn đây có vẻ là một hàm `static` hợp lý. Nó không thao tác trên một đối tượng cụ thể nào và lấy toàn bộ dữ liệu từ các tham số của nó. Tuy vậy, có khả năng rất hợp lý là ta sẽ muốn hàm này có tính đa hình. Ta có thể muốn cài đặt nhiều thuật toán tính lương theo giờ khác nhau, ví dụ như `OvertimeHourlyPayCalculator` và `StraightTimeHourlyPayCalculator`. Vì vậy, trong trường hợp này, hàm không nên là `static`. Nó nên là một phương thức thành viên không phải `static` của `Employee`.

Nói chung, bạn nên ưu tiên phương thức không `static` (*nonstatic*) hơn phương thức `static`. Khi còn nghi ngờ, hãy viết hàm dưới dạng `nonstatic`. Nếu bạn thực sự muốn một hàm là `static`, hãy chắc chắn rằng không có khả năng nào bạn sẽ muốn nó hoạt động theo cơ chế đa hình.

### G19: Sử dụng biến giải thích (Use Explanatory Variables)

Kent Beck đã viết về điều này trong cuốn sách tuyệt vời *Smalltalk Best Practice Patterns*[^8] và gần đây hơn một lần nữa trong cuốn sách cũng tuyệt vời không kém là *Implementation Patterns*[^9]. Một trong những cách mạnh mẽ nhất để làm cho chương trình dễ đọc là chia nhỏ các phép tính thành các giá trị trung gian và lưu chúng trong những biến có tên gọi giàu ý nghĩa.

Hãy xem ví dụ sau từ FitNesse:

```java
Matcher match = headerPattern.matcher(line);
if(match.find())
{
  String key = match.group(1);
  String value = match.group(2);
  headers.put(key.toLowerCase(), value);
}
```

Việc sử dụng đơn giản các biến giải thích giúp làm rõ ngay lập tức rằng nhóm khớp đầu tiên là `key`, còn nhóm khớp thứ hai là `value`.

Rất khó để làm quá tay kỹ thuật này. Có nhiều biến giải thích nhìn chung vẫn tốt hơn là quá ít. Thật đáng kinh ngạc khi một mô-đun tối nghĩa bỗng trở nên trong suốt chỉ bằng cách tách các phép tính ra thành những giá trị trung gian được đặt tên rõ ràng.

### G20: Tên hàm nên nói rõ điều nó làm (Function Names Should Say What They Do)

Hãy nhìn vào dòng mã sau:

```java
Date newDate = date.add(5);
```

Bạn sẽ kỳ vọng hàm này cộng thêm 5 ngày vào `date`? Hay là 5 tuần, hay 5 giờ? Đối tượng `date` ban đầu có bị thay đổi hay hàm chỉ trả về một đối tượng `Date` mới mà không làm thay đổi đối tượng cũ? Bạn không thể biết hàm làm gì chỉ bằng cách nhìn vào lời gọi đó.

Nếu hàm cộng thêm 5 ngày vào ngày hiện tại và thay đổi chính đối tượng `date`, nó nên được đặt tên là `addDaysTo` hoặc `increaseByDays`. Ngược lại, nếu hàm trả về một ngày mới muộn hơn 5 ngày mà không làm thay đổi đối tượng `date`, nó nên được gọi là `daysLater` hoặc `daysSince`.

Nếu bạn phải xem phần cài đặt (hoặc tài liệu) của hàm mới biết nó làm gì, bạn nên cố tìm một cái tên tốt hơn hoặc sắp xếp lại chức năng để đặt nó vào những hàm có tên rõ nghĩa hơn.

### G21: Hiểu rõ thuật toán (Understand the Algorithm)

Rất nhiều đoạn mã kỳ quặc được viết ra bởi vì người lập trình không chịu dành thời gian để thực sự hiểu thuật toán. Họ làm cho một thứ gì đó chạy được bằng cách nhồi nhét đủ loại câu lệnh `if` và biến cờ, mà không thực sự dừng lại để xem xét điều gì đang diễn ra bên dưới.

Lập trình thường là một quá trình khám phá. Bạn *nghĩ* mình đã biết đúng thuật toán cho một bài toán, nhưng rồi bạn lại loay hoay chỉnh sửa, chọc ngoáy và vá víu nó cho đến khi nó "chạy được". Làm sao bạn biết nó "chạy được"? Vì nó vượt qua những trường hợp kiểm thử mà bạn nghĩ ra.

Không có gì sai với cách tiếp cận này. Quả thực, thường thì đó là cách duy nhất để khiến một hàm làm đúng điều bạn muốn. Tuy nhiên, dừng lại ở chữ "chạy được" trong dấu ngoặc kép là chưa đủ.

Trước khi coi rằng mình đã hoàn thành một hàm, hãy đảm bảo bạn *hiểu rõ nó hoạt động như thế nào*[^10]. Việc nó vượt qua mọi bài kiểm thử vẫn chưa đủ tốt. Bạn phải *biết chắc chắn* rằng giải pháp đó là đúng đắn.

Thường thì cách tốt nhất để đạt được sự am hiểu này là tái cấu trúc hàm đó cho đến khi nó sạch sẽ và giàu tính biểu đạt đến mức cách thức hoạt động của nó trở nên hiển nhiên.

### G22: Biến phụ thuộc logic thành phụ thuộc vật lý (Make Logical Dependencies Physical)

Nếu một mô-đun phụ thuộc vào một mô-đun khác, sự phụ thuộc đó phải mang tính vật lý (*physical*), chứ không chỉ mang tính logic (*logical*). Mô-đun phụ thuộc không nên tự đưa ra các giả định (nói cách khác là phụ thuộc logic) về mô-đun mà nó phụ thuộc vào. Thay vào đó, nó nên yêu cầu tường minh mô-đun kia cung cấp mọi thông tin mà nó cần.

Chẳng hạn, hãy tưởng tượng bạn đang viết một hàm in báo cáo dạng văn bản thuần về số giờ làm việc của nhân viên. Một lớp tên là `HourlyReporter` thu thập toàn bộ dữ liệu thành dạng thuận tiện rồi truyền sang cho `HourlyReportFormatter` để in ra (xem Đoạn mã 17-1).

**Đoạn mã 17-1 (Listing 17-1):** `HourlyReporter.java`

```java
public class HourlyReporter {
  private HourlyReportFormatter formatter;
  private List<LineItem> page;
  private final int PAGE_SIZE = 55;

  public HourlyReporter(HourlyReportFormatter formatter) {
    this.formatter = formatter;
    page = new ArrayList<LineItem>();
  }

  public void generateReport(List<HourlyEmployee> employees) {
    for (HourlyEmployee e : employees) {
      addLineItemToPage(e);
      if (page.size() == PAGE_SIZE)
        printAndClearItemList();
    }
    if (page.size() > 0)
      printAndClearItemList();
  }

  private void printAndClearItemList() {
    formatter.format(page);
    page.clear();
  }

  private void addLineItemToPage(HourlyEmployee e) {
    LineItem item = new LineItem();
    item.name = e.getName();
    item.hours = e.getTenthsWorked() / 10;
    item.tenths = e.getTenthsWorked() % 10;
    page.add(item);
  }

  public class LineItem {
    public String name;
    public int hours;
    public int tenths;
  }
}
```

Đoạn mã này có một sự phụ thuộc logic chưa được vật lý hóa. Bạn có nhận ra không? Đó chính là hằng số `PAGE_SIZE`. Tại sao `HourlyReporter` lại phải biết kích thước trang in? Kích thước trang phải là trách nhiệm của `HourlyReportFormatter`.

Việc `PAGE_SIZE` được khai báo trong `HourlyReporter` thể hiện một sự đặt sai trách nhiệm `[G17]`, khiến `HourlyReporter` tự giả định rằng nó biết kích thước trang nên là bao nhiêu. Một giả định như vậy chính là phụ thuộc logic. `HourlyReporter` phụ thuộc ngầm vào việc `HourlyReportFormatter` có thể xử lý được kích thước trang là `55`. Nếu có một bản cài đặt nào đó của `HourlyReportFormatter` không thể xử lý kích thước đó, lỗi sẽ xảy ra.

Chúng ta có thể vật lý hóa sự phụ thuộc này bằng cách tạo một phương thức mới trong `HourlyReportFormatter` có tên là `getMaxPageSize()`. Khi đó `HourlyReporter` sẽ gọi hàm này thay vì dùng hằng số `PAGE_SIZE`.

### G23: Ưu tiên đa hình hơn If/Else hoặc Switch/Case (Prefer Polymorphism to If/Else or Switch/Case)

Lời khuyên này nghe có vẻ lạ nếu đặt cạnh chủ đề của Chương 6. Xét cho cùng, ở chương đó tôi đã chỉ ra rằng các câu lệnh `switch` có thể phù hợp tại những phần của hệ thống nơi việc thêm hàm mới có khả năng xảy ra cao hơn việc thêm kiểu dữ liệu mới.

Thứ nhất, đa số mọi người dùng câu lệnh `switch` vì đó là giải pháp thô sơ dễ nghĩ ra nhất, chứ không phải vì nó là giải pháp đúng cho tình huống đó. Do vậy, nguyên tắc kinh nghiệm này ở đây để nhắc nhở chúng ta hãy cân nhắc tính đa hình trước khi dùng `switch`.

Thứ hai, những trường hợp mà tập hàm biến động nhiều hơn tập kiểu dữ liệu là tương đối hiếm. Vì thế, mọi câu lệnh `switch` đều nên bị đặt dưới sự nghi ngờ.

Tôi áp dụng quy tắc **"MỘT SWITCH DUY NHẤT" (*ONE SWITCH*)** như sau: Không được có nhiều hơn một câu lệnh `switch` cho một loại lựa chọn cụ thể. Các nhánh `case` trong câu lệnh `switch` duy nhất đó phải tạo ra các đối tượng đa hình để thay thế cho tất cả những câu lệnh `switch` tương tự khác trong phần còn lại của hệ thống.

### G24: Tuân thủ các quy ước chuẩn (Follow Standard Conventions)

Mỗi nhóm phát triển nên tuân thủ một bộ chuẩn lập trình (*coding standard*) dựa trên những chuẩn mực phổ biến trong ngành. Bộ chuẩn này nên quy định rõ những thứ như vị trí khai báo biến thực thể; cách đặt tên lớp, phương thức và biến; vị trí đặt dấu ngoặc nhọn; v.v. Nhóm không cần đến một tài liệu dài dòng để mô tả các quy ước này bởi chính mã nguồn của họ đã là những ví dụ sống động.

Mọi thành viên trong nhóm đều phải tuân theo các quy ước này. Điều đó đòi hỏi mỗi thành viên phải đủ trưởng thành để nhận ra rằng việc đặt dấu ngoặc nhọn ở đâu chẳng quan trọng một chút nào miễn là cả nhóm cùng đồng thuận đặt nó ở cùng một chỗ.

Nếu bạn muốn biết tôi tuân theo những quy ước nào, bạn có thể xem trong phần mã đã tái cấu trúc từ Đoạn mã B-7 (trang 394 trong bản gốc) cho đến Đoạn mã B-14.

### G25: Thay thế các con số ma thuật bằng hằng số có tên (Replace Magic Numbers with Named Constants)

Đây có lẽ là một trong những quy tắc lâu đời nhất trong ngành phát triển phần mềm. Tôi nhớ mình từng đọc nó vào cuối thập niên 1960 trong các sách hướng dẫn nhập môn COBOL, FORTRAN và PL/1. Nhìn chung, để các con số trần (*raw numbers*) xuất hiện trực tiếp trong mã nguồn là một ý tưởng tồi. Bạn nên ẩn chúng đằng sau những hằng số được đặt tên rõ ràng.

Chẳng hạn, con số `86,400` nên được ẩn đằng sau hằng số `SECONDS_PER_DAY`. Nếu bạn đang in 55 dòng mỗi trang, con số `55` nên được ẩn đằng sau hằng số `LINES_PER_PAGE`.

Một số hằng số rất dễ nhận diện đến mức không nhất thiết lúc nào cũng cần một hằng số có tên để che giấu, miễn là chúng được dùng trong những đoạn mã cực kỳ dễ hiểu. Ví dụ:

```java
double milesWalked = feetWalked/5280.0;
int dailyPay = hourlyRate * 8;
double circumference = radius * Math.PI * 2;
```

Chúng ta có thực sự cần các hằng số `FEET_PER_MILE`, `WORK_HOURS_PER_DAY`, và `TWO` trong các ví dụ trên không? Rõ ràng trường hợp cuối cùng thật nực cười. Có những công thức mà các hằng số viết thẳng thành số trần lại hay hơn. Bạn có thể tranh luận về trường hợp `WORK_HOURS_PER_DAY` vì luật pháp hoặc quy ước có thể thay đổi. Mặt khác, công thức đó đọc tự nhiên với con số `8` đến mức tôi ngần ngại không muốn bắt người đọc phải gánh thêm 17 ký tự nữa. Còn trong trường hợp `FEET_PER_MILE`, con số `5280` quá nổi tiếng và quá đặc trưng đến nỗi người đọc vẫn nhận ra ngay cả khi nó đứng trơ trọi trên một trang giấy không có ngữ cảnh đi kèm.

Những hằng số như `3.141592653589793` cũng rất quen thuộc và dễ nhận biết. Tuy nhiên, khả năng gõ nhầm lại quá lớn nếu để trần. Mỗi khi ai đó thấy `3.1415927535890793`, họ biết ngay đó là π, nên họ bỏ qua không kiểm tra kỹ. (Bạn có phát hiện ra lỗi sai một chữ số đó không?) Chúng ta cũng không muốn mọi người dùng lúc thì `3.14`, lúc thì `3.14159`, lúc lại `3.142`, v.v. Do đó, thật tốt khi `Math.PI` đã được định nghĩa sẵn cho chúng ta.

Thuật ngữ "Con số ma thuật" (*Magic Number*) không chỉ áp dụng cho các con số. Nó áp dụng cho bất kỳ token nào mang một giá trị không tự giải thích được ý nghĩa của chính nó. Ví dụ:

```java
assertEquals(7777, Employee.find("John Doe").employeeNumber());
```

Có hai con số ma thuật trong câu khẳng định (*assertion*) này. Con số đầu tiên hiển nhiên là `7777`, dù ý nghĩa của nó không hề rõ ràng. "Con số ma thuật" thứ hai là `"John Doe"`, và một lần nữa ý định của nó không hề rõ ràng.

Hóa ra `"John Doe"` là tên của nhân viên mã số `#7777` trong một cơ sở dữ liệu kiểm thử nổi tiếng do nhóm chúng tôi tạo ra. Mọi người trong nhóm đều biết rằng khi kết nối tới cơ sở dữ liệu này, trong đó đã có sẵn vài nhân viên với các giá trị và thuộc tính cố định. Hóa ra `"John Doe"` còn đại diện cho nhân viên làm công theo giờ duy nhất trong cơ sở dữ liệu kiểm thử đó. Vì vậy, bài kiểm thử này thực sự nên được viết là:

```java
assertEquals(
  HOURLY_EMPLOYEE_ID,
  Employee.find(HOURLY_EMPLOYEE_NAME).employeeNumber());
```

### G26: Hãy chính xác (Be Precise)

Kỳ vọng rằng kết quả khớp đầu tiên là kết quả khớp duy nhất của một truy vấn có lẽ là quá ngây thơ. Dùng số dấu phẩy động (*floating point numbers*) để biểu diễn tiền tệ gần như là một tội ác. Tránh dùng khóa (*locks*) và/hoặc quản lý giao dịch (*transaction management*) chỉ vì bạn nghĩ khả năng cập nhật đồng thời ít xảy ra thì ít nhất cũng là sự lười biếng. Khai báo một biến là `ArrayList` trong khi chỉ cần `List` là quá gò bó. Để mặc định mọi biến là `protected` lại là chưa đủ chặt chẽ.

Khi bạn đưa ra một quyết định trong mã nguồn, hãy đảm bảo bạn đưa ra nó một cách chính xác. Hãy biết rõ lý do vì sao bạn chọn như vậy và bạn sẽ xử lý các ngoại lệ ra sao. Đừng cẩu thả với độ chính xác trong các quyết định của mình. Nếu bạn gọi một hàm có thể trả về `null`, hãy chắc chắn bạn kiểm tra `null`. Nếu bạn truy vấn thứ mà bạn nghĩ là bản ghi duy nhất trong cơ sở dữ liệu, hãy chắc chắn mã nguồn có kiểm tra để khẳng định không có bản ghi nào khác. Nếu bạn phải xử lý tiền tệ, hãy dùng số nguyên[^11] và xử lý làm tròn cho đúng đắn. Nếu có khả năng xảy ra cập nhật đồng thời, hãy chắc chắn bạn cài đặt một cơ chế khóa nào đó.

Sự mơ hồ và thiếu chính xác trong mã nguồn đều xuất phát từ sự bất đồng quan điểm hoặc sự lười biếng. Dù là nguyên nhân nào, chúng cũng cần phải được loại bỏ.

### G27: Ưu tiên cấu trúc hơn quy ước (Structure over Convention)

Hãy cưỡng chế các quyết định thiết kế bằng cấu trúc thay vì chỉ bằng quy ước. Quy ước đặt tên là điều tốt, nhưng chúng kém xa các cấu trúc có khả năng ép buộc sự tuân thủ. Ví dụ, câu lệnh `switch/case` kết hợp với các `enum` đặt tên đẹp vẫn thua kém so với các lớp cơ sở có các phương thức trừu tượng (*abstract methods*). Không ai bị bắt buộc phải cài đặt câu lệnh `switch/case` theo cùng một cách ở mọi nơi; nhưng các lớp cơ sở sẽ ép buộc mọi lớp cụ thể (*concrete classes*) phải cài đặt đầy đủ tất cả các phương thức trừu tượng.

### G28: Đóng gói các biểu thức điều kiện (Encapsulate Conditionals)

Logic Boolean vốn đã đủ khó hiểu ngay cả khi không phải đọc nó lồng bên trong ngữ cảnh của câu lệnh `if` hay `while`. Hãy tách ra thành các hàm giải thích rõ ý định của biểu thức điều kiện.

Ví dụ:

```java
if (shouldBeDeleted(timer))
```

tốt hơn nhiều so với:

```java
if (timer.hasExpired() && !timer.isRecurrent())
```

### G29: Tránh các điều kiện phủ định (Avoid Negative Conditionals)

Các biểu thức phủ định bao giờ cũng hơi khó hiểu hơn so với biểu thức khẳng định. Vì vậy, bất cứ khi nào có thể, điều kiện nên được diễn đạt dưới dạng khẳng định. Ví dụ:

```java
if (buffer.shouldCompact())
```

tốt hơn so với:

```java
if (!buffer.shouldNotCompact())
```

### G30: Hàm chỉ nên làm một việc (Functions Should Do One Thing)

Người ta thường bị cám dỗ tạo ra những hàm gồm nhiều phân đoạn thực hiện một chuỗi các thao tác khác nhau. Những hàm kiểu này làm nhiều hơn *một việc*, và nên được chuyển đổi thành nhiều hàm nhỏ hơn, trong đó mỗi hàm chỉ làm đúng một việc.

Ví dụ:

```java
public void pay() {
  for (Employee e : employees) {
    if (e.isPayday()) {
      Money pay = e.calculatePay();
      e.deliverPay(pay);
    }
  }
}
```

Đoạn mã này đang làm ba việc: nó duyệt qua tất cả các nhân viên, kiểm tra xem từng nhân viên có đến kỳ nhận lương không, và sau đó trả lương cho nhân viên đó. Đoạn mã này sẽ tốt hơn nếu được viết thành:

```java
public void pay() {
  for (Employee e : employees)
    payIfNecessary(e);
}

private void payIfNecessary(Employee e) {
  if (e.isPayday())
    calculateAndDeliverPay(e);
}

private void calculateAndDeliverPay(Employee e) {
  Money pay = e.calculatePay();
  e.deliverPay(pay);
}
```

Mỗi hàm ở trên đều chỉ làm đúng một việc. (Xem mục "Chỉ làm một việc" / *"Do One Thing"* ở trang 35 trong bản gốc.)

### G31: Sự kết dính ẩn theo thời gian (Hidden Temporal Couplings)

Sự kết dính theo thời gian (*temporal couplings*) thường là điều không thể tránh khỏi, nhưng bạn không nên che giấu nó. Hãy thiết kế cấu trúc tham số của các hàm sao cho thứ tự cần gọi chúng trở nên hiển nhiên. Hãy xét ví dụ sau:

```java
public class MoogDiver {
  Gradient gradient;
  List<Spline> splines;

  public void dive(String reason) {
    saturateGradient();
    reticulateSplines();
    diveForMoog(reason);
  }
  ...
}
```

Thứ tự của ba hàm này rất quan trọng. Bạn phải gọi `saturateGradient` trước khi có thể gọi `reticulateSplines`, và chỉ sau đó mới có thể gọi `diveForMoog`. Đáng tiếc là mã nguồn không hề cưỡng chế sự phụ thuộc theo thời gian này. Một lập trình viên khác hoàn toàn có thể gọi `reticulateSplines` trước khi `saturateGradient` được gọi, dẫn tới lỗi `UnsaturatedGradientException`. Một giải pháp tốt hơn là:

```java
public class MoogDiver {
  Gradient gradient;
  List<Spline> splines;

  public void dive(String reason) {
    Gradient gradient = saturateGradient();
    List<Spline> splines = reticulateSplines(gradient);
    diveForMoog(splines, reason);
  }
  ...
}
```

Cách này phơi bày rõ sự kết dính theo thời gian bằng cách tạo ra một chuỗi chuyền tay (*bucket brigade*). Mỗi hàm tạo ra một kết quả mà hàm tiếp theo cần đến, vì vậy không có cách hợp lý nào để gọi sai thứ tự của chúng.

Bạn có thể phàn nàn rằng cách này làm tăng độ phức tạp của các hàm, và bạn nói đúng. Nhưng độ phức tạp cú pháp tăng thêm đó đã phơi bày đúng độ phức tạp thực sự về mặt thời gian của bài toán.

Lưu ý rằng tôi vẫn giữ lại các biến thực thể (*instance variables*). Tôi giả định chúng vẫn cần thiết cho các phương thức `private` khác trong lớp. Dù vậy, tôi vẫn muốn có các tham số kia để khiến sự kết dính theo thời gian trở nên tường minh.

### G32: Đừng tùy tiện (Don't Be Arbitrary)

Hãy luôn có lý do cho cách bạn tổ chức cấu trúc mã nguồn, và đảm bảo lý do đó được truyền tải qua chính cấu trúc của mã nguồn. Nếu một cấu trúc trông có vẻ tùy tiện, người khác sẽ cảm thấy mình có quyền tùy ý thay đổi nó. Nếu một cấu trúc xuất hiện nhất quán xuyên suốt hệ thống, người khác sẽ sử dụng nó và gìn giữ quy ước đó. Chẳng hạn, gần đây khi tôi hợp nhất (*merge*) các thay đổi vào FitNesse, tôi phát hiện một lập trình viên đã viết như sau:

```java
public class AliasLinkWidget extends ParentWidget
{
  public static class VariableExpandingWidgetRoot {
    ...
  ...
}
```

Vấn đề của đoạn mã này là `VariableExpandingWidgetRoot` chẳng có lý do gì phải nằm trong phạm vi của `AliasLinkWidget`. Hơn nữa, nhiều lớp không liên quan khác lại đang sử dụng `AliasLinkWidget.VariableExpandingWidgetRoot`. Những lớp đó hoàn toàn không cần biết gì về `AliasLinkWidget`.

Có lẽ người lập trình viên đã ném `VariableExpandingWidgetRoot` vào trong `AliasWidget` chỉ cho tiện tay, hoặc có lẽ anh ta tưởng nó thực sự cần nằm trong phạm vi `AliasWidget`. Dù lý do là gì, kết quả cuối cùng lại trở nên tùy tiện. Các lớp `public` không phải là lớp tiện ích riêng của một lớp khác thì không nên được đặt lồng bên trong một lớp khác. Quy ước chuẩn là đặt chúng ở dạng `public` tại cấp cao nhất (*top level*) trong package của chúng.

### G33: Đóng gói các điều kiện biên (Encapsulate Boundary Conditions)

Các điều kiện biên rất khó theo dõi. Hãy gom việc xử lý chúng vào một nơi duy nhất. Đừng để chúng rò rỉ khắp nơi trong mã nguồn. Chúng ta không muốn hàng loạt phép `+1` và `-1` nằm rải rác khắp chốn. Hãy xem ví dụ đơn giản sau từ FIT:

```java
if(level + 1 < tags.length)
{
  parts = new Parse(body, tags, level + 1, offset + endTag);
  body = null;
}
```

Hãy để ý rằng `level + 1` xuất hiện hai lần. Đây là một điều kiện biên nên được đóng gói vào trong một biến có tên như `nextLevel`:

```java
int nextLevel = level + 1;
if(nextLevel < tags.length)
{
  parts = new Parse(body, tags, nextLevel, offset + endTag);
  body = null;
}
```

### G34: Hàm chỉ nên hạ xuống một mức trừu tượng (Functions Should Descend Only One Level of Abstraction)

Mọi câu lệnh bên trong một hàm đều nên được viết ở cùng một mức độ trừu tượng, và mức này chỉ nên thấp hơn đúng một bậc so với thao tác được mô tả bởi tên của hàm. Đây có lẽ là nguyên tắc kinh nghiệm khó diễn giải và khó tuân thủ nhất trong danh sách này. Dù ý tưởng rất rõ ràng, con người lại quá giỏi trong việc trộn lẫn các mức độ trừu tượng một cách vô thức. Hãy xét ví dụ sau lấy từ FitNesse:

```java
public String render() throws Exception
{
  StringBuffer html = new StringBuffer("<hr");
  if(size > 0)
    html.append(" size=\"").append(size + 1).append("\"");
  html.append(">");
  return html.toString();
}
```

Chỉ cần nhìn qua một lát là bạn sẽ hiểu chuyện gì đang diễn ra. Hàm này xây dựng thẻ HTML vẽ một đường kẻ ngang chạy ngang trang. Độ dày của đường kẻ đó được chỉ định trong biến `size`.

Bây giờ hãy nhìn lại kỹ hơn. Phương thức này đang trộn lẫn ít nhất hai mức độ trừu tượng. Mức thứ nhất là khái niệm một đường kẻ ngang có kích thước (*size*). Mức thứ hai là bản thân cú pháp của thẻ `HR`. Đoạn mã này đến từ mô-đun `HruleWidget` trong FitNesse. Mô-đun này phát hiện một hàng gồm bốn dấu gạch ngang trở lên và chuyển đổi nó thành thẻ `HR` tương ứng. Càng nhiều dấu gạch ngang, kích thước càng lớn.

Tôi đã tái cấu trúc đoạn mã này như sau. Lưu ý rằng tôi đã đổi tên trường `size` để phản ánh đúng mục đích thực sự của nó: nó lưu trữ số lượng dấu gạch ngang dư thêm (*extra dashes*).

```java
public String render() throws Exception
{
  HtmlTag hr = new HtmlTag("hr");
  if (extraDashes > 0)
    hr.addAttribute("size", hrSize(extraDashes));
  return hr.html();
}

private String hrSize(int height)
{
  int hrSize = height + 1;
  return String.format("%d", hrSize);
}
```

Thay đổi này tách biệt hai mức độ trừu tượng rất gọn gàng. Hàm `render` đơn giản chỉ tạo ra một thẻ `HR`, mà không cần biết bất cứ gì về cú pháp HTML của thẻ đó. Mô-đun `HtmlTag` sẽ lo liệu toàn bộ các vấn đề cú pháp rắc rối.

Thực tế, nhờ thực hiện thay đổi này mà tôi đã phát hiện ra một lỗi tinh vi. Đoạn mã ban đầu không thêm dấu gạch chéo đóng vào thẻ `HR` theo chuẩn XHTML (nói cách khác, nó sinh ra `<hr>` thay vì `<hr/>`). Mô-đun `HtmlTag` đã được cập nhật để tuân thủ chuẩn XHTML từ rất lâu trước đó.

Tách biệt các mức độ trừu tượng là một trong những nhiệm vụ quan trọng nhất của việc tái cấu trúc, và cũng là một trong những việc khó làm tốt nhất. Để làm ví dụ, hãy nhìn đoạn mã bên dưới. Đây là lần thử đầu tiên của tôi khi tách các mức độ trừu tượng trong phương thức `HruleWidget.render`:

```java
public String render() throws Exception
{
  HtmlTag hr = new HtmlTag("hr");
  if (size > 0) {
    hr.addAttribute("size", ""+(size+1));
  }
  return hr.html();
}
```

Mục tiêu của tôi tại thời điểm đó là tạo ra sự tách biệt cần thiết và khiến các bài kiểm thử vượt qua. Tôi đã đạt được mục tiêu đó một cách dễ dàng, nhưng kết quả thu được lại là một hàm *vẫn còn* trộn lẫn các mức độ trừu tượng. Trong trường hợp này, hai mức độ bị trộn lẫn là việc xây dựng thẻ `HR` và việc diễn giải cũng như định dạng biến `size`. Điều này cho thấy rằng khi bạn tách một hàm theo các ranh giới trừu tượng, bạn thường sẽ phát hiện ra thêm những ranh giới trừu tượng mới vốn trước đó bị che khuất bởi cấu trúc cũ.

### G35: Giữ dữ liệu cấu hình ở các tầng cao (Keep Configurable Data at High Levels)

Nếu bạn có một hằng số chẳng hạn như giá trị mặc định hoặc giá trị cấu hình vốn được biết đến và kỳ vọng ở mức độ trừu tượng cao, đừng chôn vùi nó trong một hàm mức thấp. Hãy phơi bày nó dưới dạng một tham số truyền vào hàm mức thấp đó từ hàm mức cao. Hãy xem xét đoạn mã sau từ FitNesse:

```java
public static void main(String[] args) throws Exception
{
  Arguments arguments = parseCommandLine(args);
  ...
}

public class Arguments
{
  public static final String DEFAULT_PATH = ".";
  public static final String DEFAULT_ROOT = "FitNesseRoot";
  public static final int DEFAULT_PORT = 80;
  public static final int DEFAULT_VERSION_DAYS = 14;
  ...
}
```

Các tham số dòng lệnh được phân tích ngay tại dòng lệnh thực thi đầu tiên của FitNesse. Các giá trị mặc định của những tham số đó được khai báo ngay đầu lớp `Arguments`. Bạn không cần phải lùng sục xuống tận các tầng thấp của hệ thống để tìm những câu lệnh kiểu như thế này:

```java
if (arguments.port == 0) // use 80 by default
```

Các hằng số cấu hình nằm ở tầng rất cao và rất dễ thay đổi. Chúng được truyền dần xuống phần còn lại của ứng dụng. Các tầng thấp hơn của ứng dụng không sở hữu giá trị của những hằng số này.

### G36: Tránh điều hướng bắc cầu (Avoid Transitive Navigation)

Nhìn chung, chúng ta không muốn một mô-đun đơn lẻ phải biết quá nhiều về các đối tác cộng tác (*collaborators*) của nó. Cụ thể hơn, nếu `A` cộng tác với `B`, và `B` cộng tác với `C`, chúng ta không muốn những mô-đun sử dụng `A` phải biết về `C` (ví dụ, ta không muốn viết `a.getB().getC().doSomething();`).

Điều này đôi khi được gọi là **Định luật Demeter (*Law of Demeter*)**. Cuốn *The Pragmatic Programmer* gọi nó là **"Viết mã rụt rè" (*Writing Shy Code*)**[^12]. Dù gọi theo cách nào, cốt lõi vẫn là đảm bảo mỗi mô-đun chỉ biết về các đối tác trực tiếp của mình chứ không biết bản đồ điều hướng của toàn bộ hệ thống.

Nếu nhiều mô-đun đều sử dụng một dạng nào đó của câu lệnh `a.getB().getC()`, thì sẽ vô cùng khó khăn để thay đổi thiết kế và kiến trúc nhằm chèn thêm một đối tượng `Q` vào giữa `B` và `C`. Bạn sẽ phải tìm mọi chỗ xuất hiện của `a.getB().getC()` và sửa thành `a.getB().getQ().getC()`. Đó chính là cách khiến các kiến trúc trở nên cứng nhắc (*rigid*): quá nhiều mô-đun biết quá nhiều về kiến trúc.

Thay vào đó, chúng ta muốn các đối tác trực tiếp của mình cung cấp tất cả dịch vụ mà ta cần. Ta không nên phải lang thang qua khắp đồ thị đối tượng (*object graph*) của hệ thống để săn tìm phương thức mình muốn gọi. Thay vào đó, ta đơn giản chỉ cần gọi:

```java
myCollaborator.doSomething();
```

---

## Java

### J1: Tránh danh sách import dài bằng ký tự đại diện (Avoid Long Import Lists by Using Wildcards)

Nếu bạn sử dụng từ hai lớp trở lên trong cùng một package, hãy import cả package đó bằng:

```java
import package.*;
```

Những danh sách import dài dằng dặc gây choáng ngợp cho người đọc. Chúng ta không muốn phần đầu các mô-đun của mình bị lấp đầy bởi 80 dòng import. Thay vào đó, chúng ta muốn các câu lệnh import đóng vai trò như một tuyên bố súc tích cho biết mô-đun này đang cộng tác với những package nào.

Các câu lệnh import cụ thể (*specific imports*) tạo ra phụ thuộc cứng, còn import bằng ký tự đại diện (*wildcard imports*) thì không. Nếu bạn import đích danh một lớp, lớp đó bắt buộc phải tồn tại. Nhưng nếu bạn import cả package bằng ký tự đại diện, không có lớp cụ thể nào bắt buộc phải tồn tại. Câu lệnh import đó đơn giản chỉ bổ sung package vào đường dẫn tìm kiếm khi trình biên dịch tra cứu tên. Vì vậy không có sự phụ thuộc thực sự nào bị tạo ra bởi kiểu import này, và nhờ đó chúng giúp các mô-đun của ta giảm bớt độ kết dính.

Vẫn có những lúc một danh sách import cụ thể lại hữu ích. Ví dụ, nếu bạn đang làm việc với mã nguồn cũ (*legacy code*) và muốn biết chính xác cần tạo *mock* và *stub* cho những lớp nào, bạn có thể dò theo danh sách import cụ thể để tìm ra tên đầy đủ (*qualified names*) của tất cả các lớp đó rồi dựng các stub tương ứng. Tuy nhiên, trường hợp cần đến import cụ thể như thế này rất hiếm gặp. Hơn nữa, hầu hết các IDE hiện đại đều cho phép chuyển đổi wildcard import sang danh sách import cụ thể chỉ bằng một câu lệnh duy nhất. Do đó, ngay cả trong trường hợp mã nguồn cũ, dùng wildcard import vẫn tốt hơn.

Đôi khi wildcard import có thể gây ra xung đột tên và sự mơ hồ. Hai lớp trùng tên nhưng nằm ở hai package khác nhau sẽ cần được import cụ thể, hoặc ít nhất phải ghi rõ tên đầy đủ khi sử dụng. Điều này hơi phiền một chút nhưng đủ hiếm để nhìn chung dùng wildcard import vẫn tốt hơn dùng import cụ thể.

### J2: Đừng kế thừa hằng số (Don't Inherit Constants)

Tôi đã bắt gặp kiểu viết này nhiều lần và lần nào nó cũng khiến tôi nhăn mặt. Một lập trình viên đặt vài hằng số vào một `interface` rồi truy cập những hằng số đó bằng cách kế thừa `interface` ấy. Hãy nhìn đoạn mã dưới đây:

```java
public class HourlyEmployee extends Employee {
  private int tenthsWorked;
  private double hourlyRate;

  public Money calculatePay() {
    int straightTime = Math.min(tenthsWorked, TENTHS_PER_WEEK);
    int overTime = tenthsWorked - straightTime;
    return new Money(
      hourlyRate * (tenthsWorked + OVERTIME_RATE * overTime)
    );
  }
  ...
}
```

Các hằng số `TENTHS_PER_WEEK` và `OVERTIME_RATE` đến từ đâu? Có thể chúng đến từ lớp `Employee`; hãy cùng kiểm tra lớp đó:

```java
public abstract class Employee implements PayrollConstants {
  public abstract boolean isPayday();
  public abstract Money calculatePay();
  public abstract void deliverPay(Money pay);
}
```

Không có ở đây. Vậy thì ở đâu? Hãy nhìn kỹ vào lớp `Employee`: nó cài đặt (*implements*) giao diện `PayrollConstants`.

```java
public interface PayrollConstants {
  public static final int TENTHS_PER_WEEK = 400;
  public static final double OVERTIME_RATE = 1.5;
}
```

Đây là một thói quen kinh khủng! Các hằng số bị giấu tuốt ở đỉnh của cây phân cấp kế thừa. Thật khó chịu! Đừng lạm dụng kế thừa như một mánh khóe để lách quy tắc phạm vi (*scoping rules*) của ngôn ngữ. Hãy dùng `static import` thay thế:

```java
import static PayrollConstants.*;

public class HourlyEmployee extends Employee {
  private int tenthsWorked;
  private double hourlyRate;

  public Money calculatePay() {
    int straightTime = Math.min(tenthsWorked, TENTHS_PER_WEEK);
    int overTime = tenthsWorked - straightTime;
    return new Money(
      hourlyRate * (tenthsWorked + OVERTIME_RATE * overTime)
    );
  }
  ...
}
```

### J3: Hằng số so với Enum (Constants versus Enums)

Giờ đây khi `enum` đã được bổ sung vào ngôn ngữ (từ Java 5), hãy sử dụng chúng! Đừng tiếp tục dùng chiêu cũ kỹ là các hằng `public static final int` nữa. Ý nghĩa của các số `int` rất dễ bị thất lạc, còn ý nghĩa của `enum` thì không, bởi chúng thuộc về một kiểu liệt kê có tên gọi rõ ràng.

Hơn thế nữa, hãy nghiên cứu kỹ cú pháp của `enum`. Chúng có thể có cả phương thức lẫn trường dữ liệu (*fields*). Điều này biến `enum` thành những công cụ cực kỳ mạnh mẽ, giàu tính biểu đạt và linh hoạt hơn hẳn so với `int`. Hãy xét biến thể sau của đoạn mã tính lương:

```java
public class HourlyEmployee extends Employee {
  private int tenthsWorked;
  HourlyPayGrade grade;

  public Money calculatePay() {
    int straightTime = Math.min(tenthsWorked, TENTHS_PER_WEEK);
    int overTime = tenthsWorked - straightTime;
    return new Money(
      grade.rate() * (tenthsWorked + OVERTIME_RATE * overTime)
    );
  }
  ...
}

public enum HourlyPayGrade {
  APPRENTICE {
    public double rate() {
      return 1.0;
    }
  },
  LEUTENANT_JOURNEYMAN {
    public double rate() {
      return 1.2;
    }
  },
  JOURNEYMAN {
    public double rate() {
      return 1.5;
    }
  },
  MASTER {
    public double rate() {
      return 2.0;
    }
  };

  public abstract double rate();
}
```

---

## Đặt tên (Names)

### N1: Chọn tên mang tính mô tả (Choose Descriptive Names)

Đừng quá vội vàng khi đặt tên. Hãy chắc chắn cái tên có tính mô tả rõ ràng. Hãy nhớ rằng ý nghĩa có xu hướng dịch chuyển theo quá trình tiến hóa của phần mềm, vì vậy hãy thường xuyên đánh giá lại sự phù hợp của những cái tên bạn đã chọn.

Đây không chỉ là một lời khuyên mang tính "cho vui". Tên gọi chiếm tới 90% những gì làm nên khả năng dễ đọc của phần mềm. Bạn cần dành thời gian chọn tên thật khôn ngoan và giữ cho chúng luôn sát nghĩa. Tên gọi quá quan trọng để có thể đối xử hời hợt.

Hãy xem đoạn mã dưới đây. Nó làm gì? Nếu tôi cho bạn xem đoạn mã này với những cái tên được chọn kỹ càng, bạn sẽ hiểu ngay lập tức, còn viết thế này thì nó chỉ là một mớ hỗn độn gồm các ký hiệu và con số ma thuật:

```java
public int x() {
  int q = 0;
  int z = 0;
  for (int kk = 0; kk < 10; kk++) {
    if (l[z] == 10)
    {
      q += 10 + (l[z + 1] + l[z + 2]);
      z += 1;
    }
    else if (l[z] + l[z + 1] == 10)
    {
      q += 10 + l[z + 2];
      z += 2;
    } else {
      q += l[z] + l[z + 1];
      z += 2;
    }
  }
  return q;
}
```

Còn đây là cách đoạn mã đó nên được viết. Thực tế, đoạn trích này còn kém đầy đủ hơn đoạn ở trên. Ấy vậy mà bạn có thể suy ra ngay lập tức nó đang cố gắng làm gì, thậm chí rất có thể tự viết nốt các hàm còn thiếu chỉ dựa trên ý nghĩa suy luận được. Các con số ma thuật không còn "ma thuật" nữa, và cấu trúc thuật toán trở nên giàu sức mô tả một cách thuyết phục:

```java
public int score() {
  int score = 0;
  int frame = 0;
  for (int frameNumber = 0; frameNumber < 10; frameNumber++) {
    if (isStrike(frame)) {
      score += 10 + nextTwoBallsForStrike(frame);
      frame += 1;
    } else if (isSpare(frame)) {
      score += 10 + nextBallForSpare(frame);
      frame += 2;
    } else {
      score += twoBallsInFrame(frame);
      frame += 2;
    }
  }
  return score;
}
```

Sức mạnh của những cái tên được lựa chọn cẩn thận là chúng phủ lên cấu trúc mã nguồn một lớp ý nghĩa mô tả. Điều đó định hình kỳ vọng của người đọc về việc các hàm khác trong mô-đun đang làm gì. Bạn có thể tự suy ra cách cài đặt của `isStrike()` chỉ bằng cách nhìn đoạn mã trên. Khi đọc đến phương thức `isStrike`, nó sẽ "gần như đúng y những gì bạn kỳ vọng"[^13]:

```java
private boolean isStrike(int frame) {
  return rolls[frame] == 10;
}
```

### N2: Chọn tên ở mức độ trừu tượng phù hợp (Choose Names at the Appropriate Level of Abstraction)

Đừng chọn những cái tên để lộ chi tiết cài đặt; hãy chọn tên phản ánh đúng mức độ trừu tượng của lớp hoặc hàm bạn đang làm việc. Việc này không hề dễ. Một lần nữa, con người quá giỏi trong việc trộn lẫn các mức độ trừu tượng. Mỗi lần rà soát lại mã nguồn của mình, rất có thể bạn sẽ phát hiện một vài biến được đặt tên ở mức quá thấp. Hãy tận dụng cơ hội đổi tên chúng ngay khi phát hiện ra. Viết mã dễ đọc đòi hỏi sự tận tâm cải tiến liên tục. Hãy xét giao diện `Modem` bên dưới:

```java
public interface Modem {
  boolean dial(String phoneNumber);
  boolean disconnect();
  boolean send(char c);
  char recv();
  String getConnectedPhoneNumber();
}
```

Thoạt nhìn đoạn mã này có vẻ ổn. Mọi hàm đều trông hợp lý. Thực tế là với nhiều ứng dụng, chúng đúng là hợp lý. Nhưng giờ hãy xét một ứng dụng trong đó một số modem không kết nối bằng cách quay số (*dialing*). Thay vào đó, chúng được nối cứng cố định với nhau (hãy nghĩ đến những chiếc modem cáp cung cấp truy cập Internet cho hầu hết các hộ gia đình ngày nay). Có khi một số modem khác lại kết nối bằng cách gửi số cổng (*port number*) tới một bộ chuyển mạch qua kết nối USB. Rõ ràng khái niệm số điện thoại đang ở sai mức độ trừu tượng. Một chiến lược đặt tên tốt hơn cho kịch bản này có thể là:

```java
public interface Modem {
  boolean connect(String connectionLocator);
  boolean disconnect();
  boolean send(char c);
  char recv();
  String getConnectedLocator();
}
```

Giờ đây các tên gọi không còn ràng buộc gì với số điện thoại nữa. Chúng vẫn có thể được dùng cho số điện thoại, hoặc cho bất kỳ chiến lược kết nối nào khác.

### N3: Sử dụng danh pháp chuẩn khi có thể (Use Standard Nomenclature Where Possible)

Tên gọi sẽ dễ hiểu hơn nhiều nếu chúng dựa trên các quy ước hoặc cách dùng đã có sẵn. Ví dụ, nếu bạn đang sử dụng mẫu thiết kế **DECORATOR**, bạn nên đưa từ `Decorator` vào tên của các lớp trang trí (*decorating classes*). Chẳng hạn, `AutoHangupModemDecorator` có thể là tên của một lớp bổ sung khả năng tự động gác máy cuối phiên cho một `Modem`.

Các mẫu thiết kế chỉ là một loại quy chuẩn. Trong Java, ví dụ, những hàm chuyển đổi đối tượng sang biểu diễn chuỗi thường được đặt tên là `toString`. Tuân theo những quy ước như vậy luôn tốt hơn là tự bịa ra kiểu của riêng mình.

Các nhóm phát triển cũng thường xây dựng một hệ thống tên gọi chuẩn riêng cho từng dự án cụ thể. Eric Evans gọi đây là **ngôn ngữ chung (*ubiquitous language*)**[^14] của dự án. Mã nguồn của bạn nên sử dụng rộng rãi các thuật ngữ từ ngôn ngữ chung này. Tóm lại, bạn càng sử dụng nhiều những cái tên hàm chứa ý nghĩa chuyên biệt gắn liền với dự án, người đọc càng dễ dàng nắm bắt mã nguồn của bạn đang nói về điều gì.

### N4: Tên không gây mơ hồ (Unambiguous Names)

Hãy chọn những cái tên làm cho hoạt động của hàm hoặc biến trở nên rõ ràng, không mơ hồ. Hãy xem ví dụ sau từ FitNesse:

```java
private String doRename() throws Exception
{
  if(refactorReferences)
    renameReferences();
  renamePage();

  pathToRename.removeNameFromEnd();
  pathToRename.addNameToEnd(newName);
  return PathParser.render(pathToRename);
}
```

Tên của hàm này chẳng nói lên được nó làm gì ngoại trừ một ý nghĩa quá chung chung và mơ hồ. Điều này càng lộ rõ hơn khi bên trong hàm `doRename` lại có một hàm tên là `renamePage`! Hai cái tên đó cho bạn biết điều gì về sự khác nhau giữa hai hàm? Chẳng có gì cả.

Một cái tên tốt hơn cho hàm đó là `renamePageAndOptionallyAllReferences`. Cái tên này trông có vẻ dài — và nó dài thật — nhưng nó chỉ được gọi tại một chỗ duy nhất trong mô-đun, nên giá trị giải thích của nó hoàn toàn vượt trội so với độ dài.

### N5: Dùng tên dài cho phạm vi rộng (Use Long Names for Long Scopes)

Độ dài của một cái tên nên tỷ lệ thuận với độ rộng của phạm vi (*scope*) mà nó tồn tại. Bạn có thể dùng tên biến rất ngắn cho những phạm vi nhỏ xíu, nhưng với những phạm vi lớn, bạn phải dùng tên dài hơn.

Những tên biến như `i` và `j` hoàn toàn ổn nếu phạm vi của chúng chỉ dài năm dòng. Hãy xem đoạn mã từ bài toán kinh điển "Bowling Game":

```java
private void rollMany(int n, int pins)
{
  for (int i=0; i<n; i++)
    g.roll(pins);
}
```

Đoạn mã này hoàn toàn rõ ràng và thậm chí sẽ trở nên rối mắt nếu biến `i` bị thay bằng một cái tên phiền toái như `rollCount`. Mặt khác, những biến và hàm có tên ngắn sẽ mất dần ý nghĩa khi phải đọc cách xa nhau. Do đó, phạm vi của cái tên càng rộng thì cái tên càng cần dài và chính xác hơn.

### N6: Tránh mã hóa thông tin vào tên (Avoid Encodings)

Tên không nên bị mã hóa kèm theo thông tin về kiểu dữ liệu hay phạm vi. Các tiền tố như `m_` hay `f` là vô ích trong các môi trường phát triển ngày nay. Tương tự, các tiền tố mã hóa dự án và/hoặc phân hệ như `vis_` (cho *visual imaging system*) chỉ gây xao nhãng và dư thừa. Một lần nữa, các môi trường lập trình ngày nay cung cấp đầy đủ thông tin đó mà không cần phải làm biến dạng tên gọi. Hãy giữ cho tên của bạn sạch bóng khỏi "sự ô nhiễm ký pháp Hungary" (*Hungarian pollution*).

### N7: Tên nên mô tả cả các hiệu ứng phụ (Names Should Describe Side-Effects)

Tên gọi phải mô tả mọi thứ mà một hàm, biến hay lớp đại diện hoặc thực hiện. Đừng che giấu hiệu ứng phụ (*side effects*) đằng sau một cái tên. Đừng dùng một động từ đơn giản để đặt tên cho một hàm làm nhiều hơn hành động đơn giản đó. Ví dụ, hãy xét đoạn mã sau từ TestNG:

```java
public ObjectOutputStream getOos() throws IOException {
  if (m_oos == null) {
    m_oos = new ObjectOutputStream(m_socket.getOutputStream());
  }
  return m_oos;
}
```

Hàm này làm nhiều hơn việc chỉ lấy ("get") một `oos`; nó còn khởi tạo `oos` nếu đối tượng đó chưa từng được tạo trước đó. Do vậy, một cái tên tốt hơn có thể là `createOrReturnOos`.

---

## Kiểm thử (Tests)

### T1: Kiểm thử không đầy đủ (Insufficient Tests)

Một bộ kiểm thử (*test suite*) nên có bao nhiêu bài kiểm thử? Đáng tiếc là thước đo mà nhiều lập trình viên dùng lại là "Nhìn có vẻ đủ rồi đấy". Một bộ kiểm thử phải kiểm tra *mọi thứ* có khả năng bị hỏng. Kiểm thử vẫn còn chưa đầy đủ chừng nào vẫn còn những điều kiện chưa được bộ kiểm thử rà soát tới hoặc còn những phép tính chưa được xác thực.

### T2: Hãy dùng công cụ đo độ phủ! (Use a Coverage Tool!)

Các công cụ đo độ phủ kiểm thử (*coverage tools*) sẽ chỉ ra những lỗ hổng trong chiến lược kiểm thử của bạn. Chúng giúp bạn dễ dàng tìm thấy những mô-đun, lớp và hàm chưa được kiểm thử đầy đủ. Hầu hết các IDE đều cung cấp chỉ báo trực quan, đánh dấu màu xanh lá cho các dòng đã được kiểm thử phủ qua và màu đỏ cho các dòng chưa được phủ tới. Nhờ đó bạn có thể nhanh chóng và dễ dàng phát hiện những khối `if` hay `catch` có phần thân chưa bao giờ được kiểm tra.

### T3: Đừng bỏ qua các bài kiểm thử đơn giản (Don't Skip Trivial Tests)

Chúng rất dễ viết, và giá trị làm tài liệu mô tả (*documentary value*) của chúng cao hơn nhiều so với chi phí bỏ ra để viết chúng.

### T4: Một bài kiểm thử bị bỏ qua là một câu hỏi về sự mơ hồ (An Ignored Test Is a Question about an Ambiguity)

Đôi khi chúng ta không chắc chắn về một chi tiết hành vi nào đó vì yêu cầu nghiệp vụ chưa rõ ràng. Chúng ta có thể diễn đạt câu hỏi của mình về yêu cầu đó dưới dạng một bài kiểm thử bị chú thích hóa (*commented out*), hoặc một bài kiểm thử được gắn chú thích `@Ignore`. Việc chọn cách nào phụ thuộc vào chuyện sự mơ hồ đó có liên quan đến thứ có thể biên dịch được hay không.

### T5: Kiểm thử các điều kiện biên (Test Boundary Conditions)

Hãy đặc biệt chú trọng kiểm thử các điều kiện biên (*boundary conditions*). Chúng ta thường làm đúng phần giữa của một thuật toán nhưng lại tính sai ở các biên.

### T6: Kiểm thử kỹ lưỡng xung quanh các lỗi (Exhaustively Test Near Bugs)

Lỗi (*bugs*) có xu hướng tụ tập thành bầy. Khi bạn tìm thấy một lỗi trong một hàm, hành động khôn ngoan là kiểm thử thật kỹ lưỡng toàn bộ hàm đó. Rất có thể lỗi bạn vừa thấy không hề đứng một mình.

### T7: Các mẫu hình thất bại rất giàu thông tin (Patterns of Failure Are Revealing)

Đôi khi bạn có thể chẩn đoán ra nguyên nhân vấn đề bằng cách nhận diện các mẫu hình (*patterns*) trong cách các ca kiểm thử bị thất bại. Đây lại là một lý do nữa để viết các ca kiểm thử đầy đủ nhất có thể. Các ca kiểm thử đầy đủ, được sắp xếp theo một trật tự hợp lý, sẽ làm lộ ra các mẫu hình.

Lấy một ví dụ đơn giản: giả sử bạn nhận thấy tất cả các bài kiểm thử có đầu vào dài hơn năm ký tự đều thất bại? Hay điều gì xảy ra nếu bất kỳ bài kiểm thử nào truyền số âm vào tham số thứ hai của hàm đều thất bại? Đôi khi chỉ cần nhìn vào mảng màu đỏ và xanh trên báo cáo kiểm thử là đủ để lóe lên khoảnh khắc "À ha!" dẫn thẳng tới lời giải. Hãy xem lại trang 267 trong bản gốc để thấy một ví dụ rất thú vị về điều này trong ví dụ `SerialDate`.

### T8: Các mẫu hình độ phủ kiểm thử cũng rất giàu thông tin (Test Coverage Patterns Can Be Revealing)

Việc quan sát xem những dòng mã nào được thực thi và không được thực thi bởi các bài kiểm thử đã chạy qua (*passing tests*) sẽ cung cấp manh mối quan trọng giải thích vì sao các bài kiểm thử thất bại (*failing tests*) lại bị lỗi.

### T9: Các bài kiểm thử phải nhanh (Tests Should Be Fast)

Một bài kiểm thử chạy chậm là một bài kiểm thử sẽ chẳng bao giờ được chạy. Khi tiến độ trở nên gấp rút, chính những bài kiểm thử chậm chạp là thứ đầu tiên bị loại bỏ khỏi bộ kiểm thử. Vì vậy, hãy làm mọi thứ cần thiết để giữ cho các bài kiểm thử của bạn chạy thật nhanh.

---

## Kết luận (Conclusion)

Danh sách các nguyên tắc kinh nghiệm và dấu hiệu code xấu này khó có thể nói là hoàn chỉnh. Thật ra, tôi không chắc một danh sách như vậy *có bao giờ* hoàn chỉnh được hay không. Nhưng có lẽ sự hoàn chỉnh không nên là mục tiêu, bởi điều mà danh sách này thực sự làm được là hàm chứa một hệ giá trị (*value system*).

Thật vậy, hệ giá trị đó chính là mục tiêu, và cũng là chủ đề xuyên suốt của cuốn sách này. Mã nguồn sạch (*clean code*) không được viết ra chỉ bằng cách tuân theo một tập hợp các quy tắc máy móc. Bạn không thể trở thành một nghệ nhân phần mềm (*software craftsman*) chỉ bằng cách học thuộc lòng một danh sách các nguyên tắc kinh nghiệm. Tính chuyên nghiệp và tinh thần thủ công bậc thầy bắt nguồn từ những giá trị cốt lõi dẫn dắt nên kỷ luật nghề nghiệp.

---

## Tài liệu tham khảo (Bibliography)

- **[Refactoring]:** *Refactoring: Improving the Design of Existing Code*, Martin Fowler et al., Addison-Wesley, 1999.
- **[PRAG]:** *The Pragmatic Programmer*, Andrew Hunt, Dave Thomas, Addison-Wesley, 2000.
- **[GOF]:** *Design Patterns: Elements of Reusable Object Oriented Software*, Gamma et al., Addison-Wesley, 1996.
- **[Beck97]:** *Smalltalk Best Practice Patterns*, Kent Beck, Prentice Hall, 1997.
- **[Beck07]:** *Implementation Patterns*, Kent Beck, Addison-Wesley, 2008.
- **[PPP]:** *Agile Software Development: Principles, Patterns, and Practices*, Robert C. Martin, Prentice Hall, 2002.
- **[DDD]:** *Domain Driven Design*, Eric Evans, Addison-Wesley, 2003.

---

## Chú thích (Footnotes)

[^1]: `[Refactoring]`.
[^2]: Hoặc "Nguyên lý Ít gây kinh ngạc nhất" (*The Principle of Least Astonishment*): http://en.wikipedia.org/wiki/Principle_of_least_astonishment
[^3]: `[PRAG]`.
[^4]: `[GOF]`.
[^5]: `[GOF]`.
[^6]: `[Refactoring]`.
[^7]: Cụ thể là Nguyên lý Trách nhiệm Đơn lẻ (*Single Responsibility Principle*), Nguyên lý Đóng/Mở (*Open Closed Principle*), và Nguyên lý Đóng chung (*Common Closure Principle*). Xem `[PPP]`.
[^8]: `[Beck97]`, trang 108.
[^9]: `[Beck07]`.
[^10]: Có sự khác biệt giữa việc biết mã nguồn hoạt động như thế nào và việc biết liệu thuật toán có đáp ứng đúng công việc được yêu cầu hay không. Việc không chắc chắn một thuật toán có phù hợp hay không thường là một thực tế khó tránh trong cuộc sống. Còn việc không chắc chắn chính mã nguồn do mình viết đang làm gì thì chỉ đơn thuần là sự lười biếng.
[^11]: Hoặc tốt hơn nữa, một lớp `Money` sử dụng số nguyên bên trong.
[^12]: `[PRAG]`, trang 138.
[^13]: Xem câu trích dẫn của Ward Cunningham ở trang 11 trong bản gốc.
[^14]: `[DDD]`.
