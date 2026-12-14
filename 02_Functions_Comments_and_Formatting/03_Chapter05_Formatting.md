# CHƯƠNG 5: ĐỊNH DẠNG CODE

Khi mọi người xem xét sâu bên trong dự án, chúng tôi muốn họ ấn tượng bởi sự gọn gàng, nhất quán và chú ý đến từng chi tiết mà chúng tôi đã tạo ra. Chúng tôi muốn họ choáng ngợp bởi sự ngăn nắp. Chúng tôi muốn họ phải nhướng mày kinh ngạc khi lướt qua các module. Chúng tôi muốn họ nhận ra rằng đây là sản phẩm được tạo ra bởi những người chuyên nghiệp. Nhưng nếu thay vào đó, họ nhìn thấy một mớ code hỗn độn trông như thể được viết bởi một nhóm thủy thủ say xỉn, thì nhiều khả năng họ sẽ kết luận rằng sự cẩu thả tương tự cũng lan tràn ở mọi khía cạnh khác của dự án.

Bạn nên để tâm đến việc định dạng code của mình. Bạn nên chọn ra một tập hợp các quy tắc định dạng đơn giản để chi phối bố cục code và áp dụng chúng một cách nhất quán. Nếu bạn đang làm việc trong một nhóm thì cả nhóm nên thống nhất một bộ quy tắc định dạng chung và tất cả thành viên đều phải tuân thủ. Sẽ rất hữu ích nếu có một công cụ tự động giúp bạn áp dụng các quy tắc định dạng đó.

## Mục đích của việc định dạng

Trước hết, hãy làm rõ một điều: định dạng code rất quan trọng. Nó quá quan trọng để có thể bỏ qua, nhưng cũng quá quan trọng để biến thành một thứ giáo điều cứng nhắc. Định dạng code là vấn đề giao tiếp, mà giao tiếp chính là nhiệm vụ ưu tiên hàng đầu của một lập trình viên chuyên nghiệp.

Có lẽ bạn từng nghĩ rằng việc _làm cho sản phẩm chạy được_ là ưu tiên hàng đầu của lập trình viên chuyên nghiệp. Tuy nhiên, tôi hy vọng đến lúc này cuốn sách đã giúp bạn từ bỏ suy nghĩ đó. Chức năng bạn tạo ra hôm nay rất có thể sẽ thay đổi trong bản phát hành kế tiếp, nhưng độ dễ đọc của code sẽ có ảnh hưởng sâu sắc đến mọi thay đổi về sau. Phong cách viết code và độ dễ đọc đặt ra những tiền lệ tiếp tục ảnh hưởng đến khả năng bảo trì và mở rộng rất lâu sau khi đoạn code gốc đã bị sửa đổi đến mức không còn nhận ra. Phong cách và kỷ luật của bạn vẫn còn tồn tại, ngay cả khi code của bạn không còn nữa.

Vậy đâu là những yếu tố định dạng giúp chúng ta giao tiếp hiệu quả nhất?

## Định dạng theo chiều dọc

Hãy bắt đầu với kích thước theo chiều dọc. Một file mã nguồn nên lớn đến mức nào? Trong Java, kích thước file gắn liền với kích thước của class. Chúng tôi sẽ nói về kích thước của class khi đề cập đến chúng. Hiện tại chỉ cần xem xét kích thước file.

Kích thước phổ biến của một file mã nguồn Java là bao nhiêu? Hóa ra chúng có dải kích thước rất rộng cùng một số khác biệt đáng chú ý về phong cách. Hình 5.1 minh họa một vài sự khác biệt đó.

Có bảy dự án khác nhau được mô tả: JUnit, FitNesse, TestNG, Time and Money (tam), JDepend, Ant và Tomcat. Đường kẻ đen xuyên qua hình chữ nhật biểu thị độ dài nhỏ nhất và lớn nhất của file trong mỗi dự án. Hình chữ nhật biểu thị khoảng 1/3 số lượng file (một độ lệch chuẩn). Điểm giữa hình chữ nhật là giá trị trung bình. Ví dụ với dự án FitNesse, kích thước file trung bình khoảng 65 dòng, và khoảng 1/3 số file nằm trong khoảng 40 đến hơn 100 dòng. File lớn nhất trong FitNesse dài khoảng 400 dòng và nhỏ nhất là 6 dòng. Xin lưu ý rằng đây là thang đo logarit, do đó một sự khác biệt nhỏ về vị trí theo chiều dọc cũng tương ứng với một sự chênh lệch rất lớn về kích thước thực tế.

![Độ dài tệp trong một số dự án](../image/chap05_img01.png "Độ dài tệp trong một số dự án")

_Hình 5.1 Độ dài tệp trong một số dự án_

JUnit, FitNesse và Time and Money (tam) bao gồm các file tương đối nhỏ. Không có file nào vượt quá 500 dòng và đa số các file dưới 200 dòng. Mặt khác, Tomcat và Ant có một số file dài vài nghìn dòng và gần một nửa số file dài hơn 200 dòng.

