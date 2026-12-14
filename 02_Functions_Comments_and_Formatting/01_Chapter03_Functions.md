# CHƯƠNG 3: HÀM

Trong những ngày đầu của ngành lập trình, chúng ta xây dựng hệ thống từ các thủ tục (*routine*) và chương trình con (*subroutine*). Sau đó, vào thời đại của Fortran và PL/1, chúng ta tổ chức hệ thống thành các chương trình, chương trình con và hàm. Ngày nay, chỉ còn hàm là tồn tại từ thời kỳ sơ khai ấy. Hàm là cấp độ tổ chức đầu tiên của bất kỳ chương trình nào. Viết hàm sao cho tốt là chủ đề của chương này.

Hãy xem đoạn code trong *Listing 3-1*. Rất khó để tìm thấy một hàm dài trong FitNesse,[^1] nhưng sau một hồi tìm kiếm, tôi đã bắt gặp hàm này. Nó không chỉ dài mà còn chứa code trùng lặp, nhiều chuỗi ký tự kỳ lạ cùng nhiều kiểu dữ liệu và API không rõ ràng. Hãy thử xem bạn hiểu được bao nhiêu trong ba phút tới.

[^1]: Một công cụ kiểm thử mã nguồn mở: www.fitnesse.org.

**Listing 3-1: `HtmlUtil.java` (FitNesse 20070619)**

```java
public static String testableHtml(
    PageData pageData,
    boolean includeSuiteSetup
) throws Exception {
    WikiPage wikiPage = pageData.getWikiPage();
    StringBuffer buffer = new StringBuffer();
    if (pageData.hasAttribute("Test")) {
        if (includeSuiteSetup) {
            WikiPage suiteSetup =
                PageCrawlerImpl.getInheritedPage(
                    SuiteResponder.SUITE_SETUP_NAME, wikiPage
                );
            if (suiteSetup != null) {
                WikiPagePath pagePath =
                    suiteSetup.getPageCrawler().getFullPath(suiteSetup);
                String pagePathName = PathParser.render(pagePath);
                buffer.append("!include -setup .")
                    .append(pagePathName)
                    .append("\n");
            }
        }
        WikiPage setup =
            PageCrawlerImpl.getInheritedPage("SetUp", wikiPage);
        if (setup != null) {
            WikiPagePath setupPath =
                wikiPage.getPageCrawler().getFullPath(setup);
            String setupPathName = PathParser.render(setupPath);
            buffer.append("!include -setup .")
                .append(setupPathName)
                .append("\n");
        }
    }
    buffer.append(pageData.getContent());
    if (pageData.hasAttribute("Test")) {
        WikiPage teardown =
            PageCrawlerImpl.getInheritedPage("TearDown", wikiPage);
        if (teardown != null) {
            WikiPagePath tearDownPath =
                wikiPage.getPageCrawler().getFullPath(teardown);
            String tearDownPathName = PathParser.render(tearDownPath);
            buffer.append("\n")
                .append("!include -teardown .")
                .append(tearDownPathName)
                .append("\n");
        }
        if (includeSuiteSetup) {
            WikiPage suiteTeardown =
                PageCrawlerImpl.getInheritedPage(
                    SuiteResponder.SUITE_TEARDOWN_NAME,
                    wikiPage
                );
            if (suiteTeardown != null) {
                WikiPagePath pagePath =
                    suiteTeardown.getPageCrawler().getFullPath(suiteTeardown);
                String pagePathName = PathParser.render(pagePath);
                buffer.append("!include -teardown .")
                    .append(pagePathName)
                    .append("\n");
            }
        }
    }
    pageData.setContent(buffer.toString());
    return pageData.getHtml();
}
```

Bạn có hiểu hàm trên sau ba phút nghiên cứu không? Chắc là không. Có quá nhiều thứ diễn ra bên trong ở quá nhiều cấp độ trừu tượng khác nhau. Những chuỗi ký tự lạ lùng và các lời gọi hàm kỳ quặc bị trộn lẫn với các câu lệnh `if` lồng hai tầng được điều khiển bởi các biến cờ.

Tuy nhiên, chỉ với vài thao tác tách phương thức đơn giản, đổi lại một số cái tên và tái cấu trúc nhẹ, tôi đã có thể nắm bắt trọn vẹn ý định của hàm đó trong chín dòng của *Listing 3-2*. Hãy thử xem bạn có hiểu nó trong ba phút tới không.

**Listing 3-2: `HtmlUtil.java` (đã tái cấu trúc)**

```java
public static String renderPageWithSetupsAndTeardowns(
    PageData pageData, boolean isSuite
) throws Exception {
    boolean isTestPage = pageData.hasAttribute("Test");
    if (isTestPage) {
        WikiPage testPage = pageData.getWikiPage();
        StringBuffer newPageContent = new StringBuffer();
        includeSetupPages(testPage, newPageContent, isSuite);
        newPageContent.append(pageData.getContent());
        includeTeardownPages(testPage, newPageContent, isSuite);
        pageData.setContent(newPageContent.toString());
    }
    return pageData.getHtml();
}
```

Trừ khi bạn là người am hiểu FitNesse, có thể bạn vẫn chưa nắm hết mọi chi tiết. Nhưng dù sao, bạn cũng hiểu ngay rằng hàm này thực hiện việc chèn một số trang thiết lập (*setup*) và dọn dẹp (*teardown*) vào một trang kiểm thử rồi kết xuất trang đó ra HTML. Nếu bạn quen thuộc với JUnit,[^2] có thể bạn còn nhận ra hàm này thuộc về một framework kiểm thử nền web nào đó. Và tất nhiên, điều đó hoàn toàn chính xác. Suy luận ra thông tin đó từ *Listing 3-2* khá dễ dàng, nhưng trong *Listing 3-1* nó gần như bị che lấp hoàn toàn.

[^2]: Một công cụ kiểm thử đơn vị mã nguồn mở cho Java: www.junit.org.

Vậy điều gì khiến một hàm như *Listing 3-2* dễ đọc và dễ hiểu? Làm thế nào để một hàm truyền đạt rõ ràng ý định của nó? Ta có thể trao cho các hàm những đặc tính nào để ngay cả người đọc lướt qua cũng cảm nhận được loại chương trình mà chúng thuộc về?

## Nhỏ gọn!

Quy tắc đầu tiên của hàm là chúng phải nhỏ. Quy tắc thứ hai của hàm là chúng *phải nhỏ hơn thế nữa*. Đây không phải là một khẳng định tôi có thể chứng minh bằng học thuật. Tôi không thể viện dẫn nghiên cứu nào chỉ ra rằng hàm rất nhỏ thì tốt hơn. Điều tôi có thể nói với bạn là trong gần bốn thập kỷ, tôi đã viết hàm ở đủ mọi kích thước: vài "con quái vật" 3.000 dòng đáng sợ, hàng tá hàm dài từ 100 đến 300 dòng, và cả những hàm dài từ 20 đến 30 dòng. Kinh nghiệm rút ra sau quá trình thử–sai lâu dài đã dạy tôi rằng: hàm nên rất nhỏ.

Vào những năm 1980, chúng tôi từng nói rằng một hàm không nên lớn hơn một màn hình. Dĩ nhiên, chúng tôi nói điều đó vào thời màn hình VT100 chỉ có 24 dòng x 80 cột, và trình soạn thảo đã chiếm mất 4 dòng cho mục đích quản trị. Ngày nay, với cỡ chữ thu nhỏ và một màn hình lớn, bạn có thể nhét 150 ký tự trên một dòng và từ 100 dòng trở lên trên một màn hình. Các dòng code không nên dài tới 150 ký tự. Các hàm không nên dài tới 100 dòng. Các hàm hầu như không bao giờ nên dài tới 20 dòng.

