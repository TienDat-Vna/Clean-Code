# PHỤ LỤC A: LẬP TRÌNH ĐỒNG THỜI II (CONCURRENCY II)

*Tác giả: Brett L. Schuchert*

Phụ lục này hỗ trợ và mở rộng cho chương *Lập trình đồng thời (Concurrency)* (trang 177 trong bản gốc). Nội dung được viết thành một chuỗi các chủ đề độc lập, và nhìn chung bạn có thể đọc chúng theo bất kỳ thứ tự nào. Có một số nội dung trùng lặp giữa các phần để cho phép cách đọc linh hoạt đó.

---

## Ví dụ Client/Server (Client/Server Example)

Hãy tưởng tượng một ứng dụng client/server đơn giản. Một máy chủ (server) ngồi chờ và lắng nghe trên một socket để máy khách (client) kết nối tới. Một client kết nối vào và gửi một yêu cầu (request).

### Máy chủ (The Server)

Dưới đây là phiên bản rút gọn của một ứng dụng server. Mã nguồn đầy đủ cho ví dụ này nằm ở phần *Hướng dẫn: Ví dụ mã nguồn đầy đủ — Client/Server không dùng đa luồng (Client/Server Nonthreaded)* ở cuối phụ lục.

```java
ServerSocket serverSocket = new ServerSocket(8009);

while (keepProcessing) {
    try {
        Socket socket = serverSocket.accept();
        process(socket);
    } catch (Exception e) {
        handle(e);
    }
}
```

Ứng dụng đơn giản này chờ kết nối, xử lý thông điệp đến, rồi lại quay về chờ yêu cầu tiếp theo từ client. Dưới đây là mã nguồn phía client kết nối tới server này:

```java
private void connectSendReceive(int i) {
    try {
        Socket socket = new Socket("localhost", PORT);
        MessageUtils.sendMessage(socket, Integer.toString(i));
        MessageUtils.getMessage(socket);
        socket.close();
    } catch (Exception e) {
        e.printStackTrace();
    }
}
```

Cặp client/server này hoạt động hiệu quả đến mức nào? Làm sao chúng ta mô tả hiệu năng đó một cách chính quy? Dưới đây là một bài kiểm thử (test) khẳng định rằng hiệu năng ở mức "chấp nhận được":

```java
@Test(timeout = 10000)
public void shouldRunInUnder10Seconds() throws Exception {
    Thread[] threads = createThreads();
    startAllThreadsw(threads);
    waitForAllThreadsToFinish(threads);
}
```

Phần thiết lập (setup) được lược bỏ để ví dụ gọn gàng (xem `ClientTest.java` ở cuối phụ lục). Bài test này khẳng định rằng quá trình chạy phải hoàn tất trong vòng 10.000 mili-giây.

Đây là một ví dụ kinh điển về việc kiểm chứng thông lượng (throughput) của hệ thống. Hệ thống này phải hoàn thành một loạt yêu cầu từ client trong vòng 10 giây. Miễn là server có thể xử lý từng yêu cầu client kịp thời, bài test sẽ đạt (pass).

Điều gì xảy ra nếu bài test thất bại (fail)? Ngoại trừ việc tự xây dựng một dạng vòng lặp thăm dò sự kiện (event polling loop), không còn nhiều cách bên trong một luồng duy nhất để làm đoạn mã này chạy nhanh hơn. Liệu dùng nhiều luồng (multiple threads) có giải quyết được vấn đề không? Có thể, nhưng chúng ta cần biết thời gian đang bị tiêu tốn vào đâu. Có hai khả năng:

- **I/O** — sử dụng socket, kết nối cơ sở dữ liệu, chờ hoán đổi bộ nhớ ảo (virtual memory swapping), v.v.
- **Bộ xử lý (Processor)** — tính toán số học, xử lý biểu thức chính quy (regular expression), thu gom rác (garbage collection), v.v.

Các hệ thống thường có cả hai yếu tố này, nhưng với một tác vụ cụ thể thì một trong hai sẽ chiếm ưu thế. Nếu mã nguồn bị giới hạn bởi bộ xử lý (*processor bound* / *CPU bound*), việc bổ sung thêm phần cứng xử lý có thể cải thiện thông lượng, giúp bài test pass. Tuy nhiên, số chu kỳ CPU hiện có là hữu hạn, nên việc thêm luồng vào một bài toán bị giới hạn bởi CPU sẽ không làm nó chạy nhanh hơn.

Ngược lại, nếu tiến trình bị giới hạn bởi I/O (*I/O bound*), thì lập trình đồng thời có thể gia tăng hiệu suất. Khi một phần của hệ thống đang chờ I/O, một phần khác có thể tận dụng khoảng thời gian chờ đó để xử lý việc khác, giúp khai thác CPU hiệu quả hơn.

### Thêm đa luồng (Adding Threading)

Tạm giả sử bài test hiệu năng thất bại. Làm sao chúng ta có thể cải thiện thông lượng để bài test pass? Nếu phương thức `process` của server bị giới hạn bởi I/O, thì đây là một cách giúp server sử dụng đa luồng (chỉ cần sửa đổi phần xử lý thông điệp):

```java
void process(final Socket socket) {
    if (socket == null)
        return;

    Runnable clientHandler = new Runnable() {
        public void run() {
            try {
                String message = MessageUtils.getMessage(socket);
                MessageUtils.sendMessage(socket, "Processed: " + message);
                closeIgnoringException(socket);
            } catch (Exception e) {
                e.printStackTrace();
            }
        }
    };

    Thread clientConnection = new Thread(clientHandler);
    clientConnection.start();
}
```

Giả sử thay đổi này khiến bài test pass[^1]; vậy đoạn mã đã hoàn chỉnh rồi, đúng không?

### Nhận xét về Máy chủ (Server Observations)

Phiên bản server mới hoàn thành bài test thành công chỉ trong hơn một giây. Đáng tiếc là giải pháp này còn khá ngây thơ và làm nảy sinh một số vấn đề mới.

Server của chúng ta có thể tạo ra bao nhiêu luồng? Đoạn mã không hề đặt giới hạn nào, nên chúng ta hoàn toàn có thể chạm tới giới hạn mà Máy ảo Java (JVM) áp đặt. Với nhiều hệ thống đơn giản, cách này có thể tạm đủ. Nhưng nếu hệ thống được thiết kế để phục vụ rất nhiều người dùng trên mạng công cộng thì sao? Nếu quá nhiều người dùng kết nối cùng một lúc, hệ thống có thể bị tê liệt hoàn toàn.

Nhưng tạm gác vấn đề hành vi sang một bên. Giải pháp vừa nêu còn có vấn đề về độ sạch sẽ và cấu trúc mã nguồn. Đoạn mã server đang gánh bao nhiêu trách nhiệm?

- Quản lý kết nối socket
- Xử lý yêu cầu từ client
- Chính sách tạo và quản lý luồng (threading policy)
- Chính sách tắt máy chủ (server shutdown policy)

Đáng tiếc là tất cả các trách nhiệm này đều nằm chung trong hàm `process`. Thêm vào đó, đoạn mã trộn lẫn nhiều mức độ trừu tượng khác nhau. Vì vậy, dù hàm `process` nhỏ, nó vẫn cần được phân tách lại.

Máy chủ đang có nhiều lý do để thay đổi; do đó nó vi phạm Nguyên lý Đơn trách nhiệm (*Single Responsibility Principle* — SRP). Để giữ cho các hệ thống đồng thời luôn sạch sẽ, việc quản lý luồng cần được gom gọn vào một vài nơi được kiểm soát chặt chẽ. Hơn nữa, bất kỳ đoạn mã nào quản lý luồng thì không nên làm gì khác ngoài quản lý luồng. Tại sao? Nếu không vì lý do nào khác, thì chỉ riêng việc truy tìm các lỗi đồng thời đã đủ khó khăn rồi, đừng tự bắt mình phải gỡ rối thêm các vấn đề không liên quan đến đồng thời cùng một lúc.

Nếu chúng ta tạo một lớp riêng cho từng trách nhiệm liệt kê ở trên, bao gồm cả trách nhiệm quản lý luồng, thì khi thay đổi chiến lược quản lý luồng, thay đổi đó sẽ ảnh hưởng đến ít mã nguồn hơn và không làm "ô nhiễm" các trách nhiệm khác. Cách làm này cũng giúp việc kiểm thử tất cả các trách nhiệm còn lại trở nên dễ dàng hơn nhiều mà không phải bận tâm đến đa luồng. Dưới đây là phiên bản cập nhật thực hiện đúng điều đó:

```java
public void run() {
    while (keepProcessing) {
        try {
            ClientConnection clientConnection = connectionManager.awaitClient();
            ClientRequestProcessor requestProcessor
                = new ClientRequestProcessor(clientConnection);
            clientScheduler.schedule(requestProcessor);
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
    connectionManager.shutdown();
}
```

Giờ đây mọi thứ liên quan đến luồng đều tập trung vào một nơi duy nhất: `clientScheduler`. Nếu có sự cố về đồng thời, chỉ có đúng một chỗ cần kiểm tra:

```java
public interface ClientScheduler {
    void schedule(ClientRequestProcessor requestProcessor);
}
```

Chính sách hiện tại rất dễ cài đặt:

```java
public class ThreadPerRequestScheduler implements ClientScheduler {
    public void schedule(final ClientRequestProcessor requestProcessor) {
        Runnable runnable = new Runnable() {
            public void run() {
                requestProcessor.process();
            }
        };
        Thread thread = new Thread(runnable);
        thread.start();
    }
}
```

Khi đã cô lập toàn bộ việc quản lý luồng vào một chỗ duy nhất, việc thay đổi cách điều khiển luồng trở nên dễ dàng hơn nhiều. Chẳng hạn, chuyển sang sử dụng framework `Executor` của Java 5 chỉ cần viết một lớp mới và lắp nó vào (Listing A-1).

**Listing A-1: `ExecutorClientScheduler.java`**

```java
import java.util.concurrent.Executor;
import java.util.concurrent.Executors;

public class ExecutorClientScheduler implements ClientScheduler {
    Executor executor;

    public ExecutorClientScheduler(int availableThreads) {
        executor = Executors.newFixedThreadPool(availableThreads);
    }

    public void schedule(final ClientRequestProcessor requestProcessor) {
        Runnable runnable = new Runnable() {
            public void run() {
                requestProcessor.process();
            }
        };
        executor.execute(runnable);
    }
}
```