Điều này có ý nghĩa gì đối với chúng ta? Có vẻ như hoàn toàn có thể xây dựng các hệ thống lớn và quan trọng (FitNesse dài gần 50.000 dòng code) chỉ từ các file thường dài khoảng 200 dòng, với giới hạn trên là 500 dòng. Mặc dù đây không nên là một quy tắc cứng nhắc, nhưng nó là điều rất đáng hướng tới. Các file nhỏ thường dễ hiểu hơn các file lớn.

### Phép ẩn dụ về bài báo

Hãy nghĩ về một bài báo được viết tốt. Bạn đọc nó theo chiều dọc. Ngay ở đầu, tiêu đề bài báo cho bạn biết câu chuyện nói về vấn đề gì và giúp bạn quyết định xem mình có muốn đọc tiếp hay không. Đoạn mở đầu tóm lược toàn bộ câu chuyện, ẩn đi các chi tiết vụn vặt nhưng vẫn cung cấp cho bạn bức tranh tổng quan. Khi bạn đọc tiếp xuống dưới, các chi tiết sẽ tăng dần cho đến khi bạn có đầy đủ ngày tháng, tên riêng, trích dẫn, nhận định và các tình tiết nhỏ khác.

Chúng tôi muốn một file mã nguồn cũng giống như một bài báo. Tên file nên đơn giản nhưng giàu tính giải thích. Bản thân tên file phải đủ để cho chúng ta biết mình có đang ở đúng module hay không. Phần trên cùng của file mã nguồn nên cung cấp các khái niệm và thuật toán ở mức cao. Độ chi tiết sẽ tăng dần khi ta đọc xuống dưới, cho đến cuối file là nơi đặt các hàm và chi tiết ở mức thấp nhất.

Một tờ báo bao gồm nhiều bài báo; hầu hết đều rất ngắn. Một số bài dài hơn một chút. Rất hiếm khi một bài báo dài kín cả trang. Điều này giúp tờ báo trở nên dễ sử dụng. Nếu tờ báo chỉ là một câu chuyện dài ngoằng chứa một mớ hỗn độn các sự kiện, ngày tháng và tên riêng thì đơn giản là sẽ chẳng ai đọc nó.

### Khoảng cách theo chiều dọc giữa các khái niệm

Gần như tất cả mã nguồn được đọc từ trái qua phải và từ trên xuống dưới. Mỗi dòng đại diện cho một biểu thức hoặc một mệnh đề, và mỗi nhóm dòng đại diện cho một mạch suy nghĩ hoàn chỉnh. Những khái niệm đó nên được tách biệt với nhau bằng các dòng trống.

Hãy xem qua ví dụ trong Listing 5-1, có các dòng trống phân tách giữa khai báo package, lệnh import và từng hàm. Quy tắc cực kỳ đơn giản này có ảnh hưởng rất lớn đến bố cục trực quan của code. Mỗi dòng trống là một dấu hiệu trực quan giúp xác định một khái niệm mới và riêng biệt. Khi bạn lướt mắt xuống danh sách code, ánh mắt bạn sẽ tự nhiên bị hút vào dòng đầu tiên ngay sau mỗi dòng trống.

| Listing 5-1 **BoldWidget.java** |
| --- |
```java
package fitnesse.wikitext.widgets;

import java.util.regex.*;

public class BoldWidget extends ParentWidget {
    public static final String REGEXP = "'''.+?'''";
    private static final Pattern pattern = Pattern.compile("'''(.+?)'''",
        Pattern.MULTILINE + Pattern.DOTALL
    );

    public BoldWidget(ParentWidget parent, String text) throws Exception {
        super(parent);
        Matcher match = pattern.matcher(text);
        match.find();
        addChildWidgets(match.group(1));
    }

    public String render() throws Exception {
        StringBuffer html = new StringBuffer("<b>");
        html.append(childHtml()).append("</b>");
        return html.toString();
    }
}
```

Lấy các dòng trống đó ra, code của bạn làm người đọc đau đầu và đau cả mắt như trong Listing 5-2 dưới đây:

| Listing 5-2 **BoldWidget.java** |
| --- |
```java
package fitnesse.wikitext.widgets;
import java.util.regex.*;
public class BoldWidget extends ParentWidget {
    public static final String REGEXP = "'''.+?'''";
    private static final Pattern pattern = Pattern.compile("'''(.+?)'''",
        Pattern.MULTILINE + Pattern.DOTALL);
    public BoldWidget(ParentWidget parent, String text) throws Exception {
        super(parent);
        Matcher match = pattern.matcher(text);
        match.find();
        addChildWidgets(match.group(1));}
    public String render() throws Exception {
        StringBuffer html = new StringBuffer("<b>");
        html.append(childHtml()).append("</b>");
        return html.toString();
    }
}
```

Hiệu ứng này thậm chí còn rõ rệt hơn khi bạn thả lỏng mắt (không nhìn tập trung vào từng chữ). Ở ví dụ đầu tiên, các nhóm dòng khác nhau hiện ra rất rõ ràng, trong khi ví dụ thứ hai trông như một mớ rối rắm. Sự khác biệt giữa hai đoạn mã này chỉ là một chút độ thoáng theo chiều dọc.

