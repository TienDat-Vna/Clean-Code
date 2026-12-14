# CHƯƠNG 7: XỬ LÝ LỖI

_Tác giả: Michael Feathers_

![Minh họa mở đầu Chương 7 - Xử lý lỗi](../image/chap07_image01.png)

Có vẻ hơi kỳ lạ khi lại có một chương về xử lý lỗi trong một cuốn sách về mã sạch. Xử lý lỗi chỉ là một trong những việc mà tất cả chúng ta đều phải làm khi lập trình. Dữ liệu đầu vào có thể bất thường và thiết bị có thể gặp sự cố. Nói tóm lại, mọi thứ đều có thể trục trặc, và khi điều đó xảy ra, với tư cách là lập trình viên, chúng ta có trách nhiệm đảm bảo mã nguồn vẫn thực hiện đúng những gì cần làm.

Tuy nhiên, mối liên hệ giữa xử lý lỗi và mã sạch là rất rõ ràng. Nhiều hệ thống mã nguồn bị chi phối hoàn toàn bởi việc xử lý lỗi. Khi nói "bị chi phối", tôi không có ý nói rằng xử lý lỗi là việc duy nhất mã nguồn làm. Ý tôi là gần như không thể nhìn ra mã nguồn thực sự đang làm gì bởi vì các đoạn xử lý lỗi nằm rải rác khắp nơi. Xử lý lỗi rất quan trọng, _nhưng nếu nó che khuất logic nghiệp vụ thì đó là sai_.

Trong chương này, tôi sẽ trình bày một số kỹ thuật và lưu ý giúp bạn viết mã nguồn vừa sạch vừa vững chắc — mã nguồn xử lý lỗi một cách tinh tế và chuẩn mực.

## Sử dụng ngoại lệ thay vì mã trả về

Trong quá khứ xa xưa, có rất nhiều ngôn ngữ không hỗ trợ ngoại lệ (exception). Trong các ngôn ngữ đó, kỹ thuật xử lý và báo cáo lỗi bị hạn chế: bạn chỉ có thể bật một cờ lỗi (error flag) hoặc trả về một mã lỗi (error code) để bên gọi kiểm tra. Đoạn mã trong Listing 7-1 minh họa các cách tiếp cận này.

| Listing 7-1 **DeviceController.java** |
| --- |
```java
public class DeviceController {
    ...
    public void sendShutDown() {
        DeviceHandle handle = getHandle(DEV1);
        // Check the state of the device
        if (handle != DeviceHandle.INVALID) {
            // Save the device status to the record field
            retrieveDeviceRecord(handle);
            // If not suspended, shut down
            if (record.getStatus() != DEVICE_SUSPENDED) {
                pauseDevice(handle);
                clearDeviceWorkQueue(handle);
                closeDevice(handle);
            } else {
                logger.log("Device suspended. Unable to shut down");
            }
        } else {
            logger.log("Invalid handle for: " + DEV1.toString());
        }
    }
    ...
}
```

Vấn đề với các cách tiếp cận này là chúng làm lộn xộn mã của bên gọi. Bên gọi phải kiểm tra lỗi ngay sau lời gọi hàm. Thật không may, điều này rất dễ bị quên. Vì lý do đó, tốt hơn hết là bạn nên ném ra một ngoại lệ khi phát hiện lỗi. Mã gọi hàm sẽ sạch hơn nhiều và logic của nó không bị che khuất bởi việc xử lý lỗi.

Listing 7-2 cho thấy đoạn mã sau khi chúng ta chọn ném ngoại lệ trong các phương thức có thể phát hiện lỗi.

