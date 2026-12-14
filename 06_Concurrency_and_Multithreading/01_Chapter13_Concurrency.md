# CHƯƠNG 13: LẬP TRÌNH ĐỒNG THỜI (CONCURRENCY)

*Tác giả: Brett L. Schuchert*

> “Các đối tượng là sự trừu tượng hóa của quá trình xử lý. Các luồng là sự trừu tượng hóa của lịch trình thực thi.”[^1]
> — *James O. Coplien*

Viết các chương trình đồng thời (concurrent programs) sạch là việc khó — thực sự rất khó. Viết mã thực thi trên một luồng duy nhất (single thread) dễ hơn nhiều. Cũng rất dễ để viết ra đoạn mã đa luồng (multithreaded) trông có vẻ ổn ở bề ngoài nhưng lại chứa lỗi ẩn sâu bên trong. Những đoạn mã như vậy thường hoạt động bình thường cho đến khi hệ thống phải chịu tải nặng.

Trong chương này, chúng ta sẽ thảo luận về lý do cần lập trình đồng thời và những khó khăn mà nó mang lại. Sau đó, chúng ta sẽ trình bày một số khuyến nghị giúp xử lý các khó khăn đó và viết mã đồng thời sạch. Cuối cùng, chúng ta sẽ khép lại bằng các vấn đề liên quan đến kiểm thử mã đồng thời.

Lập trình đồng thời sạch (Clean Concurrency) là một chủ đề phức tạp, xứng đáng để viết thành một cuốn sách riêng. Chiến lược của chúng tôi trong cuốn sách này là trình bày một cái nhìn tổng quan tại đây và cung cấp bài hướng dẫn chi tiết hơn ở mục “Concurrency II” tại trang 317. Nếu bạn chỉ mới tò mò tìm hiểu về lập trình đồng thời, chương này hiện tại là đủ với bạn. Nếu bạn cần hiểu sâu hơn về lập trình đồng thời, bạn cũng nên đọc kỹ phần hướng dẫn chuyên sâu đó.

## Tại sao cần Lập trình đồng thời? (Why Concurrency?)

Lập trình đồng thời là một chiến lược tách rời sự phụ thuộc (decoupling strategy). Nó giúp chúng ta tách rời *cái gì* (*what*) được thực hiện khỏi *khi nào* (*when*) nó được thực hiện. Trong các ứng dụng đơn luồng, *what* và *when* gắn kết chặt chẽ đến mức trạng thái của toàn bộ ứng dụng thường có thể được xác định chỉ bằng cách nhìn vào dấu vết ngăn xếp (stack backtrace). Một lập trình viên gỡ lỗi hệ thống như vậy có thể đặt một điểm dừng (breakpoint), hoặc một chuỗi các breakpoint, và biết được trạng thái của hệ thống dựa vào việc breakpoint nào được kích hoạt.

Việc tách rời *what* khỏi *when* có thể cải thiện đáng kể cả thông lượng (throughput) lẫn cấu trúc của ứng dụng. Xét về mặt cấu trúc, ứng dụng sẽ trông giống như nhiều chiếc máy tính nhỏ đang phối hợp với nhau thay vì một vòng lặp chính khổng lồ. Điều này có thể giúp hệ thống dễ hiểu hơn và mang lại những cách thức mạnh mẽ để tách biệt các mối quan tâm (separate concerns).

Ví dụ, hãy xem xét mô hình “Servlet” chuẩn của các ứng dụng Web. Các hệ thống này chạy dưới sự quản lý của một Web container hoặc EJB container, nơi *phần nào* quản lý tính đồng thời giúp bạn. Các servlet được thực thi bất đồng bộ bất cứ khi nào có yêu cầu Web (Web request) gửi đến. Lập trình viên viết servlet không phải tự quản lý tất cả các yêu cầu đến. Về nguyên tắc, mỗi lần thực thi servlet sống trong thế giới nhỏ riêng của nó và được tách biệt khỏi tất cả các lần thực thi servlet khác.

Tất nhiên, nếu mọi thứ dễ dàng như vậy thì chương này đã chẳng cần tồn tại. Trên thực tế, sự tách biệt mà các Web container cung cấp còn cách rất xa sự hoàn hảo. Lập trình viên servlet phải hết sức tỉnh táo và cực kỳ cẩn trọng để đảm bảo các chương trình đồng thời của họ hoạt động chính xác. Dẫu vậy, những lợi ích về mặt cấu trúc của mô hình servlet là rất đáng kể.

Nhưng cấu trúc không phải là động lực duy nhất để áp dụng lập trình đồng thời. Một số hệ thống có các ràng buộc khắt khe về thời gian phản hồi (response time) và thông lượng (throughput) đòi hỏi các giải pháp đồng thời được viết thủ công. Ví dụ, hãy xem xét một hệ thống tổng hợp thông tin đơn luồng thu thập dữ liệu từ nhiều trang Web khác nhau và hợp nhất thông tin đó thành một bản tóm tắt hằng ngày. Bởi vì hệ thống này chạy đơn luồng, nó truy cập lần lượt từng trang Web, luôn hoàn tất trang này rồi mới bắt đầu trang tiếp theo. Lượt chạy hằng ngày cần hoàn thành trong chưa đầy 24 giờ. Tuy nhiên, khi ngày càng có nhiều trang Web được thêm vào, thời gian thực thi tăng lên cho đến khi mất hơn 24 giờ để thu thập toàn bộ dữ liệu. Luồng đơn này tốn rất nhiều thời gian chờ đợi trên các Web socket để tác vụ I/O hoàn tất. Chúng ta có thể cải thiện hiệu năng bằng cách sử dụng một thuật toán đa luồng truy cập đồng thời nhiều hơn một trang Web tại cùng một thời điểm.

Hoặc hãy xem xét một hệ thống xử lý từng người dùng một và chỉ mất một giây cho mỗi người dùng. Hệ thống này phản hồi khá nhanh khi chỉ có vài người dùng, nhưng khi số lượng người dùng tăng lên, thời gian phản hồi của hệ thống cũng tăng theo. Chẳng người dùng nào muốn phải xếp hàng chờ sau 150 người khác cả! Chúng ta có thể cải thiện thời gian phản hồi của hệ thống này bằng cách xử lý nhiều người dùng đồng thời.

Hoặc hãy xem xét một hệ thống phân tích các tập dữ liệu lớn nhưng chỉ có thể đưa ra lời giải hoàn chỉnh sau khi đã xử lý tất cả chúng. Có lẽ mỗi tập dữ liệu có thể được xử lý trên một máy tính khác nhau, nhờ đó nhiều tập dữ liệu được xử lý song song (in parallel).