### Mật độ theo chiều dọc

Nếu độ thoáng dùng để tách biệt các khái niệm, thì mật độ theo chiều dọc ngụ ý sự liên kết chặt chẽ. Vì vậy, các dòng code có liên quan mật thiết với nhau nên nằm sát nhau theo chiều dọc. Hãy xem các comment vô dụng trong Listing 5-3 đã phá vỡ mối liên kết chặt chẽ giữa hai biến instance như thế nào.

| Listing 5-3 |
| --- |
```java
public class ReporterConfig {
    /**
     * The class name of the reporter listener
     */
    private String m_className;

    /**
     * The properties of the reporter listener
     */
    private List<Property> m_properties = new ArrayList<Property>();

    public void addProperty(Property property) {
        m_properties.add(property);
    }
```

Listing 5-4 dễ đọc hơn nhiều. Trông nó rất "đã mắt", ít nhất là đối với tôi. Tôi có thể nhìn vào nó và biết ngay rằng đây là một class có hai biến và một phương thức mà không phải tốn sức đảo đầu và mắt. Phiên bản trước đó buộc tôi phải sử dụng đầu và mắt nhiều hơn để có được điều đó.

| Listing 5-4 |
| --- |
```java
public class ReporterConfig {
    private String m_className;
    private List<Property> m_properties = new ArrayList<Property>();

    public void addProperty(Property property) {
        m_properties.add(property);
    }
```

### Khoảng cách theo chiều dọc

Đã bao giờ bạn thấy mình như _dã tràng xe cát biển Đông_ chưa? Nhảy từ hàm này qua hàm khác, class này qua class khác, cuộn chuột lên xuống khắp các file mã nguồn, cố gắng phân loại các hàm và các biến, để rồi cuối cùng bị lạc trong mê lộ code. Bạn đã bao giờ mày mò ngược lên chuỗi kế thừa của class hiện tại chỉ để tìm hiểu định nghĩa của một hàm hay biến chưa? Điều này thật sự khó chịu vì bạn đang cố gắng hiểu hệ thống đang _làm gì_, nhưng lại mất thời gian để tìm xem các phần của hệ thống đang _ở đâu_.

Các khái niệm có liên quan chặt chẽ với nhau nên được giữ gần nhau theo chiều dọc [G10]. Rõ ràng quy tắc này không áp dụng cho các khái niệm thuộc về các file riêng biệt. Nhưng khi đó, các khái niệm có liên quan chặt chẽ cũng không nên bị tách ra thành các file khác nhau trừ khi bạn có lý do rất chính đáng. Quả thật, đây chính là một trong những lý do nên tránh sử dụng các biến `protected`.

Đối với những khái niệm liên quan mật thiết đến mức nằm chung trong một file mã nguồn, khoảng cách theo chiều dọc giữa chúng nên là thước đo mức độ quan trọng của khái niệm này đối với khả năng hiểu khái niệm kia. Chúng tôi muốn tránh buộc người đọc phải nhảy qua nhảy lại khắp các file mã nguồn và class.

**Khai báo biến.** Các biến nên được khai báo càng gần với nơi sử dụng chúng càng tốt. Bởi vì hàm của chúng ta rất ngắn, nên các biến cục bộ phải được khai báo ở những dòng đầu tiên của mỗi hàm, như trong hàm dưới đây (hàm này hơi dài, tôi trích ra từ Junit 4.3.1).

```java
private static void readPreferences(){
    InputStream is = null;
    try{
        is = new FileInputStream(getPreferencesFile());
        setPreferences(new Properties(getPreferences()));
        getPreferences().load(is);
    }catch (IOException e){
        try{
            if (is != null)
                is.close();
        }catch (IOException e1){
        }
    }
}
```

Các biến điều khiển vòng lặp nên được khai báo trong vòng lặp, như ví dụ nhỏ xinh dưới đây (cũng trích từ Junit 4.3.1)

```java
public int countTestCases() {
    int count= 0;
    for (Test each : tests)
        count += each.countTestCases();
    return count;
}
```

Trong một vài trường hợp hiếm gặp, một biến có thể được khai báo ở đầu một khối lệnh hoặc ngay trước một vòng lặp trong một hàm-hơi-dài. Bạn có thể thấy một biến như vậy bên dưới, được trích từ một hàm-rất-dài trong TestNG.

```java
for (XmlTest test : m_suite.getTests()) {
    TestRunner tr = m_runnerFactory.newTestRunner(this, test);
    tr.addListener(m_textReporter);
    m_testRunners.add(tr);

    invoker = tr.getInvoker();

    for (ITestNGMethod m : tr.getBeforeSuiteMethods()) {
        beforeSuiteMethods.put(m.getMethod(), m);
    }
    for (ITestNGMethod m : tr.getAfterSuiteMethods()) {
        afterSuiteMethods.put(m.getMethod(), m);
    }
}
```

