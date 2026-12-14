# CHƯƠNG 8: RANH GIỚI

_Tác giả: James Grenning_

![Minh họa mở đầu Chương 8 - Ranh giới](../image/chap08_image01.png)

Chúng ta hiếm khi kiểm soát toàn bộ phần mềm trong hệ thống của mình. Đôi khi ta mua các gói thư viện của bên thứ ba hoặc sử dụng mã nguồn mở. Những lúc khác, ta phụ thuộc vào các nhóm khác trong cùng công ty để xây dựng các thành phần hoặc hệ thống con cho mình. Bằng cách nào đó, chúng ta phải tích hợp gọn gàng phần mã ngoại lai này với mã của riêng mình. Trong chương này, chúng ta sẽ tìm hiểu các phương pháp và kỹ thuật để giữ cho các ranh giới (boundaries) trong phần mềm luôn sạch sẽ.

## Sử dụng mã của bên thứ ba

Luôn tồn tại một sự mâu thuẫn tự nhiên giữa nhà cung cấp interface và người sử dụng interface. Các nhà cung cấp gói thư viện và framework bên thứ ba hướng tới khả năng ứng dụng rộng rãi để sản phẩm hoạt động được trong nhiều môi trường và phục vụ đông đảo người dùng. Mặt khác, người dùng lại muốn một interface tập trung vào đúng nhu cầu cụ thể của họ. Sự mâu thuẫn này có thể gây ra rắc rối ở ranh giới hệ thống của chúng ta.

Hãy lấy `java.util.Map` làm ví dụ. Như bạn thấy trong Hình 8-1, `Map` có một interface rất rộng với vô số khả năng. Chắc chắn sức mạnh và sự linh hoạt này rất hữu ích, nhưng nó cũng có thể trở thành một rủi ro. Ví dụ, ứng dụng của chúng ta có thể tạo một `Map` rồi truyền nó đi khắp nơi. Ý định của ta là không ai nhận được `Map` này được phép xóa bất kỳ phần tử nào bên trong nó. Nhưng ngay đầu danh sách lại có phương thức `clear()` — bất kỳ người dùng `Map` nào cũng có quyền xóa sạch nó. Hoặc có thể quy ước thiết kế của ta là chỉ lưu các loại đối tượng cụ thể trong `Map`, nhưng `Map` không ràng buộc chắc chắn kiểu đối tượng được đưa vào. Bất kỳ người dùng cố chấp nào cũng có thể thêm phần tử thuộc kiểu bất kỳ vào bất kỳ `Map` nào.

* `clear()` void – Map
* `containsKey(Object key)` boolean – Map
* `containsValue(Object value)` boolean – Map
* `entrySet()` Set – Map
* `equals(Object o)` boolean – Map
* `get(Object key)` Object – Map
* `getClass()` Class<? extends Object> – Object
* `hashCode()` int – Map
* `isEmpty()` boolean – Map
* `keySet()` Set – Map
* `notify()` void – Object
* `notifyAll()` void – Object
* `put(Object key, Object value)` Object – Map
* `putAll(Map t)` void – Map
* `remove(Object key)` Object – Map
* `size()` int – Map
* `toString()` String – Object
* `values()` Collection – Map
* `wait()` void – Object
* `wait(long timeout)` void – Object
* `wait(long timeout, int nanos)` void – Object

_Hình 8-1: Các phương thức của Map_

Nếu ứng dụng của chúng ta cần một `Map` chứa các đối tượng `Sensor`, bạn có thể thấy nó được khởi tạo như sau:

```java
Map sensors = new HashMap();
```

Sau đó, khi một phần khác của mã nguồn cần truy cập cảm biến, bạn sẽ thấy dòng mã này:

```java
Sensor s = (Sensor) sensors.get(sensorId);
```

Chúng ta không chỉ gặp dòng mã này một lần, mà lặp đi lặp lại khắp nơi trong hệ thống. Mã gọi phải gánh trách nhiệm lấy một `Object` từ `Map` rồi ép kiểu (cast) sang đúng kiểu mong muốn. Cách này vẫn chạy được, nhưng không phải mã sạch. Hơn nữa, nó không diễn đạt rõ ràng ý đồ của mình. Khả năng đọc của đoạn mã có thể được cải thiện đáng kể nhờ dùng generics, như dưới đây:

```java
Map<Sensor> sensors = new HashMap<Sensor>();
...
Sensor s = sensors.get(sensorId);
```

Tuy nhiên, cách này vẫn không giải quyết được vấn đề là `Map<Sensor>` cung cấp nhiều khả năng hơn mức chúng ta cần hoặc mong muốn.

Việc truyền một thực thể `Map<Sensor>` một cách tự do đi khắp hệ thống đồng nghĩa với việc sẽ có rất nhiều chỗ cần sửa nếu interface của `Map` thay đổi. Bạn có thể nghĩ rằng một sự thay đổi như vậy khó xảy ra, nhưng hãy nhớ rằng nó đã từng thay đổi khi generics được bổ sung vào Java 5. Quả thật, chúng tôi đã chứng kiến những hệ thống không thể chuyển sang dùng generics chỉ vì quy mô thay đổi quá lớn do đã truyền `Map` đi khắp nơi một cách tùy tiện.

Một cách sạch hơn để sử dụng `Map` có thể trông như sau. Không người dùng nào của `Sensors` cần mảy may quan tâm liệu bên trong có dùng generics hay không. Lựa chọn đó đã trở thành (và luôn nên là) một chi tiết triển khai:

```java
public class Sensors {
    private Map sensors = new HashMap();

    public Sensor getById(String id) {
        return (Sensor) sensors.get(id);
    }
    // snip
}
```

Interface ở ranh giới (`Map`) đã được che giấu. Nó có thể thay đổi mà ít gây tác động đến phần còn lại của ứng dụng. Việc dùng generics không còn là vấn đề lớn vì việc ép kiểu và quản lý kiểu dữ liệu được xử lý trọn vẹn bên trong lớp `Sensors`.

Interface này cũng được tinh chỉnh và giới hạn cho vừa vặn với nhu cầu của ứng dụng. Kết quả là mã nguồn dễ hiểu hơn và khó bị lạm dụng hơn. Lớp `Sensors` cũng có thể thực thi các quy tắc thiết kế và nghiệp vụ.

Chúng tôi không đề xuất rằng mọi lần sử dụng `Map` đều phải đóng gói theo dạng này. Thay vào đó, chúng tôi khuyên bạn không nên truyền `Map` (hay bất kỳ interface ranh giới nào khác) đi khắp hệ thống. Nếu sử dụng một interface ranh giới như `Map`, hãy giữ nó bên trong lớp sử dụng nó hoặc một nhóm nhỏ các lớp có liên quan chặt chẽ. Tránh trả về nó từ các API công khai hoặc nhận nó làm tham số của các API công khai.

## Khám phá và tìm hiểu các ranh giới

Mã của bên thứ ba giúp chúng ta hoàn thành nhiều chức năng hơn trong thời gian ngắn hơn. Vậy nên bắt đầu từ đâu khi muốn sử dụng một gói thư viện bên thứ ba? Nhiệm vụ của chúng ta không phải là đi kiểm thử mã của bên thứ ba, nhưng việc viết bài kiểm thử cho phần mã bên thứ ba mà ta sử dụng lại mang lại lợi ích rất lớn cho chính chúng ta.

Giả sử ta chưa rõ cách sử dụng một thư viện bên thứ ba. Ta có thể tốn một hai ngày (hoặc lâu hơn) để đọc tài liệu và lên kế hoạch sử dụng nó. Sau đó ta viết mã ứng dụng để gọi thư viện đó rồi xem nó có hoạt động như mình nghĩ hay không. Sẽ chẳng có gì ngạc nhiên nếu ta bị sa lầy trong những buổi gỡ lỗi kéo dài chỉ để tìm xem lỗi nằm trong mã của mình hay trong mã của thư viện bên thứ ba.

Tìm hiểu mã bên thứ ba đã khó. Tích hợp mã bên thứ ba cũng khó. Làm cả hai việc đó cùng lúc lại càng khó gấp bội. Điều gì sẽ xảy ra nếu ta chọn một cách tiếp cận khác? Thay vì vừa thử vừa sửa ngay trong mã sản phẩm (production code), ta có thể viết một vài bài kiểm thử để khám phá và kiểm chứng hiểu biết của mình về mã bên thứ ba. Jim Newkirk gọi những bài kiểm thử như vậy là **kiểm thử học tập (learning tests)** ([BeckTDD], trang 136–137).