| Listing 7-2 **DeviceController.java (with exceptions)** |
| --- |
```java
public class DeviceController {
    ...
    public void sendShutDown() {
        try {
            tryToShutDown();
        } catch (DeviceShutDownError e) {
            logger.log(e);
        }
    }

    private void tryToShutDown() throws DeviceShutDownError {
        DeviceHandle handle = getHandle(DEV1);
        DeviceRecord record = retrieveDeviceRecord(handle);

        pauseDevice(handle);
        clearDeviceWorkQueue(handle);
        closeDevice(handle);
    }

    private DeviceHandle getHandle(DeviceID id) {
        ...
        throw new DeviceShutDownError("Invalid handle for: " + id.toString());
        ...
    }
    ...
}
```

Hãy để ý xem đoạn mã đã sạch hơn bao nhiêu. Đây không chỉ là vấn đề thẩm mỹ. Đoạn mã này tốt hơn vì hai mối quan tâm vốn bị trộn lẫn — thuật toán tắt thiết bị và việc xử lý lỗi — nay đã được tách bạch. Bạn có thể xem xét từng mối quan tâm và hiểu chúng một cách độc lập.

## Viết câu lệnh Try-Catch-Finally trước tiên

Một trong những điểm thú vị nhất của ngoại lệ là chúng xác định một phạm vi (scope) trong chương trình của bạn. Khi bạn thực thi mã trong phần `try` của câu lệnh `try-catch-finally`, bạn đang tuyên bố rằng quá trình thực thi có thể dừng đột ngột tại bất kỳ thời điểm nào rồi tiếp tục lại ở khối `catch`.

Theo một cách nào đó, các khối `try` giống như các giao dịch (transaction). Khối `catch` của bạn phải đảm bảo giữ chương trình ở một trạng thái nhất quán, bất kể điều gì xảy ra bên trong khối `try`. Vì lý do này, bạn nên bắt đầu bằng câu lệnh `try-catch-finally` khi viết đoạn mã có khả năng ném ngoại lệ. Điều này giúp bạn xác định rõ người dùng đoạn mã đó có thể kỳ vọng điều gì, bất kể trục trặc nào xảy ra trong khối `try`.

Hãy xem một ví dụ. Chúng ta cần viết một đoạn mã truy cập tệp và đọc một số đối tượng đã được tuần tự hóa (serialized).

Chúng ta bắt đầu với một bài kiểm thử đơn vị (unit test) khẳng định rằng sẽ có ngoại lệ được ném ra khi tệp không tồn tại:

```java
@Test(expected = StorageException.class)
public void retrieveSectionShouldThrowOnInvalidFileName() {
    sectionStore.retrieveSection("invalid - file");
}
```

Bài kiểm thử thúc đẩy chúng ta tạo ra hàm giả (stub) này:

```java
public List<RecordedGrip> retrieveSection(String sectionName) {
    // dummy return until we have a real implementation
    return new ArrayList<RecordedGrip>();
}
```

Bài kiểm thử của chúng ta thất bại vì hàm không ném ngoại lệ. Tiếp theo, chúng ta thay đổi cách triển khai để thử truy cập vào một tệp không hợp lệ. Thao tác này sẽ ném ra ngoại lệ:

```java
public List<RecordedGrip> retrieveSection(String sectionName) {
    try {
        FileInputStream stream = new FileInputStream(sectionName);
    } catch (Exception e) {
        throw new StorageException("retrieval error", e);
    }
    return new ArrayList<RecordedGrip>();
}
```

Bài kiểm thử lúc này đã vượt qua vì chúng ta đã bắt và xử lý ngoại lệ. Tại thời điểm này, chúng ta có thể tái cấu trúc (refactor). Chúng ta có thể thu hẹp kiểu ngoại lệ cần bắt để khớp với kiểu thực sự được ném ra từ hàm tạo của `FileInputStream`, đó là `FileNotFoundException`:

```java
public List<RecordedGrip> retrieveSection(String sectionName) {
    try {
        FileInputStream stream = new FileInputStream(sectionName);
        stream.close();
    } catch (FileNotFoundException e) {
        throw new StorageException("retrieval error", e);
    }
    return new ArrayList<RecordedGrip>();
}
```