Một hàm nên ngắn đến mức nào? Năm 1999, tôi đến thăm Kent Beck tại nhà ông ở Oregon. Chúng tôi ngồi xuống và cùng nhau lập trình. Có lúc ông cho tôi xem một chương trình Java/Swing nhỏ xinh mà ông gọi là *Sparkle*. Nó tạo ra hiệu ứng hình ảnh trên màn hình rất giống cây đũa thần của bà tiên đỡ đầu trong phim *Cô bé Lọ Lem*. Khi bạn di chuyển chuột, những tia sáng lấp lánh sẽ nhỏ giọt xuống từ con trỏ chuột rồi rơi xuống đáy cửa sổ qua một trường trọng lực mô phỏng. Khi Kent cho tôi xem mã nguồn, tôi thực sự choáng ngợp vì mọi hàm đều quá nhỏ gọn. Tôi vốn quen thấy các hàm trong chương trình Swing dài hàng dặm theo chiều dọc. Thế nhưng mọi hàm trong chương trình *này* chỉ dài hai, ba hoặc bốn dòng. Mỗi hàm đều trong suốt, hiển nhiên. Mỗi hàm kể một câu chuyện. Và mỗi hàm dẫn bạn sang hàm tiếp theo theo một trình tự vô cùng thuyết phục. Hàm của bạn nên ngắn đến mức đó![^3]

[^3]: Tôi đã hỏi Kent xem ông còn giữ bản sao nào không nhưng ông không tìm thấy. Tôi cũng tìm trên tất cả các máy tính cũ của mình mà không có kết quả. Giờ chỉ còn lại ký ức của tôi về chương trình đó.

Các hàm của bạn nên ngắn cỡ nào? Chúng thường nên ngắn hơn cả *Listing 3-2*! Thật vậy, *Listing 3-2* nên được rút gọn thành *Listing 3-3*.

**Listing 3-3: `HtmlUtil.java` (tái cấu trúc lần hai)**

```java
public static String renderPageWithSetupsAndTeardowns(
    PageData pageData, boolean isSuite) throws Exception {
    if (isTestPage(pageData))
        includeSetupAndTeardownPages(pageData, isSuite);
    return pageData.getHtml();
}
```

### Các khối lệnh và thụt lề

Điều này hàm ý rằng các khối lệnh bên trong câu lệnh `if`, `else`, `while`, v.v. chỉ nên dài một dòng. Và dòng đó tốt nhất nên là một lời gọi hàm. Cách này không chỉ giữ cho hàm bao ngoài nhỏ gọn mà còn tăng thêm giá trị tài liệu cho code, bởi hàm được gọi bên trong khối có thể mang một cái tên mô tả rõ ràng.

Điều này cũng hàm ý rằng các hàm không nên đủ lớn để chứa các cấu trúc lồng nhau sâu. Vì thế, mức thụt lề của một hàm không nên lớn hơn một hoặc hai. Tất nhiên, điều này làm cho hàm dễ đọc và dễ hiểu hơn rất nhiều.

## Làm một việc duy nhất

Rõ ràng *Listing 3-1* đang làm nhiều hơn một việc rất nhiều. Nó tạo bộ đệm, lấy trang, tìm các trang kế thừa, kết xuất đường dẫn, nối các chuỗi khó hiểu và sinh ra HTML, cùng nhiều việc khác. *Listing 3-1* quá bận rộn làm đủ thứ việc. Ngược lại, *Listing 3-3* làm một việc đơn giản: chèn các trang setup và teardown vào các trang kiểm thử.

Lời khuyên sau đây đã xuất hiện dưới hình thức này hay hình thức khác suốt hơn 30 năm qua:

> **HÀM CHỈ NÊN LÀM MỘT VIỆC. CHÚNG NÊN LÀM TỐT VIỆC ĐÓ. CHÚNG CHỈ NÊN LÀM DUY NHẤT VIỆC ĐÓ.**

Vấn đề với phát biểu này là khó biết thế nào là "một việc". *Listing 3-3* có đang làm một việc không? Rất dễ để lập luận rằng nó đang làm ba việc:

1. Xác định xem trang có phải là trang kiểm thử hay không.
2. Nếu đúng, chèn các trang setup và teardown.
3. Kết xuất trang dưới dạng HTML.

Vậy rốt cuộc hàm đang làm một việc hay ba việc? Hãy chú ý rằng cả ba bước của hàm đều nằm thấp hơn đúng một cấp độ trừu tượng so với tên của hàm. Ta có thể mô tả hàm như một đoạn `TO` (*ĐỂ*) ngắn gọn:[^4]

[^4]: Ngôn ngữ LOGO dùng từ khóa `TO` giống cách Ruby và Python dùng `def`. Do đó mọi hàm đều bắt đầu bằng từ `TO`, tạo ra một tác động rất thú vị lên cách thiết kế hàm.

> *ĐỂ `RenderPageWithSetupsAndTeardowns`, ta kiểm tra xem trang có phải là trang kiểm thử không và nếu phải thì chèn các trang setup và teardown. Trong cả hai trường hợp, ta kết xuất trang ra HTML.*

Nếu một hàm chỉ thực hiện các bước nằm thấp hơn một cấp độ so với tên hàm, thì hàm đó đang làm một việc. Rốt cuộc, lý do ta viết hàm là để phân rã một khái niệm lớn hơn (chính là tên hàm) thành một tập các bước ở cấp độ trừu tượng tiếp theo.

Rất rõ ràng rằng *Listing 3-1* chứa các bước ở nhiều cấp độ trừu tượng khác nhau, nên chắc chắn nó đang làm nhiều hơn một việc. Ngay cả *Listing 3-2* cũng có hai cấp độ trừu tượng, bằng chứng là ta có thể rút gọn nó thêm nữa. Nhưng rất khó để rút gọn *Listing 3-3* một cách có ý nghĩa. Ta có thể tách câu lệnh `if` thành một hàm tên `includeSetupsAndTeardownsIfTestPage`, nhưng làm vậy chỉ đơn thuần diễn đạt lại câu lệnh mà không thay đổi cấp độ trừu tượng.

Vì vậy, một cách khác để nhận biết một hàm đang làm nhiều hơn "một việc" là xem bạn có thể tách ra từ nó một hàm khác có tên không đơn thuần chỉ là sự lặp lại phần cài đặt của nó hay không [G34].

### Các phần bên trong hàm

Hãy nhìn vào *Listing 4-7* ở Chương 4. Chú ý rằng hàm `generatePrimes` bị chia thành các phần (*section*) như `declarations` (khai báo), `initializations` (khởi tạo) và `sieve` (sàng lọc). Đây là triệu chứng hiển nhiên của việc làm nhiều hơn một việc. Những hàm chỉ làm một việc không thể bị chia nhỏ một cách hợp lý thành nhiều phần như vậy.

## Một cấp độ trừu tượng cho mỗi hàm

Để đảm bảo các hàm thực sự làm "một việc", ta phải đảm bảo tất cả các câu lệnh bên trong một hàm đều ở cùng một cấp độ trừu tượng. Dễ thấy *Listing 3-1* vi phạm quy tắc này như thế nào: có những khái niệm ở cấp độ trừu tượng rất cao như `getHtml()`; có những khái niệm ở cấp độ trung gian như `String pagePathName = PathParser.render(pagePath);` và lại có những chi tiết ở cấp độ rất thấp như `.append("\n")`.