### Kết luận (Conclusion)

Việc đưa lập trình đồng thời vào ví dụ cụ thể này minh họa một cách cải thiện thông lượng hệ thống và một cách kiểm chứng thông lượng đó thông qua framework kiểm thử. Gom toàn bộ mã nguồn đồng thời vào một số ít lớp là một ví dụ của việc áp dụng Nguyên lý Đơn trách nhiệm. Trong lập trình đồng thời, điều này càng trở nên đặc biệt quan trọng do độ phức tạp vốn có của nó.

---

## Các nhánh thực thi có thể xảy ra (Possible Paths of Execution)

Hãy xem xét phương thức `incrementValue`, một phương thức Java chỉ dài một dòng, không có vòng lặp hay rẽ nhánh:

```java
public class IdGenerator {
    int lastIdUsed;

    public int incrementValue() {
        return ++lastIdUsed;
    }
}
```

Bỏ qua trường hợp tràn số nguyên (integer overflow) và giả sử chỉ có một luồng duy nhất truy cập vào một thực thể (instance) duy nhất của `IdGenerator`. Trong trường hợp này, chỉ có một nhánh thực thi duy nhất và một kết quả được đảm bảo duy nhất:

- Giá trị trả về bằng với giá trị của `lastIdUsed`, và cả hai đều lớn hơn giá trị ngay trước khi gọi phương thức đúng 1 đơn vị.

Điều gì xảy ra nếu chúng ta sử dụng hai luồng mà giữ nguyên phương thức không đổi? Những kết quả nào có thể xảy ra nếu mỗi luồng gọi `incrementValue` một lần? Có bao nhiêu nhánh thực thi có thể xảy ra? Trước hết, xét các kết quả có thể có (giả sử `lastIdUsed` bắt đầu ở giá trị 93):

- Luồng 1 nhận được giá trị 94, luồng 2 nhận được giá trị 95, và `lastIdUsed` lúc này là 95.
- Luồng 1 nhận được giá trị 95, luồng 2 nhận được giá trị 94, và `lastIdUsed` lúc này là 95.
- Luồng 1 nhận được giá trị 94, luồng 2 nhận được giá trị 94, và `lastIdUsed` lúc này là 94.

Kết quả cuối cùng, tuy gây ngạc nhiên, nhưng hoàn toàn có thể xảy ra. Để thấy được vì sao lại có những kết quả khác nhau như vậy, chúng ta cần hiểu số lượng các nhánh thực thi có thể có và cách Máy ảo Java (JVM) thực thi chúng.

### Số lượng nhánh thực thi (Number of Paths)

Để tính số nhánh thực thi có thể có, chúng ta sẽ bắt đầu từ mã bytecode được sinh ra. Một dòng mã Java (`return ++lastIdUsed;`) biến thành 8 lệnh bytecode. Hai luồng hoàn toàn có thể xen kẽ quá trình thực thi 8 lệnh này giống như cách người chia bài xáo xen kẽ hai xấp bài lại với nhau[^2]. Ngay cả khi mỗi tay chỉ cầm 8 lá bài, số cách xáo trộn kết quả vẫn lớn đến kinh ngạc.

Với trường hợp đơn giản gồm $N$ lệnh tuần tự, không có vòng lặp hay điều kiện rẽ nhánh, và $T$ luồng, tổng số nhánh thực thi có thể xảy ra bằng:

$$\frac{(NT)!}{(N!)^T}$$

> **Tính toán số thứ tự có thể xảy ra (Calculating the Possible Orderings)**
>
> Nội dung sau trích từ một email Uncle Bob gửi cho Brett:
>
> Với $N$ bước và $T$ luồng, ta có tổng cộng $T \times N$ bước. Trước mỗi bước có một lần chuyển ngữ cảnh (context switch) để chọn giữa $T$ luồng. Do đó, mỗi nhánh thực thi có thể được biểu diễn bằng một chuỗi các chữ số ký hiệu cho các lần chuyển ngữ cảnh. Với hai bước A và B cùng hai luồng 1 và 2, sáu nhánh có thể xảy ra là `1122`, `1212`, `1221`, `2112`, `2121`, và `2211`. Hay viết theo từng bước thì là `A1B1A2B2`, `A1A2B1B2`, `A1A2B2B1`, `A2A1B1B2`, `A2A1B2B1`, và `A2B2A1B1`. Với ba luồng, chuỗi sẽ là `112233`, `112323`, `113223`, `113232`, `121233`, `121323`, `121332`, `123132`, `123123`, ...
>
> Một đặc điểm của các chuỗi này là luôn phải có đúng $N$ lần xuất hiện của mỗi luồng $T$. Vì thế chuỗi `111111` là không hợp lệ bởi nó có sáu chữ số `1` và không có chữ số `2` hay `3` nào.
>
> Như vậy ta muốn tìm các hoán vị của $N$ số `1`, $N$ số `2`, ..., và $N$ số `T`. Thực chất đó chỉ là các hoán vị của $N \times T$ phần tử lấy tất cả $N \times T$ phần tử — tức là $(N \times T)!$ — nhưng đã loại bỏ hết các trường hợp trùng lặp. Do đó mẹo ở đây là đếm số lượng trùng lặp và loại trừ chúng khỏi $(N \times T)!$.
>
> Với 2 bước và 2 luồng, có bao nhiêu trường hợp trùng lặp? Mỗi chuỗi 4 chữ số có hai số `1` và hai số `2`. Mỗi cặp đó có thể hoán đổi vị trí cho nhau mà không làm thay đổi ý nghĩa của chuỗi. Ta có thể hoán đổi cặp số `1`, hoặc cặp số `2`, hoặc cả hai, hoặc không hoán đổi cặp nào. Vậy có 4 cấu hình đẳng cấu (isomorphs) cho mỗi chuỗi, nghĩa là có 3 bản trùng lặp. Nói cách khác, ba phần tư số lựa chọn là trùng lặp; hay chỉ có một phần tư số hoán vị là KHÔNG trùng lặp. $4! \times 0.25 = 6$. Lập luận này tỏ ra chính xác.
>
> Tổng quát có bao nhiêu bản đẳng cấu? Khi $N = 2$ và $T = 2$, ta có thể đổi chỗ các số `1`, các số `2`, hoặc cả hai. Khi $N = 2$ và $T = 3$, ta có thể đổi chỗ các số `1`, các số `2`, các số `3`, `1` và `2`, `1` và `3`, `2` và `3` (hoặc cả ba, hoặc không đổi). Việc đổi chỗ chính là hoán vị của $N$. Giả sử có $P$ hoán vị của $N$. Số cách khác nhau để sắp xếp các hoán vị đó qua $T$ nhóm là $P^T$.
>
> Vậy số lượng đẳng cấu có thể có là $(N!)^T$. Và do đó số nhánh thực thi là $(T \times N)! / (N!)^T$. Kiểm tra lại với trường hợp $T = 2, N = 2$, ta có $24 / 4 = 6$.
>
> Với $N = 2$ và $T = 3$, ta có $720 / 8 = 90$.
>
> Với $N = 3$ và $T = 3$, ta có $9! / 6^3 = 1680$.

Quay lại ví dụ đơn giản của chúng ta với một dòng mã Java — tương đương 8 lệnh bytecode — và 2 luồng, tổng số nhánh thực thi có thể có là **12.870**. Nếu kiểu dữ liệu của `lastIdUsed` là `long`, thì mỗi thao tác đọc/ghi trở thành hai thao tác thay vì một, và số thứ tự thực thi có thể xảy ra vọt lên **2.704.156**.

Điều gì sẽ xảy ra nếu ta thực hiện một thay đổi nhỏ cho phương thức này?

```java
public synchronized void incrementValue() {
    ++lastIdUsed;
}
```

Số nhánh thực thi có thể xảy ra giảm xuống chỉ còn 2 đối với 2 luồng, và $N!$ (với $N$ là số luồng) trong trường hợp tổng quát.

### Đào sâu hơn (Digging Deeper)

Vậy còn kết quả đáng ngạc nhiên khi hai luồng cùng gọi phương thức một lần (trước khi thêm `synchronized`) nhưng lại nhận về cùng một giá trị số? Làm sao chuyện đó có thể xảy ra? Trước hết hãy đi từ khái niệm cơ bản.

*Thao tác nguyên tử (atomic operation)* là gì? Ta có thể định nghĩa thao tác nguyên tử là bất kỳ thao tác nào không thể bị ngắt quãng giữa chừng (uninterruptable). Ví dụ, trong đoạn mã sau, dòng 5 (gán 0 cho trường giá trị) là thao tác nguyên tử bởi theo Mô hình Bộ nhớ Java (Java Memory Model), việc gán một giá trị 32-bit là không thể bị ngắt quãng.

```java
01: public class Example {
02:     int lastId;
03:
04:     public void resetId() {
05:         value = 0;
06:     }
07:
08:     public int getNextId() {
09:         ++value;
10:     }
11: }
```

Điều gì xảy ra nếu ta đổi kiểu của `lastId` từ `int` sang `long`? Dòng 5 có còn là nguyên tử không? Theo đặc tả JVM thì **không**. Nó có thể là nguyên tử trên một số bộ xử lý cụ thể, nhưng theo đặc tả JVM, phép gán cho bất kỳ giá trị 64-bit nào đòi hỏi hai phép gán 32-bit. Điều này có nghĩa là giữa phép gán 32-bit thứ nhất và phép gán 32-bit thứ hai, một luồng khác có thể chen ngang và thay đổi một trong các giá trị đó.

Thế còn toán tử tăng trước `++` ở dòng 9 thì sao? Toán tử tăng trước có thể bị ngắt quãng, nên nó **không phải** là thao tác nguyên tử. Để hiểu rõ, hãy xem xét chi tiết mã bytecode của cả hai phương thức này.

Trước khi đi tiếp, có ba định nghĩa quan trọng cần nắm:

- **Khung ngăn xếp (Frame)** — Mỗi lời gọi phương thức đòi hỏi một frame. Frame bao gồm địa chỉ trả về (return address), mọi tham số truyền vào phương thức và các biến cục bộ định nghĩa trong phương thức. Đây là kỹ thuật tiêu chuẩn dùng để xây dựng ngăn xếp lời gọi (call stack), giúp các ngôn ngữ hiện đại hỗ trợ lời gọi hàm/phương thức cơ bản cũng như gọi đệ quy.
- **Biến cục bộ (Local variable)** — Bất kỳ biến nào được định nghĩa trong phạm vi phương thức. Mọi phương thức không phải `static` đều có ít nhất một biến là `this`, đại diện cho đối tượng hiện tại — đối tượng vừa nhận thông điệp gần nhất (trong luồng hiện tại) dẫn đến lời gọi phương thức này.
- **Ngăn xếp toán hạng (Operand stack)** — Nhiều lệnh trong Máy ảo Java nhận tham số đầu vào. Ngăn xếp toán hạng là nơi đặt các tham số đó. Ngăn xếp này là một cấu trúc dữ liệu vào sau ra trước (LIFO — Last-In, First-Out) tiêu chuẩn.

Dưới đây là mã bytecode được sinh ra cho `resetId()`:

| Lệnh (Mnemonic) | Mô tả | Ngăn xếp toán hạng sau khi thực thi |
| :--- | :--- | :--- |
| `ALOAD 0` | Tải biến cục bộ thứ 0 lên ngăn xếp toán hạng. Biến thứ 0 là gì? Chính là `this`, đối tượng hiện tại. Khi phương thức được gọi, đối tượng nhận thông điệp — một thực thể của `Example` — được đẩy vào mảng biến cục bộ của frame tạo cho lời gọi phương thức. Đây luôn là biến đầu tiên được đặt vào mọi phương thức thực thể (instance method). | `this` |
| `ICONST_0` | Đẩy hằng số `0` lên ngăn xếp toán hạng. | `this, 0` |
| `PUTFIELD lastId` | Lưu giá trị ở đỉnh ngăn xếp (là `0`) vào trường `value` của đối tượng được tham chiếu bởi phần tử ngay dưới đỉnh ngăn xếp (`this`). | `<empty>` |

Ba lệnh này được đảm bảo là nguyên tử bởi vì, mặc dù luồng thực thi chúng có thể bị ngắt sau bất kỳ lệnh nào trong số đó, toàn bộ thông tin phục vụ cho lệnh `PUTFIELD` (hằng số `0` trên đỉnh ngăn xếp và tham chiếu `this` ngay phía dưới, cùng với trường dữ liệu) đều không thể bị luồng khác chạm vào. Do đó khi phép gán diễn ra, ta được đảm bảo chắc chắn giá trị `0` sẽ được lưu vào trường dữ liệu. Thao tác này mang tính nguyên tử. Tất cả các toán hạng đều làm việc với dữ liệu cục bộ của phương thức, nên không có sự can thiệp giữa nhiều luồng.

Vì vậy, nếu 3 lệnh này được thực thi bởi 10 luồng, có tới $4.38679733629 \times 10^{24}$ thứ tự xen kẽ có thể xảy ra. Tuy nhiên, chỉ có đúng **một** kết quả cuối cùng duy nhất, nên các thứ tự khác nhau hoàn toàn không ảnh hưởng. Tình cờ là trong trường hợp này, kết quả giống hệt nhau cũng được đảm bảo cho cả kiểu `long`. Tại sao? Vì cả 10 luồng đều đang gán cùng một hằng số. Ngay cả khi chúng xen kẽ nhau, kết quả cuối cùng vẫn không đổi.

Với phép toán `++` trong phương thức `getNextId`, rắc rối sẽ nảy sinh. Giả sử `lastId` đang giữ giá trị `42` khi bắt đầu gọi phương thức này. Dưới đây là mã bytecode cho phương thức mới:

| Lệnh (Mnemonic) | Mô tả | Ngăn xếp toán hạng sau khi thực thi |
| :--- | :--- | :--- |
| `ALOAD 0` | Tải `this` lên ngăn xếp toán hạng. | `this` |
| `DUP` | Nhân đôi đỉnh ngăn xếp. Lúc này ta có hai bản sao của `this` trên ngăn xếp toán hạng. | `this, this` |
| `GETFIELD lastId` | Lấy giá trị của trường `lastId` từ đối tượng được trỏ bởi đỉnh ngăn xếp (`this`) và đẩy giá trị đó ngược trở lại ngăn xếp. | `this, 42` |
| `ICONST_1` | Đẩy hằng số nguyên `1` lên ngăn xếp. | `this, 42, 1` |
| `IADD` | Cộng nguyên hai giá trị trên cùng của ngăn xếp toán hạng rồi đẩy kết quả trở lại ngăn xếp. | `this, 43` |
| `DUP_X1` | Nhân đôi giá trị `43` và chèn bản sao đó vào trước `this`. | `43, this, 43` |
| `PUTFIELD value` | Lưu giá trị ở đỉnh ngăn xếp (`43`) vào trường `value` của đối tượng hiện tại (được đại diện bởi phần tử ngay dưới đỉnh ngăn xếp là `this`). | `43` |
| `IRETURN` | Trả về giá trị trên cùng (và duy nhất) của ngăn xếp. | `<empty>` |

Hãy tưởng tượng trường hợp luồng thứ nhất thực hiện xong ba lệnh đầu tiên — cho đến và bao gồm cả `GETFIELD` — rồi bị ngắt quãng. Luồng thứ hai tiếp quản và chạy trọn vẹn cả phương thức, tăng `lastId` thêm 1 và nhận về `43`. Sau đó luồng thứ nhất tiếp tục chạy từ chỗ dừng lại; giá trị `42` vẫn đang nằm trên ngăn xếp toán hạng của nó vì đó là giá trị của `lastId` tại thời điểm nó chạy `GETFIELD`. Nó cộng thêm 1 để ra `43` một lần nữa rồi ghi kết quả này vào bộ nhớ. Giá trị `43` cũng được trả về cho luồng thứ nhất. Hậu quả là một phép tăng đã bị mất vì luồng thứ nhất đã ghi đè lên kết quả của luồng thứ hai sau khi bị luồng thứ hai chen ngang.

Chỉ cần đánh dấu phương thức `getNextId()` là `synchronized` sẽ khắc phục được vấn đề này.

### Kết luận (Conclusion)

Bạn không cần hiểu tường tận mã bytecode mới thấy được các luồng có thể giẫm chân lên nhau như thế nào. Chỉ cần hiểu rõ một ví dụ này là đủ để hình dung khả năng nhiều luồng can thiệp lẫn nhau — chừng đó kiến thức đã là đủ.

Tuy nhiên, điều mà ví dụ tưởng chừng đơn giản này cho thấy là nhu cầu phải hiểu đủ rõ về mô hình bộ nhớ (memory model) để biết cái gì an toàn và cái gì không an toàn. Một hiểu lầm rất phổ biến là cho rằng toán tử `++` (tăng trước hoặc tăng sau) mang tính nguyên tử, nhưng rõ ràng không phải vậy. Điều đó có nghĩa là bạn cần biết:

- Đâu là các đối tượng/giá trị dùng chung (shared objects/values).
- Đoạn mã nào có thể gây ra lỗi đọc/cập nhật đồng thời.
- Cách bảo vệ để ngăn chặn các sự cố đồng thời như vậy xảy ra.

---

## Hiểu rõ thư viện của bạn (Knowing Your Library)

### Framework Executor (Executor Framework)

Như đã minh họa trong `ExecutorClientScheduler.java` (Listing A-1), framework `Executor` được giới thiệu từ Java 5 cho phép thực thi đa luồng tinh vi bằng cách sử dụng các bể luồng (thread pools). Đây là một lớp thuộc gói `java.util.concurrent`.

Nếu bạn đang tạo luồng thủ công mà không dùng thread pool, hoặc đang dùng một thread pool tự viết bằng tay, bạn nên cân nhắc chuyển sang dùng `Executor`. Nó sẽ giúp mã nguồn của bạn sạch hơn, dễ theo dõi hơn và gọn hơn.

Framework `Executor` sẽ gom luồng vào bể, tự động điều chỉnh kích thước và tạo lại luồng nếu cần thiết. Nó cũng hỗ trợ `Future` — một cấu trúc rất phổ biến trong lập trình đồng thời. Framework `Executor` làm việc tốt với các lớp cài đặt `Runnable` lẫn các lớp cài đặt giao diện `Callable`. Một `Callable` trông giống như `Runnable`, nhưng có thể trả về một kết quả — nhu cầu rất thường gặp trong các giải pháp đa luồng.

`Future` đặc biệt hữu ích khi mã nguồn cần thực thi nhiều tác vụ độc lập và chờ tất cả chúng hoàn thành:

```java
public String processRequest(String message) throws Exception {
    Callable<String> makeExternalCall = new Callable<String>() {
        public String call() throws Exception {
            String result = "";
            // thực hiện lời gọi ra bên ngoài
            return result;
        }
    };

    Future<String> result = executorService.submit(makeExternalCall);
    String partialResult = doSomeLocalProcessing();
    return result.get() + partialResult;
}
```

Trong ví dụ này, phương thức khởi chạy tác vụ `makeExternalCall`, đồng thời tiếp tục xử lý các công việc cục bộ khác. Dòng cuối cùng gọi `result.get()`, lời gọi này sẽ chặn (block) luồng hiện tại cho đến khi `Future` hoàn tất.

### Các giải pháp không chặn (Nonblocking Solutions)

Máy ảo Java 5 tận dụng thiết kế của các bộ xử lý hiện đại vốn hỗ trợ các phép cập nhật không chặn (nonblocking) đáng tin cậy. Chẳng hạn, xét một lớp sử dụng đồng bộ hóa (và do đó gây chặn — blocking) để cung cấp thao tác cập nhật giá trị an toàn luồng (thread-safe):

```java
public class ObjectWithValue {
    private int value;
    public void synchronized incrementValue() { ++value; }
    public int getValue() { return value; }
}
```

Java 5 cung cấp một loạt lớp mới dành cho những tình huống như thế này: `AtomicBoolean`, `AtomicInteger`, và `AtomicReference` là ba ví dụ; còn có nhiều lớp khác nữa. Chúng ta có thể viết lại đoạn mã trên theo hướng không chặn như sau:

```java
public class ObjectWithValue {
    private AtomicInteger value = new AtomicInteger(0);

    public void incrementValue() {
        value.incrementAndGet();
    }

    public int getValue() {
        return value.get();
    }
}
```

Mặc dù phiên bản này sử dụng một đối tượng thay vì kiểu nguyên thủy (primitive) và gọi phương thức như `incrementAndGet()` thay vì `++`, hiệu năng của lớp này hầu như luôn vượt trội so với phiên bản trước. Trong một số trường hợp nó chỉ nhanh hơn một chút, nhưng các trường hợp nó chậm hơn hầu như không tồn tại.

Làm thế nào điều này lại khả thi? Các bộ xử lý hiện đại đều có một thao tác thường gọi là **So sánh và Hoán đổi (Compare and Swap — CAS)**. Thao tác này tương tự như *khóa lạc quan (optimistic locking)* trong cơ sở dữ liệu, trong khi phiên bản dùng `synchronized` tương tự như *khóa bi quan (pessimistic locking)*.

Từ khóa `synchronized` luôn luôn chiếm khóa, ngay cả khi không hề có luồng thứ hai nào đang cố cập nhật cùng giá trị đó. Dù hiệu năng của khóa nội tại (intrinsic locks) đã được cải thiện qua từng phiên bản Java, chúng vẫn tốn kém.

Phiên bản không chặn bắt đầu với giả định rằng nhiều luồng nhìn chung không sửa đổi cùng một giá trị đủ thường xuyên để gây ra xung đột. Thay vào đó, nó phát hiện hiệu quả xem tình huống xung đột có xảy ra hay không và thử lại cho đến khi việc cập nhật thành công. Cơ chế phát hiện này hầu như luôn ít tốn kém hơn việc chiếm khóa, ngay cả trong tình huống tranh chấp từ trung bình đến cao.

Máy ảo thực hiện điều này như thế nào? Phép toán CAS mang tính nguyên tử. Về mặt logic, phép toán CAS hoạt động gần giống đoạn mã minh họa sau:

```java
int variableBeingSet;

void simulateNonBlockingSet(int newValue) {
    int currentValue;
    do {
        currentValue = variableBeingSet;
    } while (currentValue != compareAndSwap(currentValue, newValue));
}

int synchronized compareAndSwap(int currentValue, int newValue) {
    if (variableBeingSet == currentValue) {
        variableBeingSet = newValue;
        return currentValue;
    }
    return variableBeingSet;
}
```

Khi một phương thức cố cập nhật một biến dùng chung, phép toán CAS kiểm tra xem biến sắp ghi có còn giữ nguyên giá trị gần nhất mà nó biết hay không. Nếu đúng, biến sẽ được thay đổi sang giá trị mới. Nếu không, biến sẽ không bị ghi đè vì một luồng khác đã kịp chen ngang. Phương thức đang thử cập nhật (dùng CAS) nhận thấy thay đổi chưa được thực hiện và lặp lại quá trình thử.

### Các lớp không an toàn luồng (Nonthread-Safe Classes)

Có một số lớp về bản chất không an toàn luồng. Dưới đây là một vài ví dụ:

- `SimpleDateFormat`
- Các kết nối cơ sở dữ liệu (Database Connections)
- Các cấu trúc chứa (Containers) trong `java.util`
- `Servlets`

Lưu ý rằng một số lớp tập hợp (collection) có từng phương thức riêng lẻ là an toàn luồng. Tuy nhiên, bất kỳ thao tác nào liên quan đến việc gọi nhiều hơn một phương thức thì **không** an toàn luồng. Ví dụ, nếu bạn không muốn ghi đè một phần tử trong `Hashtable` khi khóa đó đã tồn tại, bạn có thể viết đoạn mã sau:

```java
if (!hashTable.containsKey(someKey)) {
    hashTable.put(someKey, new SomeValue());
}
```

Mỗi phương thức riêng lẻ đều an toàn luồng. Tuy nhiên, một luồng khác vẫn có thể thêm giá trị vào đúng khoảng giữa hai lời gọi `containsKey` và `put`. Có một vài lựa chọn để xử lý vấn đề này:

- **Khóa `Hashtable` trước, và đảm bảo mọi nơi khác dùng `Hashtable` cũng làm điều tương tự — khóa phía máy khách (*client-based locking*):**

```java
synchronized (map) {
    if (!map.conainsKey(key))
        map.put(key, value);
}
```

- **Bọc `Hashtable` trong một đối tượng riêng và cung cấp một API khác — khóa phía máy chủ (*server-based locking*) sử dụng mẫu thiết kế `ADAPTER`:**

```java
public class WrappedHashtable<K, V> {
    private Map<K, V> map = new Hashtable<K, V>();

    public synchronized void putIfAbsent(K key, V value) {
        if (map.containsKey(key))
            map.put(key, value);
    }
}
```

- **Sử dụng các lớp tập hợp an toàn luồng:**

```java
ConcurrentHashMap<Integer, String> map = new ConcurrentHashMap<Integer, String>();
map.putIfAbsent(key, value);
```

Các tập hợp trong gói `java.util.concurrent` đã tích hợp sẵn những thao tác như `putIfAbsent()` để xử lý gọn gàng các tình huống như vậy.

---

## Sự phụ thuộc giữa các phương thức có thể làm hỏng mã đồng thời (Dependencies Between Methods Can Break Concurrent Code)

Dưới đây là một ví dụ rất nhỏ minh họa cách sự phụ thuộc giữa các phương thức được hình thành:

```java
public class IntegerIterator implements Iterator<Integer> {
    private Integer nextValue = 0;

    public synchronized boolean hasNext() {
        return nextValue < 100000;
    }

    public synchronized Integer next() {
        if (nextValue == 100000)
            throw new IteratorPastEndException();
        return nextValue++;
    }

    public synchronized Integer getNextValue() {
        return nextValue;
    }
}
```

Đây là đoạn mã sử dụng `IntegerIterator`:

```java
IntegerIterator iterator = new IntegerIterator();
while (iterator.hasNext()) {
    int nextValue = iterator.next();
    // làm gì đó với nextValue
}
```

Nếu chỉ một luồng thực thi đoạn mã này, sẽ không có vấn đề gì. Nhưng điều gì sẽ xảy ra nếu hai luồng cùng chia sẻ một thực thể duy nhất của `IntegerIterator` với ý định mỗi luồng sẽ xử lý các giá trị nó lấy được, và mỗi phần tử trong danh sách chỉ được xử lý đúng một lần? Hầu hết thời gian sẽ chẳng có gì xấu xảy ra; hai luồng vui vẻ chia sẻ danh sách, xử lý các phần tử mà iterator cấp cho và dừng lại khi iterator đi hết. Tuy nhiên, tồn tại một xác suất nhỏ là ở đúng phần tử cuối cùng của vòng lặp, hai luồng sẽ can thiệp lẫn nhau khiến một luồng vượt quá điểm cuối của iterator và ném ra ngoại lệ.

Vấn đề nằm ở đây: Luồng 1 hỏi `hasNext()`, kết quả trả về `true`. Luồng 1 bị chiếm quyền thực thi (preempted), sau đó Luồng 2 hỏi cùng câu hỏi đó, kết quả vẫn là `true`. Luồng 2 bèn gọi `next()`, nhận về giá trị như mong đợi nhưng đồng thời gây ra tác dụng phụ làm cho `hasNext()` từ giờ trở đi trả về `false`. Luồng 1 chạy tiếp, vẫn đinh ninh `hasNext()` đang là `true`, rồi gọi `next()`. Mặc dù từng phương thức riêng lẻ đều được gắn `synchronized`, phía client lại sử dụng đến **hai** phương thức phụ thuộc nhau.

Đây là một vấn đề rất thực tế và là ví dụ điển hình cho kiểu lỗi hay xuất hiện trong mã nguồn đồng thời. Trong tình huống cụ thể này, lỗi càng đặc biệt tinh vi vì thời điểm duy nhất nó gây ra sự cố là ở vòng lặp cuối cùng của iterator. Nếu hai luồng tình cờ chuyển ngữ cảnh đúng khoảnh khắc đó, một trong hai luồng sẽ vượt quá giới hạn cuối của iterator. Đây chính là loại lỗi chỉ bộc phát rất lâu sau khi hệ thống đã đưa vào vận hành (production), và vô cùng khó lần ra dấu vết.

Bạn có ba lựa chọn:

- Chấp nhận lỗi xảy ra (Tolerate the failure).
- Giải quyết vấn đề bằng cách thay đổi phía máy khách: *khóa phía máy khách (client-based locking)*.
- Giải quyết vấn đề bằng cách thay đổi phía máy chủ (và kéo theo thay đổi ở máy khách): *khóa phía máy chủ (server-based locking)*.

### Chấp nhận lỗi xảy ra (Tolerate the Failure)

Đôi khi bạn có thể bố trí mọi thứ sao cho lỗi xảy ra không gây hại gì. Ví dụ, client ở trên có thể bắt (catch) ngoại lệ và dọn dẹp. Thành thật mà nói, cách này khá cẩu thả. Nó chẳng khác nào việc xử lý rò rỉ bộ nhớ bằng cách khởi động lại máy chủ vào nửa đêm.

### Khóa phía máy khách (Client-Based Locking)

Để `IntegerIterator` hoạt động chính xác với nhiều luồng, hãy sửa client này (và mọi client khác) như sau:

```java
IntegerIterator iterator = new IntegerIterator();
while (true) {
    int nextValue;
    synchronized (iterator) {
        if (!iterator.hasNext())
            break;
        nextValue = iterator.next();
    }
    doSometingWith(nextValue);
}
```