## Những lầm tưởng và ngộ nhận (Myths and Misconceptions)

Như vậy, có những lý do rất thuyết phục để áp dụng lập trình đồng thời. Tuy nhiên, như đã nói ở trên, lập trình đồng thời rất khó. Nếu không thật sự cẩn thận, bạn có thể tạo ra những tình huống cực kỳ tồi tệ. Hãy xem xét những lầm tưởng và ngộ nhận phổ biến sau đây:

* **Lập trình đồng thời luôn cải thiện hiệu năng.**
  Lập trình đồng thời đôi khi có thể cải thiện hiệu năng, nhưng chỉ khi có rất nhiều thời gian chờ (wait time) có thể được chia sẻ giữa nhiều luồng hoặc nhiều bộ xử lý. Không tình huống nào trong số đó là tầm thường cả.
* **Thiết kế không thay đổi khi viết chương trình đồng thời.**
  Trên thực tế, thiết kế của một thuật toán đồng thời có thể khác biệt một cách đáng kinh ngạc so với thiết kế của một hệ thống đơn luồng. Việc tách rời *what* khỏi *when* thường tạo ra tác động to lớn lên cấu trúc của hệ thống.
* **Việc hiểu các vấn đề đồng thời không quan trọng khi làm việc với một container như Web container hoặc EJB container.**
  Trên thực tế, tốt hơn hết bạn nên biết chính xác container của mình đang làm gì và làm thế nào để phòng vệ trước các vấn đề cập nhật đồng thời (concurrent update) và khóa chết (deadlock) được mô tả ở phần sau của chương này.

Dưới đây là một vài nhận định cân bằng hơn liên quan đến việc viết phần mềm đồng thời:

* Lập trình đồng thời phát sinh một phần chi phí phụ trội (overhead), cả về hiệu năng lẫn việc phải viết thêm mã nguồn.
* Lập trình đồng thời đúng đắn vốn rất phức tạp, ngay cả với những bài toán đơn giản.
* Các lỗi đồng thời thường không dễ tái hiện, vì vậy chúng hay bị phớt lờ như những sự cố cá biệt (“one-offs”)[^2] thay vì được nhìn nhận đúng bản chất là những lỗi phần mềm thực sự.
* Lập trình đồng thời thường đòi hỏi một sự thay đổi căn bản trong chiến lược thiết kế.

## Những thách thức (Challenges)

Điều gì khiến lập trình đồng thời trở nên khó khăn đến vậy? Hãy xem xét lớp tầm thường sau đây:

```java
public class X {
   private int lastIdUsed;

   public int getNextId() {
      return ++lastIdUsed;
   }
}
```

Giả sử chúng ta tạo một thực thể (instance) của `X`, gán trường `lastIdUsed` bằng `42`, rồi chia sẻ thực thể đó giữa hai luồng. Bây giờ giả sử cả hai luồng đó đều gọi phương thức `getNextId()`; có ba kết quả có thể xảy ra:

* Luồng một nhận được giá trị `43`, luồng hai nhận được giá trị `44`, `lastIdUsed` là `44`.
* Luồng một nhận được giá trị `44`, luồng hai nhận được giá trị `43`, `lastIdUsed` là `44`.
* Luồng một nhận được giá trị `43`, luồng hai nhận được giá trị `43`, `lastIdUsed` là `43`.

Kết quả thứ ba đầy bất ngờ kia xảy ra khi hai luồng giẫm chân lên nhau.[^3] Điều này xảy ra vì có rất nhiều lộ trình (paths) khả dĩ mà hai luồng có thể đi qua chỉ trên một dòng mã Java đó, và một số lộ trình trong số chúng tạo ra kết quả sai. Có bao nhiêu lộ trình khác nhau? Để thực sự trả lời câu hỏi đó, chúng ta cần hiểu trình biên dịch Just-In-Time (JIT Compiler) làm gì với mã byte-code được sinh ra, và hiểu mô hình bộ nhớ Java (Java memory model) coi những thao tác nào là nguyên tử (atomic).

Một câu trả lời nhanh, chỉ xét trên mã byte-code được sinh ra, là có đến **12.870** lộ trình thực thi khác nhau[^4] cho hai luồng đó khi chạy trong phương thức `getNextId`. Nếu kiểu dữ liệu của `lastIdUsed` được đổi từ `int` sang `long`, số lượng lộ trình khả dĩ tăng vọt lên **2.704.156**. Tất nhiên phần lớn các lộ trình đó tạo ra kết quả hợp lệ. Vấn đề nằm ở chỗ một số ít trong chúng thì không.

## Các nguyên tắc phòng vệ khi lập trình đồng thời (Concurrency Defense Principles)

Sau đây là một loạt các nguyên tắc và kỹ thuật giúp bảo vệ hệ thống của bạn khỏi những rắc rối của mã đồng thời.

### Nguyên tắc Trách nhiệm Đơn lẻ (Single Responsibility Principle)

Nguyên tắc SRP[^5] phát biểu rằng một phương thức/lớp/thành phần bất kỳ chỉ nên có một lý do duy nhất để thay đổi. Thiết kế đồng thời tự bản thân nó đã đủ phức tạp để trở thành một lý do thay đổi riêng biệt, và do đó xứng đáng được tách khỏi phần còn lại của mã nguồn. Thật không may, việc nhúng trực tiếp các chi tiết triển khai đồng thời vào các đoạn mã nghiệp vụ khác lại diễn ra quá phổ biến. Dưới đây là một vài điều cần cân nhắc:

* Mã liên quan đến đồng thời có vòng đời phát triển, thay đổi và tinh chỉnh riêng.
* Mã liên quan đến đồng thời có những thách thức riêng, khác biệt và thường khó khăn hơn so với mã không liên quan đến đồng thời.
* Số lượng cách thức mà mã đồng thời viết sai có thể gặp lỗi tự nó đã đủ thách thức rồi, chưa cần phải gánh thêm phần mã ứng dụng bao quanh nó.

**Khuyến nghị:** Giữ mã liên quan đến đồng thời tách biệt khỏi các phần mã khác.[^6]

### Hệ quả: Giới hạn phạm vi dữ liệu (Corollary: Limit the Scope of Data)