Trộn lẫn các cấp độ trừu tượng trong cùng một hàm luôn gây bối rối. Người đọc khó biết một biểu thức cụ thể là một khái niệm cốt lõi hay chỉ là một chi tiết cài đặt. Tệ hơn, giống như hiệu ứng cửa sổ vỡ, một khi chi tiết bị trộn lẫn với khái niệm cốt lõi, ngày càng nhiều chi tiết khác sẽ có xu hướng tích tụ thêm vào trong hàm đó.

### Đọc code từ trên xuống dưới: Quy tắc Bước xuống (The Stepdown Rule)

Chúng ta muốn code đọc lên như một bài tường thuật từ trên xuống dưới [KP78]. Chúng ta muốn mỗi hàm được nối tiếp bởi những hàm ở cấp độ trừu tượng thấp hơn kế tiếp, để khi đọc lần lượt xuống danh sách hàm, ta đi xuống từng bậc trừu tượng một. Tôi gọi đây là *Quy tắc Bước xuống* (*The Stepdown Rule*).

Nói cách khác, ta muốn có thể đọc chương trình như một chuỗi các đoạn `TO`, mỗi đoạn mô tả cấp độ trừu tượng hiện tại và dẫn chiếu tới các đoạn `TO` tiếp theo ở bậc thấp hơn ngay dưới nó:

> *ĐỂ chèn các trang setup và teardown, ta chèn các trang setup, sau đó chèn nội dung trang kiểm thử, rồi chèn các trang teardown.*
>
> *ĐỂ chèn các trang setup, ta chèn suite setup nếu đây là một suite, sau đó chèn setup thông thường.*
>
> *ĐỂ chèn suite setup, ta tìm kiếm trong cây phân cấp cha trang "SuiteSetUp" và thêm một chỉ thị include cùng đường dẫn của trang đó.*
>
> *ĐỂ tìm kiếm cây phân cấp cha...*

Hóa ra việc học cách tuân theo quy tắc này và viết các hàm giữ nguyên ở một cấp độ trừu tượng duy nhất khá khó đối với lập trình viên. Nhưng nắm vững kỹ thuật này cũng cực kỳ quan trọng. Nó là chìa khóa để giữ các hàm ngắn gọn và đảm bảo chúng chỉ làm "một việc". Khiến cho code đọc được như một chuỗi các đoạn `TO` từ trên xuống là kỹ thuật rất hiệu quả để duy trì mức trừu tượng đồng nhất.

Hãy xem *Listing 3-7* ở cuối chương này. Nó trình bày toàn bộ hàm `testableHtml` sau khi được tái cấu trúc theo các nguyên tắc nêu trên. Hãy để ý cách mỗi hàm dẫn dắt sang hàm tiếp theo và giữ nguyên một cấp độ trừu tượng nhất quán.

## Câu lệnh `switch`

Rất khó để viết một câu lệnh `switch` nhỏ gọn.[^5] Ngay cả một câu lệnh `switch` chỉ có hai nhánh cũng đã lớn hơn mức tôi mong muốn cho một khối lệnh hay một hàm. Cũng rất khó để viết một câu lệnh `switch` chỉ làm một việc. Về bản chất, các câu lệnh `switch` luôn làm $N$ việc. Đáng tiếc là ta không phải lúc nào cũng tránh được `switch`, nhưng ta *có thể* đảm bảo rằng mỗi câu lệnh `switch` đều bị chôn sâu trong một lớp cấp thấp và không bao giờ bị lặp lại. Dĩ nhiên, ta làm điều này bằng tính đa hình (*polymorphism*).

[^5]: Tất nhiên, ở đây tôi tính cả các chuỗi `if/else` dài.

Hãy xem *Listing 3-4*. Nó trình bày chỉ một trong số các thao tác phụ thuộc vào loại nhân viên.

**Listing 3-4: `Payroll.java`**

```java
public Money calculatePay(Employee e)
throws InvalidEmployeeType {
    switch (e.type) {
        case COMMISSIONED:
            return calculateCommissionedPay(e);
        case HOURLY:
            return calculateHourlyPay(e);
        case SALARIED:
            return calculateSalariedPay(e);
        default:
            throw new InvalidEmployeeType(e.type);
    }
}
```

Hàm này có nhiều vấn đề. Thứ nhất, nó dài, và khi có thêm loại nhân viên mới, nó sẽ càng phình to. Thứ hai, rõ ràng nó làm nhiều hơn một việc. Thứ ba, nó vi phạm *Nguyên lý Đơn nhiệm* (*Single Responsibility Principle – SRP*)[^6] vì có nhiều hơn một lý do khiến nó phải thay đổi. Thứ tư, nó vi phạm *Nguyên lý Đóng/Mở* (*Open Closed Principle – OCP*)[^7] vì nó bắt buộc phải sửa đổi mỗi khi thêm loại nhân viên mới. Nhưng vấn đề tệ nhất của hàm này là sẽ tồn tại vô số hàm khác mang cấu trúc y hệt nó. Ví dụ, ta có thể sẽ có:

```java
isPayday(Employee e, Date date),
```

hoặc

```java
deliverPay(Employee e, Money pay),
```

cùng hàng loạt hàm khác nữa — tất cả đều mang cấu trúc tai hại giống hệt nhau!

[^6]: Nguyên lý Đơn nhiệm (SRP): Một lớp hoặc module chỉ nên có một lý do duy nhất để thay đổi.
[^7]: Nguyên lý Đóng/Mở (OCP): Thực thể phần mềm nên mở cho việc mở rộng nhưng đóng cho việc sửa đổi.

Giải pháp cho vấn đề này *(xem Listing 3-5)* là chôn câu lệnh `switch` dưới tầng hầm của một ABSTRACT FACTORY [GOF] và không bao giờ để ai nhìn thấy nó. Factory sẽ dùng câu lệnh `switch` để khởi tạo các thể hiện phù hợp của những lớp con kế thừa `Employee`, còn các hàm như `calculatePay`, `isPayday` và `deliverPay` sẽ được điều phối đa hình thông qua giao diện `Employee`.

**Listing 3-5: `Employee` và `Factory`**

```java
public abstract class Employee {
    public abstract boolean isPayday();
    public abstract Money calculatePay();
    public abstract void deliverPay(Money pay);
}
// -----------------
public interface EmployeeFactory {
    public Employee makeEmployee(EmployeeRecord r) throws InvalidEmployeeType;
}
// -----------------
public class EmployeeFactoryImpl implements EmployeeFactory {
    public Employee makeEmployee(EmployeeRecord r) throws InvalidEmployeeType {
        switch (r.type) {
            case COMMISSIONED:
                return new CommissionedEmployee(r);
            case HOURLY:
                return new HourlyEmployee(r);
            case SALARIED:
                return new SalariedEmployee(r);
            default:
                throw new InvalidEmployeeType(r.type);
        }
    }
}
```

Quy tắc chung của tôi với các câu lệnh `switch` là chúng chỉ có thể chấp nhận được nếu xuất hiện duy nhất một lần, được dùng để tạo ra các đối tượng đa hình và được ẩn sau một quan hệ kế thừa để phần còn lại của hệ thống không nhìn thấy [G23]. Dĩ nhiên mỗi hoàn cảnh đều có nét đặc thù, và đôi khi chính tôi cũng vi phạm một hoặc nhiều phần của quy tắc đó.

