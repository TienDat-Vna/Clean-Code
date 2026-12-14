# CHƯƠNG 4: CHÚ THÍCH (COMMENTS)

> *"Đừng chú thích cho đoạn code tồi — hãy viết lại nó."* [KP78]\
> — *Brian W. Kernighan và P. J. Plaugher*

Không gì hữu ích bằng một chú thích được đặt đúng chỗ. Không gì làm rối một module hơn những chú thích nhảm nhí, giáo điều. Và không gì tai hại bằng một chú thích cũ kỹ, lạc hậu lan truyền những thông tin dối trá và sai lệch.

Chú thích không giống như *Bản danh sách của Schindler* (*Schindler's List*). Chúng không phải là "thuần túy tốt đẹp". Thực chất, chú thích giỏi lắm cũng chỉ là một điều xấu cần thiết (*a necessary evil*). Nếu các ngôn ngữ lập trình của chúng ta đủ sức diễn đạt, hoặc nếu chúng ta đủ tài năng để vận dụng tinh tế chúng nhằm thể hiện ý định của mình, ta sẽ không cần đến chú thích nhiều lắm — có khi chẳng cần chút nào.

Cách dùng đúng đắn của chú thích là để bù đắp cho sự *thất bại* của chúng ta trong việc tự diễn đạt bằng code. Hãy lưu ý rằng tôi đã dùng từ *thất bại*. Tôi hoàn toàn nghiêm túc. Chú thích luôn là một sự thất bại. Ta buộc phải có chúng vì không phải lúc nào ta cũng tìm ra cách tự diễn đạt mà không cần tới chúng, nhưng việc phải dùng chú thích không phải là điều đáng ăn mừng.

Vì vậy, mỗi khi thấy mình rơi vào tình huống cần viết chú thích, hãy suy nghĩ kỹ xem liệu có cách nào lật ngược tình thế để tự diễn đạt ngay bằng code hay không. Mỗi khi bạn diễn đạt được bằng code, hãy tự vỗ vai khen ngợi mình. Mỗi khi phải viết chú thích, hãy nhăn mặt và cảm nhận sự bất lực trong khả năng diễn đạt của bản thân.

Tại sao tôi lại có thái độ khắt khe với chú thích đến vậy? Bởi vì chúng nói dối. Không phải lúc nào cũng vậy và không phải cố ý, nhưng điều đó xảy ra quá thường xuyên. Một chú thích càng cũ và càng cách xa đoạn code mà nó mô tả thì càng có nhiều khả năng sai hoàn toàn. Lý do rất đơn giản: trên thực tế, lập trình viên không thể bảo trì nổi chúng.

Code liên tục thay đổi và tiến hóa. Các khối mã di chuyển từ chỗ này sang chỗ khác, tách nhánh, nhân bản rồi ghép lại thành những cấu trúc mới. Đáng tiếc là các chú thích không phải lúc nào cũng đi theo chúng — và không *thể* lúc nào cũng đi theo chúng. Quá thường xuyên, chú thích bị tách rời khỏi đoạn code mà nó mô tả và trở thành những mẩu ghi chú mồ côi ngày càng kém chính xác. Ví dụ, hãy xem chuyện gì đã xảy ra với chú thích sau và dòng code mà nó vốn định mô tả:

```java
MockRequest request;
private final String HTTP_DATE_REGEXP =
    "[SMTWF][a-z]{2}\\,\\s[0-9]{2}\\s[JFMASOND][a-z]{2}\\s"+
    "[0-9]{4}\\s[0-9]{2}\\:[0-9]{2}\\:[0-9]{2}\\sGMT";
private Response response;
private FitNesseContext context;
private FileResponder responder;
private Locale saveLocale;
// Example: "Tue, 02 Apr 2003 22:18:49 GMT"
```

Các biến thực thể khác có lẽ đã được thêm vào sau đó và chen vào giữa hằng số `HTTP_DATE_REGEXP` với dòng chú thích giải thích cho nó.

Có thể có người lập luận rằng lập trình viên nên đủ kỷ luật để giữ cho mọi chú thích luôn được cập nhật, liên quan và chính xác. Tôi đồng ý, họ nên như vậy. Nhưng tôi thà dồn năng lượng đó vào việc làm cho code rõ ràng và giàu sức diễn đạt đến mức ngay từ đầu không cần đến chú thích nữa.

Chú thích không chính xác còn tệ hơn rất nhiều so với việc không có chú thích nào. Chúng đánh lừa và làm lạc hướng người đọc. Chúng tạo ra những kỳ vọng không bao giờ xảy ra. Chúng đặt ra những quy tắc lỗi thời vốn không còn cần thiết — hoặc không nên tuân theo nữa.

Sự thật chỉ có thể tìm thấy ở một nơi duy nhất: chính mã nguồn. Chỉ có code mới thực sự nói cho bạn biết nó làm gì. Đó là nguồn thông tin chính xác thực sự duy nhất. Vì thế, dù đôi khi chú thích là cần thiết, chúng ta sẽ dốc sức tối thiểu hóa chúng.

## Chú thích không bù đắp được cho code tồi

Một trong những động cơ phổ biến nhất khiến người ta viết chú thích là code tồi. Ta viết một module và biết nó rất rối rắm, vô tổ chức — ta biết nó là một đống hỗn độn. Thế là ta tự nhủ: "Ồ, mình nên viết chú thích giải thích chỗ này!" Không! Tốt hơn hết bạn nên dọn sạch nó đi!

Code rõ ràng, giàu sức diễn đạt với ít chú thích vượt trội hơn hẳn so với code rắc rối, phức tạp đi kèm hàng tá chú thích. Thay vì tốn thời gian viết chú thích để giải thích mớ hỗn độn bạn vừa tạo ra, hãy dùng thời gian đó để dọn sạch mớ hỗn độn ấy.

## Tự giải thích ngay trong code

Chắc chắn có những lúc bản thân code không phải phương tiện giải thích lý tưởng. Đáng tiếc là nhiều lập trình viên lại suy diễn từ đó rằng code hiếm khi là phương tiện giải thích tốt. Điều này hoàn toàn sai lầm. Bạn muốn nhìn thấy đoạn nào hơn? Đoạn này:

```java
// Check to see if the employee is eligible for full benefits
if ((employee.flags & HOURLY_FLAG) &&
    (employee.age > 65))
```

Hay đoạn này?

```java
if (employee.isEligibleForFullBenefits())
```

Chỉ cần vài giây suy nghĩ là bạn đã có thể giải thích hầu hết ý định của mình ngay trong code. Trong rất nhiều trường hợp, việc đó đơn giản chỉ là tạo ra một hàm mang tên đúng bằng nội dung dòng chú thích bạn định viết.

## Chú thích tốt (Good Comments)

Một số chú thích là cần thiết hoặc mang lại lợi ích. Chúng ta sẽ xem xét một vài loại mà tôi cho là xứng đáng với những byte bộ nhớ mà chúng chiếm dụng. Tuy nhiên, hãy luôn ghi nhớ rằng: chú thích thực sự tốt duy nhất là chú thích mà bạn tìm được cách để không phải viết ra.

### Chú thích pháp lý

Đôi khi tiêu chuẩn lập trình của doanh nghiệp buộc chúng ta phải viết một số chú thích nhất định vì lý do pháp lý. Ví dụ, các tuyên bố về bản quyền và quyền tác giả là cần thiết và hợp lý khi đặt ở đầu mỗi tệp mã nguồn.

Dưới đây là phần tiêu đề chú thích chuẩn mà chúng tôi đặt ở đầu mỗi tệp mã nguồn trong FitNesse. Rất may là IDE của chúng tôi tự động thu gọn phần chú thích này lại để nó không làm rối mắt.

```java
// Copyright (C) 2003,2004,2005 by Object Mentor, Inc. All rights reserved.
// Released under the terms of the GNU General Public License version 2 or later.
```

Những chú thích kiểu này không nên dài như cả một bản hợp đồng hay bộ luật. Khi có thể, hãy dẫn chiếu tới một giấy phép chuẩn hoặc tài liệu bên ngoài thay vì chép toàn bộ điều khoản và điều kiện vào trong chú thích.

### Chú thích cung cấp thông tin

Đôi khi việc cung cấp thông tin cơ bản bằng chú thích cũng hữu ích. Chẳng hạn, hãy xem chú thích giải thích giá trị trả về của một phương thức trừu tượng sau đây:

```java
// Returns an instance of the Responder being tested.
protected abstract Responder responderInstance();
```

Một chú thích như vậy đôi khi có ích, nhưng nếu có thể thì dùng ngay tên hàm để truyền đạt thông tin vẫn tốt hơn. Ví dụ, trong trường hợp này, chú thích sẽ trở nên thừa thãi nếu đổi tên hàm thành `responderBeingTested`.

Dưới đây là một trường hợp hợp lý hơn một chút:

```java
// format matched kk:mm:ss EEE, MMM dd, yyyy
Pattern timeMatcher = Pattern.compile(
    "\\d*:\\d*:\\d* \\w*, \\w* \\d*, \\d*");
```

Trong trường hợp này, chú thích cho ta biết biểu thức chính quy (*regular expression*) được dùng để khớp với chuỗi ngày giờ định dạng bởi hàm `SimpleDateFormat.format` theo chuỗi định dạng đã nêu. Dẫu vậy, sẽ còn tốt hơn và rõ ràng hơn nếu đoạn code này được chuyển vào một lớp chuyên biệt xử lý chuyển đổi định dạng ngày giờ — khi đó chú thích có lẽ sẽ trở nên không cần thiết.

### Giải thích ý định

Đôi khi một chú thích không chỉ cung cấp thông tin hữu ích về phần cài đặt mà còn nêu rõ ý định đằng sau một quyết định. Trong ví dụ sau, chú thích ghi lại một quyết định đáng chú ý: khi so sánh hai đối tượng, tác giả quyết định sắp xếp đối tượng thuộc lớp của mình lớn hơn mọi đối tượng thuộc kiểu khác.

```java
public int compareTo(Object o)
{
    if (o instanceof WikiPagePath)
    {
        WikiPagePath p = (WikiPagePath) o;
        String compressedName = StringUtil.join(names, "");
        String compressedArgumentName = StringUtil.join(p.names, "");
        return compressedName.compareTo(compressedArgumentName);
    }
    return 1; // we are greater because we are the right type.
}
```

Đây là một ví dụ thậm chí còn hay hơn. Có thể bạn không đồng tình với cách giải quyết của lập trình viên, nhưng ít nhất bạn biết anh ta đang cố làm gì:

```java
public void testConcurrentAddWidgets() throws Exception {
    WidgetBuilder widgetBuilder =
        new WidgetBuilder(new Class[]{BoldWidget.class});
    String text = "'''bold text'''";
    ParentWidget parent =
        new BoldWidget(new MockWidgetRoot(), "'''bold text'''");
    AtomicBoolean failFlag = new AtomicBoolean();
    failFlag.set(false);
    // This is our best attempt to get a race condition
    // by creating large number of threads.
    for (int i = 0; i < 25000; i++) {
        WidgetBuilderThread widgetBuilderThread =
            new WidgetBuilderThread(widgetBuilder, text, parent, failFlag);
        Thread thread = new Thread(widgetBuilderThread);
        thread.start();
    }
    assertEquals(false, failFlag.get());
}
```

### Làm rõ nghĩa

Đôi khi việc diễn giải ý nghĩa của một đối số hay giá trị trả về khó hiểu thành dạng dễ đọc là rất hữu ích. Nói chung, tốt hơn vẫn là tìm cách làm cho bản thân đối số hoặc giá trị trả về tự rõ nghĩa; nhưng khi nó thuộc thư viện chuẩn hoặc phần code bạn không thể sửa đổi, một chú thích làm rõ nghĩa có thể giúp ích rất nhiều.

```java
public void testCompareTo() throws Exception
{
    WikiPagePath a = PathParser.parse("PageA");
    WikiPagePath ab = PathParser.parse("PageA.PageB");
    WikiPagePath b = PathParser.parse("PageB");
    WikiPagePath aa = PathParser.parse("PageA.PageA");
    WikiPagePath bb = PathParser.parse("PageB.PageB");
    WikiPagePath ba = PathParser.parse("PageB.PageA");

    assertTrue(a.compareTo(a) == 0);  // a == a
    assertTrue(a.compareTo(b) != 0);  // a != b
    assertTrue(ab.compareTo(ab) == 0); // ab == ab
    assertTrue(a.compareTo(b) == -1); // a < b
    assertTrue(aa.compareTo(ab) == -1); // aa < ab
    assertTrue(ba.compareTo(bb) == -1); // ba < bb
    assertTrue(b.compareTo(a) == 1);  // b > a
    assertTrue(ab.compareTo(aa) == 1); // ab > aa
    assertTrue(bb.compareTo(ba) == 1); // bb > ba
}
```

Tất nhiên, rủi ro đáng kể là chú thích làm rõ nghĩa có thể bị sai. Hãy nhìn lại ví dụ trên để thấy việc kiểm chứng xem các chú thích đó có đúng không khó đến mức nào. Điều này giải thích cả hai mặt: tại sao chú thích làm rõ là cần thiết và tại sao nó rủi ro. Vì vậy, trước khi viết những chú thích thế này, hãy chắc chắn rằng không còn cách nào tốt hơn, và sau đó hãy kiểm tra thật kỹ để đảm bảo chúng hoàn toàn chính xác.

### Cảnh báo về hậu quả

Đôi khi việc cảnh báo các lập trình viên khác về những hậu quả nhất định là rất hữu ích. Ví dụ, đây là chú thích giải thích vì sao một ca kiểm thử cụ thể bị tắt đi:

```java
// Don't run unless you
// have some time to kill.
public void _testWithReallyBigFile()
{
    writeLinesToFile(10000000);

    response.setBody(testFile);
    response.readyToSend(this);
    String responseString = output.toString();
    assertSubString("Content-Length: 1000000000", responseString);
    assertTrue(bytesSent > 1000000000);
}
```

Tất nhiên ngày nay chúng ta tắt ca kiểm thử bằng annotation `@Ignore` kèm chuỗi giải thích phù hợp như `@Ignore("Takes too long to run")`. Nhưng trước thời JUnit 4, thêm dấu gạch dưới trước tên phương thức là một quy ước phổ biến. Chú thích trên tuy hơi bông đùa nhưng truyền đạt thông điệp rất rõ ràng.

Đây là một ví dụ sâu sắc hơn:

```java
public static SimpleDateFormat makeStandardHttpDateFormat()
{
    // SimpleDateFormat is not thread safe,
    // so we need to create each instance independently.
    SimpleDateFormat df = new SimpleDateFormat("EEE, dd MMM yyyy HH:mm:ss z");
    df.setTimeZone(TimeZone.getTimeZone("GMT"));
    return df;
}
```

Có thể bạn sẽ nói rằng có nhiều cách tốt hơn để giải quyết vấn đề này, và tôi cũng đồng ý. Nhưng chú thích trong trường hợp này là hoàn toàn hợp lý: nó sẽ ngăn một lập trình viên quá sốt sắng tối ưu hiệu năng bằng cách chuyển nó thành biến khởi tạo tĩnh (*static initializer*).

### Chú thích TODO

Đôi khi việc để lại ghi chú "cần làm" dưới dạng `//TODO` là hợp lý. Trong trường hợp sau, chú thích `TODO` giải thích tại sao hàm lại có phần cài đặt suy biến và tương lai của hàm này sẽ ra sao:

```java
// TODO-MdM these are not needed
// We expect this to go away when we do the checkout model
protected VersionInfo makeVersion() throws Exception
{
    return null;
}
```

`TODO` là những công việc mà lập trình viên thấy cần làm nhưng vì lý do nào đó chưa thể thực hiện ngay lúc này. Đó có thể là lời nhắc xóa một tính năng lỗi thời, lời nhờ người khác xem xét một vấn đề, đề nghị nghĩ ra cái tên hay hơn, hoặc lời nhắc thay đổi code phụ thuộc vào một sự kiện đã lên kế hoạch. Nhưng dù mang ý nghĩa gì, `TODO` tuyệt đối *không phải* là cái cớ để để lại code tồi trong hệ thống.

Ngày nay, hầu hết các IDE tốt đều cung cấp tính năng chuyên biệt để tìm tất cả các chú thích `TODO`, nên chúng khó lòng bị thất lạc. Dẫu vậy, bạn vẫn không muốn mã nguồn ngập tràn `TODO`. Hãy thường xuyên rà soát và dọn dẹp những mục nào có thể.

### Nhấn mạnh tầm quan trọng

Chú thích có thể được dùng để nhấn mạnh (*amplify*) tầm quan trọng của một chi tiết trông có vẻ không đáng kể:

```java
String listItemContent = match.group(3).trim();
// the trim is real important. It removes the starting
// spaces that could cause the item to be recognized
// as another list.
new ListItemWidget(this, listItemContent, this.level + 1);
return buildList(text.substring(match.end()));
```

### Javadoc trong các Public API

Không gì hữu ích và đem lại cảm giác dễ chịu bằng một public API được mô tả tốt. Bộ Javadoc của thư viện chuẩn Java là một ví dụ điển hình — sẽ vô cùng khó khăn nếu phải viết chương trình Java mà thiếu chúng.

Nếu bạn đang viết một public API, chắc chắn bạn nên viết Javadoc thật tốt cho nó. Nhưng hãy ghi nhớ những lời khuyên còn lại trong chương này: Javadoc cũng có thể gây hiểu nhầm, thiếu tính cục bộ và thiếu trung thực hệt như bất kỳ loại chú thích nào khác.

## Chú thích xấu (Bad Comments)

Đa số chú thích đều rơi vào nhóm này. Chúng thường là cái nạng hoặc lời bào chữa cho code tồi, hay sự biện minh cho những quyết định thiết kế thiếu sót — chẳng khác nào lập trình viên đang tự lẩm bẩm với chính mình.

### Lầm bầm một mình

Nhét bừa một chú thích vào code chỉ vì cảm thấy nên làm vậy hoặc vì quy trình bắt buộc là một cách làm đối phó. Nếu đã quyết định viết chú thích, hãy dành đủ thời gian cần thiết để đảm bảo đó là chú thích tốt nhất bạn có thể viết.

Dưới đây là một ví dụ tôi tìm thấy trong FitNesse, nơi một chú thích lẽ ra đã rất hữu ích. Nhưng tác giả lại quá vội vàng hoặc không thực sự chú tâm. Cách viết lẩm bầm của anh ta để lại một câu đố cho người đến sau:

```java
public void loadProperties()
{
    try
    {
        String propertiesPath = propertiesLocation + "/" + PROPERTIES_FILE;
        FileInputStream propertiesStream = new FileInputStream(propertiesPath);
        loadedProperties.load(propertiesStream);
    }
    catch(IOException e)
    {
        // No properties files means all defaults are loaded
    }
}
```

Chú thích trong khối `catch` kia có nghĩa là gì? Rõ ràng nó có ý nghĩa với tác giả, nhưng ý nghĩa đó chẳng hề được truyền đạt rõ ràng. Có vẻ như nếu xảy ra `IOException`, điều đó có nghĩa là không có tệp cấu hình thuộc tính (*properties file*), và trong trường hợp đó toàn bộ giá trị mặc định sẽ được nạp. Nhưng *cái gì* nạp các giá trị mặc định? Chúng đã được nạp trước khi gọi `loadedProperties.load`? Hay `loadedProperties.load` tự bắt ngoại lệ, nạp giá trị mặc định rồi ném tiếp ngoại lệ ra để ta bỏ qua? Hay `loadedProperties.load` nạp sẵn giá trị mặc định trước khi thử đọc tệp? Phải chăng tác giả chỉ đang tự trấn an mình về việc bỏ trống khối `catch`? Hay — khả năng đáng sợ hơn — tác giả định tự nhắc mình sau này quay lại viết code nạp các giá trị mặc định ở đây?

Cách duy nhất để biết là đi lục soát code ở các phần khác của hệ thống. Bất kỳ chú thích nào buộc bạn phải tìm sang module khác mới hiểu nổi ý nghĩa của nó đều đã thất bại trong việc giao tiếp và không xứng đáng với số bit bộ nhớ nó chiếm dụng.

### Chú thích thừa thãi

*Listing 4-1* trình bày một hàm đơn giản với phần chú thích đầu hàm hoàn toàn thừa thãi. Đọc dòng chú thích này thậm chí có thể mất nhiều thời gian hơn đọc chính đoạn code.

**Listing 4-1: `waitForClose`**

```java
// Utility method that returns when this.closed is true. Throws an exception
// if the timeout is reached.
public synchronized void waitForClose(final long timeoutMillis)
throws Exception
{
    if (!closed)
    {
        wait(timeoutMillis);
        if (!closed)
            throw new Exception("MockResponseSender could not be closed");
    }
}
```

Chú thích này phục vụ mục đích gì? Nó chắc chắn không cung cấp nhiều thông tin hơn bản thân đoạn code. Nó không giải thích lý do, cũng không nêu ý định hay căn cứ thiết kế. Nó không dễ đọc hơn code. Thật vậy, nó còn kém chính xác hơn cả code và dụ dỗ người đọc chấp nhận sự thiếu chính xác đó thay cho việc hiểu thực sự — chẳng khác nào một tay bán xe cũ xởi lởi đảm bảo với bạn rằng không cần mở nắp ca-pô kiểm tra đâu.

Bây giờ hãy xem hàng loạt Javadoc vô ích và thừa thãi trong *Listing 4-2* trích từ Tomcat. Những chú thích này chỉ làm rối và che khuất mã nguồn mà chẳng hề mang lại giá trị tài liệu nào. Tệ hơn nữa, tôi mới chỉ trích ra vài trường đầu tiên — trong module này còn rất nhiều nữa.

**Listing 4-2: `ContainerBase.java` (Tomcat)**

```java
public abstract class ContainerBase
implements Container, Lifecycle, Pipeline,
MBeanRegistration, Serializable {

    /**
     * The processor delay for this component.
     */
    protected int backgroundProcessorDelay = -1;

    /**
     * The lifecycle event support for this component.
     */
    protected LifecycleSupport lifecycle =
        new LifecycleSupport(this);

    /**
     * The container event listeners for this Container.
     */
    protected ArrayList listeners = new ArrayList();

    /**
     * The Loader implementation with which this Container is
     * associated.
     */
    protected Loader loader = null;

    /**
     * The Logger implementation with which this Container is
     * associated.
     */
    protected Log logger = null;

    /**
     * Associated logger name.
     */
    protected String logName = null;

    /**
     * The Manager implementation with which this Container is
     * associated.
     */
    protected Manager manager = null;

    /**
     * The cluster with which this Container is associated.
     */
    protected Cluster cluster = null;

    /**
     * The human-readable name of this Container.
     */
    protected String name = null;

    /**
     * The parent Container to which this Container is a child.
     */
    protected Container parent = null;

    /**
     * The parent class loader to be configured when we install a
     * Loader.
     */
    protected ClassLoader parentClassLoader = null;

    /**
     * The Pipeline object with which this Container is
     * associated.
     */
    protected Pipeline pipeline = new StandardPipeline(this);

    /**
     * The Realm with which this Container is associated.
     */
    protected Realm realm = null;

    /**
     * The resources DirContext object with which this Container
     * is associated.
     */
    protected DirContext resources = null;
```

### Chú thích gây hiểu nhầm

Đôi khi, dù với ý định hoàn toàn tốt đẹp, một lập trình viên vẫn viết trong chú thích một phát biểu chưa đủ chính xác. Hãy xem lại thêm một lần nữa dòng chú thích vừa thừa thãi vừa gây hiểu nhầm một cách tinh vi trong *Listing 4-1*.

Bạn đã phát hiện ra nó gây hiểu nhầm ở điểm nào chưa? Phương thức này *không* trả về ngay khi `this.closed` trở thành `true`. Nó chỉ trả về *nếu* `this.closed` đang là `true`; ngược lại, nó chờ hết khoảng thời gian chờ (*time-out*) một cách thụ động rồi ném ra ngoại lệ nếu `this.closed` vẫn chưa là `true`.

Một chi tiết sai lệch tinh vi ẩn trong một chú thích còn khó đọc hơn chính thân hàm có thể khiến một lập trình viên khác vô tư gọi hàm này với kỳ vọng nó sẽ trả về ngay lập tức khi `this.closed` chuyển sang `true`. Sau đó, lập trình viên tội nghiệp ấy sẽ phải ngồi gỡ lỗi để tìm hiểu vì sao chương trình của mình chạy chậm đến thế.

### Chú thích bắt buộc

Thật ngớ ngẩn khi đặt ra quy tắc rằng mọi hàm đều phải có Javadoc hay mọi biến đều phải có chú thích. Những chú thích như vậy chỉ làm rối mã nguồn, gieo rắc thông tin sai lệch và tạo ra sự hỗn loạn, thiếu tổ chức.

Ví dụ, quy định bắt buộc Javadoc cho mọi hàm dẫn đến những đoạn code tồi tệ như *Listing 4-3*. Mớ chữ thừa thãi này không đem lại giá trị gì, chỉ làm mờ đi mã nguồn và mở đường cho những sai lệch và hiểu nhầm.

**Listing 4-3**

```java
/**
 *
 * @param title The title of the CD
 * @param author The author of the CD
 * @param tracks The number of tracks on the CD
 * @param durationInMinutes The duration of the CD in minutes
 */
public void addCD(String title, String author,
                  int tracks, int durationInMinutes) {
    CD cd = new CD();
    cd.title = title;
    cd.author = author;
    cd.tracks = tracks;
    cd.duration = duration;
    cdList.add(cd);
}
```

### Chú thích nhật ký

Đôi khi mọi người thêm một chú thích vào đầu module mỗi lần chỉnh sửa nó. Những chú thích này tích tụ lại thành một dạng nhật ký (*journal*) ghi chép mọi thay đổi từng thực hiện. Tôi từng thấy những module có hàng chục trang nhật ký dài dằng dặc như thế này:

```java
/*
 * Changes (from 11-Oct-2001)
 * --------------------------
 * 11-Oct-2001 : Re-organised the class and moved it to new package
 * com.jrefinery.date (DG);
 * 05-Nov-2001 : Added a getDescription() method, and eliminated NotableDate
 * class (DG);
 * 12-Nov-2001 : IBD requires setDescription() method, now that NotableDate
 * class is gone (DG); Changed getPreviousDayOfWeek(),
 * getFollowingDayOfWeek() and getNearestDayOfWeek() to correct
 * bugs (DG);
 * 05-Dec-2001 : Fixed bug in SpreadsheetDate class (DG);
 * 29-May-2002 : Moved the month constants into a separate interface
 * (MonthConstants) (DG);
 * 27-Aug-2002 : Fixed bug in addMonths() method, thanks to N???levka Petr (DG);
 * 03-Oct-2002 : Fixed errors reported by Checkstyle (DG);
 * 13-Mar-2003 : Implemented Serializable (DG);
 * 29-May-2003 : Fixed bug in addMonths method (DG);
 * 04-Sep-2003 : Implemented Comparable. Updated the isInRange javadocs (DG);
 * 05-Jan-2005 : Fixed bug in addYears() method (1096282) (DG);
 */
```

Ngày xưa, ta có lý do chính đáng để tạo và duy trì các dòng nhật ký này ở đầu mỗi module vì khi đó chưa có các hệ thống quản lý mã nguồn (*source code control systems*) làm thay việc đó. Nhưng ngày nay, những cuốn nhật ký dài dòng này chỉ là rác làm rối module. Chúng nên bị xóa bỏ hoàn toàn.

### Chú thích gây nhiễu

Đôi khi bạn bắt gặp những chú thích chẳng gì hơn ngoài tiếng ồn gây nhiễu. Chúng chỉ lặp lại điều hiển nhiên và không cung cấp thêm thông tin mới nào.

```java
/**
 * Default constructor.
 */
protected AnnualDateRule() {
}
```

Thật vậy sao? Thế còn dòng này:

```java
/** The day of the month. */
private int dayOfMonth;
```

Và tiếp theo là hình mẫu tiêu biểu của sự thừa thãi:

```java
/**
 * Returns the day of the month.
 *
 * @return the day of the month.
 */
public int getDayOfMonth() {
    return dayOfMonth;
}
```

Những chú thích này gây nhiễu đến mức ta học cách phớt lờ chúng. Khi đọc code, mắt ta chỉ lướt qua chúng. Cuối cùng, các chú thích bắt đầu nói dối khi đoạn code xung quanh thay đổi còn chúng thì đứng yên.[^1]

[^1]: Xu hướng hiện nay của các IDE trong việc kiểm tra chính tả trong chú thích cũng là một liều thuốc xoa dịu cho những ai phải đọc nhiều code.

Chú thích đầu tiên trong *Listing 4-4* có vẻ hợp lý: nó giải thích vì sao khối `catch` bị bỏ qua. Nhưng chú thích thứ hai thuần túy là nhiễu. Rõ ràng lập trình viên đã quá bực bội vì phải viết nhiều khối `try/catch` trong hàm này nên muốn xả nỗi bực tức.

**Listing 4-4: `startSending`**

```java
private void startSending()
{
    try
    {
        doSending();
    }
    catch(SocketException e)
    {
        // normal. someone stopped the request.
    }
    catch(Exception e)
    {
        try
        {
            response.add(ErrorResponder.makeExceptionString(e));
            response.closeAll();
        }
        catch(Exception e1)
        {
            // Give me a break!
        }
    }
}
```

Thay vì xả bực dọc vào một chú thích vô giá trị và gây nhiễu, lập trình viên đáng lẽ phải nhận ra rằng nỗi khó chịu đó có thể được giải quyết bằng cách cải thiện cấu trúc mã nguồn. Anh ta nên chuyển hướng năng lượng đó vào việc tách khối `try/catch` cuối cùng ra thành một hàm riêng biệt, như trong *Listing 4-5*.

**Listing 4-5: `startSending` (đã tái cấu trúc)**

```java
private void startSending()
{
    try
    {
        doSending();
    }
    catch(SocketException e)
    {
        // normal. someone stopped the request.
    }
    catch(Exception e)
    {
        addExceptionAndCloseResponse(e);
    }
}

private void addExceptionAndCloseResponse(Exception e)
{
    try
    {
        response.add(ErrorResponder.makeExceptionString(e));
        response.closeAll();
    }
    catch(Exception e1)
    {
    }
}
```

Hãy thay thế sự cám dỗ viết chú thích gây nhiễu bằng quyết tâm dọn sạch code của bạn. Bạn sẽ thấy điều đó giúp mình trở thành một lập trình viên giỏi hơn và hạnh phúc hơn.

### Nhiễu đáng sợ

Javadoc cũng có thể trở thành nhiễu. Các Javadoc sau đây (trích từ một thư viện mã nguồn mở nổi tiếng) phục vụ mục đích gì? Câu trả lời: chẳng gì cả. Chúng chỉ là các chú thích dư thừa gây nhiễu được viết ra từ một mong muốn viết tài liệu đặt nhầm chỗ.

```java
/** The name. */
private String name;

/** The version. */
private String version;

/** The licenceName. */
private String licenceName;

/** The version. */
private String info;
```

Hãy đọc kỹ lại những dòng chú thích trên. Bạn có thấy lỗi sao chép–dán (*cut-paste error*) không? Nếu tác giả còn chẳng chú tâm khi viết (hay dán) chú thích, làm sao có thể trông đợi người đọc thu được lợi ích gì từ chúng?

### Đừng dùng chú thích khi bạn có thể dùng hàm hoặc biến

Hãy xem xét đoạn code sau:

```java
// does the module from the global list <mod> depend on the
// subsystem we are part of?
if (smodule.getDependSubsystems().contains(subSysMod.getSubSystem()))
```

Đoạn này có thể diễn đạt lại mà không cần chú thích:

```java
ArrayList moduleDependees = smodule.getDependSubsystems();
String ourSubSystem = subSysMod.getSubSystem();
if (moduleDependees.contains(ourSubSystem))
```

Có thể tác giả ban đầu đã viết chú thích trước (dù khó có khả năng đó) rồi mới viết code để thực hiện ý của chú thích. Tuy nhiên, sau đó tác giả đáng lẽ phải tái cấu trúc lại code như tôi vừa làm để có thể xóa bỏ dòng chú thích đi.

### Dấu định vị vị trí

Đôi khi lập trình viên thích đánh dấu một vị trí cụ thể trong tệp mã nguồn. Ví dụ, gần đây tôi thấy dòng này trong một chương trình mình đang xem:

```java
// Actions //////////////////////////////////
```

Có những trường hợp hiếm hoi việc gom một số hàm nhất định bên dưới một tiêu đề phân tách (*banner*) như thế này là có ý nghĩa. Nhưng nhìn chung chúng chỉ gây rối và nên bị loại bỏ — đặc biệt là dãy dài các dấu gạch chéo ồn ào ở phía sau.

Hãy nghĩ theo cách này: một tiêu đề phân tách chỉ thực sự nổi bật và gây chú ý khi bạn ít khi nhìn thấy nó. Vì vậy hãy dùng chúng thật tiết kiệm, và chỉ dùng khi lợi ích mang lại thực sự đáng kể. Nếu lạm dụng, chúng sẽ chìm vào nền nhiễu và bị phớt lờ.

### Chú thích ở dấu ngoặc đóng

Đôi khi lập trình viên đặt những chú thích đặc biệt ngay sau các dấu ngoặc nhọn đóng, như trong *Listing 4-6*. Dù việc này có thể có chút ý nghĩa đối với các hàm dài có cấu trúc lồng nhau sâu, nó lại chỉ làm rối mắt đối với kiểu hàm nhỏ gọn, đóng gói tốt mà chúng ta ưa chuộng. Vì thế, nếu thấy mình muốn ghi chú vào dấu ngoặc đóng, hãy thử rút ngắn hàm của bạn thay vì làm vậy.

**Listing 4-6: `wc.java`**

```java
public class wc {
    public static void main(String[] args) {
        BufferedReader in = new BufferedReader(new InputStreamReader(System.in));
        String line;
        int lineCount = 0;
        int charCount = 0;
        int wordCount = 0;
        try {
            while ((line = in.readLine()) != null) {
                lineCount++;
                charCount += line.length();
                String words[] = line.split("\\W");
                wordCount += words.length;
            } // while
            System.out.println("wordCount = " + wordCount);
            System.out.println("lineCount = " + lineCount);
            System.out.println("charCount = " + charCount);
        } // try
        catch (IOException e) {
            System.err.println("Error:" + e.getMessage());
        } // catch
    } // main
}
```

### Ghi công và dòng tên tác giả

```java
/* Added by Rick */
```

Các hệ thống quản lý mã nguồn rất giỏi trong việc ghi nhớ ai đã thêm gì và vào lúc nào. Không cần phải làm ô nhiễm mã nguồn bằng những dòng ghi tên tác giả lắt nhắt. Bạn có thể nghĩ những chú thích kiểu đó giúp người khác biết nên tìm ai để hỏi về đoạn code. Nhưng thực tế là chúng thường nằm ì ở đó hết năm này qua năm khác, ngày càng kém chính xác và ít liên quan.

Một lần nữa, hệ thống quản lý mã nguồn là nơi tốt hơn nhiều cho loại thông tin này.

### Code bị chuyển thành chú thích

Ít có thói quen nào đáng ghét bằng việc chuyển code thành chú thích (*commenting-out code*). Đừng làm điều đó!

```java
InputStreamResponse response = new InputStreamResponse();
response.setBody(formatter.getResultStream(), formatter.getByteCount());
// InputStream resultsStream = formatter.getResultStream();
// StreamReader reader = new StreamReader(resultsStream);
// response.setContent(reader.read(formatter.getByteCount()));
```

Những người khác khi nhìn thấy đoạn code bị chú thích hóa đó sẽ không đủ can đảm để xóa nó. Họ nghĩ rằng nó nằm đó ắt hẳn phải có lý do và quá quan trọng để xóa. Thế là code bị chú thích hóa cứ lắng đọng lại như cặn dưới đáy một chai rượu hỏng.

Hãy xem ví dụ sau trích từ Apache Commons:

```java
this.bytePos = writeBytes(pngIdBytes, 0);
//hdrPos = bytePos;
writeHeader();
writeResolution();
//dataPos = bytePos;
if (writeImageData()) {
    writeEnd();
    this.pngBytes = resizeByteArray(this.pngBytes, this.maxPos);
}
else {
    this.pngBytes = null;
}
return this.pngBytes;
```

Tại sao hai dòng code kia lại bị biến thành chú thích? Chúng có quan trọng không? Có phải chúng được để lại làm lời nhắc cho một thay đổi sắp tới? Hay chúng chỉ là phế liệu ai đó đã vô hiệu hóa từ nhiều năm trước rồi chẳng thèm dọn dẹp?

Từng có thời kỳ vào những năm 1960 việc biến code thành chú thích có ích. Nhưng chúng ta đã có các hệ thống quản lý mã nguồn tốt từ rất lâu rồi. Những hệ thống đó sẽ ghi nhớ code thay chúng ta. Ta không cần biến code thành chú thích nữa. Cứ xóa nó đi — chúng ta sẽ không làm mất nó đâu. Tôi hứa đấy.

### Chú thích chứa HTML

Đưa HTML vào chú thích mã nguồn là một điều kinh khủng, như bạn có thể thấy ngay ở đoạn code dưới đây. Nó khiến các chú thích trở nên khó đọc ngay tại nơi duy nhất mà chúng cần phải dễ đọc nhất — trình soạn thảo/IDE. Nếu chú thích được trích xuất bởi một công cụ (như Javadoc) để hiển thị thành trang web, thì trách nhiệm trang trí HTML thích hợp thuộc về công cụ đó, chứ không phải lập trình viên.

```java
/**
 * Task to run fit tests.
 * This task runs fitnesse tests and publishes the results.
 * <p/>
 * <pre>
 * Usage:
 * &lt;taskdef name=&quot;execute-fitnesse-tests&quot;
 *  classname=&quot;fitnesse.ant.ExecuteFitnesseTestsTask&quot;
 *  classpathref=&quot;classpath&quot; /&gt;
 * OR
 * &lt;taskdef classpathref=&quot;classpath&quot;
 *  resource=&quot;tasks.properties&quot; /&gt;
 * <p/>
 * &lt;execute-fitnesse-tests
 *  suitepage=&quot;FitNesse.SuiteAcceptanceTests&quot;
 *  fitnesseport=&quot;8082&quot;
 *  resultsdir=&quot;${results.dir}&quot;
 *  resultshtmlpage=&quot;fit-results.html&quot;
 *  classpathref=&quot;classpath&quot; /&gt;
 * </pre>
 */
```

### Thông tin không cục bộ

Nếu bắt buộc phải viết chú thích, hãy đảm bảo nó mô tả phần code nằm ngay gần nó. Đừng cung cấp thông tin tầm toàn hệ thống trong ngữ cảnh của một chú thích cục bộ. Hãy xem đoạn Javadoc dưới đây: ngoài việc thừa thãi một cách khủng khiếp, nó còn cung cấp thông tin về cổng mặc định. Thế nhưng bản thân hàm này hoàn toàn không có quyền kiểm soát giá trị mặc định đó. Chú thích không hề mô tả hàm này, mà đang mô tả một phần nào đó rất xa trong hệ thống. Tất nhiên, không có gì đảm bảo chú thích này sẽ được cập nhật khi đoạn code chứa giá trị mặc định thay đổi.

```java
/**
 * Port on which fitnesse would run. Defaults to <b>8082</b>.
 *
 * @param fitnessePort
 */
public void setFitnessePort(int fitnessePort)
{
    this.fitnessePort = fitnessePort;
}
```

### Quá nhiều thông tin

Đừng đưa các cuộc thảo luận lịch sử thú vị hay mô tả chi tiết không liên quan vào chú thích của bạn. Đoạn chú thích dưới đây được trích từ một module dùng để kiểm thử khả năng mã hóa và giải mã Base64 của một hàm. Ngoại trừ số hiệu RFC, người đọc đoạn code này hoàn toàn không cần những thông tin rườm rà trong chú thích đó.

```java
/*
 RFC 2045 - Multipurpose Internet Mail Extensions (MIME)
 Part One: Format of Internet Message Bodies
 section 6.8. Base64 Content-Transfer-Encoding
 The encoding process represents 24-bit groups of input bits as output
 strings of 4 encoded characters. Proceeding from left to right, a
 24-bit input group is formed by concatenating 3 8-bit input groups.
 These 24 bits are then treated as 4 concatenated 6-bit groups, each
 of which is translated into a single digit in the base64 alphabet.
 When encoding a bit stream via the base64 encoding, the bit stream
 must be presumed to be ordered with the most-significant-bit first.
 That is, the first bit in the stream will be the high-order bit in
 the first 8-bit byte, and the eighth bit will be the low-order bit in
 the first 8-bit byte, and so on.
 */
```

### Mối liên hệ khó hiểu

Mối liên hệ giữa chú thích và đoạn code nó mô tả phải thật hiển nhiên. Nếu đã cất công viết chú thích, ít nhất bạn cũng muốn người đọc nhìn vào chú thích và code rồi hiểu ngay chú thích đang nói về cái gì.

Hãy xem chú thích sau trích từ Apache Commons:

```java
/*
 * start with an array that is big enough to hold all the pixels
 * (plus filter bytes), and an extra 200 bytes for header info
 */
this.pngBytes = new byte[((this.width + 1) * this.height * 3) + 200];
```

"Filter byte" là gì? Nó liên quan tới `+ 1` hay `* 3` hay cả hai? Một pixel có phải là một byte không? Tại sao lại là `200`? Mục đích của chú thích là giải thích đoạn code không tự giải thích được. Thật đáng tiếc khi bản thân chú thích lại cần thêm một lời giải thích riêng.

### Tiêu đề cho hàm

Các hàm ngắn không cần nhiều mô tả. Một cái tên được chọn tốt cho một hàm nhỏ chỉ làm một việc thường tốt hơn hẳn một khối chú thích tiêu đề đầu hàm.

### Javadoc trong code không công khai

Dù Javadoc hữu ích cho các public API đến đâu, chúng lại là điều tối kỵ đối với mã nguồn không dành cho bên ngoài sử dụng. Việc sinh các trang Javadoc cho các lớp và hàm nội bộ bên trong một hệ thống nhìn chung không hữu ích, và hình thức rườm rà của các chú thích Javadoc chẳng khác nào rác thải gây mất tập trung.

### Ví dụ

Tôi viết module trong *Listing 4-7* cho khóa *XP Immersion* đầu tiên. Nó được thiết kế để làm ví dụ về phong cách viết code và viết chú thích xấu. Kent Beck sau đó đã tái cấu trúc đoạn code này sang dạng dễ chịu hơn nhiều trước sự chứng kiến của hàng chục học viên đầy hào hứng. Về sau tôi điều chỉnh ví dụ này cho cuốn sách *Agile Software Development, Principles, Patterns, and Practices* và bài viết *Craftsman* đầu tiên đăng trên tạp chí *Software Development*.

Điều khiến tôi thấy thú vị ở module này là từng có thời nhiều người trong chúng ta coi nó là "có tài liệu tốt". Còn giờ đây ta thấy nó như một mớ hỗn độn nhỏ. Hãy xem bạn tìm được bao nhiêu vấn đề khác nhau về chú thích trong đoạn code này.

**Listing 4-7: `GeneratePrimes.java`**

```java
/**
 * This class Generates prime numbers up to a user specified
 * maximum. The algorithm used is the Sieve of Eratosthenes.
 * <p>
 * Eratosthenes of Cyrene, b. c. 276 BC, Cyrene, Libya --
 * d. c. 194, Alexandria. The first man to calculate the
 * circumference of the Earth. Also known for working on
 * calendars with leap years and ran the library at Alexandria.
 * <p>
 * The algorithm is quite simple. Given an array of integers
 * starting at 2. Cross out all multiples of 2. Find the next
 * uncrossed integer, and cross out all of its multiples.
 * Repeat untilyou have passed the square root of the maximum
 * value.
 *
 * @author Alphonse
 * @version 13 Feb 2002 atp
 */
import java.util.*;

public class GeneratePrimes
{
    /**
     * @param maxValue is the generation limit.
     */
    public static int[] generatePrimes(int maxValue)
    {
        if (maxValue >= 2) // the only valid case
        {
            // declarations
            int s = maxValue + 1; // size of array
            boolean[] f = new boolean[s];
            int i;

            // initialize array to true.
            for (i = 0; i < s; i++)
                f[i] = true;

            // get rid of known non-primes
            f[0] = f[1] = false;

            // sieve
            int j;
            for (i = 2; i < Math.sqrt(s) + 1; i++)
            {
                if (f[i]) // if i is uncrossed, cross its multiples.
                {
                    for (j = 2 * i; j < s; j += i)
                        f[j] = false; // multiple is not prime
                }
            }

            // how many primes are there?
            int count = 0;
            for (i = 0; i < s; i++)
            {
                if (f[i])
                    count++; // bump count.
            }

            int[] primes = new int[count];

            // move the primes into the result
            for (i = 0, j = 0; i < s; i++)
            {
                if (f[i]) // if prime
                    primes[j++] = i;
            }

            return primes; // return the primes
        }
        else // maxValue < 2
            return new int[0]; // return null array if bad input.
    }
}
```

Trong *Listing 4-8*, bạn có thể thấy phiên bản đã tái cấu trúc của cùng module đó. Hãy chú ý việc sử dụng chú thích đã được tiết chế đáng kể: chỉ còn đúng hai chú thích trong toàn bộ module, và cả hai đều mang tính giải thích.

**Listing 4-8: `PrimeGenerator.java` (đã tái cấu trúc)**

```java
/**
 * This class Generates prime numbers up to a user specified
 * maximum. The algorithm used is the Sieve of Eratosthenes.
 * Given an array of integers starting at 2:
 * Find the first uncrossed integer, and cross out all its
 * multiples. Repeat until there are no more multiples
 * in the array.
 */
public class PrimeGenerator
{
    private static boolean[] crossedOut;
    private static int[] result;

    public static int[] generatePrimes(int maxValue)
    {
        if (maxValue < 2)
            return new int[0];
        else
        {
            uncrossIntegersUpTo(maxValue);
            crossOutMultiples();
            putUncrossedIntegersIntoResult();
            return result;
        }
    }

    private static void uncrossIntegersUpTo(int maxValue)
    {
        crossedOut = new boolean[maxValue + 1];
        for (int i = 2; i < crossedOut.length; i++)
            crossedOut[i] = false;
    }

    private static void crossOutMultiples()
    {
        int limit = determineIterationLimit();
        for (int i = 2; i <= limit; i++)
            if (notCrossed(i))
                crossOutMultiplesOf(i);
    }

    private static int determineIterationLimit()
    {
        // Every multiple in the array has a prime factor that
        // is less than or equal to the root of the array size,
        // so we don't have to cross out multiples of numbers
        // larger than that root.
        double iterationLimit = Math.sqrt(crossedOut.length);
        return (int) iterationLimit;
    }

    private static void crossOutMultiplesOf(int i)
    {
        for (int multiple = 2 * i;
             multiple < crossedOut.length;
             multiple += i)
            crossedOut[multiple] = true;
    }

    private static boolean notCrossed(int i)
    {
        return crossedOut[i] == false;
    }

    private static void putUncrossedIntegersIntoResult()
    {
        result = new int[numberOfUncrossedIntegers()];
        for (int j = 0, i = 2; i < crossedOut.length; i++)
            if (notCrossed(i))
                result[j++] = i;
    }

    private static int numberOfUncrossedIntegers()
    {
        int count = 0;
        for (int i = 2; i < crossedOut.length; i++)
            if (notCrossed(i))
                count++;
        return count;
    }
}
```

Rất dễ lập luận rằng chú thích đầu tiên là thừa thãi vì nó đọc lên rất giống với bản thân hàm `generatePrimes`. Tuy nhiên, tôi nghĩ chú thích này giúp người đọc dễ dàng làm quen với thuật toán hơn, nên tôi thiên về việc giữ lại nó.

Chú thích thứ hai gần như chắc chắn là cần thiết. Nó giải thích lý do đằng sau việc dùng căn bậc hai làm giới hạn vòng lặp. Tôi không tìm được tên biến đơn giản nào hay cấu trúc mã nguồn nào khác có thể làm rõ điểm này. Mặt khác, việc dùng căn bậc hai có khi lại là một sự tự mãn kỹ thuật. Liệu tôi có thực sự tiết kiệm được nhiều thời gian khi giới hạn vòng lặp tới căn bậc hai không? Liệu phép tính căn bậc hai có tốn nhiều thời gian hơn cả lượng thời gian tiết kiệm được không?

Điều này rất đáng để suy nghĩ. Dùng căn bậc hai làm giới hạn vòng lặp thỏa mãn chất lập trình viên C và hợp ngữ ngày xưa trong tôi, nhưng tôi không chắc nó có xứng đáng với thời gian và công sức mà mọi người khác phải bỏ ra để hiểu nó hay không.

## Tham khảo

**[KP78]:** Kernighan and Plaugher, *The Elements of Programming Style*, 2d. ed., McGraw-Hill, 1978.