Giờ đây khi đã xác định phạm vi bằng cấu trúc `try-catch`, chúng ta có thể dùng TDD để xây dựng phần logic còn lại. Phần logic đó sẽ được thêm vào giữa bước tạo `FileInputStream` và lệnh `close`, và có thể viết như thể mọi thứ đều suôn sẻ.

Hãy cố gắng viết các bài kiểm thử ép buộc phát sinh ngoại lệ, sau đó thêm hành vi vào trình xử lý của bạn để thỏa mãn các bài kiểm thử đó. Cách này sẽ buộc bạn xây dựng phạm vi giao dịch của khối `try` trước tiên và giúp bạn duy trì bản chất giao dịch của phạm vi đó.

## Sử dụng Unchecked Exceptions

Cuộc tranh luận đã ngã ngũ. Trong nhiều năm, các lập trình viên Java đã tranh luận về lợi ích và bất cập của checked exceptions. Khi checked exceptions được giới thiệu trong phiên bản Java đầu tiên, chúng có vẻ là một ý tưởng tuyệt vời. Chữ ký (signature) của mọi phương thức sẽ liệt kê tất cả các ngoại lệ mà nó có thể ném cho bên gọi. Hơn nữa, những ngoại lệ này là một phần trong kiểu (type) của phương thức. Mã của bạn thực sự sẽ không biên dịch được nếu chữ ký phương thức không khớp với những gì mã bên trong có thể ném ra.

Vào thời điểm đó, chúng ta nghĩ rằng checked exceptions là một ý tưởng hay; và đúng là chúng có thể mang lại _một số_ lợi ích. Tuy nhiên, giờ đây đã rõ ràng rằng chúng không hề cần thiết để tạo ra phần mềm vững chắc. C# không có checked exceptions, và bất chấp những nỗ lực kiên trì, C++ cũng không có. Python và Ruby cũng vậy. Thế nhưng hoàn toàn có thể viết phần mềm vững chắc bằng tất cả các ngôn ngữ này. Vì vậy, chúng ta phải cân nhắc thực sự xem liệu checked exceptions có xứng đáng với cái giá phải trả hay không.

Cái giá đó là gì? Cái giá của checked exceptions là sự vi phạm Nguyên lý Đóng/Mở (Open/Closed Principle) [Martin]. Nếu bạn ném một checked exception từ một phương thức trong mã của mình và lệnh `catch` nằm ở ba tầng phía trên, _bạn phải khai báo ngoại lệ đó trong chữ ký của mọi phương thức nằm giữa bạn và lệnh `catch`_. Điều này có nghĩa là một thay đổi ở tầng thấp của phần mềm có thể buộc phải thay đổi chữ ký ở rất nhiều tầng cao hơn. Các module bị thay đổi phải được biên dịch lại và triển khai lại, mặc dù không có gì mà chúng thực sự quan tâm bị thay đổi.

Hãy xem xét cây phân cấp lời gọi hàm của một hệ thống lớn. Các hàm ở tầng trên cùng gọi các hàm bên dưới, các hàm đó lại gọi tiếp các hàm khác bên dưới, cứ thế nối dài mãi. Giờ giả sử một trong những hàm ở tầng thấp nhất được sửa đổi theo cách khiến nó phải ném ra một ngoại lệ. Nếu ngoại lệ đó là checked exception, chữ ký của hàm đó phải thêm mệnh đề `throws`. Điều này đồng nghĩa mọi hàm gọi tới hàm vừa sửa đổi cũng phải bị sửa theo — hoặc để bắt ngoại lệ mới, hoặc để nối thêm mệnh đề `throws` thích hợp vào chữ ký của nó — và cứ thế lan truyền lên trên. Kết quả thực tế là một chuỗi thay đổi dây chuyền chạy từ tầng thấp nhất lên đến tầng cao nhất của phần mềm! Tính đóng gói (encapsulation) bị phá vỡ vì tất cả các hàm nằm trên đường truyền của ngoại lệ đều phải biết về chi tiết của ngoại lệ tầng thấp đó. Trong khi mục đích của ngoại lệ là cho phép xử lý lỗi từ xa, thật đáng tiếc khi checked exceptions lại phá vỡ tính đóng gói theo cách này.