## Dùng tên có tính mô tả

Trong *Listing 3-7*, tôi đã đổi tên hàm ví dụ từ `testableHtml` thành `SetupTeardownIncluder.render`. Đây là cái tên tốt hơn nhiều vì nó mô tả chính xác việc hàm làm. Tôi cũng đặt cho từng phương thức `private` một cái tên có tính mô tả tương đương như `isTestPage` hay `includeSetupAndTeardownPages`. Không thể đánh giá quá cao giá trị của những cái tên tốt. Hãy nhớ lại nguyên tắc của Ward Cunningham: *"Bạn biết mình đang làm việc với code sạch khi mỗi hàm bạn đọc hóa ra gần như đúng với những gì bạn mong đợi."* Một nửa chặng đường để đạt được điều đó là chọn tên tốt cho những hàm nhỏ chỉ làm một việc. Hàm càng nhỏ và càng tập trung, việc chọn tên mô tả càng dễ dàng.

Đừng ngại đặt tên dài. Một cái tên dài nhưng giàu tính mô tả luôn tốt hơn một cái tên ngắn khó hiểu. Một cái tên dài giàu tính mô tả cũng tốt hơn một dòng chú thích dài để giải thích. Hãy sử dụng một quy ước đặt tên cho phép dễ dàng đọc nhiều từ trong tên hàm, rồi tận dụng các từ đó để tạo nên một cái tên nói rõ hàm đang làm gì.

Đừng ngại dành thời gian chọn tên. Thực tế, bạn nên thử nhiều cái tên khác nhau và đọc lại code với từng cái tên đó. Các IDE hiện đại như Eclipse hay IntelliJ giúp việc đổi tên trở nên vô cùng nhẹ nhàng. Hãy tận dụng IDE để thử nghiệm nhiều phương án cho đến khi tìm được cái tên mô tả tốt nhất có thể.

Chọn những cái tên giàu tính mô tả sẽ giúp làm sáng tỏ thiết kế của module trong đầu bạn và giúp bạn cải thiện nó. Không hề hiếm gặp chuyện quá trình đi tìm một cái tên hay lại dẫn đến một đợt tái cấu trúc mã nguồn đầy tích cực.

Hãy nhất quán trong cách đặt tên. Sử dụng cùng một hệ thống cụm từ, danh từ và động từ trong tên các hàm của các module. Ví dụ, hãy xem chuỗi tên: `includeSetupAndTeardownPages`, `includeSetupPages`, `includeSuiteSetupPage` và `includeSetupPage`. Cách diễn đạt tương đồng trong các cái tên này giúp cả chuỗi hàm kể lên một câu chuyện. Thật vậy, nếu tôi chỉ đưa bạn chuỗi tên trên, hẳn bạn sẽ tự hỏi ngay: *"Thế còn `includeTeardownPages`, `includeSuiteTeardownPage` và `includeTeardownPage` đâu rồi?"* Chẳng phải điều đó quá đúng với tinh thần *"...gần như đúng với những gì bạn mong đợi"* hay sao!

## Đối số của hàm

Số lượng đối số lý tưởng cho một hàm là không (*niladic*). Tiếp đến là một (*monadic*), theo sát sau là hai (*dyadic*). Nên tránh ba đối số (*triadic*) bất cứ khi nào có thể. Nhiều hơn ba đối số (*polyadic*) đòi hỏi lý do đặc biệt thuyết phục — và ngay cả khi đó cũng không nên dùng.

Đối số rất nặng nề về mặt nhận thức. Chúng tiêu tốn nhiều sức tập trung khái niệm. Đó là lý do tôi đã loại bỏ gần như toàn bộ đối số trong ví dụ trên. Hãy xem đối tượng `StringBuffer`: ta hoàn toàn có thể truyền nó qua lại dưới dạng đối số thay vì biến nó thành biến thực thể (*instance variable*), nhưng khi ấy độc giả sẽ phải diễn giải nó mỗi lần bắt gặp. Khi đọc câu chuyện mà module kể lại, `includeSetupPage()` dễ hiểu hơn nhiều so với `includeSetupPageInto(newPageContent)`. Đối số đó nằm ở một cấp độ trừu tượng khác với tên hàm và ép bạn phải quan tâm tới một chi tiết (`StringBuffer`) vốn chẳng quan trọng vào thời điểm ấy.

Đối số còn gây khó khăn hơn nữa dưới góc độ kiểm thử. Hãy tưởng tượng sự vất vả khi phải viết đủ các ca kiểm thử để đảm bảo mọi tổ hợp giá trị đối số đều hoạt động đúng. Nếu không có đối số, việc này rất đơn giản. Nếu có một đối số, vẫn chưa quá khó. Với hai đối số, bài toán bắt đầu thách thức hơn. Với nhiều hơn hai đối số, kiểm thử mọi tổ hợp giá trị hợp lệ trở nên vô cùng nan giải.

Các đối số đầu ra (*output arguments*) khó hiểu hơn đối số đầu vào (*input arguments*). Khi đọc một hàm, ta đã quen với tư duy thông tin đi *vào* hàm qua đối số và đi *ra* qua giá trị trả về. Ta thường không kỳ vọng thông tin được trả ra qua đối số. Do đó, đối số đầu ra thường khiến người đọc khựng lại vì bất ngờ.

Một đối số đầu vào là lựa chọn tốt thứ nhì sau hàm không có đối số. `SetupTeardownIncluder.render(pageData)` rất dễ hiểu: rõ ràng ta sẽ kết xuất dữ liệu nằm trong đối tượng `pageData`.

### Các dạng phổ biến của hàm một đối số (Monadic)

Có hai lý do rất phổ biến để truyền một đối số duy nhất vào hàm. Bạn có thể đặt một câu hỏi về đối số đó, như `boolean fileExists("MyFile")`. Hoặc bạn có thể thao tác trên đối số đó, biến đổi nó thành một thứ khác rồi trả về, ví dụ `InputStream fileOpen("MyFile")` biến đổi một chuỗi tên tệp thành một giá trị trả về kiểu `InputStream`. Đây là hai dạng người đọc kỳ vọng khi nhìn thấy hàm một đối số. Bạn nên đặt tên sao cho phân biệt rõ ràng và luôn sử dụng hai dạng này trong ngữ cảnh nhất quán *(xem mục Tách biệt Lệnh và Truy vấn bên dưới)*.

Một dạng ít phổ biến hơn nhưng vẫn rất hữu ích cho hàm một đối số là *sự kiện* (*event*). Ở dạng này, hàm có một đối số đầu vào nhưng không có giá trị trả về. Toàn bộ chương trình hiểu lời gọi hàm như một sự kiện và dùng đối số để thay đổi trạng thái hệ thống, ví dụ `void passwordAttemptFailedNtimes(int attempts)`. Hãy dùng dạng này cẩn trọng: phải thật rõ ràng với người đọc rằng đây là một sự kiện, vì vậy hãy chọn tên và ngữ cảnh hết sức kỹ lưỡng.