**Các biến instance**. Nên được khai báo ở đầu các class, và cũng không nên tạo khoảng cách giữa các biến này vì trong một class được thiết kế tốt, các biến instance được sử dụng bởi nhiều phương thức của class.

Đã có nhiều cuộc tranh luận về việc nên đặt các biến instance ở đâu. Trong C++, chúng tôi thường sử dụng quy tắc được gọi là _nguyên tắc cái kéo_, với việc đặt tất cả các biến instance ở cuối class. Tuy nhiên, quy ước chung trong Java là đặt tất cả chúng ở đầu. Tôi không thấy có lý do nào để tuân theo một nguyên tắc khác. Điều quan trọng là các biến instance phải được khai báo ở một nơi đủ "nổi tiếng" để mọi người dễ dàng tìm ra chúng.

Hãy xem xét ví dụ kỳ lạ của class `TestSuite` trong JUnit 4.3.1. Tôi đã rút gọn đáng kể class này để làm rõ vấn đề. Nếu bạn nhìn xuống khoảng giữa của đoạn mã, bạn sẽ thấy hai biến instance được khai báo ở đó. Thật khó có thể tìm được chỗ nào giấu chúng kỹ hơn thế. Ai đó đọc đoạn code này sẽ chỉ có thể tình cờ vấp phải các khai báo đó (như chính tôi đã từng gặp).

```java
public class TestSuite implements Test {
    static public Test createTest(Class<? extends TestCase> theClass,
                String name) {
        ...
    }

    public static Constructor<? extends TestCase>
    getTestConstructor(Class<? extends TestCase> theClass)
    throws NoSuchMethodException {
        ...
    }

    public static Test warning(final String message) {
        ...
    }

    private static String exceptionToString(Throwable t) {
        ...
    }

    private String fName;
    private Vector<Test> fTests= new Vector<Test>(10);

    public TestSuite() {
    }

    public TestSuite(final Class<? extends TestCase> theClass) {
        ...
    }

    public TestSuite(Class<? extends TestCase> theClass, String name) {
        ...
    }
    ... ... ... ... ...
}
```

**Các hàm phụ thuộc nhau**. Nếu một hàm gọi một hàm khác, chúng nên được đặt gần nhau. Và nếu có thể, hàm gọi nên ở trên hàm được gọi. Điều này mang lại cho chương trình một luồng dữ liệu tự nhiên. Nếu nguyên tắc này được tuân theo, các độc giả sẽ tin rằng nội dung của những hàm được gọi sẽ xuất hiện ngay sau khi họ thấy lời gọi chúng. Hãy xem xét ví dụ được trích từ FitNesse trong Listing 5-5. Lưu ý cách các hàm trên cùng gọi các hàm bên dưới nó và cách chúng lần lượt gọi các hàm khác bên dưới chúng. Việc sắp xếp này giúp bạn dễ dàng tìm thấy các hàm được gọi và tăng đáng kể khả năng đọc cho toàn bộ module.

| Listing 5-5 **WikiPageResponder.java** |
| --- |
```java
public class WikiPageResponder implements SecureResponder {
    protected WikiPage page;
    protected PageData pageData;
    protected String pageTitle;
    protected Request request;
    protected PageCrawler crawler;

    public Response makeResponse(FitNesseContext context, Request request)
    throws Exception {
        String pageName = getPageNameOrDefault(request, "FrontPage");
        loadPage(pageName, context);
        if (page == null)
            return notFoundResponse(context, request);
        else
            return makePageResponse(context);
    }
    private String getPageNameOrDefault(Request request, String defaultPageName)
    {
        String pageName = request.getResource();
        if (StringUtil.isBlank(pageName))
            pageName = defaultPageName;

        return pageName;
    }

    protected void loadPage(String resource, FitNesseContext context)
        throws Exception {
        WikiPagePath path = PathParser.parse(resource);
        crawler = context.root.getPageCrawler();
        crawler.setDeadEndStrategy(new VirtualEnabledPageCrawler());
        page = crawler.getPage(context.root, path);
        if (page != null)
            pageData = page.getData();
    }
    private Response notFoundResponse(FitNesseContext context, Request request)
        throws Exception {
        return new NotFoundResponder().makeResponse(context, request);
    }

    private SimpleResponse makePageResponse(FitNesseContext context)
        throws Exception {
        pageTitle = PathParser.render(crawler.getFullPath(page));
        String html = makeHtml(context);

        SimpleResponse response = new SimpleResponse();
        response.setMaxAge(0);
        response.setContent(html);
        return response;
    }
...
```

Bên cạnh đó, đoạn trích này cung cấp một ví dụ hay về việc giữ các hằng số ở mức thích hợp [G35]. Hằng số `"FrontPage"` có thể đã bị chôn vùi trong hàm `getPageNameOrDefault`, nhưng làm vậy sẽ giấu một hằng số quen thuộc và dễ đoán vào bên trong một hàm cấp thấp không phù hợp. Tốt hơn là truyền hằng số đó từ nơi có ý nghĩa biết về nó xuống nơi thực sự sử dụng nó.