Mỗi client đều phải tự tạo khóa thông qua từ khóa `synchronized`. Sự lặp lại này vi phạm nguyên lý DRY (*Don't Repeat Yourself*), nhưng đôi khi lại là điều bắt buộc nếu mã nguồn đang dùng các công cụ bên thứ ba không an toàn luồng.

Chiến lược này rất rủi ro vì **tất cả** lập trình viên sử dụng đối tượng server đều phải nhớ khóa nó trước khi dùng và mở khóa khi xong. Rất nhiều (rất nhiều!) năm về trước, tôi từng làm việc trên một hệ thống áp dụng khóa phía máy khách lên một tài nguyên dùng chung. Tài nguyên này được sử dụng ở hàng trăm vị trí khác nhau khắp mã nguồn. Một lập trình viên tội nghiệp đã quên khóa tài nguyên ở đúng một chỗ trong số đó.

Hệ thống đó là một hệ thống chia sẻ thời gian đa thiết bị đầu cuối (multi-terminal time-sharing system) chạy phần mềm kế toán cho Chi hội 705 (Local 705) của nghiệp đoàn tài xế xe tải. Chiếc máy tính đặt trong một phòng nâng sàn, kiểm soát nhiệt độ cách trụ sở Chi hội 705 chừng 50 dặm về phía bắc. Tại trụ sở có hàng chục nhân viên nhập liệu gõ các khoản thu hội phí nghiệp đoàn trên các máy trạm (terminal). Các máy trạm này nối về máy tính trung tâm qua đường dây điện thoại thuê riêng và modem bán song công tốc độ 600bps. *(Chuyện này xảy ra từ rất, rất lâu rồi.)*

Khoảng mỗi ngày một lần, một trong các máy trạm lại bị "treo cứng" (*lock up*). Chẳng có quy luật hay lý do nào cả. Hiện tượng treo không thiên vị máy trạm nào hay khung giờ nào. Cảm giác như có ai đó tung xúc xắc để chọn ngẫu nhiên thời điểm và máy trạm phải treo. Đôi khi nhiều hơn một máy trạm bị treo cùng lúc. Đôi khi nhiều ngày liền trôi qua êm ả chẳng có máy nào bị treo.

Ban đầu cách duy nhất để xử lý là khởi động lại hệ thống. Nhưng việc khởi động lại rất khó điều phối. Chúng tôi phải gọi điện về trụ sở để mọi người kết thúc công việc dang dở trên tất cả các máy trạm. Sau đó chúng tôi mới có thể tắt máy và khởi động lại. Nếu ai đó đang xử lý một tác vụ quan trọng kéo dài một hai tiếng, chiếc máy trạm bị treo đành phải nằm im như vậy.

Sau vài tuần gỡ lỗi, chúng tôi tìm ra nguyên nhân là bộ đếm của một bộ đệm vòng (ring-buffer counter) bị lệch pha so với con trỏ của nó. Bộ đệm này điều khiển dữ liệu xuất ra màn hình máy trạm. Giá trị con trỏ báo rằng bộ đệm đang rỗng, nhưng bộ đếm lại báo rằng bộ đệm đã đầy. Vì nó rỗng nên chẳng có gì để hiển thị; nhưng vì nó cũng đang đầy nên không thể đẩy thêm gì vào bộ đệm để hiển thị lên màn hình.

Thế là chúng tôi biết *tại sao* các máy trạm bị treo, nhưng vẫn chưa biết *tại sao* bộ đệm vòng lại bị lệch pha. Vì vậy chúng tôi viết một bản vá tạm (hack) để vượt qua sự cố. Trên chiếc máy tính đó có thể đọc trạng thái các công tắc ở bảng điều khiển mặt trước. *(Chuyện này xảy ra từ rất, rất, rất lâu rồi.)* Chúng tôi viết một hàm bẫy (trap) nhỏ để phát hiện khi một trong các công tắc này được gạt, rồi đi tìm xem có bộ đệm vòng nào vừa rỗng vừa đầy hay không. Nếu tìm thấy, hàm sẽ đặt lại bộ đệm đó về trạng thái rỗng. Thế là xong! Các máy trạm bị treo lập tức hiển thị trở lại.

Nhờ vậy chúng tôi không còn phải khởi động lại hệ thống mỗi khi máy trạm treo nữa. Phía Chi hội chỉ cần gọi điện báo có máy bị treo, và chúng tôi chỉ việc đi vào phòng máy tính rồi gạt một cái công tắc.

Tất nhiên thỉnh thoảng họ làm việc vào cuối tuần, còn chúng tôi thì không. Thế là chúng tôi thêm một hàm vào bộ lập lịch (scheduler) để cứ mỗi phút kiểm tra toàn bộ các bộ đệm vòng một lần và đặt lại bất kỳ bộ đệm nào vừa rỗng vừa đầy. Việc này giúp màn hình tự thông suốt trước cả khi bên Chi hội kịp nhấc máy gọi điện.

Phải mất thêm vài tuần nữa cặm cụi dò từng trang giấy in mã hợp ngữ nguyên khối (monolithic assembly), chúng tôi mới tìm ra thủ phạm. Chúng tôi đã làm phép tính toán học và suy ra tần suất xảy ra lỗi treo khớp với đúng một chỗ sử dụng bộ đệm vòng duy nhất không được bảo vệ. Thế nên việc duy nhất cần làm là tìm ra đúng một chỗ dùng sai đó. Đáng tiếc, thời đó xưa đến mức chúng tôi chẳng có công cụ tìm kiếm (search), tham chiếu chéo (cross reference) hay bất kỳ sự trợ giúp tự động nào. Chúng tôi đành phải dò bằng mắt qua từng tập bản in mã nguồn.

Tôi đã học được một bài học thấm thía vào mùa đông lạnh giá năm 1971 ở Chicago đó: **Khóa phía máy khách thật sự tệ hại.**

### Khóa phía máy chủ (Server-Based Locking)

Ta có thể loại bỏ sự lặp mã bằng cách sửa đổi `IntegerIterator` như sau:

```java
public class IntegerIteratorServerLocked {
    private Integer nextValue = 0;

    public synchronized Integer getNextOrNull() {
        if (nextValue < 100000)
            return nextValue++;
        else
            return null;
    }
}
```

Và mã nguồn phía client cũng thay đổi tương ứng:

```java
while (true) {
    Integer nextValue = iterator.getNextOrNull();
    if (next == null)
        break;
    // làm gì đó với nextValue
}
```

Trong trường hợp này, chúng ta thực chất đã thay đổi API của lớp để nó có nhận thức về đa luồng (*multithread aware*)[^3]. Client cần kiểm tra giá trị `null` thay vì kiểm tra `hasNext()`.

Nhìn chung bạn nên ưu tiên khóa phía máy chủ vì những lý do sau:

- **Giảm lặp mã** — Khóa phía máy khách buộc mọi client phải tự khóa server đúng cách. Khi đưa mã khóa vào bên trong server, các client có thể tự do sử dụng đối tượng mà không phải lo viết thêm mã khóa.
- **Cho phép hiệu năng tốt hơn** — Bạn có thể tráo đổi một server an toàn luồng sang một server không an toàn luồng khi triển khai ở môi trường đơn luồng, nhờ đó loại bỏ hoàn toàn chi phí đồng bộ hóa.
- **Giảm khả năng phát sinh lỗi** — Chỉ cần một lập trình viên quên khóa đúng cách là đủ gây họa.
- **Áp đặt một chính sách duy nhất** — Chính sách khóa nằm tại một nơi duy nhất (server), thay vì rải rác ở nhiều nơi (từng client).
- **Thu hẹp phạm vi của các biến dùng chung** — Client không cần biết đến các biến đó hay cách chúng được khóa. Mọi thứ đều được che giấu trong server. Khi có sự cố xảy ra, số chỗ phải kiểm tra ít hơn nhiều.

Còn nếu bạn không sở hữu mã nguồn của server thì sao?

- **Dùng mẫu `ADAPTER` để đổi API và bổ sung khóa:**

```java
public class ThreadSafeIntegerIterator {
    private IntegerIterator iterator = new IntegerIterator();

    public synchronized Integer getNextOrNull() {
        if (iterator.hasNext())
            return iterator.next();
        return null;
    }
}
```

- **HOẶC tốt hơn nữa**, hãy sử dụng các lớp tập hợp an toàn luồng vốn đã có sẵn giao diện mở rộng.

---

## Tăng thông lượng (Increasing Throughput)

Giả sử chúng ta muốn truy cập mạng và đọc nội dung của một tập các trang web từ một danh sách URL. Mỗi khi đọc xong một trang, ta sẽ phân tích cú pháp (parse) nó để tích lũy một số số liệu thống kê. Sau khi đã đọc hết tất cả các trang, ta sẽ in ra một báo cáo tổng kết.

Lớp sau đây trả về nội dung của một trang dựa trên một URL cho trước:

```java
public class PageReader {
    // ...
    public String getPageFor(String url) {
        HttpMethod method = new GetMethod(url);
        try {
            httpClient.executeMethod(method);
            String response = method.getResponseBodyAsString();
            return response;
        } catch (Exception e) {
            handle(e);
        } finally {
            method.releaseConnection();
        }
    }
}
```

Lớp tiếp theo là iterator cung cấp nội dung các trang dựa trên một iterator danh sách URL:

```java
public class PageIterator {
    private PageReader reader;
    private URLIterator urls;

    public PageIterator(PageReader reader, URLIterator urls) {
        this.urls = urls;
        this.reader = reader;
    }

    public synchronized String getNextPageOrNull() {
        if (urls.hasNext())
            getPageFor(urls.next());
        else
            return null;
    }

    public String getPageFor(String url) {
        return reader.getPageFor(url);
    }
}
```

Một thực thể của `PageIterator` có thể được chia sẻ giữa nhiều luồng khác nhau, mỗi luồng dùng thực thể `PageReader` riêng của mình để đọc và phân tích các trang mà nó lấy từ iterator.

Lưu ý rằng chúng ta đã giữ khối `synchronized` rất nhỏ. Nó chỉ chứa đúng đoạn găng (critical section) nằm sâu bên trong `PageIterator`. Luôn tốt hơn nếu đồng bộ hóa ít nhất có thể, thay vì đồng bộ hóa nhiều nhất có thể.

### Tính toán thông lượng cho đơn luồng (Single-Thread Calculation of Throughput)

Bây giờ hãy làm một vài phép tính đơn giản. Để phục vụ lập luận, giả sử các thông số sau:

- Thời gian I/O để tải một trang (trung bình): 1 giây.
- Thời gian xử lý để phân tích (parse) trang (trung bình): 0,5 giây.
- I/O tiêu tốn 0% CPU trong khi phân tích tiêu tốn 100% CPU.

Với $N$ trang được xử lý bởi một luồng duy nhất, tổng thời gian thực thi là $1.5 \text{ giây} \times N$. Hình A-1 cho thấy lát cắt thời gian xử lý 13 trang, tốn khoảng 19,5 giây.

![Figure A-1: Minh họa xử lý đơn luồng](../image/appA_fig01.png)

*Hình A-1: Xử lý đơn luồng (Single thread).*

### Tính toán thông lượng cho đa luồng (Multithread Calculation of Throughput)

Nếu có thể tải các trang theo bất kỳ thứ tự nào và xử lý chúng độc lập với nhau, ta có thể dùng nhiều luồng để gia tăng thông lượng. Điều gì xảy ra nếu ta dùng 3 luồng? Ta có thể xử lý được bao nhiêu trang trong cùng khoảng thời gian đó?

Như bạn có thể thấy trong Hình A-2, giải pháp đa luồng cho phép công việc phân tích trang (giới hạn bởi CPU) chạy gối đầu (overlap) với công việc đọc trang (giới hạn bởi I/O). Trong thế giới lý tưởng, điều này đồng nghĩa bộ xử lý được khai thác trọn vẹn 100%. Mỗi lần đọc trang kéo dài 1 giây được gối đầu với hai lần phân tích trang. Do đó, ta có thể xử lý 2 trang mỗi giây — gấp **3 lần** thông lượng của giải pháp đơn luồng.

![Figure A-2: Minh họa xử lý đa luồng](../image/appA_fig02.png)

*Hình A-2: Ba luồng chạy đồng thời (Three concurrent threads).*

---

## Khóa chết (Deadlock)

Hãy tưởng tượng một ứng dụng Web có hai bể tài nguyên (resource pools) dùng chung với kích thước hữu hạn:

- Một bể kết nối cơ sở dữ liệu (database connections) phục vụ lưu trữ công việc đang xử lý cục bộ (local work in process storage).
- Một bể kết nối MQ tới một kho lưu trữ chính (master repository).

Giả sử ứng dụng này có hai thao tác là *tạo mới (create)* và *cập nhật (update)*:

- **Create** — Lấy kết nối tới kho lưu trữ chính và cơ sở dữ liệu. Giao tiếp với dịch vụ kho lưu trữ chính, sau đó lưu công việc vào cơ sở dữ liệu xử lý cục bộ.
- **Update** — Lấy kết nối tới cơ sở dữ liệu rồi mới tới kho lưu trữ chính. Đọc từ cơ sở dữ liệu xử lý cục bộ rồi gửi lên kho lưu trữ chính.

Điều gì xảy ra khi số lượng người dùng vượt quá kích thước của các bể tài nguyên? Giả sử mỗi bể có kích thước bằng 10:

- 10 người dùng cùng thực hiện thao tác `create`, nên toàn bộ 10 kết nối cơ sở dữ liệu bị chiếm giữ, và mỗi luồng bị ngắt quãng sau khi đã lấy được kết nối cơ sở dữ liệu nhưng trước khi kịp lấy kết nối tới kho lưu trữ chính.
- 10 người dùng cùng thực hiện thao tác `update`, nên toàn bộ 10 kết nối tới kho lưu trữ chính bị chiếm giữ, và mỗi luồng bị ngắt quãng sau khi đã lấy được kết nối kho lưu trữ chính nhưng trước khi kịp lấy kết nối cơ sở dữ liệu.
- Lúc này, 10 luồng `create` phải chờ để lấy một kết nối kho lưu trữ chính, còn 10 luồng `update` lại phải chờ để lấy một kết nối cơ sở dữ liệu.
- **Deadlock (Khóa chết).** Hệ thống không bao giờ tự phục hồi được nữa.

Tình huống này nghe có vẻ khó xảy ra, nhưng ai lại muốn một hệ thống cứ cách tuần lại đóng băng hoàn toàn một lần? Ai lại muốn gỡ lỗi một hệ thống mà triệu chứng quá khó tái hiện? Đây chính là loại lỗi xảy ra trên môi trường thực tế rồi mất hàng tuần mới giải quyết nổi.

Một "giải pháp" phổ biến là chèn thêm các câu lệnh ghi log gỡ lỗi (debugging statements) để tìm hiểu xem chuyện gì đang diễn ra. Tất nhiên, chính những câu lệnh gỡ lỗi đó lại làm thay đổi hành vi thời gian của mã nguồn đủ nhiều để deadlock không xảy ra ở tình huống cũ nữa mà chuyển sang tình huống khác, phải nhiều tháng sau mới tái diễn[^4].

Để thực sự giải quyết triệt để vấn đề deadlock, chúng ta cần hiểu điều gì gây ra nó. Có **bốn điều kiện** bắt buộc để deadlock xảy ra:

- Loại trừ lẫn nhau (*Mutual exclusion*)
- Giữ và chờ (*Lock & wait*)
- Không chiếm quyền (*No preemption*)
- Chờ vòng tròn (*Circular wait*)

### Loại trừ lẫn nhau (Mutual Exclusion)

Loại trừ lẫn nhau xảy ra khi nhiều luồng cần dùng chung các tài nguyên, và các tài nguyên đó:

- Không thể được sử dụng đồng thời bởi nhiều luồng cùng một lúc.
- Có số lượng hữu hạn.

Ví dụ điển hình cho loại tài nguyên này là kết nối cơ sở dữ liệu, một tệp đang mở để ghi, một khóa bản ghi (record lock), hay một semaphore.

### Giữ và chờ (Lock & Wait)

Một khi luồng đã chiếm giữ một tài nguyên, nó sẽ không giải phóng tài nguyên đó cho đến khi nó chiếm được toàn bộ các tài nguyên khác mình cần và hoàn thành công việc.

### Không chiếm quyền (No Preemption)

Một luồng không thể tước đoạt tài nguyên từ tay luồng khác. Một khi một luồng đang nắm giữ tài nguyên, cách duy nhất để luồng khác có được tài nguyên đó là luồng đang nắm giữ tự nguyện nhả ra.

### Chờ vòng tròn (Circular Wait)

Điều kiện này còn được gọi là *"cái ôm tử thần" (the deadly embrace)*. Hãy tưởng tượng hai luồng `T1` và `T2`, cùng hai tài nguyên `R1` và `R2`. `T1` đang giữ `R1`, `T2` đang giữ `R2`. `T1` đồng thời cần `R2`, còn `T2` lại cần `R1`. Điều này tạo nên sơ đồ như Hình A-3:

![Figure A-3: Mô hình chờ vòng tròn gây Deadlock](../image/appA_fig03.png)

*Hình A-3: Mô hình chờ vòng tròn gây Deadlock.*

Cả bốn điều kiện này phải **đồng thời** thỏa mãn thì deadlock mới có thể xảy ra. Phá vỡ bất kỳ điều kiện nào trong bốn điều kiện trên thì deadlock sẽ không thể xảy ra.

### Phá vỡ điều kiện Loại trừ lẫn nhau (Breaking Mutual Exclusion)

Một chiến lược để tránh deadlock là né tránh điều kiện loại trừ lẫn nhau. Bạn có thể làm điều này bằng cách:

- Sử dụng các tài nguyên cho phép truy cập đồng thời, ví dụ `AtomicInteger`.
- Tăng số lượng tài nguyên lên sao cho bằng hoặc lớn hơn số luồng cạnh tranh.
- Kiểm tra xem toàn bộ các tài nguyên bạn cần đều đang rảnh trước khi chiếm giữ bất kỳ tài nguyên nào.

Đáng tiếc là hầu hết tài nguyên đều hữu hạn và không cho phép sử dụng đồng thời. Hơn nữa, việc xác định danh tính của tài nguyên thứ hai thường lại phụ thuộc vào kết quả thao tác trên tài nguyên thứ nhất. Nhưng đừng nản chí; chúng ta vẫn còn ba điều kiện nữa.

### Phá vỡ điều kiện Giữ và chờ (Breaking Lock & Wait)

Bạn cũng có thể loại bỏ deadlock nếu từ chối việc chờ đợi. Hãy kiểm tra từng tài nguyên trước khi chiếm giữ; nếu gặp bất kỳ tài nguyên nào đang bận, hãy nhả hết toàn bộ các tài nguyên đã giữ và bắt đầu lại từ đầu.

Cách tiếp cận này có thể dẫn đến một số vấn đề tiềm ẩn:

- **Đói tài nguyên (Starvation)** — Một luồng liên tục không thể chiếm được các tài nguyên nó cần (có thể vì nó đòi hỏi một tổ hợp tài nguyên đặc thù hiếm khi cùng lúc rảnh rỗi).
- **Khóa sống (Livelock)** — Nhiều luồng có thể rơi vào vòng lặp đồng bộ với nhau: cùng chiếm một tài nguyên rồi cùng nhả tài nguyên đó ra, lặp đi lặp lại mãi mãi. Tình trạng này đặc biệt dễ xảy ra với các thuật toán lập lịch CPU đơn giản (như trên các thiết bị nhúng hoặc các thuật toán cân bằng luồng đơn sơ tự viết bằng tay).

Cả hai vấn đề này đều gây ra thông lượng kém. Vấn đề đầu dẫn đến mức sử dụng CPU thấp, còn vấn đề sau dẫn đến mức sử dụng CPU cao nhưng hoàn toàn vô ích.

Dù chiến lược này nghe có vẻ kém hiệu quả, nó vẫn tốt hơn là không làm gì. Ưu điểm của nó là hầu như lúc nào cũng có thể triển khai được khi mọi cách khác đều thất bại.

### Phá vỡ điều kiện Không chiếm quyền (Breaking Preemption)

Một chiến lược khác để tránh deadlock là cho phép các luồng lấy tài nguyên từ tay luồng khác. Việc này thường thực hiện qua một cơ chế yêu cầu đơn giản: khi một luồng phát hiện tài nguyên đang bận, nó đề nghị luồng đang sở hữu nhả tài nguyên ra. Nếu luồng sở hữu đó cũng đang phải chờ một tài nguyên khác, nó sẽ giải phóng tất cả tài nguyên mình đang giữ và bắt đầu lại.

Cách này tương tự chiến lược trước nhưng có ưu điểm là một luồng vẫn được phép chờ tài nguyên. Điều đó làm giảm số lần phải khởi động lại từ đầu. Tuy nhiên hãy cẩn thận: việc quản lý toàn bộ các yêu cầu đòi tài nguyên qua lại như vậy có thể trở nên khá rắc rối.

### Phá vỡ điều kiện Chờ vòng tròn (Breaking Circular Wait)

Đây là cách tiếp cận phổ biến nhất để ngăn chặn deadlock. Với đa số hệ thống, nó chỉ đòi hỏi một quy ước đơn giản mà mọi bên cùng tuân thủ.

Trong ví dụ ở trên khi Luồng 1 cần Tài nguyên 1 và Tài nguyên 2, còn Luồng 2 cần Tài nguyên 2 rồi mới đến Tài nguyên 1, chỉ cần buộc cả Luồng 1 và Luồng 2 đều phải xin cấp phát tài nguyên theo cùng một thứ tự là đã triệt tiêu hoàn toàn khả năng chờ vòng tròn.

Tổng quát hơn, nếu mọi luồng đều thống nhất một thứ tự toàn cục (global ordering) cho các tài nguyên và tất cả đều xin cấp phát tài nguyên theo đúng thứ tự đó, thì deadlock là bất khả thi. Giống như mọi chiến lược khác, cách này cũng có những mặt hạn chế riêng:

- Thứ tự xin cấp phát có thể không trùng khớp với thứ tự sử dụng; do đó một tài nguyên phải xin ngay từ đầu có thể mãi đến cuối mới được dùng tới. Điều này khiến tài nguyên bị giữ khóa lâu hơn mức thực sự cần thiết.
- Đôi khi bạn không thể áp đặt thứ tự xin cấp phát tài nguyên. Nếu định danh (ID) của tài nguyên thứ hai chỉ có được sau khi thực hiện một thao tác trên tài nguyên thứ nhất, thì việc sắp thứ tự trước là bất khả thi.

Như vậy có nhiều cách để tránh deadlock. Một số cách dẫn tới đói tài nguyên, trong khi số khác lại ngốn nhiều CPU và giảm độ phản hồi. *TANSTAAFL!*[^5]

Cô lập phần mã nguồn liên quan đến luồng trong giải pháp của bạn để dễ dàng tinh chỉnh và thử nghiệm là một cách cực kỳ mạnh mẽ nhằm có được những hiểu biết cần thiết, từ đó chọn ra chiến lược tốt nhất.

---

## Kiểm thử mã nguồn đa luồng (Testing Multithreaded Code)

Làm thế nào để viết một bài kiểm thử chứng minh đoạn mã sau bị lỗi?

```java
01: public class ClassWithThreadingProblem {
02:     int nextId;
03:
04:     public int takeNextId() {
05:         return nextId++;
06:     }
07: }
```

Dưới đây là mô tả một bài kiểm thử sẽ chứng minh đoạn mã trên bị lỗi:

- Ghi nhớ giá trị hiện tại của `nextId`.
- Tạo hai luồng, cả hai đều gọi `takeNextId()` một lần.
- Kiểm chứng xem `nextId` có lớn hơn giá trị ban đầu đúng 2 đơn vị hay không.
- Chạy lặp lại cho đến khi chứng minh được rằng `nextId` chỉ tăng thêm 1 thay vì 2.

Listing A-2 minh họa một bài kiểm thử như vậy:

**Listing A-2: `ClassWithThreadingProblemTest.java`**

```java
01: package example;
02:
03: import static org.junit.Assert.fail;
04:
05: import org.junit.Test;
06:
07: public class ClassWithThreadingProblemTest {
08:     @Test
09:     public void twoThreadsShouldFailEventually() throws Exception {
10:         final ClassWithThreadingProblem classWithThreadingProblem
                = new ClassWithThreadingProblem();
11:
12:         Runnable runnable = new Runnable() {
13:             public void run() {
14:                 classWithThreadingProblem.takeNextId();
15:             }
16:         };
17:
18:         for (int i = 0; i < 50000; ++i) {
19:             int startingId = classWithThreadingProblem.lastId;
20:             int expectedResult = 2 + startingId;
21:
22:             Thread t1 = new Thread(runnable);
23:             Thread t2 = new Thread(runnable);
24:             t1.start();
25:             t2.start();
26:             t1.join();
27:             t2.join();
28:
29:             int endingId = classWithThreadingProblem.lastId;
30:
31:             if (endingId != expectedResult)
32:                 return;
33:         }
34:
35:         fail("Should have exposed a threading issue but it did not.");
36:     }
37: }
```

| Dòng | Mô tả |
| :--- | :--- |
| 10 | Tạo một thực thể duy nhất của `ClassWithThreadingProblem`. Lưu ý: ta phải dùng từ khóa `final` vì nó được sử dụng bên trong lớp ẩn danh (anonymous inner class) ở dưới. |
| 12–16 | Tạo một lớp ẩn danh sử dụng thực thể duy nhất của `ClassWithThreadingProblem`. |
| 18 | Chạy đoạn mã này "đủ" số lần để chứng minh mã nguồn bị lỗi, nhưng không quá nhiều đến mức bài test "chạy quá lâu". Đây là sự cân bằng khó khăn; ta không muốn chờ quá lâu mới thấy lỗi. Chọn con số này rất khó — dù lát nữa ta sẽ thấy cách giảm con số này xuống rất nhiều. |
| 19 | Ghi nhớ giá trị khởi đầu. Bài test này cố gắng chứng minh mã trong `ClassWithThreadingProblem` bị lỗi. Nếu bài test này **đạt (pass)**, nghĩa là nó đã chứng minh mã bị lỗi. Nếu bài test **thất bại (fail)**, nghĩa là bài test đã không thể chứng minh được mã bị lỗi. |
| 20 | Ta kỳ vọng giá trị cuối cùng sẽ lớn hơn giá trị hiện tại đúng 2 đơn vị. |
| 22–23 | Tạo hai luồng, cả hai cùng dùng đối tượng `runnable` tạo ở dòng 12–16. Điều này mở ra khả năng hai luồng cùng truy cập thực thể `ClassWithThreadingProblem` duy nhất và can thiệp lẫn nhau. |
| 24–25 | Đưa hai luồng vào trạng thái sẵn sàng chạy. |
| 26–27 | Chờ cả hai luồng hoàn tất trước khi kiểm tra kết quả. |
| 29 | Ghi nhận giá trị cuối cùng thực tế. |
| 31–32 | Giá trị `endingId` có khác với kỳ vọng không? Nếu có, `return` để kết thúc bài test — ta đã chứng minh được mã bị lỗi. Nếu không, thử lại vòng tiếp theo. |
| 35 | Nếu chạy tới tận đây, bài test đã không thể chứng minh mã nguồn sản phẩm (production code) bị lỗi trong khoảng thời gian "hợp lý"; bài kiểm thử của ta thất bại. Hoặc là mã nguồn không bị lỗi, hoặc ta chưa chạy đủ số vòng lặp để điều kiện lỗi kịp xảy ra. |

Bài kiểm thử này chắc chắn đã thiết lập đầy đủ điều kiện cho một lỗi cập nhật đồng thời. Tuy nhiên, lỗi này xảy ra quá hiếm đến mức trong đại đa số lần chạy, bài test sẽ không phát hiện ra.

Thực tế, để thực sự phát hiện ra vấn đề, ta phải nâng số vòng lặp lên hơn **một triệu**. Ngay cả khi đó, trong 10 lần chạy với số vòng lặp 1.000.000, lỗi chỉ xuất hiện đúng **một lần**. Điều đó có nghĩa là có lẽ ta phải đặt số vòng lặp lên hơn **một trăm triệu** mới thu được lỗi một cách đáng tin cậy. Bạn sẵn sàng ngồi chờ bao lâu?

Kể cả khi ta tinh chỉnh được bài test để bắt lỗi ổn định trên một máy, rất có thể ta vẫn phải tinh chỉnh lại bằng những thông số khác để tái hiện lỗi trên một máy tính khác, hệ điều hành khác hoặc phiên bản JVM khác.

Và đây mới chỉ là một vấn đề *đơn giản*. Nếu ta còn không thể dễ dàng chứng minh đoạn mã lỗi ở bài toán đơn giản này, làm sao ta có thể phát hiện ra những vấn đề thực sự phức tạp?

Vậy ta có thể áp dụng những cách tiếp cận nào để làm lộ ra lỗi đơn giản này? Và quan trọng hơn, làm sao viết các bài kiểm thử phơi bày lỗi trong những đoạn mã phức tạp hơn? Làm sao phát hiện mã nguồn có lỗi khi ta còn chẳng biết phải tìm ở đâu?

Dưới đây là một vài ý tưởng:

- **Kiểm thử Monte Carlo (Monte Carlo Testing).** Hãy thiết kế bài test thật linh hoạt để có thể tinh chỉnh tham số. Sau đó cho chạy đi chạy lại — chẳng hạn trên một máy chủ kiểm thử — và thay đổi ngẫu nhiên các giá trị tinh chỉnh. Nếu bài test có bất kỳ lần nào thất bại, mã nguồn đang có lỗi. Hãy bắt đầu viết các bài test này thật sớm để máy chủ tích hợp liên tục (CI server) bắt đầu chạy chúng ngay từ đầu. Nhân tiện, hãy nhớ ghi log cẩn thận các điều kiện tại thời điểm bài test thất bại.
- **Chạy kiểm thử trên mọi nền tảng triển khai đích (target deployment platforms).** Lặp đi lặp lại. Liên tục. Các bài test chạy càng lâu mà không gặp lỗi, thì càng có khả năng cao là:
  - Mã nguồn sản phẩm đúng, **hoặc**
  - Các bài test chưa đủ mạnh để phơi bày vấn đề.
- **Chạy kiểm thử trên máy có mức tải biến thiên (varying loads).** Nếu bạn có thể mô phỏng mức tải sát với môi trường vận hành thực tế, hãy làm điều đó.

Thế nhưng, ngay cả khi bạn làm đủ tất cả những việc trên, cơ hội tìm ra các lỗi đa luồng trong mã nguồn của bạn vẫn không cao lắm. Những lỗi hiểm hóc nhất là những lỗi có "tiết diện" nhỏ đến mức chỉ xảy ra một lần trong một tỷ cơ hội. Những lỗi như thế chính là nỗi kinh hoàng của các hệ thống phức tạp.

---

## Công cụ hỗ trợ kiểm thử mã nguồn dựa trên luồng (Tool Support for Testing Thread-Based Code)

IBM đã tạo ra một công cụ có tên **ConTest**[^6]. Công cụ này thực hiện gắn mã theo dõi/can thiệp (instrument) vào các lớp (classes) nhằm làm tăng khả năng các đoạn mã không an toàn luồng bộc lộ lỗi.

Chúng tôi không có bất kỳ mối liên hệ trực tiếp nào với IBM hay nhóm phát triển ConTest. Một đồng nghiệp đã giới thiệu nó cho chúng tôi. Chúng tôi nhận thấy khả năng tìm ra lỗi đa luồng cải thiện vượt bậc chỉ sau vài phút sử dụng.

Dưới đây là quy trình khái quát để sử dụng ConTest:

- Viết mã kiểm thử và mã sản phẩm, đảm bảo có các bài test được thiết kế riêng để mô phỏng nhiều người dùng dưới các mức tải thay đổi như đã đề cập ở trên.
- Dùng ConTest để gắn mã can thiệp (instrument) vào cả mã kiểm thử lẫn mã sản phẩm.
- Chạy các bài kiểm thử.

Khi chúng tôi dùng ConTest để gắn mã can thiệp, tỷ lệ phát hiện lỗi tăng vọt từ xấp xỉ **1 lỗi trong 10 triệu vòng lặp** lên xấp xỉ **1 lỗi trong 30 vòng lặp**. Dưới đây là số vòng lặp cần thiết để bắt được lỗi trong nhiều lần chạy thử sau khi instrument: `13, 23, 0, 54, 16, 14, 6, 69, 107, 49, 2`. Rõ ràng các lớp đã được instrument phát hiện lỗi sớm hơn rất nhiều và với độ tin cậy cao hơn hẳn.

---

## Kết luận (Conclusion)

Chương này chỉ là một chuyến ghé thăm rất ngắn ngủi xuyên qua vùng đất rộng lớn và đầy hiểm trở của lập trình đồng thời. Chúng ta mới chỉ chạm nhẹ vào bề nổi. Trọng tâm ở đây là những kỷ luật giúp giữ mã nguồn đồng thời được sạch sẽ, nhưng vẫn còn rất nhiều điều bạn cần học nếu muốn xây dựng các hệ thống đồng thời. Chúng tôi khuyên bạn nên bắt đầu với cuốn sách tuyệt vời của Doug Lea: *Concurrent Programming in Java: Design Principles and Patterns*[^7].

Trong phụ lục này, chúng ta đã bàn về lỗi cập nhật đồng thời cùng các kỷ luật đồng bộ hóa và khóa sạch sẽ giúp ngăn chặn nó. Chúng ta đã tìm hiểu cách đa luồng nâng cao thông lượng của hệ thống bị giới hạn bởi I/O và chỉ ra các kỹ thuật sạch sẽ để đạt được cải thiện đó. Chúng ta đã phân tích deadlock và các kỷ luật phòng tránh deadlock một cách rõ ràng. Cuối cùng, chúng ta đã bàn về các chiến lược phơi bày lỗi đồng thời bằng cách gắn mã can thiệp (instrumenting) vào mã nguồn của bạn.

---

## Hướng dẫn: Ví dụ mã nguồn đầy đủ (Tutorial: Full Code Examples)

### Client/Server không dùng đa luồng (Client/Server Nonthreaded)

**Listing A-3: `Server.java`**

```java
package com.objectmentor.clientserver.nonthreaded;

import java.io.IOException;
import java.net.ServerSocket;
import java.net.Socket;
import java.net.SocketException;
import common.MessageUtils;

public class Server implements Runnable {
    ServerSocket serverSocket;
    volatile boolean keepProcessing = true;

    public Server(int port, int millisecondsTimeout) throws IOException {
        serverSocket = new ServerSocket(port);
        serverSocket.setSoTimeout(millisecondsTimeout);
    }

    public void run() {
        System.out.printf("Server Starting\n");

        while (keepProcessing) {
            try {
                System.out.printf("accepting client\n");
                Socket socket = serverSocket.accept();
                System.out.printf("got client\n");
                process(socket);
            } catch (Exception e) {
                handle(e);
            }
        }
    }

    private void handle(Exception e) {
        if (!(e instanceof SocketException)) {
            e.printStackTrace();
        }
    }

    public void stopProcessing() {
        keepProcessing = false;
        closeIgnoringException(serverSocket);
    }

    void process(Socket socket) {
        if (socket == null)
            return;

        try {
            System.out.printf("Server: getting message\n");
            String message = MessageUtils.getMessage(socket);
            System.out.printf("Server: got message: %s\n", message);
            Thread.sleep(1000);
            System.out.printf("Server: sending reply: %s\n", message);
            MessageUtils.sendMessage(socket, "Processed: " + message);
            System.out.printf("Server: sent\n");
            closeIgnoringException(socket);
        } catch (Exception e) {
            e.printStackTrace();
        }
    }

    private void closeIgnoringException(Socket socket) {
        if (socket != null)
            try {
                socket.close();
            } catch (IOException ignore) {
            }
    }

    private void closeIgnoringException(ServerSocket serverSocket) {
        if (serverSocket != null)
            try {
                serverSocket.close();
            } catch (IOException ignore) {
            }
    }
}
```

**Listing A-4: `ClientTest.java`**

> *Chú thích người dịch: Trong ấn bản gốc tiếng Anh của sách Clean Code, Listing A-4 mang tiêu đề `ClientTest.java` nhưng bị lỗi in ấn (vô tình in trùng lại mã nguồn của `Server.java`). Bản dịch giữ nguyên đoạn mã theo nguyên bản.*

```java
package com.objectmentor.clientserver.nonthreaded;

import java.io.IOException;
import java.net.ServerSocket;
import java.net.Socket;
import java.net.SocketException;
import common.MessageUtils;

public class Server implements Runnable {
    ServerSocket serverSocket;
    volatile boolean keepProcessing = true;

    public Server(int port, int millisecondsTimeout) throws IOException {
        serverSocket = new ServerSocket(port);
        serverSocket.setSoTimeout(millisecondsTimeout);
    }

    public void run() {
        System.out.printf("Server Starting\n");

        while (keepProcessing) {
            try {
                System.out.printf("accepting client\n");
                Socket socket = serverSocket.accept();
                System.out.printf("got client\n");
                process(socket);
            } catch (Exception e) {
                handle(e);
            }
        }
    }

    private void handle(Exception e) {
        if (!(e instanceof SocketException)) {
            e.printStackTrace();
        }
    }

    public void stopProcessing() {
        keepProcessing = false;
        closeIgnoringException(serverSocket);
    }

    void process(Socket socket) {
        if (socket == null)
            return;

        try {
            System.out.printf("Server: getting message\n");
            String message = MessageUtils.getMessage(socket);
            System.out.printf("Server: got message: %s\n", message);
            Thread.sleep(1000);
            System.out.printf("Server: sending reply: %s\n", message);
            MessageUtils.sendMessage(socket, "Processed: " + message);
            System.out.printf("Server: sent\n");
            closeIgnoringException(socket);
        } catch (Exception e) {
            e.printStackTrace();
        }
    }

    private void closeIgnoringException(Socket socket) {
        if (socket != null)
            try {
                socket.close();
            } catch (IOException ignore) {
            }
    }

    private void closeIgnoringException(ServerSocket serverSocket) {
        if (serverSocket != null)
            try {
                serverSocket.close();
            } catch (IOException ignore) {
            }
    }
}
```

**Listing A-5: `MessageUtils.java`**

```java
package common;

import java.io.IOException;
import java.io.InputStream;
import java.io.ObjectInputStream;
import java.io.ObjectOutputStream;
import java.io.OutputStream;
import java.net.Socket;

public class MessageUtils {
    public static void sendMessage(Socket socket, String message)
            throws IOException {
        OutputStream stream = socket.getOutputStream();
        ObjectOutputStream oos = new ObjectOutputStream(stream);
        oos.writeUTF(message);
        oos.flush();
    }

    public static String getMessage(Socket socket) throws IOException {
        InputStream stream = socket.getInputStream();
        ObjectInputStream ois = new ObjectInputStream(stream);
        return ois.readUTF();
    }
}
```

### Client/Server sử dụng đa luồng (Client/Server Using Threads)

Để chuyển server sang sử dụng đa luồng, chỉ cần thay đổi phương thức `process` (phần bọc trong `Runnable` và khởi chạy `Thread` là các dòng mới thêm vào):

```java
void process(final Socket socket) {
    if (socket == null)
        return;

    Runnable clientHandler = new Runnable() {
        public void run() {
            try {
                System.out.printf("Server: getting message\n");
                String message = MessageUtils.getMessage(socket);
                System.out.printf("Server: got message: %s\n", message);
                Thread.sleep(1000);
                System.out.printf("Server: sending reply: %s\n", message);
                MessageUtils.sendMessage(socket, "Processed: " + message);
                System.out.printf("Server: sent\n");
                closeIgnoringException(socket);
            } catch (Exception e) {
                e.printStackTrace();
            }
        }
    };

    Thread clientConnection = new Thread(clientHandler);
    clientConnection.start();
}
```

---

## Chú thích (Footnotes)

[^1]: Bạn có thể tự kiểm chứng bằng cách chạy thử mã trước và sau khi sửa. Xem mã nguồn không dùng đa luồng ở phần *Client/Server không dùng đa luồng* và mã nguồn dùng đa luồng ở phần *Client/Server sử dụng đa luồng* ở cuối phụ lục.
[^2]: Đây là một cách mô hình hóa mang tính đơn giản hóa. Tuy nhiên, trong phạm vi thảo luận này, ta có thể dùng mô hình đơn giản hóa đó.
[^3]: Thực chất, giao diện `Iterator` vốn dĩ không an toàn luồng. Nó chưa bao giờ được thiết kế để dùng bởi nhiều luồng cùng lúc, nên điều này hoàn toàn không có gì bất ngờ.
[^4]: Ví dụ, ai đó thêm vài câu lệnh in thông tin gỡ lỗi và lỗi "biến mất". Thế là đoạn mã gỡ lỗi đó "sửa" được vấn đề và bị để nguyên trong hệ thống.
[^5]: *There ain't no such thing as a free lunch* — Không có bữa trưa nào miễn phí cả.
[^6]: http://www.haifa.ibm.com/projects/verification/contest/index.html
[^7]: Xem tài liệu tham khảo `[Lea99]`, trang 191.