Cố gắng tránh mọi hàm một đối số không tuân theo các mẫu trên, chẳng hạn `void includeSetupPageInto(StringBuffer pageText)`. Dùng đối số đầu ra thay cho giá trị trả về trong một phép biến đổi rất dễ gây nhầm lẫn. Nếu một hàm biến đổi đối số đầu vào, kết quả biến đổi nên xuất hiện ở giá trị trả về. Thật vậy, `StringBuffer transform(StringBuffer in)` tốt hơn hẳn `void transform(StringBuffer out)`, ngay cả khi phần cài đặt của dạng đầu tiên chỉ đơn giản trả lại chính đối số đầu vào — ít nhất nó vẫn giữ đúng hình thức của một phép biến đổi.

### Đối số cờ (Flag Arguments)

Đối số cờ (*flag argument*) rất xấu xí. Truyền một giá trị `boolean` vào hàm là một thực hành thực sự tồi tệ. Nó lập tức làm phức tạp chữ ký của phương thức và tuyên bố ầm ĩ rằng hàm này đang làm nhiều hơn một việc: làm một việc nếu cờ là `true`, và làm một việc khác nếu cờ là `false`!

Trong *Listing 3-7*, chúng ta không có lựa chọn nào khác vì các đoạn gọi hàm bên ngoài đã truyền sẵn cờ đó vào, và tôi muốn giới hạn phạm vi tái cấu trúc ở hàm này trở xuống. Dẫu vậy, lời gọi `render(true)` thực sự khó hiểu đối với người đọc. Di chuột lên lời gọi và thấy `render(boolean isSuite)` chỉ giúp ích được một chút chứ không nhiều. Đáng lẽ ta nên tách hàm đó thành hai hàm riêng biệt: `renderForSuite()` và `renderForSingleTest()`.

### Hàm hai đối số (Dyadic)

Một hàm có hai đối số khó hiểu hơn hàm một đối số. Ví dụ, `writeField(name)` dễ hiểu hơn `writeField(outputStream, name)`.[^8] Dù ý nghĩa cả hai đều rõ ràng, dạng thứ nhất lướt qua mắt rất nhẹ nhàng và truyền tải ý nghĩa ngay lập tức. Dạng thứ hai buộc ta phải khựng lại một nhịp, cho đến khi ta học cách lờ đi tham số đầu tiên. Và tất nhiên, điều đó sớm muộn cũng gây rắc rối vì ta không bao giờ nên phớt lờ bất kỳ phần nào của code — chính những phần bị phớt lờ là nơi lỗi ẩn náu.

[^8]: Tôi vừa hoàn tất việc tái cấu trúc một module sử dụng dạng hai đối số. Tôi đã chuyển `outputStream` thành một trường của lớp và đưa toàn bộ các lời gọi `writeField` về dạng một đối số. Kết quả sạch sẽ hơn hẳn.

Tất nhiên có những trường hợp hai đối số hoàn toàn hợp lý. Ví dụ, `Point p = new Point(0, 0);` là rất tự nhiên. Tọa độ Descartes vốn tự nhiên cần hai đối số; thậm chí ta sẽ rất ngạc nhiên nếu thấy `new Point(0)`. Tuy nhiên, hai đối số trong trường hợp này *là hai thành phần có thứ tự của cùng một giá trị duy nhất*! Trong khi đó, `outputStream` và `name` không có sự gắn kết tự nhiên cũng không có thứ tự tự nhiên nào.

Ngay cả những hàm hai đối số hiển nhiên như `assertEquals(expected, actual)` cũng có vấn đề. Đã bao nhiêu lần bạn đặt nhầm `actual` vào chỗ đáng lẽ của `expected`? Hai đối số này không có thứ tự tự nhiên. Thứ tự `expected, actual` chỉ là một quy ước đòi hỏi phải luyện tập mới nhớ được.

Hàm hai đối số không phải điều xấu xa tuyệt đối, và chắc chắn bạn sẽ phải viết chúng. Tuy nhiên, bạn nên ý thức rằng chúng đi kèm cái giá phải trả và nên tận dụng mọi cơ chế sẵn có để chuyển chúng về dạng một đối số. Ví dụ, bạn có thể biến phương thức `writeField` thành phương thức thành viên của `outputStream` để gọi `outputStream.writeField(name)`. Hoặc bạn có thể biến `outputStream` thành biến thành viên của lớp hiện tại để khỏi phải truyền nó đi. Hoặc bạn có thể tách ra một lớp mới như `FieldWriter` nhận `outputStream` qua hàm khởi tạo và có phương thức `write`.

### Hàm ba đối số (Triadic)

Các hàm nhận ba đối số khó hiểu hơn đáng kể so với hàm hai đối số. Các vấn đề về thứ tự, sự khựng lại khi đọc và nguy cơ phớt lờ tăng lên hơn gấp đôi. Tôi khuyên bạn nên cân nhắc thật kỹ trước khi tạo ra một hàm ba đối số.

Ví dụ, hãy xem phiên bản nạp chồng phổ biến của `assertEquals` nhận ba đối số: `assertEquals(message, expected, actual)`. Đã bao nhiêu lần bạn đọc `message` mà tưởng nhầm nó là `expected`? Chính tôi đã vấp và khựng lại ở hàm ba đối số đó rất nhiều lần. Thực tế, mỗi lần thấy nó, tôi đều phải nhìn lại lần hai rồi tập cách lờ đi `message`.

Mặt khác, có một hàm ba đối số không đến nỗi quá tệ: `assertEquals(1.0, amount, .001)`. Dù vẫn cần nhìn kỹ lại một chút, nhưng điều đó hoàn toàn xứng đáng — luôn hữu ích khi được nhắc rằng phép so sánh bằng trên số dấu phẩy động là mang tính tương đối.

### Đối số đối tượng

Khi một hàm có vẻ cần nhiều hơn hai hoặc ba đối số, nhiều khả năng một số đối số đó nên được gói lại thành một lớp riêng. Hãy xem sự khác biệt giữa hai khai báo sau:

```java
Circle makeCircle(double x, double y, double radius);
Circle makeCircle(Point center, double radius);
```

Giảm số lượng đối số bằng cách tạo đối tượng bọc chúng lại nghe có vẻ như "ăn gian", nhưng không phải vậy. Khi các nhóm biến luôn đi cùng nhau, như `x` và `y` ở ví dụ trên, chúng rất có thể là một phần của một khái niệm xứng đáng có tên riêng.

### Danh sách đối số

Đôi khi ta muốn truyền vào hàm một số lượng đối số thay đổi. Hãy xem phương thức `String.format`:

```java
String.format("%s worked %.2f hours.", name, hours);
```

Nếu các đối số biến thiên đều được xử lý giống hệt nhau như ví dụ trên, chúng tương đương với một đối số duy nhất kiểu `List`. Theo lý lẽ đó, `String.format` thực chất là một hàm hai đối số. Thật vậy, khai báo của `String.format` dưới đây rõ ràng là một hàm hai đối số:

```java
public String format(String format, Object... args)
```

Do đó mọi quy tắc tương tự đều được áp dụng. Các hàm nhận đối số biến thiên có thể ở dạng một đối số, hai đối số hoặc thậm chí ba đối số. Nhưng sẽ là sai lầm nếu cho chúng nhiều đối số hơn thế:

```java
void monad(Integer... args);
void dyad(String name, Integer... args);
void triad(String name, int count, Integer... args);
```

### Động từ và Từ khóa

Chọn tên tốt cho hàm có thể góp phần rất lớn vào việc giải thích ý định của hàm cũng như thứ tự và mục đích của các đối số. Với hàm một đối số, hàm và đối số nên tạo thành một cặp động từ/danh từ đẹp mắt. Ví dụ, `write(name)` rất gợi nghĩa: bất kể `name` là gì, nó đang được "ghi" ra. Một cái tên thậm chí còn hay hơn là `writeField(name)`, cho ta biết rằng `name` là một trường (*field*).