Như chúng ta đã thấy, hai luồng cùng sửa đổi một trường của một đối tượng dùng chung có thể can thiệp lẫn nhau, gây ra hành vi không mong muốn. Một giải pháp là sử dụng từ khóa `synchronized` để bảo vệ một *vùng găng* (*critical section*) trong đoạn mã sử dụng đối tượng dùng chung đó. Điều quan trọng là phải hạn chế số lượng các vùng găng như vậy. Càng có nhiều nơi dữ liệu dùng chung có thể bị cập nhật thì càng dễ xảy ra các rủi ro sau:

* Bạn sẽ quên bảo vệ một hoặc nhiều vị trí trong số đó — làm hỏng toàn bộ phần mã sửa đổi dữ liệu dùng chung ấy.
* Sẽ phát sinh sự trùng lặp công sức để đảm bảo mọi nơi đều được bảo vệ hiệu quả (vi phạm nguyên tắc DRY[^7]).
* Sẽ rất khó xác định nguồn gốc của các lỗi, vốn dĩ đã đủ khó để tìm ra.

**Khuyến nghị:** Thấm nhuần tính đóng gói dữ liệu (data encapsulation); giới hạn nghiêm ngặt quyền truy cập vào bất kỳ dữ liệu nào có thể được chia sẻ.

### Hệ quả: Sử dụng bản sao của dữ liệu (Corollary: Use Copies of Data)

Một cách tốt để tránh dữ liệu dùng chung là ngay từ đầu đừng chia sẻ dữ liệu. Trong một số tình huống, có thể sao chép các đối tượng và coi chúng là chỉ đọc (read-only). Trong các trường hợp khác, có thể sao chép đối tượng, thu thập kết quả từ nhiều luồng trên các bản sao này rồi hợp nhất kết quả trong một luồng duy nhất.

Nếu có cách đơn giản để tránh chia sẻ đối tượng, mã nguồn thu được sẽ ít có khả năng gây ra sự cố hơn rất nhiều. Bạn có thể lo ngại về chi phí của việc tạo thêm tất cả các đối tượng đó. Rất đáng để thử nghiệm nhằm xem liệu đó có thực sự là vấn đề hay không. Tuy nhiên, nếu việc sử dụng bản sao đối tượng giúp mã nguồn tránh được việc phải đồng bộ hóa (`synchronized`), thì chi phí tiết kiệm được từ việc tránh khóa nội tại (intrinsic lock) nhiều khả năng sẽ bù đắp được cho chi phí phụ trội của việc khởi tạo thêm đối tượng và thu gom rác (garbage collection).

### Hệ quả: Các luồng nên độc lập tối đa có thể (Corollary: Threads Should Be as Independent as Possible)

Hãy cân nhắc viết mã đa luồng sao cho mỗi luồng tồn tại trong thế giới riêng của nó, không chia sẻ dữ liệu với bất kỳ luồng nào khác. Mỗi luồng xử lý một yêu cầu của khách hàng, với toàn bộ dữ liệu cần thiết đến từ một nguồn không dùng chung và được lưu dưới dạng biến cục bộ (local variables). Điều này khiến mỗi luồng hoạt động như thể nó là luồng duy nhất trên đời và không hề có yêu cầu đồng bộ hóa nào.

Ví dụ, các lớp kế thừa từ `HttpServlet` nhận toàn bộ thông tin của chúng thông qua các tham số được truyền vào các phương thức `doGet` và `doPost`. Điều này khiến mỗi `Servlet` hoạt động như thể nó có cỗ máy riêng. Miễn là mã nguồn bên trong `Servlet` chỉ sử dụng biến cục bộ, sẽ không có khả năng `Servlet` gây ra các vấn đề đồng bộ hóa. Tất nhiên, hầu hết các ứng dụng sử dụng `Servlet` cuối cùng vẫn sẽ đụng phải các tài nguyên dùng chung như kết nối cơ sở dữ liệu (database connections).

**Khuyến nghị:** Cố gắng phân hoạch dữ liệu thành các tập con độc lập để có thể được xử lý bởi các luồng độc lập, thậm chí trên các bộ xử lý khác nhau.

## Hiểu rõ thư viện của bạn (Know Your Library)

Java 5 mang lại rất nhiều cải tiến cho việc phát triển phần mềm đồng thời so với các phiên bản trước. Có một số điều cần lưu ý khi viết mã đa luồng trong Java 5:

* Sử dụng các tập hợp an toàn luồng (thread-safe collections) được cung cấp sẵn.
* Sử dụng executor framework để thực thi các tác vụ không liên quan đến nhau.
* Sử dụng các giải pháp không khóa chặn (nonblocking solutions) khi có thể.
* Một số lớp trong thư viện không an toàn luồng (not thread safe).

### Các tập hợp an toàn luồng (Thread-Safe Collections)

Khi Java còn non trẻ, Doug Lea đã viết cuốn sách kinh điển *Concurrent Programming in Java*.[^8] Cùng với cuốn sách, ông đã phát triển một số tập hợp an toàn luồng, và chúng sau này trở thành một phần của JDK trong gói `java.util.concurrent`. Các tập hợp trong gói đó vừa an toàn cho các tình huống đa luồng vừa có hiệu năng rất tốt. Trên thực tế, bản cài đặt `ConcurrentHashMap` hoạt động hiệu quả hơn `HashMap` trong hầu hết mọi tình huống. Nó cũng cho phép đọc và ghi đồng thời cùng lúc, đồng thời có các phương thức hỗ trợ những thao tác tổng hợp (composite operations) phổ biến mà thông thường không an toàn luồng. Nếu Java 5 là môi trường triển khai của bạn, hãy bắt đầu với `ConcurrentHashMap`.

Còn có một số loại lớp khác được bổ sung nhằm hỗ trợ thiết kế đồng thời nâng cao. Dưới đây là một vài ví dụ:

| Lớp | Mô tả |
| :--- | :--- |
| `ReentrantLock` | Một khóa (lock) có thể được chiếm giữ (acquire) trong một phương thức và giải phóng (release) trong một phương thức khác. |
| `Semaphore` | Một bản cài đặt của semaphore kinh điển — một khóa có kèm bộ đếm. |
| `CountDownLatch` | Một khóa chờ cho đến khi một số lượng sự kiện nhất định xảy ra trước khi giải phóng tất cả các luồng đang chờ trên nó. Điều này giúp tất cả các luồng có cơ hội công bằng để bắt đầu vào gần như cùng một thời điểm. |

**Khuyến nghị:** Xem xét kỹ các lớp sẵn có cho bạn. Trong trường hợp của Java, hãy làm quen với `java.util.concurrent`, `java.util.concurrent.atomic`, `java.util.concurrent.locks`.