**Sự gắn kết về mặt khái niệm (Conceptual Affinity).** Một vài phần của mã nguồn cần nằm gần các phần khác vì chúng có sự gắn kết nhất định về mặt khái niệm. Sự gắn kết càng mạnh thì khoảng cách theo chiều dọc giữa chúng càng nên ngắn.

Như chúng ta đã thấy, sự gắn kết này có thể dựa trên sự phụ thuộc trực tiếp, chẳng hạn một hàm gọi hàm khác hoặc một hàm sử dụng một biến. Nhưng cũng có những nguyên nhân khác tạo nên sự gắn kết. Nó có thể xuất phát từ việc một nhóm hàm thực hiện các thao tác tương tự nhau. Hãy xem xét đoạn code sau từ JUnit 4.3.1:

```java
public class Assert {
    static public void assertTrue(String message, boolean condition) {
        if (!condition)
            fail(message);
    }

    static public void assertTrue(boolean condition) {
        assertTrue(null, condition);
    }

    static public void assertFalse(String message, boolean condition) {
        assertTrue(message, !condition);
    }

    static public void assertFalse(boolean condition) {
        assertFalse(null, condition);
    }
    ...
```

Các hàm này có sự gắn kết mạnh về mặt khái niệm vì chúng có chung quy ước đặt tên và thực hiện các biến thể của cùng một tác vụ cơ bản. Việc chúng gọi lẫn nhau chỉ là yếu tố thứ yếu. Ngay cả khi không gọi nhau, chúng vẫn nên nằm gần nhau.

### Trật tự theo chiều dọc

Nói chung, chúng tôi muốn các phụ thuộc lời gọi hàm đi theo hướng từ trên xuống dưới, nghĩa là hàm được gọi nên nằm bên dưới hàm gọi nó (điều này ngược lại với các ngôn ngữ như Pascal, C và C++ vốn bắt buộc hàm phải được định nghĩa hoặc ít nhất là khai báo trước khi sử dụng). Điều này giúp tạo ra một luồng đọc tự nhiên trong module mã nguồn từ cấp cao đến cấp thấp.

Như trong các bài báo, chúng tôi mong rằng các khái niệm quan trọng nhất sẽ xuất hiện trước và được diễn đạt với ít chi tiết gây nhiễu nhất. Các chi tiết cấp thấp sẽ xuất hiện cuối cùng. Điều này cho phép chúng ta đọc lướt qua các file mã nguồn, nắm bắt ý chính ngay từ vài hàm đầu tiên mà không cần phải chìm vào các chi tiết. Listing 5-5 được tổ chức theo cách này; Listing 15-5 và Listing 3-7 có lẽ còn là những ví dụ tốt hơn nữa.

## Định dạng theo chiều ngang

Một dòng nên có độ rộng như thế nào? Để trả lời điều đó, chúng ta hãy xem độ rộng các dòng trong các chương trình điển hình. Một lần nữa, chúng tôi khảo sát bảy dự án khác nhau. Hình 5.2 cho thấy phân bố độ dài dòng của cả bảy dự án. Tính đều đặn ở đây thật ấn tượng, đặc biệt là xung quanh mức 45 ký tự. Thật vậy, mỗi độ dài từ 20 đến 60 ký tự đều chiếm khoảng 1% tổng số dòng — tức là 40% mã nguồn! Khoảng 30% số dòng khác có độ rộng dưới 10 ký tự. Hãy nhớ rằng đây là thang đo logarit, nên đường dốc đi xuống ở mức trên 80 ký tự thực sự rất đáng kể. Rõ ràng các lập trình viên thích những dòng code ngắn.

Điều này cho thấy chúng ta nên cố gắng giữ các dòng code ngắn gọn. Giới hạn cũ 80 ký tự của thẻ đục lỗ Hollerith có phần hơi tùy tiện, và tôi không phản đối khi các dòng kéo dài tới 100 hay thậm chí 120 ký tự. Nhưng vượt quá mức đó thì có lẽ chỉ là sự cẩu thả.

Tôi từng tuân theo nguyên tắc rằng bạn không bao giờ phải cuộn ngang sang phải. Nhưng hiện nay màn hình đã rất rộng và các lập trình viên trẻ có thể thu nhỏ phông chữ đến mức nhồi được 200 ký tự trên một dòng. Đừng làm thế. Cá nhân tôi đặt giới hạn của mình là 120 ký tự.

![Phân bố kích thước một dòng trong Java](../image/chap05_img02.png "Phân bố kích thước một dòng trong Java")

_Hình 5.2 Phân bố kích thước một dòng trong Java_

### Độ thoáng và mật độ theo chiều ngang

Chúng tôi sử dụng khoảng trắng theo chiều ngang để gắn kết những thứ có liên quan chặt chẽ và tách rời những thứ ít liên quan hơn. Hãy xem xét hàm dưới đây:

```java
private void measureLine(String line) {
    lineCount++;
    int lineSize = line.length();
    totalChars += lineSize;
    lineWidthHistogram.addLine(lineSize, lineCount);
    recordWidestLine(lineSize);
}
```