Ví dụ sau cùng đó là dạng *từ khóa* (*keyword form*) của tên hàm. Với dạng này, ta mã hóa tên các đối số vào chính tên hàm. Chẳng hạn, `assertEquals` có thể viết tốt hơn thành `assertExpectedEqualsActual(expected, actual)`. Cách này giảm thiểu đáng kể rắc rối khi phải ghi nhớ thứ tự đối số.

## Không có tác dụng phụ

Tác dụng phụ (*side effects*) là những lời nói dối. Hàm của bạn hứa hẹn làm một việc, nhưng lại lén làm thêm những việc ẩn giấu khác. Đôi khi nó âm thầm thay đổi các biến trong chính lớp của nó; đôi khi nó thay đổi tham số truyền vào hoặc các biến toàn cục của hệ thống. Dù theo cách nào, đó đều là những sự đánh lừa tai hại thường dẫn đến sự phụ thuộc theo thời gian (*temporal coupling*) và phụ thuộc thứ tự kỳ quặc.

Hãy xem hàm trông có vẻ vô hại trong *Listing 3-6*. Hàm này dùng một thuật toán chuẩn để đối chiếu `userName` với `password`. Nó trả về `true` nếu khớp và `false` nếu có gì sai. Nhưng nó cũng có một tác dụng phụ. Bạn có phát hiện ra không?

**Listing 3-6: `UserValidator.java`**

```java
public class UserValidator {
    private Cryptographer cryptographer;

    public boolean checkPassword(String userName, String password) {
        User user = UserGateway.findByName(userName);
        if (user != User.NULL) {
            String codedPhrase = user.getPhraseEncodedByPassword();
            String phrase = cryptographer.decrypt(codedPhrase, password);
            if ("Valid Password".equals(phrase)) {
                Session.initialize();
                return true;
            }
        }
        return false;
    }
}
```

Tác dụng phụ ở đây tất nhiên là lời gọi `Session.initialize()`. Hàm `checkPassword`, xét theo tên gọi, nói rằng nó chỉ kiểm tra mật khẩu. Tên hàm không hề gợi ý rằng nó sẽ khởi tạo lại phiên làm việc (*session*). Do đó, người gọi hàm tin vào tên hàm sẽ đối mặt với nguy cơ xóa sạch dữ liệu phiên hiện có chỉ vì muốn kiểm tra tính hợp lệ của người dùng.

Tác dụng phụ này tạo ra một *sự phụ thuộc theo thời gian*: tức là `checkPassword` chỉ có thể được gọi vào những thời điểm nhất định (khi việc khởi tạo lại phiên là an toàn). Nếu gọi sai thời điểm, dữ liệu phiên có thể vô tình bị mất. Phụ thuộc theo thời gian rất dễ gây nhầm lẫn, đặc biệt khi bị giấu kín như một tác dụng phụ. Nếu bắt buộc phải có sự phụ thuộc thời gian, bạn cần thể hiện rõ ngay trong tên hàm. Trong trường hợp này, ta có thể đổi tên hàm thành `checkPasswordAndInitializeSession`, dù chắc chắn cái tên đó vi phạm nguyên tắc "Làm một việc duy nhất".

### Đối số đầu ra

Đối số được hiểu tự nhiên nhất là *đầu vào* cho hàm. Nếu bạn đã lập trình vài năm, chắc chắn bạn từng phải khựng lại nhìn kỹ một đối số hóa ra lại là *đầu ra* chứ không phải đầu vào. Ví dụ:

```java
appendFooter(s);
```

Hàm này nối `s` làm chân trang (*footer*) vào một thứ gì đó, hay nó nối một chân trang vào `s`? `s` là đầu vào hay đầu ra? Không mất nhiều thời gian để tra cứu khai báo hàm và thấy:

```java
public void appendFooter(StringBuffer report)
```

Điều này làm rõ vấn đề, nhưng bạn phải trả giá bằng việc nhảy đi xem khai báo hàm. Bất cứ thứ gì ép bạn phải kiểm tra chữ ký hàm đều tương đương một cú khựng lại — một sự gián đoạn mạch tư duy cần tránh.

Thời trước lập trình hướng đối tượng, đôi khi ta bắt buộc phải dùng đối số đầu ra. Tuy nhiên, phần lớn nhu cầu đối số đầu ra đã biến mất trong các ngôn ngữ hướng đối tượng bởi vì `this` được sinh ra để đóng vai trò đối số đầu ra. Nói cách khác, sẽ tốt hơn nhiều nếu `appendFooter` được gọi như sau:

```java
report.appendFooter();
```

Nhìn chung, nên tránh các đối số đầu ra. Nếu hàm của bạn cần thay đổi trạng thái của một thứ gì đó, hãy để nó thay đổi trạng thái của chính đối tượng sở hữu nó.

## Tách biệt Lệnh và Truy vấn

Hàm chỉ nên *làm một việc gì đó* hoặc *trả lời một câu hỏi gì đó*, chứ không nên làm cả hai. Hoặc hàm của bạn thay đổi trạng thái của một đối tượng, hoặc nó trả về thông tin về đối tượng đó. Làm cả hai thường gây nhầm lẫn. Hãy xem hàm sau:

```java
public boolean set(String attribute, String value);
```

Hàm này gán giá trị cho một thuộc tính theo tên và trả về `true` nếu thành công, `false` nếu thuộc tính đó không tồn tại. Điều này dẫn tới những câu lệnh kỳ quặc như:

```java
if (set("username", "unclebob"))...
```

Hãy tưởng tượng câu lệnh này dưới góc nhìn của người đọc. Nó có nghĩa là gì? Nó đang hỏi xem thuộc tính `"username"` trước đó đã được gán là `"unclebob"` hay chưa? Hay nó đang hỏi xem việc gán `"username"` thành `"unclebob"` có thành công không? Rất khó suy ra ý nghĩa từ lời gọi hàm vì không rõ từ `set` là động từ hay tính từ.

Tác giả muốn `set` là động từ, nhưng trong ngữ cảnh câu lệnh `if`, nó lại mang cảm giác như một tính từ. Thế nên câu lệnh bị đọc thành *"Nếu thuộc tính `username` trước đó đã được đặt là `unclebob`"* thay vì *"hãy gán thuộc tính `username` bằng `unclebob` và nếu việc đó thành công thì..."*. Ta có thể thử khắc phục bằng cách đổi tên `set` thành `setAndCheckIfExists`, nhưng điều đó chẳng giúp câu lệnh `if` dễ đọc hơn bao nhiêu. Giải pháp thực sự là tách lệnh (*command*) khỏi truy vấn (*query*) để sự mơ hồ không thể xảy ra:

```java
if (attributeExists("username")) {
    setAttribute("username", "unclebob");
    ...
}
```

## Ưu tiên Ngoại lệ thay vì trả về Mã lỗi

Trả về mã lỗi từ các hàm dạng lệnh là một sự vi phạm tinh vi nguyên tắc tách biệt lệnh và truy vấn. Nó khuyến khích việc đưa các hàm dạng lệnh vào làm biểu thức điều kiện trong câu lệnh `if`:

```java
if (deletePage(page) == E_OK)
```