Checked exceptions đôi khi có thể hữu ích nếu bạn đang viết một thư viện trọng yếu: khi đó bạn bắt buộc bên gọi phải bắt chúng. Nhưng trong phát triển ứng dụng thông thường, chi phí phụ thuộc lớn hơn nhiều so với lợi ích mà chúng mang lại.

## Cung cấp ngữ cảnh cho ngoại lệ

Mỗi ngoại lệ mà bạn ném ra cần cung cấp đủ ngữ cảnh để xác định nguồn gốc và vị trí của lỗi. Trong Java, bạn có thể lấy dấu vết ngăn xếp (stack trace) từ bất kỳ ngoại lệ nào; tuy nhiên, stack trace không thể cho bạn biết mục đích của thao tác đã bị thất bại.

Hãy tạo các thông báo lỗi giàu thông tin và truyền chúng đi cùng ngoại lệ. Hãy nêu rõ thao tác nào đã thất bại và loại lỗi là gì. Nếu ứng dụng có ghi nhật ký (logging), hãy truyền đủ thông tin để có thể ghi lại lỗi trong khối `catch` của bạn.

## Định nghĩa các lớp ngoại lệ theo nhu cầu của người gọi

Có nhiều cách để phân loại lỗi. Chúng ta có thể phân loại theo nguồn gốc: lỗi đến từ thành phần này hay thành phần kia? Hoặc theo loại: lỗi thiết bị, lỗi mạng hay lỗi lập trình? Tuy nhiên, khi định nghĩa các lớp ngoại lệ trong một ứng dụng, mối quan tâm quan trọng nhất của chúng ta phải là _cách chúng được bắt (catch)_.

Hãy xem một ví dụ về phân loại ngoại lệ kém. Dưới đây là câu lệnh `try-catch-finally` cho một lời gọi thư viện của bên thứ ba, bao quát tất cả các ngoại lệ mà lời gọi đó có thể ném ra:

```java
ACMEPort port = new ACMEPort(12);

try {
    port.open();
} catch (DeviceResponseException e) {
    reportPortError(e);
    logger.log("Device response exception", e);
} catch (ATM1212UnlockedException e) {
    reportPortError(e);
    logger.log("Unlock exception", e);
} catch (GMXError e) {
    reportPortError(e);
    logger.log("Device response exception");
} finally {
    ...
}
```

Câu lệnh trên chứa rất nhiều sự trùng lặp, và chúng ta không nên ngạc nhiên về điều đó. Trong hầu hết các tình huống xử lý ngoại lệ, công việc chúng ta làm tương đối giống nhau bất kể nguyên nhân thực tế là gì: ghi nhận lỗi và đảm bảo chương trình có thể tiếp tục.

Trong trường hợp này, vì biết rằng công việc xử lý gần như giống hệt nhau bất kể ngoại lệ nào xảy ra, chúng ta có thể đơn giản hóa mã nguồn đáng kể bằng cách bao bọc (wrap) API đang gọi và đảm bảo nó chỉ ném ra một kiểu ngoại lệ chung:

```java
LocalPort port = new LocalPort(12);
try {
    port.open();
} catch (PortDeviceFailure e) {
    reportError(e);
    logger.log(e.getMessage(), e);
} finally {
    ...
}
```

Lớp `LocalPort` của chúng ta chỉ là một lớp bao bọc đơn giản có nhiệm vụ bắt và chuyển đổi các ngoại lệ được ném ra bởi lớp `ACMEPort`:

```java
public class LocalPort {
    private ACMEPort innerPort;

    public LocalPort(int portNumber) {
        innerPort = new ACMEPort(portNumber);
    }

    public void open() {
        try {
            innerPort.open();
        } catch (DeviceResponseException e) {
            throw new PortDeviceFailure(e);
        } catch (ATM1212UnlockedException e) {
            throw new PortDeviceFailure(e);
        } catch (GMXError e) {
            throw new PortDeviceFailure(e);
        }
    }
    ...
}
```

Các lớp bao bọc (wrapper) như chúng ta vừa định nghĩa cho `ACMEPort` có thể rất hữu ích. Trên thực tế, bao bọc các API của bên thứ ba là một thông lệ rất tốt. Khi bao bọc một API bên thứ ba, bạn giảm thiểu sự phụ thuộc vào nó: bạn có thể chuyển sang một thư viện khác trong tương lai mà không phải trả giá quá đắt. Việc bao bọc cũng giúp dễ dàng giả lập (mock) các lời gọi bên thứ ba hơn khi bạn kiểm thử mã của chính mình.

Một lợi thế cuối cùng của việc bao bọc là bạn không bị trói buộc vào các lựa chọn thiết kế API của một nhà cung cấp cụ thể. Bạn có thể tự định nghĩa một API khiến mình cảm thấy thoải mái. Trong ví dụ trên, chúng ta định nghĩa một kiểu ngoại lệ duy nhất cho lỗi thiết bị cổng (`port`) và thấy rằng mình có thể viết mã sạch hơn nhiều.

Thông thường, một lớp ngoại lệ duy nhất là đủ cho một vùng mã cụ thể; thông tin đi kèm với ngoại lệ sẽ giúp phân biệt các lỗi với nhau. Chỉ nên dùng nhiều lớp ngoại lệ khác nhau khi có những lúc bạn muốn bắt một ngoại lệ này và để ngoại lệ kia đi qua.

## Xác định luồng xử lý bình thường

![Minh họa luồng xử lý bình thường](../image/chap07_image02.png)

Nếu làm theo lời khuyên ở các phần trước, bạn sẽ đạt được sự tách biệt rõ ràng giữa logic nghiệp vụ và phần xử lý lỗi. Phần lớn mã nguồn của bạn sẽ trông như một thuật toán gọn gàng, không rườm rà. Tuy nhiên, cách làm này đẩy việc phát hiện lỗi ra các biên của chương trình: bạn bao bọc các API bên ngoài để ném ngoại lệ của riêng mình và định nghĩa một trình xử lý ở tầng trên để đối phó với mọi phép tính bị hủy bỏ. Phần lớn thời gian đây là một cách tiếp cận tuyệt vời, nhưng có những lúc bạn không muốn hủy bỏ quá trình tính toán.

Hãy xem một ví dụ. Dưới đây là một đoạn mã cồng kềnh tính tổng chi phí trong một ứng dụng thanh toán:

```java
try {
    MealExpenses expenses = expenseReportDAO.getMeals(employee.getID());
    m_total += expenses.getTotal();
} catch (MealExpensesNotFound e) {
    m_total += getMealPerDiem();
}
```

Trong nghiệp vụ này, nếu các bữa ăn được kê khai chi phí, chúng sẽ được cộng vào tổng số. Nếu không, nhân viên sẽ nhận được khoản phụ cấp công tác phí (per diem) cho ngày hôm đó. Ngoại lệ ở đây làm rối logic. Sẽ tốt hơn biết bao nếu chúng ta không phải xử lý trường hợp đặc biệt đó? Khi ấy đoạn mã sẽ đơn giản hơn nhiều:

```java
MealExpenses expenses = expenseReportDAO.getMeals(employee.getID());
m_total += expenses.getTotal();
```

Chúng ta có thể làm cho đoạn mã đơn giản như vậy không? Hóa ra là hoàn toàn có thể. Chúng ta có thể thay đổi `ExpenseReportDAO` để nó luôn trả về một đối tượng `MealExpenses`. Nếu không có chi phí bữa ăn nào được kê khai, nó sẽ trả về một đối tượng `MealExpenses` có tổng là mức công tác phí mặc định:

```java
public class PerDiemMealExpenses implements MealExpenses {
    public int getTotal() {
        // return the per diem default
    }
}
```

Kỹ thuật này được gọi là **MẪU TRƯỜNG HỢP ĐẶC BIỆT (SPECIAL CASE PATTERN)** [Fowler]. Bạn tạo ra một lớp hoặc cấu hình một đối tượng để nó tự xử lý trường hợp đặc biệt thay cho bạn. Khi làm vậy, mã gọi (client code) không phải đối phó với hành vi ngoại lệ — hành vi đó đã được đóng gói gọn gàng trong đối tượng trường hợp đặc biệt.

## Đừng trả về Null

Tôi cho rằng bất kỳ cuộc thảo luận nào về xử lý lỗi cũng nên đề cập đến những thói quen dễ gây ra lỗi. Đứng đầu danh sách là **trả về `null`**. Tôi không đếm xuể bao nhiêu ứng dụng tôi từng thấy mà cứ cách một dòng lại có một lệnh kiểm tra `null`. Dưới đây là một đoạn mã ví dụ:

```java
public void registerItem(Item item) {
    if (item != null) {
        ItemRegistry registry = peristentStore.getItemRegistry();
        if (registry != null) {
            Item existing = registry.getItem(item.getID());
            if (existing.getBillingPeriod().hasRetailOwner()) {
                existing.register(item);
            }
        }
    }
}
```

Nếu bạn quen làm việc trong một dự án có mã nguồn kiểu này, có thể bạn thấy nó chẳng tệ lắm — nhưng thực sự là nó rất tệ! Khi trả về `null`, về cơ bản chúng ta đang tự tạo thêm việc cho mình và đẩy rắc rối sang cho người gọi. Chỉ cần thiếu một lệnh kiểm tra `null` duy nhất cũng đủ khiến cả ứng dụng mất kiểm soát.

Bạn có để ý thấy rằng không có lệnh kiểm tra `null` ở dòng thứ hai bên trong câu lệnh `if` lồng nhau đó không? Chuyện gì sẽ xảy ra lúc chạy nếu `persistentStore` bị `null`? Chúng ta sẽ gặp `NullPointerException` lúc thực thi, và hoặc là có ai đó đang bắt `NullPointerException` ở tầng trên cùng, hoặc là không ai bắt cả. Dù theo cách nào thì cũng đều tệ. Chính xác thì bạn có thể làm gì để ứng phó với một `NullPointerException` ném ra từ sâu bên trong ứng dụng của mình?

Rất dễ để nói rằng vấn đề của đoạn mã trên là thiếu một lệnh kiểm tra `null`, nhưng thực tế vấn đề là nó có _quá nhiều_ lệnh kiểm tra `null`. Nếu bạn có ý định trả về `null` từ một phương thức, hãy cân nhắc ném ngoại lệ hoặc trả về một đối tượng **trường hợp đặc biệt (SPECIAL CASE)** thay thế. Nếu bạn phải gọi một phương thức trả về `null` từ API của bên thứ ba, hãy cân nhắc bao bọc phương thức đó bằng một phương thức khác ném ngoại lệ hoặc trả về đối tượng trường hợp đặc biệt.

Trong nhiều trường hợp, đối tượng trường hợp đặc biệt là một giải pháp rất đơn giản. Hãy tưởng tượng bạn có đoạn mã như sau:

```java
List<Employee> employees = getEmployees();
if (employees != null) {
    for (Employee e : employees) {
        totalPay += e.getPay();
    }
}
```

Hiện tại `getEmployees` có thể trả về `null`, nhưng có nhất thiết phải vậy không? Nếu ta sửa `getEmployees` để nó trả về một danh sách rỗng thay vì `null`, ta có thể dọn gọn đoạn mã:

```java
List<Employee> employees = getEmployees();
for (Employee e : employees) {
    totalPay += e.getPay();
}
```