Chúng tôi bao quanh các toán tử gán bằng khoảng trắng để làm nổi bật chúng. Câu lệnh gán có hai yếu tố rõ ràng: vế trái và vế phải. Các khoảng trắng làm sự tách biệt này thêm rõ ràng.

Mặt khác, tôi không đặt khoảng trắng giữa tên hàm và dấu ngoặc đơn mở. Điều này là do hàm và các đối số của nó có liên quan chặt chẽ với nhau. Tách chúng ra khiến chúng trông rời rạc thay vì gắn liền. Tôi đặt khoảng trắng tách các đối số trong ngoặc đơn của lời gọi hàm để làm nổi bật dấu phẩy và cho thấy các đối số này là riêng biệt.

Một cách sử dụng khoảng trắng khác là làm nổi bật độ ưu tiên của các toán tử:

```java
public class Quadratic {
    public static double root1(double a, double b, double c) {
        double determinant = determinant(a, b, c);
        return (-b + Math.sqrt(determinant)) / (2*a);
    }

    public static double root2(int a, int b, int c) {
        double determinant = determinant(a, b, c);
        return (-b - Math.sqrt(determinant)) / (2*a);
    }

    private static double determinant(double a, double b, double c) {
        return b*b - 4*a*c;
    }
}
```

Hãy chú ý vào các biểu thức. Các hệ số (của phép nhân) không chứa khoảng trắng vì chúng có độ ưu tiên cao. Các số hạng được phân tách bởi khoảng trắng bởi vì phép cộng và phép trừ có độ ưu tiên thấp hơn.

Thật không may là, các công cụ tự động định dạng hiện tại đều không phân biệt được độ ưu tiên giữa các toán tử, và chúng áp cách khoảng trắng giống nhau cho các toán tử có độ ưu tiên khác nhau. Vì vậy, việc sử dụng khoảng trắng một cách tinh tế như ví dụ trên có xu hướng biến mất khi bạn dùng chức năng định dạng của IDE.

### Căn chỉnh theo chiều ngang

Khi tôi còn là một lập trình viên Assembly, tôi đã sử dụng biện pháp căn chỉnh theo chiều ngang để làm nổi bật một số cấu trúc nhất định. Khi tôi bắt đầu code bằng C, C++ và cuối cùng là Java, tôi vẫn cố gắng sắp xếp tất cả các tên biến vào một tập hợp các khai báo, hoặc tất cả các rvalue vào một tập hợp các câu lệnh gán. Code của tôi có thể trông như thế này:

```java
public class FitNesseExpediter implements ResponseSender
{
    private     Socket          socket;
    private     InputStream     input;
    private     OutputStream    output;
    private     Request         request;
    private     Response        response;
    private     FitNesseContext context;
    protected   long            requestParsingTimeLimit;
    private     long            requestProgress;
    private     long            requestParsingDeadline;
    private     boolean         hasError;

    public FitNesseExpediter(Socket s,
                    FitNesseContext context) throws Exception
    {
        this.context =              context;
        socket =                    s;
        input =                     s.getInputStream();
        output =                    s.getOutputStream();
        requestParsingTimeLimit =   10000;
    }
```

Tuy nhiên, tôi nhận thấy rằng kiểu căn chỉnh này không hữu ích. Cách căn chỉnh này dường như nhấn mạnh sai trọng tâm và kéo mắt tôi rời khỏi ý định thực sự của code. Trong ví dụ trên, bạn dễ bị hút mắt đọc dọc theo danh sách tên biến mà không nhìn vào kiểu dữ liệu của chúng. Tương tự với các câu lệnh gán, bạn dễ nhìn dọc theo danh sách các rvalue mà chẳng buồn để ý tới toán tử gán. Tệ hơn nữa, các công cụ định dạng tự động thường sẽ xóa bỏ kiểu căn chỉnh này.

Vậy nên cuối cùng, tôi không dùng cách căn chỉnh này nữa. Ngày nay tôi thích các khai báo và lệnh gán không căn chỉnh ngang, như ví dụ dưới đây, vì chúng chỉ ra một vài khuyết điểm quan trọng. Nếu tôi có một danh sách dài các khai báo cần được căn chỉnh, vấn đề nằm ở _độ dài_ của chúng. Độ dài của các khai báo trong class FitNesseExpediter bên dưới cho thấy rằng lớp này nên được tách ra.

```java
public class FitNesseExpediter implements ResponseSender
{
    private Socket socket;
    private InputStream input;
    private OutputStream output;
    private Request request;
    private Response response;
    private FitNesseContext context;
    protected long requestParsingTimeLimit;
    private long requestProgress;
    private long requestParsingDeadline;
    private boolean hasError;

    public FitNesseExpediter(Socket s, FitNesseContext context) throws Exception
    {
        this.context = context;
        socket = s;
        input = s.getInputStream();
        output = s.getOutputStream();
        requestParsingTimeLimit = 10000;
    }
```

### Việc thụt lề (Indentation)