## Hiểu rõ các mô hình thực thi (Know Your Execution Models)

Có nhiều cách khác nhau để phân hoạch hành vi trong một ứng dụng đồng thời. Để thảo luận về chúng, chúng ta cần hiểu một số định nghĩa cơ bản:

| Thuật ngữ | Định nghĩa |
| :--- | :--- |
| **Tài nguyên hữu hạn (Bound Resources)** | Các tài nguyên có kích thước hoặc số lượng cố định được sử dụng trong môi trường đồng thời. Ví dụ bao gồm các kết nối cơ sở dữ liệu và bộ đệm đọc/ghi kích thước cố định. |
| **Loại trừ tương hỗ (Mutual Exclusion)** | Tại một thời điểm chỉ có duy nhất một luồng được phép truy cập vào dữ liệu dùng chung hoặc tài nguyên dùng chung. |
| **Đói tài nguyên (Starvation)** | Một luồng hoặc một nhóm luồng bị ngăn cản không thể tiếp tục tiến trình trong một khoảng thời gian quá dài hoặc mãi mãi. Ví dụ, việc luôn cho phép các luồng chạy nhanh đi qua trước có thể khiến các luồng chạy lâu hơn bị “đói” nếu các luồng chạy nhanh cứ đến liên tục không ngừng. |
| **Khóa chết (Deadlock)** | Hai hoặc nhiều luồng chờ đợi lẫn nhau hoàn tất. Mỗi luồng đang giữ một tài nguyên mà luồng kia cần và không luồng nào có thể hoàn tất cho đến khi lấy được tài nguyên kia. |
| **Khóa sống (Livelock)** | Các luồng bị kẹt nhịp (lockstep), mỗi luồng đều cố gắng làm việc nhưng lại thấy luồng khác “đang cản đường”. Do sự cộng hưởng (resonance), các luồng cứ tiếp tục cố gắng tiến lên nhưng không thể đạt được tiến triển nào trong một khoảng thời gian quá dài — hoặc mãi mãi. |

Với các định nghĩa này, giờ đây chúng ta có thể thảo luận về các mô hình thực thi khác nhau được dùng trong lập trình đồng thời.

### Mô hình Nhà sản xuất – Người tiêu thụ (Producer-Consumer)[^9]

Một hoặc nhiều luồng sản xuất (producer) tạo ra một số công việc và đặt chúng vào một bộ đệm hoặc hàng đợi (queue). Một hoặc nhiều luồng tiêu thụ (consumer) lấy công việc đó từ hàng đợi và hoàn thành nó. Hàng đợi nằm giữa producer và consumer là một *tài nguyên hữu hạn* (*bound resource*). Điều này có nghĩa là các producer phải chờ chỗ trống trong hàng đợi trước khi ghi vào, và các consumer phải chờ cho đến khi có dữ liệu trong hàng đợi để tiêu thụ. Sự phối hợp giữa producer và consumer thông qua hàng đợi bao gồm việc producer và consumer phát tín hiệu cho nhau. Các producer ghi vào hàng đợi và báo hiệu rằng hàng đợi không còn rỗng nữa. Các consumer đọc từ hàng đợi và báo hiệu rằng hàng đợi không còn đầy nữa. Cả hai bên đều có khả năng phải chờ được thông báo khi nào chúng có thể tiếp tục.

### Bài toán Người đọc – Người viết (Readers-Writers)[^10]

Khi bạn có một tài nguyên dùng chung chủ yếu đóng vai trò là nguồn thông tin cho các luồng đọc (readers), nhưng thỉnh thoảng được cập nhật bởi các luồng viết (writers), thông lượng sẽ trở thành một vấn đề. Nếu quá chú trọng vào thông lượng thì có thể gây ra tình trạng đói tài nguyên (starvation) và tích tụ thông tin cũ lỗi thời (stale information). Cho phép cập nhật lại có thể ảnh hưởng đến thông lượng. Việc điều phối các luồng đọc sao cho chúng không đọc phải thứ mà luồng viết đang cập nhật dở và ngược lại là một bài toán cân bằng hóc búa. Các luồng viết có xu hướng chặn (block) rất nhiều luồng đọc trong một khoảng thời gian dài, từ đó gây ra các vấn đề về thông lượng.

Thách thức đặt ra là phải cân bằng nhu cầu của cả người đọc lẫn người viết nhằm đảm bảo hoạt động đúng đắn, cung cấp thông lượng hợp lý và tránh tình trạng đói tài nguyên. Một chiến lược đơn giản là buộc các luồng viết phải chờ cho đến khi không còn luồng đọc nào trước khi cho phép luồng viết thực hiện cập nhật. Tuy nhiên, nếu liên tục có các luồng đọc, các luồng viết sẽ bị đói tài nguyên. Ngược lại, nếu các luồng viết xuất hiện thường xuyên và được ưu tiên, thông lượng sẽ bị suy giảm. Tìm ra điểm cân bằng đó và tránh các vấn đề cập nhật đồng thời chính là nội dung mà bài toán này giải quyết.

### Bài toán Bữa tối của các triết gia (Dining Philosophers)[^11]

Hãy tưởng tượng một số triết gia ngồi quanh một chiếc bàn tròn. Một chiếc nĩa được đặt ở bên trái mỗi triết gia. Ở giữa bàn có một tô mì Ý lớn. Các triết gia dành thời gian để suy ngẫm cho đến khi họ cảm thấy đói. Khi đói, họ nhặt hai chiếc nĩa ở hai bên của mình lên và ăn. Một triết gia không thể ăn trừ khi đang cầm cả hai chiếc nĩa. Nếu triết gia ngồi bên phải hoặc bên trái đang sử dụng một trong hai chiếc nĩa mà ông ta cần, ông ta phải chờ cho đến khi vị triết gia kia ăn xong và đặt nĩa xuống bàn. Sau khi ăn xong, vị triết gia đặt cả hai chiếc nĩa trở lại bàn và chờ cho đến khi đói trở lại.

Hãy thay các triết gia bằng các luồng (threads) và những chiếc nĩa bằng các tài nguyên (resources), bạn sẽ thấy bài toán này tương đồng với rất nhiều ứng dụng doanh nghiệp nơi các tiến trình cạnh tranh tài nguyên với nhau. Nếu không được thiết kế cẩn thận, các hệ thống cạnh tranh theo cách này có thể gặp phải khóa chết (deadlock), khóa sống (livelock), cũng như suy giảm thông lượng và hiệu suất.