Trong các bài kiểm thử học tập, ta gọi API của bên thứ ba theo đúng cách ta dự định dùng trong ứng dụng. Về bản chất, ta đang thực hiện các thí nghiệm có kiểm soát để kiểm chứng hiểu biết của mình về API đó. Các bài kiểm thử tập trung vào đúng những gì ta cần ở API.

## Tìm hiểu log4j

Giả sử chúng ta muốn dùng gói `log4j` của Apache thay vì tự viết trình ghi nhật ký (logger) riêng. Ta tải thư viện về và mở trang tài liệu giới thiệu. Chưa cần đọc quá nhiều, ta viết ngay trường hợp kiểm thử đầu tiên với kỳ vọng nó sẽ in chữ `"hello"` ra console:

```java
@Test
public void testLogCreate() {
    Logger logger = Logger.getLogger("MyLogger");
    logger.info("hello");
}
```

Khi chạy, logger báo lỗi rằng nó cần một thứ gọi là `Appender`. Đọc thêm một chút, ta thấy có lớp `ConsoleAppender`. Vì vậy ta tạo một `ConsoleAppender` để xem mình đã nắm được bí quyết ghi log ra console hay chưa:

```java
@Test
public void testLogAddAppender() {
    Logger logger = Logger.getLogger("MyLogger");
    ConsoleAppender appender = new ConsoleAppender();
    logger.addAppender(appender);
    logger.info("hello");
}
```

Lần này, ta phát hiện ra rằng `Appender` không có luồng đầu ra (output stream). Thật kỳ lạ — lẽ ra hợp lý thì nó phải có sẵn một luồng chứ. Sau một chút trợ giúp từ Google, ta thử đoạn mã sau:

```java
@Test
public void testLogAddAppender() {
    Logger logger = Logger.getLogger("MyLogger");
    logger.removeAllAppenders();
    logger.addAppender(new ConsoleAppender(
        new PatternLayout("%p %t %m%n"),
        ConsoleAppender.SYSTEM_OUT));
    logger.info("hello");
}
```

Cách này đã hoạt động; một thông báo log chứa chữ `"hello"` đã hiện ra trên console! Tuy vậy, thật kỳ lạ khi ta phải bảo `ConsoleAppender` rằng nó cần ghi ra console.

Điều thú vị là khi bỏ tham số `ConsoleAppender.SYSTEM_OUT` đi, ta thấy chữ `"hello"` vẫn được in ra. Nhưng khi bỏ luôn `PatternLayout`, nó lại phàn nàn về việc thiếu luồng đầu ra. Đây là một hành vi rất kỳ quặc.

Đọc kỹ tài liệu hơn một chút, ta thấy rằng hàm tạo (constructor) mặc định của `ConsoleAppender` ở trạng thái "chưa được cấu hình" ("unconfigured") — điều này chẳng rõ ràng hay hữu ích chút nào. Cảm giác như đây là một lỗi, hoặc ít nhất là một sự thiếu nhất quán trong `log4j`.

Tìm kiếm trên Google, đọc tài liệu và thử nghiệm thêm một chút nữa, cuối cùng chúng ta thu được Listing 8-1. Ta đã khám phá ra rất nhiều điều về cách `log4j` vận hành và đã mã hóa toàn bộ kiến thức đó thành một tập hợp các bài kiểm thử đơn vị đơn giản.

| Listing 8-1 **LogTest.java** |
| --- |
```java
public class LogTest {
    private Logger logger;

    @Before
    public void initialize() {
        logger = Logger.getLogger("logger");
        logger.removeAllAppenders();
        Logger.getRootLogger().removeAllAppenders();
    }

    @Test
    public void basicLogger() {
        BasicConfigurator.configure();
        logger.info("basicLogger");
    }

    @Test
    public void addAppenderWithStream() {
        logger.addAppender(new ConsoleAppender(
            new PatternLayout("%p %t %m%n"),
            ConsoleAppender.SYSTEM_OUT));
        logger.info("addAppenderWithStream");
    }

    @Test
    public void addAppenderWithoutStream() {
        logger.addAppender(new ConsoleAppender(
            new PatternLayout("%p %t %m%n")));
        logger.info("addAppenderWithoutStream");
    }
}
```