May mắn thay, Java có sẵn `Collections.emptyList()`, trả về một danh sách rỗng bất biến định nghĩa sẵn mà chúng ta có thể dùng cho mục đích này:

```java
public List<Employee> getEmployees() {
    if ( .. there are no employees .. )
        return Collections.emptyList();
}
```

Nếu viết mã theo cách này, bạn sẽ giảm thiểu tối đa nguy cơ xảy ra `NullPointerException` và mã nguồn của bạn sẽ sạch hơn nhiều.

## Đừng truyền Null

Trả về `null` từ phương thức đã tệ, nhưng truyền `null` vào phương thức còn tệ hơn. Trừ khi bạn đang làm việc với một API yêu cầu phải truyền `null`, hãy tránh truyền `null` trong mã của bạn bất cứ khi nào có thể.

Hãy xem một ví dụ để hiểu lý do. Đây là một phương thức đơn giản tính một chỉ số cho hai điểm:

```java
public class MetricsCalculator {
    public double xProjection(Point p1, Point p2) {
        return (p2.x - p1.x) * 1.5;
    }
    ...
}
```

Chuyện gì xảy ra khi ai đó truyền `null` làm đối số cho hàm này?

```java
calculator.xProjection(null, new Point(12, 13));
```

Tất nhiên chúng ta sẽ nhận được một `NullPointerException`.

Làm sao để khắc phục điều này? Chúng ta có thể tạo một kiểu ngoại lệ mới và ném nó ra:

```java
public class MetricsCalculator {
    public double xProjection(Point p1, Point p2) {
        if (p1 == null || p2 == null) {
            throw InvalidArgumentException(
                "Invalid argument for MetricsCalculator.xProjection");
        }
        return (p2.x - p1.x) * 1.5;
    }
}
```

Cách này có tốt hơn không? Có thể nhỉnh hơn `NullPointerException` một chút, nhưng hãy nhớ rằng chúng ta lại phải định nghĩa một trình xử lý cho `InvalidArgumentException`. Trình xử lý đó nên làm gì? Có hướng xử lý nào thực sự tốt không?

Có một cách thay thế khác là sử dụng các câu lệnh khẳng định (`assert`):

```java
public class MetricsCalculator {
    public double xProjection(Point p1, Point p2) {
        assert p1 != null : "p1 should not be null";
        assert p2 != null : "p2 should not be null";
        return (p2.x - p1.x) * 1.5;
    }
}
```

Đó là cách tài liệu hóa mã nguồn khá tốt, nhưng nó không giải quyết được gốc rễ vấn đề. Nếu ai đó vẫn truyền `null`, chúng ta vẫn gặp lỗi lúc chạy chương trình.

Trong hầu hết các ngôn ngữ lập trình, không có cách nào thực sự tốt để đối phó với một giá trị `null` do bên gọi vô tình truyền vào. Vì thế, cách tiếp cận hợp lý nhất là mặc định cấm truyền `null`. Khi làm như vậy, bạn có thể viết mã với nhận thức rõ ràng rằng sự xuất hiện của `null` trong danh sách đối số là dấu hiệu của một lỗi lập trình, từ đó giảm đi rất nhiều sai sót bất cẩn.

## Kết luận

Mã sạch phải dễ đọc, nhưng đồng thời cũng phải vững chắc. Đây không phải là hai mục tiêu mâu thuẫn nhau. Chúng ta hoàn toàn có thể viết mã vừa sạch vừa vững chắc nếu xem việc xử lý lỗi là một mối quan tâm tách biệt, có thể quan sát độc lập với logic chính. Khi đạt được sự tách biệt đó, ta có thể suy luận về việc xử lý lỗi một cách độc lập và tạo ra bước tiến lớn về khả năng bảo trì cho mã nguồn.

## Tham khảo

[Martin]: _Agile Software Development: Principles, Patterns, and Practices_, Robert C. Martin, Prentice Hall, 2002.