Hầu hết các bài toán đồng thời mà bạn có khả năng gặp phải đều sẽ là một biến thể nào đó của ba bài toán này. Hãy nghiên cứu các thuật toán này và tự mình viết các lời giải cho chúng để khi đối mặt với những bài toán đồng thời trong thực tế, bạn sẽ chuẩn bị tốt hơn để giải quyết vấn đề.

**Khuyến nghị:** Học các thuật toán cơ bản này và hiểu rõ các lời giải của chúng.

## Cảnh giác với sự phụ thuộc giữa các phương thức synchronized (Beware Dependencies Between Synchronized Methods)

Sự phụ thuộc giữa các phương thức `synchronized` gây ra những lỗi cực kỳ tinh vi trong mã đồng thời. Ngôn ngữ Java có khái niệm `synchronized`, dùng để bảo vệ từng phương thức riêng lẻ. Tuy nhiên, nếu có nhiều hơn một phương thức `synchronized` trên cùng một lớp dùng chung, hệ thống của bạn có thể đang được viết sai.[^12]

**Khuyến nghị:** Tránh sử dụng nhiều hơn một phương thức trên một đối tượng dùng chung.

Sẽ có những lúc bạn bắt buộc phải sử dụng nhiều hơn một phương thức trên một đối tượng dùng chung. Khi gặp trường hợp này, có ba cách để làm cho mã chạy đúng:

* **Khóa phía Client (Client-Based Locking)** — Để client khóa server trước khi gọi phương thức đầu tiên và đảm bảo phạm vi khóa bao trùm cho đến tận đoạn mã gọi phương thức cuối cùng.
* **Khóa phía Server (Server-Based Locking)** — Bên trong server, tạo một phương thức thực hiện khóa server, gọi tất cả các phương thức cần thiết, rồi mở khóa. Sau đó để client gọi phương thức mới này.
* **Server thích ứng (Adapted Server)** — Tạo một lớp trung gian (intermediary) thực hiện việc khóa. Đây là một dạng của khóa phía server, áp dụng khi không thể sửa đổi server gốc.

## Giữ các vùng synchronized thật nhỏ (Keep Synchronized Sections Small)

Từ khóa `synchronized` tạo ra một khóa (lock). Tất cả các đoạn mã được bảo vệ bởi cùng một khóa được đảm bảo tại bất kỳ thời điểm nào chỉ có duy nhất một luồng được thực thi bên trong chúng. Khóa rất tốn kém vì chúng gây ra độ trễ và phát sinh chi phí phụ trội. Do đó, chúng ta không muốn rải rác câu lệnh `synchronized` khắp nơi trong mã nguồn. Mặt khác, các vùng găng (critical sections)[^13] bắt buộc phải được bảo vệ. Vì vậy, chúng ta muốn thiết kế mã nguồn với ít vùng găng nhất có thể.

Một số lập trình viên thiếu kinh nghiệm cố gắng đạt được điều này bằng cách làm cho các vùng găng trở nên rất lớn. Tuy nhiên, việc mở rộng phạm vi đồng bộ hóa vượt quá vùng găng tối thiểu sẽ làm tăng tranh chấp tài nguyên (contention) và làm giảm hiệu năng.[^14]

**Khuyến nghị:** Giữ các vùng `synchronized` của bạn càng nhỏ càng tốt.

## Viết mã tắt hệ thống (Shut-Down) đúng là rất khó (Writing Correct Shut-Down Code Is Hard)

Viết một hệ thống được thiết kế để luôn sống và chạy mãi mãi rất khác so với viết một hệ thống hoạt động một thời gian rồi tắt một cách êm đẹp (gracefully).

Tắt hệ thống êm đẹp là điều rất khó để làm cho đúng. Các vấn đề phổ biến thường liên quan đến khóa chết (deadlock),[^15] khi các luồng chờ đợi một tín hiệu để tiếp tục mà tín hiệu đó chẳng bao giờ đến.

Ví dụ, hãy tưởng tượng một hệ thống có một luồng cha (parent thread) sinh ra vài luồng con (child threads) rồi chờ tất cả chúng hoàn thành trước khi giải phóng tài nguyên và tắt hệ thống. Chuyện gì xảy ra nếu một trong các luồng con bị deadlock? Luồng cha sẽ chờ mãi mãi, và hệ thống sẽ không bao giờ tắt được.

Hoặc hãy xem xét một hệ thống tương tự nhận được lệnh tắt. Luồng cha yêu cầu tất cả các luồng con hủy bỏ công việc và kết thúc. Nhưng chuyện gì xảy ra nếu hai trong số các luồng con đang hoạt động như một cặp producer/consumer? Giả sử luồng producer nhận được tín hiệu từ luồng cha và nhanh chóng tắt đi. Luồng consumer có thể đang chờ một thông điệp từ producer và bị chặn (blocked) ở một trạng thái mà nó không thể nhận tín hiệu tắt. Nó có thể bị kẹt mãi trong lúc chờ producer và không bao giờ kết thúc, kéo theo việc luồng cha cũng không thể kết thúc được.

Những tình huống như thế này hoàn toàn không hề hiếm gặp. Vì vậy, nếu bạn phải viết mã đồng thời có liên quan đến việc tắt hệ thống êm đẹp, hãy chuẩn bị tinh thần dành phần lớn thời gian để đảm bảo quy trình tắt diễn ra chính xác.

**Khuyến nghị:** Hãy nghĩ về việc tắt hệ thống ngay từ sớm và làm cho nó hoạt động sớm. Việc này sẽ tốn nhiều thời gian hơn bạn tưởng. Hãy xem lại các thuật toán hiện có vì việc này có lẽ khó hơn bạn nghĩ đấy.

## Kiểm thử mã đa luồng (Testing Threaded Code)

Chứng minh rằng mã nguồn hoàn toàn đúng là điều bất khả thi trên thực tế. Kiểm thử cũng không đảm bảo tính đúng đắn tuyệt đối. Tuy nhiên, kiểm thử tốt có thể giảm thiểu rủi ro. Điều này đúng với giải pháp đơn luồng. Ngay khi có từ hai luồng trở lên sử dụng cùng một đoạn mã và thao tác trên dữ liệu dùng chung, mọi thứ trở nên phức tạp hơn rất nhiều.