Cách viết này không gây nhầm lẫn giữa động từ và tính từ nhưng lại dẫn đến các cấu trúc lồng nhau sâu. Khi trả về mã lỗi, bạn tạo ra rắc rối là bên gọi hàm phải xử lý lỗi ngay lập tức:

```java
if (deletePage(page) == E_OK) {
    if (registry.deleteReference(page.name) == E_OK) {
        if (configKeys.deleteKey(page.name.makeKey()) == E_OK) {
            logger.log("page deleted");
        } else {
            logger.log("configKey not deleted");
        }
    } else {
        logger.log("deleteReference from registry failed");
    }
} else {
    logger.log("delete failed");
    return E_ERROR;
}
```

Ngược lại, nếu bạn dùng ngoại lệ (*exception*) thay cho mã lỗi trả về, phần code xử lý lỗi có thể được tách rời khỏi luồng xử lý bình thường (*happy path*) và trở nên đơn giản hơn nhiều:

```java
try {
    deletePage(page);
    registry.deleteReference(page.name);
    configKeys.deleteKey(page.name.makeKey());
}
catch (Exception e) {
    logger.log(e.getMessage());
}
```

### Tách khối `try/catch`

Bản thân các khối `try/catch` vốn đã xấu xí. Chúng làm rối cấu trúc mã nguồn và trộn lẫn logic xử lý lỗi với logic xử lý bình thường. Vì vậy, tốt hơn hết là tách phần thân của khối `try` và `catch` ra thành các hàm riêng của chúng:

```java
public void delete(Page page) {
    try {
        deletePageAndAllReferences(page);
    }
    catch (Exception e) {
        logError(e);
    }
}

private void deletePageAndAllReferences(Page page) throws Exception {
    deletePage(page);
    registry.deleteReference(page.name);
    configKeys.deleteKey(page.name.makeKey());
}

private void logError(Exception e) {
    logger.log(e.getMessage());
}
```

Trong ví dụ trên, hàm `delete` chỉ tập trung hoàn toàn vào xử lý lỗi — nó rất dễ hiểu rồi lướt qua. Còn hàm `deletePageAndAllReferences` chỉ tập trung hoàn toàn vào quy trình xóa triệt để một trang, không phải bận tâm đến việc xử lý lỗi. Sự tách bạch rành mạch này giúp mã nguồn dễ hiểu và dễ chỉnh sửa hơn rất nhiều.

### Xử lý lỗi là một việc

Hàm chỉ nên làm một việc. Xử lý lỗi là một việc. Do đó, một hàm xử lý lỗi không nên làm bất cứ việc gì khác. Điều này hàm ý (như trong ví dụ trên) rằng nếu từ khóa `try` xuất hiện trong một hàm, nó nên là từ đầu tiên trong hàm và không nên có gì đứng sau khối `catch`/`finally`.

### Nam châm phụ thuộc `Error.java`

Việc trả về mã lỗi thường kéo theo sự tồn tại của một lớp hoặc `enum` định nghĩa tất cả các mã lỗi:

```java
public enum Error {
    OK,
    INVALID,
    NO_SUCH,
    LOCKED,
    OUT_OF_RESOURCES,
    WAITING_FOR_EVENT;
}
```

Những lớp như vậy là một *nam châm phụ thuộc* (*dependency magnet*): rất nhiều lớp khác phải import và sử dụng chúng. Hệ quả là mỗi khi `enum Error` thay đổi, tất cả các lớp kia đều phải được biên dịch lại và triển khai lại.[^9] Điều này tạo áp lực tiêu cực lên lớp `Error`: lập trình viên ngại thêm mã lỗi mới vì không muốn phải build lại và deploy lại toàn bộ hệ thống. Thế là họ tái sử dụng các mã lỗi cũ thay vì định nghĩa mã lỗi mới.

[^9]: Những ai từng nghĩ rằng mình có thể bỏ qua việc biên dịch lại và triển khai lại đều đã bị phát hiện — và trả giá.

Khi bạn dùng ngoại lệ thay cho mã lỗi, các ngoại lệ mới chỉ đơn giản là các lớp con kế thừa từ lớp ngoại lệ gốc. Chúng có thể được thêm vào mà không bắt buộc phải biên dịch lại hay triển khai lại phần còn lại của hệ thống.[^10]

[^10]: Đây là một ví dụ của Nguyên lý Đóng/Mở (OCP) [PPP02].

## Đừng lặp lại chính mình (DRY)

Hãy nhìn kỹ lại *Listing 3-1*, bạn sẽ thấy có một thuật toán bị lặp lại bốn lần, mỗi lần cho một trường hợp: `SetUp`, `SuiteSetUp`, `TearDown` và `SuiteTearDown`.[^11] Không dễ phát hiện sự trùng lặp này vì cả bốn chỗ đều bị trộn lẫn với các đoạn code khác và không giống hệt nhau hoàn toàn. Tuy nhiên, sự trùng lặp vẫn là một vấn đề nghiêm trọng vì nó làm phình to mã nguồn và bắt buộc phải sửa ở bốn nơi mỗi khi thuật toán thay đổi — đồng nghĩa với gấp bốn lần nguy cơ bỏ sót gây lỗi.