Bây giờ ta đã biết cách khởi tạo một trình ghi log ra console đơn giản, và ta có thể đóng gói kiến thức đó vào lớp logger của riêng mình để phần còn lại của ứng dụng được cách ly hoàn toàn khỏi interface ranh giới `log4j`.

## Kiểm thử học tập còn hơn cả miễn phí

Các bài kiểm thử học tập rốt cuộc chẳng tốn thêm chi phí nào. Dù sao thì ta cũng phải học cách dùng API, và viết các bài kiểm thử này là một cách dễ dàng, tách biệt để nắm bắt kiến thức đó. Chúng là những thí nghiệm chính xác giúp củng cố sự hiểu biết của chúng ta.

Kiểm thử học tập không chỉ miễn phí mà còn mang lại lợi tức đầu tư (ROI) dương. Khi gói thư viện bên thứ ba có phiên bản phát hành mới, ta chỉ cần chạy lại các bài kiểm thử học tập để xem có sự khác biệt nào về hành vi hay không.

Kiểm thử học tập xác minh rằng các gói bên thứ ba đang hoạt động đúng như kỳ vọng của ta. Sau khi đã tích hợp, không có gì đảm bảo rằng mã của bên thứ ba sẽ luôn tương thích với nhu cầu của ta. Các tác giả gốc chịu áp lực phải thay đổi mã để đáp ứng các nhu cầu mới của riêng họ: họ sửa lỗi và bổ sung tính năng mới. Mỗi bản phát hành mới đều đi kèm rủi ro. Nếu gói bên thứ ba thay đổi theo cách nào đó không tương thích với các bài kiểm thử của ta, ta sẽ phát hiện ra ngay lập tức.

Dù bạn có cần kiến thức thu được từ các bài kiểm thử học tập hay không, một ranh giới sạch vẫn nên được bảo vệ bởi một tập hợp các bài kiểm thử hướng ngoại (outbound tests) gọi vào interface theo đúng cách mã sản phẩm sử dụng. Nếu không có các **bài kiểm thử ranh giới (boundary tests)** này để giúp việc nâng cấp trở nên nhẹ nhàng hơn, chúng ta rất dễ bị cám dỗ bám trụ với phiên bản cũ lâu hơn mức cần thiết.

## Sử dụng mã chưa tồn tại

Còn có một loại ranh giới khác: ranh giới ngăn cách giữa cái đã biết và cái chưa biết. Trong mã nguồn thường có những điểm mà sự hiểu biết của chúng ta dường như chạm tới giới hạn. Đôi khi những gì nằm bên kia ranh giới là chưa thể biết được (ít nhất là tại thời điểm hiện tại). Đôi khi chúng ta chủ động chọn không nhìn xa hơn ranh giới đó.

Nhiều năm trước, tôi tham gia một nhóm phát triển phần mềm cho hệ thống thông tin liên lạc vô tuyến. Có một hệ thống con tên là "Transmitter" (Bộ phát) mà chúng tôi biết rất ít về nó, và nhóm phụ trách hệ thống con đó vẫn chưa định nghĩa xong interface. Chúng tôi không muốn bị chặn tiến độ, vì vậy đã bắt đầu công việc của mình ở phần cách xa khu vực chưa xác định đó.

Chúng tôi hình dung khá rõ nơi thế giới của mình kết thúc và thế giới mới bắt đầu. Trong quá trình làm việc, đôi khi chúng tôi va chạm tới ranh giới này. Mặc dù màn sương mù của sự thiếu thông tin che khuất tầm nhìn phía bên kia ranh giới, công việc thực tế vẫn giúp chúng tôi nhận ra mình muốn interface ở ranh giới đó trông như thế nào. Chúng tôi muốn ra lệnh cho bộ phát đại loại như sau:

>_Kích hoạt bộ phát ở tần số được cung cấp và phát ra tín hiệu tương tự (analog) biểu diễn dữ liệu đến từ luồng (stream) này._