**Khuyến nghị:** Viết các bài kiểm thử có khả năng phơi bày các vấn đề và sau đó chạy chúng thường xuyên, với các cấu hình chương trình, cấu hình hệ thống và mức tải khác nhau. Nếu bài kiểm thử từng thất bại dù chỉ một lần, hãy truy tìm nguyên nhân đến cùng. Đừng phớt lờ một thất bại chỉ vì bài kiểm thử chạy thành công ở lần chạy kế tiếp.

Đó là rất nhiều thứ cần phải cân nhắc. Dưới đây là một vài khuyến nghị chi tiết hơn:

* Coi các lỗi ngẫu nhiên là ứng viên của lỗi đa luồng.
* Làm cho mã đơn luồng chạy đúng trước.
* Thiết kế mã đa luồng có thể cắm ghép linh hoạt (pluggable).
* Thiết kế mã đa luồng có thể tinh chỉnh được (tunable).
* Chạy với số luồng nhiều hơn số bộ xử lý.
* Chạy trên các nền tảng khác nhau.
* Chèn công cụ vào mã (instrument your code) để chủ động ép lỗi xảy ra.

### Coi các lỗi ngẫu nhiên là ứng viên của lỗi đa luồng (Treat Spurious Failures as Candidate Threading Issues)

Mã đa luồng làm hỏng cả những thứ “đơn giản là không thể hỏng được”. Hầu hết các lập trình viên không có cảm quan trực giác chính xác về cách các luồng tương tác với phần mã khác (kể cả tác giả cuốn sách này). Các lỗi trong mã đa luồng có thể chỉ biểu hiện triệu chứng một lần trong một nghìn, hoặc một triệu lần thực thi. Những nỗ lực nhằm tái hiện lại sự cố có thể gây ức chế tột độ. Điều này thường dẫn đến việc lập trình viên gạt bỏ sự cố đi và đổ cho tia vũ trụ, trục trặc phần cứng, hay một dạng sự cố cá biệt (“one-off”) nào đó. Tốt nhất là hãy giả định rằng không hề tồn tại thứ gọi là “lỗi cá biệt”. Những “lỗi cá biệt” này càng bị phớt lờ lâu bao nhiêu, thì càng có nhiều mã nguồn được xây dựng chồng lên trên một cách tiếp cận tiềm ẩn sai sót bấy nhiêu.

**Khuyến nghị:** Đừng phớt lờ các lỗi hệ thống như thể chúng chỉ là sự cố cá biệt.

### Làm cho mã đơn luồng chạy đúng trước (Get Your Nonthreaded Code Working First)

Điều này nghe có vẻ hiển nhiên, nhưng nhắc lại vẫn không hề thừa. Hãy đảm bảo mã nguồn hoạt động đúng bên ngoài môi trường đa luồng. Thông thường, điều này có nghĩa là tạo ra các POJO (Plain Old Java Objects) để các luồng gọi vào. Các POJO này không hề hay biết gì về luồng (not thread aware), và do đó có thể được kiểm thử bên ngoài môi trường đa luồng. Bạn càng đưa được nhiều phần của hệ thống vào các POJO như vậy thì càng tốt.

**Khuyến nghị:** Đừng cố gắng săn tìm lỗi không liên quan đến luồng và lỗi đa luồng cùng một lúc. Hãy đảm bảo mã của bạn chạy đúng bên ngoài các luồng trước đã.

### Thiết kế mã đa luồng có thể cắm ghép linh hoạt (Make Your Threaded Code Pluggable)

Hãy viết phần mã hỗ trợ đồng thời sao cho nó có thể chạy trong nhiều cấu hình khác nhau:

* Một luồng, nhiều luồng, hoặc thay đổi số luồng trong khi đang thực thi.
* Mã đa luồng tương tác với một thành phần có thể là đối tượng thật hoặc đối tượng giả lập kiểm thử (test double).
* Thực thi với các test double chạy nhanh, chậm, hoặc có tốc độ biến thiên.
* Cấu hình để các bài kiểm thử có thể chạy lặp lại một số lần nhất định.

**Khuyến nghị:** Hãy làm cho mã dựa trên luồng của bạn đặc biệt linh hoạt (pluggable) để bạn có thể chạy nó dưới nhiều cấu hình khác nhau.

### Thiết kế mã đa luồng có thể tinh chỉnh được (Make Your Threaded Code Tunable)

Tìm ra điểm cân bằng đúng về số lượng luồng thường đòi hỏi quá trình thử và sai (trial and error). Ngay từ sớm, hãy tìm cách đo thời gian và hiệu năng của hệ thống dưới các cấu hình khác nhau. Cho phép dễ dàng tinh chỉnh số lượng luồng. Cân nhắc cho phép thay đổi thông số này ngay trong khi hệ thống đang chạy. Cân nhắc cho phép hệ thống tự tinh chỉnh (self-tuning) dựa trên thông lượng và mức độ sử dụng tài nguyên hệ thống.

### Chạy với số luồng nhiều hơn số bộ xử lý (Run with More Threads Than Processors)

Các vấn đề thường bộc lộ khi hệ thống chuyển đổi giữa các tác vụ (task swapping). Để thúc đẩy việc chuyển đổi tác vụ diễn ra nhiều hơn, hãy chạy với số lượng luồng nhiều hơn số bộ xử lý hoặc số nhân (cores). Tác vụ chuyển đổi càng thường xuyên, bạn càng có nhiều khả năng đụng phải những đoạn mã bị thiếu vùng găng hoặc gây ra deadlock.

### Chạy trên các nền tảng khác nhau (Run on Different Platforms)

Vào giữa năm 2007, chúng tôi phát triển một khóa học về lập trình đồng thời. Quá trình phát triển khóa học diễn ra chủ yếu trên OS X. Tuy nhiên, khóa học lại được giảng dạy trên Windows XP chạy trong máy ảo (VM). Các bài kiểm thử được viết để minh họa các điều kiện gây lỗi lại không thất bại thường xuyên trên môi trường XP như khi chạy trên OS X.

Trong mọi trường hợp, đoạn mã đang được kiểm thử đều chắc chắn là sai. Điều này càng củng cố thêm sự thật rằng các hệ điều hành khác nhau có các chính sách lập lịch luồng khác nhau, và mỗi chính sách đều tác động đến quá trình thực thi của mã nguồn.[^16] Mã đa luồng hành xử khác nhau trên các môi trường khác nhau. Bạn nên chạy các bài kiểm thử của mình trên mọi môi trường triển khai tiềm năng.

**Khuyến nghị:** Chạy mã đa luồng của bạn trên tất cả các nền tảng đích từ sớm và thường xuyên.