[^11]: Nguyên lý DRY (*Don't Repeat Yourself*) [PRAG].

Sự trùng lặp này đã được khắc phục bằng phương thức `include` trong *Listing 3-7*. Hãy đọc lại đoạn code đó và để ý xem khả năng đọc hiểu của toàn bộ module được cải thiện rõ rệt như thế nào chỉ nhờ loại bỏ sự trùng lặp ấy.

Trùng lặp có lẽ là cội nguồn của mọi tai họa trong phần mềm. Rất nhiều nguyên lý và thực hành đã ra đời nhằm kiểm soát hoặc loại bỏ nó. Ví dụ, tất cả các dạng chuẩn cơ sở dữ liệu của Codd đều phục vụ việc loại bỏ trùng lặp dữ liệu. Lập trình hướng đối tượng (OOP) cũng nhằm gom phần code vốn bị lặp lại vào các lớp cơ sở. Lập trình có cấu trúc, Lập trình hướng khía cạnh (*Aspect Oriented Programming – AOP*), Lập trình hướng thành phần (*Component Oriented Programming – COP*) — tất cả, ở một khía cạnh nào đó, đều là những chiến lược loại bỏ trùng lặp. Có vẻ như kể từ khi chương trình con được phát minh, mọi cải tiến trong ngành phát triển phần mềm đều là nỗ lực không ngừng để loại bỏ sự trùng lặp khỏi mã nguồn.

## Lập trình có cấu trúc

Một số lập trình viên tuân theo các quy tắc lập trình có cấu trúc của Edsger Dijkstra [SP72]. Dijkstra nói rằng mọi hàm và mọi khối lệnh bên trong hàm chỉ nên có một lối vào và một lối ra. Tuân theo quy tắc này nghĩa là mỗi hàm chỉ nên có duy nhất một câu lệnh `return`, không dùng `break` hay `continue` trong vòng lặp, và tuyệt đối không bao giờ dùng câu lệnh `goto`.

Dù chúng ta rất đồng cảm với mục tiêu và kỷ luật của lập trình có cấu trúc, các quy tắc đó chỉ mang lại rất ít lợi ích khi các hàm cực kỳ nhỏ. Chỉ trong các hàm lớn thì những quy tắc ấy mới đem lại lợi ích đáng kể.

Vì vậy, nếu bạn giữ cho hàm của mình thật nhỏ, việc thỉnh thoảng dùng nhiều câu lệnh `return`, `break` hay `continue` hoàn toàn vô hại, thậm chí đôi khi còn diễn đạt rõ ràng hơn quy tắc một lối vào – một lối ra. Ngược lại, `goto` chỉ có nghĩa trong các hàm lớn, do đó nên tránh sử dụng nó.

## Làm thế nào để viết được những hàm như vậy?

Viết phần mềm cũng giống như mọi hình thức viết lách khác. Khi viết một bài báo hay một tài liệu, trước tiên bạn viết hết ý tưởng ra, rồi mới trau chuốt lại cho trôi chảy. Bản nháp đầu tiên có thể vụng về và lộn xộn, nên bạn gọt giũa câu chữ, sắp xếp lại bố cục và tinh chỉnh cho đến khi nó đọc lên đúng như ý muốn.

Khi tôi bắt đầu viết các hàm, chúng cũng dài và phức tạp. Chúng có nhiều mức thụt lề và vòng lặp lồng nhau. Chúng có danh sách đối số dài. Tên gọi thì tùy tiện, và code bị trùng lặp. Nhưng tôi luôn có một bộ unit test bao phủ từng dòng code vụng về ấy.

Sau đó, tôi bắt đầu gọt giũa và tinh chỉnh đoạn code đó: tách hàm, đổi tên, loại bỏ trùng lặp. Tôi thu nhỏ các phương thức và sắp xếp lại thứ tự của chúng. Đôi khi tôi tách hẳn ra thành các lớp mới, trong khi vẫn giữ cho toàn bộ bài kiểm thử chạy qua.

Cuối cùng, tôi có được những hàm tuân thủ các quy tắc đặt ra trong chương này. Tôi không viết được chúng như vậy ngay từ đầu — tôi cũng không nghĩ có ai làm được điều đó.

## Kết luận

Mỗi hệ thống được xây dựng từ một ngôn ngữ chuyên biệt theo miền (*domain-specific language – DSL*) do chính các lập trình viên thiết kế để mô tả hệ thống đó. Hàm là động từ của ngôn ngữ ấy, còn lớp là danh từ. Điều này không phải là sự quay lại với quan niệm cũ kỹ tai hại cho rằng danh từ và động từ trong tài liệu yêu cầu là bản phác thảo đầu tiên của các lớp và hàm trong hệ thống. Thay vào đó, đây là một chân lý cổ xưa hơn nhiều: nghệ thuật lập trình luôn luôn là nghệ thuật thiết kế ngôn ngữ.

Những lập trình viên bậc thầy coi hệ thống như những câu chuyện cần được kể, chứ không chỉ là những chương trình cần được viết. Họ dùng các công cụ của ngôn ngữ lập trình mình chọn để dựng nên một ngôn ngữ phong phú hơn, giàu sức diễn đạt hơn nhằm kể câu chuyện đó. Một phần của ngôn ngữ chuyên biệt đó là hệ thống phân cấp các hàm mô tả mọi hành động diễn ra trong hệ thống. Bằng một phép đệ quy đầy nghệ thuật, chính những hành động đó lại được viết bằng thứ ngôn ngữ chuyên biệt mà chúng định nghĩa để kể phần câu chuyện nhỏ của riêng mình.

Chương này bàn về kỹ thuật để viết hàm cho tốt. Nếu tuân thủ các quy tắc ở đây, các hàm của bạn sẽ ngắn gọn, được đặt tên tốt và tổ chức mạch lạc. Nhưng đừng bao giờ quên rằng mục tiêu thực sự của bạn là kể câu chuyện của hệ thống, và những hàm bạn viết cần khớp nối gọn gàng với nhau thành một ngôn ngữ rõ ràng, chính xác để giúp bạn kể câu chuyện đó.

## `SetupTeardownIncluder`

**Listing 3-7: `SetupTeardownIncluder.java`**

```java
package fitnesse.html;

import fitnesse.responders.run.SuiteResponder;
import fitnesse.wiki.*;

public class SetupTeardownIncluder {
    private PageData pageData;
    private boolean isSuite;
    private WikiPage testPage;
    private StringBuffer newPageContent;
    private PageCrawler pageCrawler;

    public static String render(PageData pageData) throws Exception {
        return render(pageData, false);
    }

    public static String render(PageData pageData, boolean isSuite)
    throws Exception {
        return new SetupTeardownIncluder(pageData).render(isSuite);
    }

    private SetupTeardownIncluder(PageData pageData) {
        this.pageData = pageData;
        testPage = pageData.getWikiPage();
        pageCrawler = testPage.getPageCrawler();
        newPageContent = new StringBuffer();
    }

    private String render(boolean isSuite) throws Exception {
        this.isSuite = isSuite;
        if (isTestPage())
            includeSetupAndTeardownPages();
        return pageData.getHtml();
    }

    private boolean isTestPage() throws Exception {
        return pageData.hasAttribute("Test");
    }

    private void includeSetupAndTeardownPages() throws Exception {
        includeSetupPages();
        includePageContent();
        includeTeardownPages();
        updatePageContent();
    }

    private void includeSetupPages() throws Exception {
        if (isSuite)
            includeSuiteSetupPage();
        includeSetupPage();
    }

    private void includeSuiteSetupPage() throws Exception {
        include(SuiteResponder.SUITE_SETUP_NAME, "-setup");
    }

    private void includeSetupPage() throws Exception {
        include("SetUp", "-setup");
    }

    private void includePageContent() throws Exception {
        newPageContent.append(pageData.getContent());
    }

    private void includeTeardownPages() throws Exception {
        includeTeardownPage();
        if (isSuite)
            includeSuiteTeardownPage();
    }

    private void includeTeardownPage() throws Exception {
        include("TearDown", "-teardown");
    }

    private void includeSuiteTeardownPage() throws Exception {
        include(SuiteResponder.SUITE_TEARDOWN_NAME, "-teardown");
    }

    private void updatePageContent() throws Exception {
        pageData.setContent(newPageContent.toString());
    }

    private void include(String pageName, String arg) throws Exception {
        WikiPage inheritedPage = findInheritedPage(pageName);
        if (inheritedPage != null) {
            String pagePathName = getPathNameForPage(inheritedPage);
            buildIncludeDirective(pagePathName, arg);
        }
    }

    private WikiPage findInheritedPage(String pageName) throws Exception {
        return PageCrawlerImpl.getInheritedPage(pageName, testPage);
    }

    private String getPathNameForPage(WikiPage page) throws Exception {
        WikiPagePath pagePath = pageCrawler.getFullPath(page);
        return PathParser.render(pagePath);
    }

    private void buildIncludeDirective(String pagePathName, String arg) {
        newPageContent
            .append("\n!include ")
            .append(arg)
            .append(" .")
            .append(pagePathName)
            .append("\n");
    }
}
```

## Tham khảo

**[KP78]:** Kernighan and Plaugher, *The Elements of Programming Style*, 2d. ed., McGraw-Hill, 1978.

**[PPP02]:** Robert C. Martin, *Agile Software Development: Principles, Patterns, and Practices*, Prentice Hall, 2002.

**[GOF]:** *Design Patterns: Elements of Reusable Object Oriented Software*, Gamma et al., Addison-Wesley, 1996.

**[PRAG]:** *The Pragmatic Programmer*, Andrew Hunt, Dave Thomas, Addison-Wesley, 2000.

**[SP72]:** *Structured Programming*, O.-J. Dahl, E. W. Dijkstra, C. A. R. Hoare, Academic Press, London, 1972.