Chúng tôi chưa biết việc đó sẽ được thực hiện ra sao vì API chưa được thiết kế. Do đó, chúng tôi quyết định để các chi tiết đó giải quyết sau.

Để không bị gián đoạn, chúng tôi tự định nghĩa interface của riêng mình. Chúng tôi đặt cho nó một cái tên ngắn gọn là `Transmitter`, với một phương thức `transmit` nhận vào tần số và luồng dữ liệu. Đó chính là interface mà chúng tôi mong muốn có.

Một ưu điểm lớn khi viết ra interface mà ta mong muốn là nó nằm hoàn toàn trong tầm kiểm soát của ta. Điều này giúp mã gọi dễ đọc hơn và tập trung vào đúng mục tiêu cần hoàn thành.

Trong Hình 8-2, bạn có thể thấy chúng tôi đã cách ly các lớp `CommunicationsController` khỏi API bộ phát (vốn nằm ngoài tầm kiểm soát và chưa được định nghĩa). Nhờ sử dụng interface đặc thù của riêng ứng dụng, chúng tôi giữ cho mã `CommunicationsController` luôn sạch sẽ và giàu tính diễn đạt. Khi API bộ phát được định nghĩa xong, chúng tôi viết lớp `TransmitterAdapter` để bắc cầu giữa hai bên. Lớp **ADAPTER** (xem mẫu Adapter trong [GOF]) đóng gói toàn bộ tương tác với API và cung cấp một điểm duy nhất cần chỉnh sửa khi API thay đổi.

![Hình 8-2: Dự đoán bộ phát (Predicting the transmitter)](../image/chap08_image02.png)

_Hình 8-2: Dự đoán bộ phát (Predicting the transmitter)_

Thiết kế này cũng mang lại một điểm ghép nối (seam — xem thêm trong [WELC]) rất thuận tiện trong mã nguồn để phục vụ kiểm thử. Bằng cách sử dụng một lớp giả lập `FakeTransmitter` phù hợp, chúng tôi có thể kiểm thử các lớp `CommunicationsController`. Chúng tôi cũng có thể viết thêm các bài kiểm thử ranh giới sau khi có `TransmitterAPI` để đảm bảo mình sử dụng API đó đúng cách.

## Ranh giới sạch

Nhiều điều thú vị diễn ra tại các ranh giới — và thay đổi là một trong số đó. Những thiết kế phần mềm tốt có thể thích ứng với sự thay đổi mà không đòi hỏi đầu tư quá lớn hay phải làm lại từ đầu. Khi sử dụng mã nằm ngoài tầm kiểm soát của mình, ta phải đặc biệt cẩn trọng để bảo vệ công sức đã bỏ ra và đảm bảo những thay đổi trong tương lai không quá tốn kém.

Mã nguồn tại các ranh giới cần có sự phân tách rõ ràng cùng các bài kiểm thử định nghĩa rõ kỳ vọng. Ta nên tránh để quá nhiều phần mã của mình biết tới các chi tiết đặc thù của bên thứ ba. Tốt hơn là phụ thuộc vào thứ _bạn kiểm soát_ thay vì thứ bạn không kiểm soát, kẻo cuối cùng chính nó sẽ kiểm soát bạn.

Chúng ta quản lý ranh giới bên thứ ba bằng cách chỉ có rất ít vị trí trong mã tham chiếu tới chúng. Ta có thể bao bọc chúng như đã làm với `Map`, hoặc dùng một **ADAPTER** để chuyển đổi từ interface lý tưởng của ta sang interface do bên thứ ba cung cấp. Dù bằng cách nào, mã nguồn của ta cũng diễn đạt ý định rõ ràng hơn, thúc đẩy cách sử dụng nhất quán trên toàn bộ ranh giới và giảm thiểu số điểm cần bảo trì khi mã bên thứ ba thay đổi.

## Tham khảo

**[BeckTDD]**: _Test Driven Development_, Kent Beck, Addison-Wesley, 2003.

**[GOF]**: _Design Patterns: Elements of Reusable Object Oriented Software_, Gamma et al., Addison-Wesley, 1996.

**[WELC]**: _Working Effectively with Legacy Code_, Addison-Wesley, 2004.