Một file mã nguồn có cấu trúc phân cấp khá giống với một dàn ý (outline). Sẽ có thông tin thuộc về toàn bộ file, thông tin về từng class riêng lẻ trong file, thông tin về các phương thức trong class, về các khối lệnh trong phương thức và đệ quy xuống các khối lệnh con bên trong khối lệnh. Mỗi cấp độ trong hệ thống phân cấp này là một phạm vi (scope) nơi tên có thể được khai báo và nơi các khai báo cùng câu lệnh thực thi được diễn giải.

Để làm cho hệ thống này trở nên rõ hơn với người đọc, chúng tôi lùi các dòng code tỉ lệ thuận với vị trí của chúng trong hệ thống phân cấp. Các câu lệnh ở cấp độ cao, ví dụ như khai báo class, hoàn toàn không lùi lề. Các phương thức trong một class được lùi vào một cấp. Các dòng lệnh thực hiện chức năng của phương thức được lùi vào một cấp so với dòng khai báo phương thức đó. Các khối lệnh cũng được lùi một cấp so với khối lệnh cha của chúng.

Các lập trình viên phụ thuộc rất nhiều vào sơ đồ lùi dòng này. Họ nhìn vào đầu dòng để xác định cấp độ của các dòng code trong hệ thống. Điều này cho phép họ nhanh chóng nhảy qua các khối lệnh, chẳng hạn như các khối lệnh if hoặc while không liên quan đến tình huống hiện tại. Họ lướt mắt về phía bên trái màn hình để thấy các phương thức mới, biến mới hay thậm chí là class mới. Nếu không thực hiện việc lùi đầu dòng, code của bạn không dành cho con người đọc.

Hãy xem hai đoạn code giống hệt nhau về mặt cú pháp và ngữ nghĩa dưới đây:

```java
public class FitNesseServer implements SocketServer { private FitNesseContext
context; public FitNesseServer(FitNesseContext context) { this.context =
context; } public void serve(Socket s) { serve(s, 10000); } public void
serve(Socket s, long requestTimeout) { try { FitNesseExpediter sender = new
FitNesseExpediter(s, context);
sender.setRequestParsingTimeLimit(requestTimeout); sender.start(); }
catch(Exception e) { e.printStackTrace(); } } }

-----

public class FitNesseServer implements SocketServer {
    private FitNesseContext context;

    public FitNesseServer(FitNesseContext context) {
        this.context = context;
    }

    public void serve(Socket s) {
        serve(s, 10000);
    }

    public void serve(Socket s, long requestTimeout) {
        try {
            FitNesseExpediter sender = new FitNesseExpediter(s, context);
            sender.setRequestParsingTimeLimit(requestTimeout);
            sender.start();
        }
        catch (Exception e) {
            e.printStackTrace();
        }
    }
}
```

Mắt của bạn có thể nhanh chóng nhận diện cấu trúc của một tập tin có thụt lề. Bạn gần như có thể ngay lập tức phát hiện ra các biến, constructor, hàm truy cập và các phương thức. Bạn chỉ mất vài giây để nhận ra đây là một lớp giao tiếp đơn giản phía trước một socket có thời gian chờ (time-out). Tuy nhiên, với phiên bản không thụt lề, bạn gần như không thể hiểu nổi nếu không nghiền ngẫm rất vất vả.

**Phá vỡ quy tắc thụt lề.** Thỉnh thoảng tôi bị cám dỗ phá vỡ quy tắc thụt lề cho các câu lệnh `if` ngắn, vòng lặp `while` ngắn hay các hàm ngắn. Bất cứ khi nào chiều theo sự cám dỗ đó, tôi hầu như luôn phải quay lại và thêm thụt lề vào như cũ. Vì vậy tôi tránh thu gọn các khối lệnh xuống còn một dòng như thế này:

```java
public class CommentWidget extends TextWidget
{
    public static final String REGEXP = "^#[^\r\n]*(?:(?:\r\n)|\n|\r)?";

    public CommentWidget(ParentWidget parent, String text){super(parent, text);}
    public String render() throws Exception {return ""; }
}
```

Thay vào đó, tôi thích viết chúng lại theo cách này:

```java
public class CommentWidget extends TextWidget
{
    public static final String REGEXP = "^#[^\r\n]*(?:(?:\r\n)|\n|\r)?";

    public CommentWidget(ParentWidget parent, String text){
        super(parent, text);
    }

    public String render() throws Exception {
        return "";
    }
}
```

### Phạm vi giả (Dummy Scopes)

Đôi khi phần thân của vòng lặp `while` hoặc vòng lặp `for` là một _thân giả_, như ví dụ dưới đây. Tôi không thích cấu trúc này và cố gắng tránh chúng. Khi không thể tránh, tôi luôn chắc chắn rằng phần thân giả được thụt lề đúng cách và bao quanh bởi dấu ngoặc nhọn. Tôi không thể nhớ nổi mình đã bị đánh lừa bao nhiêu lần bởi một dấu chấm phẩy nằm lặng lẽ ở cuối vòng lặp `while` trên cùng một dòng. Trừ khi bạn làm cho dấu chấm phẩy đó lộ rõ bằng cách thụt lề trên một dòng riêng, nếu không thì rất khó nhìn thấy nó.