### Chèn công cụ vào mã để chủ động ép lỗi xảy ra (Instrument Your Code to Try and Force Failures)

Việc các khiếm khuyết trong mã đồng thời ẩn mình là chuyện hoàn toàn bình thường. Các bài kiểm thử đơn giản thường không làm lộ chúng ra. Thực vậy, chúng thường ẩn kỹ trong quá trình xử lý bình thường. Chúng có thể chỉ xuất hiện một lần sau vài giờ, vài ngày, hoặc vài tuần!

Lý do khiến các lỗi đa luồng ít xuất hiện, rời rạc và khó tái hiện là vì chỉ có một số rất ít lộ trình trong số hàng nghìn lộ trình khả dĩ đi qua một đoạn mã dễ tổn thương thực sự gây ra lỗi. Vì thế xác suất để hệ thống rơi vào một lộ trình lỗi có thể thấp đến mức đáng kinh ngạc. Điều này khiến việc phát hiện và gỡ lỗi trở nên vô cùng khó khăn.

Làm thế nào bạn có thể tăng cơ hội bắt được những tình huống hiếm hoi như vậy? Bạn có thể chèn công cụ vào mã nguồn (instrument your code) và ép nó chạy theo các thứ tự thực thi khác nhau bằng cách thêm các lời gọi tới những phương thức như `Object.wait()`, `Object.sleep()`, `Object.yield()` và `Object.priority()`.

Mỗi phương thức này đều có thể ảnh hưởng đến thứ tự thực thi, qua đó làm tăng tỷ lệ phát hiện khiếm khuyết. Sẽ tốt hơn nhiều khi mã bị lỗi bộc lộ sai sót càng sớm và càng thường xuyên càng tốt.

Có hai lựa chọn để chèn công cụ vào mã nguồn:

* Chèn thủ công (Hand-coded)
* Tự động hóa (Automated)

#### Chèn thủ công (Hand-Coded)

Bạn có thể tự tay chèn các lời gọi tới `wait()`, `sleep()`, `yield()` và `priority()` vào mã của mình. Đó có thể chính là việc cần làm khi bạn đang kiểm thử một đoạn mã đặc biệt gai góc.

Dưới đây là một ví dụ về việc làm đúng như vậy:

```java
public synchronized String nextUrlOrNull() {
   if(hasNext()) {
      String url = urlGenerator.next();
      Thread.yield(); // inserted for testing.
      updateHasNext();
      return url;
   }
   return null;
}
```

Lời gọi `yield()` được chèn vào sẽ thay đổi các lộ trình thực thi mà mã nguồn đi qua và có khả năng khiến đoạn mã thất bại ở nơi trước đây nó chưa từng thất bại. Nếu mã bị lỗi, thì đó không phải là vì bạn đã thêm lời gọi `yield()`.[^17] Đúng hơn là mã của bạn vốn đã sai sẵn và điều này chỉ đơn giản giúp lỗi lộ rõ ra mà thôi.

Có nhiều vấn đề với cách tiếp cận này:

* Bạn phải tự tìm kiếm thủ công những vị trí thích hợp để chèn vào.
* Làm sao bạn biết nên đặt lời gọi ở đâu và nên dùng loại lời gọi nào?
* Để sót những đoạn mã như vậy trong môi trường production sẽ làm chậm chương trình một cách không cần thiết.
* Đây là cách tiếp cận kiểu bắn hú họa (shotgun approach). Bạn có thể tìm thấy lỗi hoặc không. Thực tế là xác suất không đứng về phía bạn.

Thứ chúng ta cần là một cách làm chỉ thực hiện điều này trong lúc kiểm thử chứ không chạy trong môi trường production. Chúng ta cũng cần dễ dàng xáo trộn các cấu hình giữa các lần chạy khác nhau, giúp tăng khả năng phát hiện lỗi trên tổng thể.

Rõ ràng, nếu chúng ta chia hệ thống thành các POJO không biết gì về luồng và các lớp chuyên điều khiển luồng, việc tìm ra những vị trí thích hợp để chèn công cụ vào mã sẽ dễ dàng hơn nhiều. Hơn nữa, chúng ta có thể tạo nhiều bộ khung kiểm thử (test jigs) khác nhau để gọi các POJO dưới nhiều chế độ gọi `sleep`, `yield`, v.v. khác nhau.

#### Tự động hóa (Automated)

Bạn có thể sử dụng các công cụ như một Aspect-Oriented Framework, CGLIB hoặc ASM để chèn công cụ vào mã một cách tự động bằng chương trình. Ví dụ, bạn có thể sử dụng một lớp chỉ có một phương thức duy nhất:

```java
public class ThreadJigglePoint {
   public static void jiggle() {
   }
}
```

Bạn có thể thêm các lời gọi tới phương thức này ở nhiều vị trí khác nhau trong mã nguồn:

```java
public synchronized String nextUrlOrNull() {
   if(hasNext()) {
      ThreadJiglePoint.jiggle();
      String url = urlGenerator.next();
      ThreadJiglePoint.jiggle();
      updateHasNext();
      ThreadJiglePoint.jiggle();
      return url;
   }
   return null;
}
```

Giờ đây bạn chỉ cần dùng một aspect đơn giản chọn ngẫu nhiên giữa việc không làm gì cả, tạm ngủ (`sleep`), hoặc nhường quyền thực thi (`yield`).

Hoặc hãy tưởng tượng lớp `ThreadJigglePoint` có hai bản cài đặt. Bản cài đặt thứ nhất triển khai `jiggle` không làm gì cả và được dùng trong môi trường production. Bản thứ hai sinh một số ngẫu nhiên để chọn giữa việc `sleep`, `yield`, hoặc cứ thế đi tiếp. Nếu bạn chạy các bài kiểm thử của mình một nghìn lần với cơ chế rung lắc ngẫu nhiên (random jiggling) này, bạn có thể sẽ lôi ra được một vài khiếm khuyết. Nếu các bài kiểm thử vượt qua, ít nhất bạn cũng có thể nói rằng mình đã kiểm tra cẩn trọng hết sức có thể (due diligence). Dù hơi đơn giản, đây vẫn có thể là một lựa chọn hợp lý để thay thế khi chưa có công cụ tinh vi hơn.

Có một công cụ tên là ConTest,[^18] do IBM phát triển, cũng làm điều tương tự nhưng với độ tinh vi cao hơn rất nhiều.

Mấu chốt là làm rung lắc (jiggle) mã nguồn sao cho các luồng chạy theo những thứ tự khác nhau ở những thời điểm khác nhau. Sự kết hợp giữa các bài kiểm thử được viết tốt và cơ chế rung lắc có thể làm tăng đáng kể cơ hội tìm thấy lỗi.