```java
while (dis.read(buf, 0, readBufferSize) != -1)
    ;
```

## Quy tắc của nhóm (Team Rules)

Tiêu đề của mục này là một cách chơi chữ ("team rules" vừa có nghĩa là quy tắc của nhóm, vừa có nghĩa là nhóm nắm quyền quyết định). Mỗi lập trình viên đều có bộ quy tắc định dạng yêu thích của riêng mình, nhưng nếu làm việc trong một nhóm, thì nhóm sẽ là bên quyết định.

Một nhóm các nhà phát triển nên thống nhất một kiểu định dạng duy nhất và mọi thành viên trong nhóm đều nên sử dụng kiểu đó. Chúng tôi muốn phần mềm có một phong cách nhất quán; chúng tôi không muốn nó trông như được viết bởi một tập hợp những cá nhân bất đồng quan điểm.

Khi bắt đầu dự án FitNesse vào năm 2002, tôi đã ngồi lại với nhóm để thống nhất phong cách code. Việc này mất khoảng 10 phút. Chúng tôi đã quyết định nơi đặt dấu ngoặc nhọn, kích thước thụt lề, cách đặt tên class, biến và phương thức, v.v. Sau đó chúng tôi đưa các quy tắc đó vào bộ định dạng tự động của IDE và tuân theo chúng kể từ đó. Đây không phải là những quy tắc mà cá nhân tôi thích; chúng là những quy tắc do cả nhóm quyết định. Là một thành viên của nhóm, tôi tuân thủ chúng khi viết code cho dự án FitNesse.

Hãy nhớ rằng, một hệ thống phần mềm tốt bao gồm một tập hợp các tài liệu dễ đọc. Chúng cần có phong cách nhất quán và mạch lạc. Người đọc cần có thể tin tưởng rằng các kiểu định dạng họ thấy trong một file mã nguồn sẽ mang ý nghĩa tương tự ở các file khác. Điều cuối cùng chúng ta muốn làm là gia tăng thêm sự phức tạp cho mã nguồn bằng cách viết nó bằng một mớ hỗn độn các phong cách cá nhân khác nhau.

## Các quy tắc định dạng của Uncle Bob

Các quy tắc cá nhân tôi sử dụng rất đơn giản và được minh họa bằng đoạn code trong Listing 5-6. Hãy xem đây là một ví dụ về việc chính mã nguồn có thể trở thành tài liệu quy chuẩn viết code tốt nhất như thế nào.

| Listing 5-6 **CodeAnalyzer.java** |
| --- |
```java
public class CodeAnalyzer implements JavaFileAnalysis {
    private int lineCount;
    private int maxLineWidth;
    private int widestLineNumber;
    private LineWidthHistogram lineWidthHistogram;
    private int totalChars;

    public CodeAnalyzer() {
        lineWidthHistogram = new LineWidthHistogram();
    }

    public static List<File> findJavaFiles(File parentDirectory) {
        List<File> files = new ArrayList<File>();
        findJavaFiles(parentDirectory, files);
        return files;
    }

    private static void findJavaFiles(File parentDirectory, List<File> files) {
        for (File file : parentDirectory.listFiles()) {
            if (file.getName().endsWith(".java"))
                files.add(file);
            else if (file.isDirectory())
                findJavaFiles(file, files);
        }
    }

    public void analyzeFile(File javaFile) throws Exception {
        BufferedReader br = new BufferedReader(new FileReader(javaFile));
        String line;
        while ((line = br.readLine()) != null)
            measureLine(line);
    }

    private void measureLine(String line) {
        lineCount++;
        int lineSize = line.length();
        totalChars += lineSize;
        lineWidthHistogram.addLine(lineSize, lineCount);
        recordWidestLine(lineSize);
    }

    private void recordWidestLine(int lineSize) {
        if (lineSize > maxLineWidth) {
            maxLineWidth = lineSize;
            widestLineNumber = lineCount;
        }
    }

    public int getLineCount() {
        return lineCount;
    }

    public int getMaxLineWidth() {
        return maxLineWidth;
    }

    public int getWidestLineNumber() {
        return widestLineNumber;
    }

    public LineWidthHistogram getLineWidthHistogram() {
        return lineWidthHistogram;
    }

    public double getMeanLineWidth() {
        return (double)totalChars/lineCount;
    }

    public int getMedianLineWidth() {
        Integer[] sortedWidths = getSortedWidths();
        int cumulativeLineCount = 0;
        for (int width : sortedWidths) {
            cumulativeLineCount += lineCountForWidth(width);
            if (cumulativeLineCount > lineCount/2)
                return width;
        }
        throw new Error("Cannot get here");
    }

    private int lineCountForWidth(int width) {
        return lineWidthHistogram.getLinesforWidth(width).size();
    }

    private Integer[] getSortedWidths() {
        Set<Integer> widths = lineWidthHistogram.getWidths();
        Integer[] sortedWidths = (widths.toArray(new Integer[0]));
        Arrays.sort(sortedWidths);
        return sortedWidths;
    }
}

```