**Khuyến nghị:** Sử dụng các chiến lược rung lắc (jiggling strategies) để truy tìm lỗi.

## Kết luận (Conclusion)

Mã đồng thời rất khó để viết cho đúng. Một đoạn mã vốn dễ theo dõi có thể biến thành cơn ác mộng khi nhiều luồng và dữ liệu dùng chung cùng tham gia vào. Nếu phải đối mặt với việc viết mã đồng thời, bạn cần viết mã sạch với sự kỷ luật nghiêm ngặt, nếu không sẽ phải hứng chịu những lỗi tinh vi và thỉnh thoảng mới xuất hiện.

Trước hết và quan trọng nhất, hãy tuân thủ Nguyên tắc Trách nhiệm Đơn lẻ (Single Responsibility Principle). Chia hệ thống của bạn thành các POJO để tách biệt phần mã nhận biết luồng (thread-aware) khỏi phần mã không liên quan đến luồng (thread-ignorant). Khi kiểm thử phần mã nhận biết luồng, hãy đảm bảo bạn chỉ kiểm thử đúng nó chứ không phải thứ gì khác. Điều này hàm ý rằng phần mã nhận biết luồng của bạn nên nhỏ gọn và tập trung.

Hãy nắm rõ các nguồn gốc tiềm ẩn của vấn đề đồng thời: nhiều luồng cùng thao tác trên dữ liệu dùng chung, hoặc cùng sử dụng một nhóm tài nguyên chung (common resource pool). Các trường hợp biên (boundary cases), chẳng hạn như tắt hệ thống sạch sẽ hay kết thúc một vòng lặp, có thể đặc biệt gai góc.

Hãy học kỹ thư viện của bạn và nắm vững các thuật toán nền tảng. Hiểu cách một số tính năng do thư viện cung cấp hỗ trợ giải quyết các bài toán tương tự như các thuật toán nền tảng đó.

Hãy học cách nhận diện những vùng mã bắt buộc phải khóa và khóa chúng lại. Đừng khóa những vùng mã không cần phải khóa. Tránh gọi một vùng mã đã khóa từ bên trong một vùng mã đã khóa khác. Điều này đòi hỏi hiểu biết sâu sắc về việc một đối tượng có đang được chia sẻ hay không. Hãy giữ số lượng đối tượng dùng chung và phạm vi chia sẻ hẹp nhất có thể. Thay đổi thiết kế của các đối tượng chứa dữ liệu dùng chung để phục vụ client thay vì ép các client phải tự quản lý trạng thái dùng chung.

Các sự cố chắc chắn sẽ phát sinh. Những sự cố không xuất hiện sớm thường bị gạt đi như một lần xảy ra cá biệt. Những cái gọi là “sự cố cá biệt” này thường chỉ xảy ra dưới tải nặng hoặc vào những thời điểm tưởng chừng ngẫu nhiên. Do đó, bạn cần có khả năng chạy phần mã liên quan đến luồng dưới nhiều cấu hình trên nhiều nền tảng một cách lặp đi lặp lại và liên tục. Tính dễ kiểm thử (testability), thứ đến một cách tự nhiên khi tuân thủ Ba Quy luật của TDD (Three Laws of TDD), hàm ý một mức độ cắm ghép linh hoạt (plug-ability), giúp hỗ trợ chạy mã trên một dải cấu hình rộng hơn nhiều.

Bạn sẽ cải thiện đáng kể cơ hội tìm ra mã lỗi nếu dành thời gian chèn công cụ vào mã nguồn. Bạn có thể làm điều đó thủ công hoặc sử dụng một loại công nghệ tự động nào đó. Hãy đầu tư vào việc này từ sớm. Bạn sẽ muốn phần mã đa luồng của mình được chạy thử càng lâu càng tốt trước khi đưa nó lên môi trường production.

Nếu bạn tiếp cận theo hướng mã sạch, cơ hội làm đúng của bạn sẽ tăng lên gấp bội.

## Tài liệu tham khảo (Bibliography)

* **[Lea99]**: *Concurrent Programming in Java: Design Principles and Patterns*, 2d. ed., Doug Lea, Prentice Hall, 1999.
* **[PPP]**: *Agile Software Development: Principles, Patterns, and Practices*, Robert C. Martin, Prentice Hall, 2002.
* **[PRAG]**: *The Pragmatic Programmer*, Andrew Hunt, Dave Thomas, Addison-Wesley, 2000.

[^1]: Trao đổi cá nhân (*Private correspondence*).
[^2]: Tia vũ trụ (*cosmic-rays*), trục trặc phần cứng (*glitches*), v.v.
[^3]: Xem mục “Digging Deeper” ở trang 323.
[^4]: Xem mục “Possible Paths of Execution” ở trang 321.
[^5]: [PPP].
[^6]: Xem mục “Client/Server Example” ở trang 317.
[^7]: [PRAG].
[^8]: [Lea99].
[^9]: http://en.wikipedia.org/wiki/Producer-consumer
[^10]: http://en.wikipedia.org/wiki/Readers-writers_problem
[^11]: http://en.wikipedia.org/wiki/Dining_philosophers_problem
[^12]: Xem mục “Dependencies Between Methods Can Break Concurrent Code” ở trang 329.
[^13]: Một vùng găng (*critical section*) là bất kỳ đoạn mã nào phải được bảo vệ khỏi việc sử dụng đồng thời để chương trình hoạt động đúng đắn.
[^14]: Xem mục “Increasing Throughput” ở trang 333.
[^15]: Xem mục “Deadlock” ở trang 335.
[^16]: Bạn có biết rằng mô hình luồng trong Java không đảm bảo cơ chế luồng chiếm quyền ưu tiên (*preemptive threading*) không? Các hệ điều hành hiện đại hỗ trợ *preemptive threading*, vì vậy bạn nhận được điều đó “miễn phí”. Dù vậy, điều này không được JVM đảm bảo.
[^17]: Điều này không hoàn toàn đúng trong mọi trường hợp. Vì JVM không đảm bảo cơ chế luồng chiếm quyền ưu tiên (*preemptive threading*), một thuật toán cụ thể có thể luôn chạy ổn trên một hệ điều hành không chiếm quyền luồng. Điều ngược lại cũng có thể xảy ra nhưng vì những lý do khác.
[^18]: http://www.alphaworks.ibm.com/tech/contest
