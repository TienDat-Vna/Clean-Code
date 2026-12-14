# CHƯƠNG 9: KIỂM THỬ ĐƠN VỊ (UNIT TESTS)

![Hình minh họa Chương 9: Kiểm thử đơn vị](../image/chap09_image01.png)

Nghề của chúng ta đã đi một chặng đường dài trong mười năm qua. Năm 1997, chưa ai từng nghe đến **Phát triển hướng kiểm thử (Test-Driven Development - TDD)**. Đối với đại đa số chúng tôi lúc bấy giờ, các bài kiểm thử đơn vị chỉ là những đoạn mã ngắn viết ra rồi bỏ đi nhằm đảm bảo chương trình “chạy được”. Chúng tôi tỉ mỉ viết các lớp và phương thức của mình, rồi sau đó chắp vá vài đoạn mã tạm thời để kiểm tra chúng. Thông thường, việc này liên quan đến một chương trình điều khiển (driver program) đơn giản cho phép tương tác thủ công với chương trình vừa viết.

Tôi nhớ mình đã viết một chương trình C++ cho một hệ thống nhúng thời gian thực vào giữa những năm 90. Chương trình là một bộ hẹn giờ (timer) đơn giản với chữ ký hàm như sau:

```cpp
void Timer::ScheduleCommand(Command* theCommand, int milliseconds)
```

Ý tưởng rất đơn giản: phương thức `execute` của `Command` sẽ được thực thi trong một luồng mới sau số mili-giây đã chỉ định. Vấn đề đặt ra là làm thế nào để kiểm thử nó.

Tôi đã ghép vội một chương trình điều khiển đơn giản lắng nghe bàn phím. Mỗi khi có một ký tự được gõ vào, nó sẽ lên lịch một lệnh in lại chính ký tự đó sau năm giây. Sau đó tôi gõ một giai điệu có tiết tấu lên bàn phím và chờ giai điệu ấy phát lại trên màn hình sau năm giây.

> “I . . . want-a-girl . . . just . . . like-the-girl-who-marr . . . ied . . . dear . . . old . . . dad.”

Tôi thực sự đã hát theo giai điệu đó trong lúc nhấn phím dấu “.”, rồi hát lại lần nữa khi các dấu chấm lần lượt xuất hiện trên màn hình.

Đó chính là bài kiểm thử của tôi! Ngay khi thấy nó hoạt động và trình diễn cho đồng nghiệp xem xong, tôi vứt bỏ luôn đoạn mã kiểm thử đó.

Như tôi đã nói, nghề của chúng ta đã tiến một bước rất dài. Ngày nay, tôi sẽ viết một bài kiểm thử để đảm bảo mọi ngóc ngách của đoạn mã đó đều hoạt động đúng như mong đợi. Tôi sẽ tách mã của mình khỏi hệ điều hành thay vì gọi trực tiếp các hàm định thời gian chuẩn. Tôi sẽ giả lập (mock) các hàm thời gian đó để nắm quyền kiểm soát tuyệt đối với thời gian. Tôi sẽ lên lịch các lệnh dùng để gán các cờ boolean, sau đó đẩy thời gian tiến về phía trước, quan sát các cờ đó và đảm bảo chúng chuyển từ `false` sang `true` ngay tại thời điểm thích hợp.

Sau khi có một bộ kiểm thử chạy đạt, tôi sẽ đảm bảo bất kỳ ai khác làm việc với mã nguồn này đều có thể chạy các bài kiểm thử đó một cách thuận tiện. Tôi cũng sẽ đảm bảo mã kiểm thử và mã sản phẩm được lưu (check in) cùng nhau trong cùng một gói mã nguồn.

Đúng vậy, chúng ta đã đi được một chặng đường dài; nhưng vẫn còn phải đi xa hơn nữa. Các phong trào Agile và TDD đã khuyến khích rất nhiều lập trình viên viết các bài kiểm thử đơn vị tự động, và ngày càng có nhiều người gia nhập hàng ngũ này mỗi ngày. Thế nhưng, trong cơn sốt vội vã đưa kiểm thử vào quy trình kỷ luật của mình, nhiều lập trình viên đã bỏ lỡ một số điểm tinh tế và quan trọng hơn của việc viết ra những bài kiểm thử tốt.

## Ba định luật của TDD

Đến nay, ai cũng biết rằng TDD yêu cầu chúng ta viết các bài kiểm thử đơn vị trước khi viết mã sản phẩm (production code). Nhưng quy tắc đó mới chỉ là phần nổi của tảng băng chìm. Hãy xem xét ba định luật sau:

* **Định luật thứ nhất:** Bạn không được viết mã sản phẩm cho đến khi đã viết một bài kiểm thử đơn vị bị lỗi (failing unit test).
* **Định luật thứ hai:** Bạn không được viết nhiều mã kiểm thử đơn vị hơn mức vừa đủ để gây lỗi, và việc không biên dịch được cũng được tính là lỗi.
* **Định luật thứ ba:** Bạn không được viết nhiều mã sản phẩm hơn mức vừa đủ để vượt qua bài kiểm thử đang bị lỗi hiện tại.

Ba định luật này đưa bạn vào một chu trình khép kín có lẽ chỉ kéo dài khoảng ba mươi giây. Các bài kiểm thử và mã sản phẩm được viết song hành cùng nhau, trong đó bài kiểm thử luôn đi trước mã sản phẩm chỉ vài giây.

Nếu làm việc theo cách này, chúng ta sẽ viết hàng chục bài kiểm thử mỗi ngày, hàng trăm bài mỗi tháng và hàng nghìn bài mỗi năm. Khi làm việc như vậy, bộ kiểm thử đó sẽ bao phủ gần như toàn bộ mã sản phẩm của chúng ta. Khối lượng đồ sộ của các bài kiểm thử này — vốn có thể sánh ngang với kích thước của chính mã sản phẩm — có thể đặt ra một bài toán quản lý đầy thách thức.

## Giữ cho các bài kiểm thử luôn sạch

Vài năm trước, tôi được mời đến huấn luyện một nhóm phát triển đã đưa ra quyết định rõ ràng rằng mã kiểm thử **không cần** phải tuân theo cùng tiêu chuẩn chất lượng như mã sản phẩm. Họ tự cho phép mình phá vỡ các quy tắc trong các bài kiểm thử đơn vị. “Làm nhanh cho xong” (quick and dirty) trở thành phương châm của họ. Các biến không cần đặt tên rõ ràng, các hàm kiểm thử không cần ngắn gọn và mang tính mô tả. Mã kiểm thử không cần thiết kế tốt hay phân vùng cẩn thận. Miễn là mã kiểm thử chạy được và bao phủ được mã sản phẩm thì thế là đủ tốt.

Một số bạn khi đọc đến đây có thể cảm thông với quyết định đó. Có lẽ trong quá khứ, bạn cũng từng viết những bài kiểm thử tạm bợ giống như tôi đã làm với lớp `Timer`. Từ việc viết các đoạn kiểm thử dùng một lần rồi bỏ sang việc viết một bộ kiểm thử đơn vị tự động là một bước tiến rất lớn. Vì vậy, giống như nhóm mà tôi huấn luyện, bạn có thể cho rằng có bài kiểm thử bẩn vẫn tốt hơn là không có bài kiểm thử nào.

Điều mà nhóm này không nhận ra là: có những bài kiểm thử bẩn cũng tương đương — nếu không muốn nói là còn tệ hơn — việc không có bài kiểm thử nào. Vấn đề nằm ở chỗ các bài kiểm thử phải thay đổi khi mã sản phẩm tiến hóa. Bài kiểm thử càng bẩn thì càng khó thay đổi. Mã kiểm thử càng rối rắm thì bạn càng dễ mất nhiều thời gian để nhồi nhét thêm bài kiểm thử mới vào bộ kiểm thử hơn cả thời gian viết mã sản phẩm mới. Khi bạn chỉnh sửa mã sản phẩm, các bài kiểm thử cũ bắt đầu thất bại, và sự lộn xộn trong mã kiểm thử khiến việc sửa chúng chạy đạt trở lại trở nên cực kỳ chật vật. Dần dần, các bài kiểm thử bị xem là một gánh nặng ngày càng phình to.

Qua từng bản phát hành, chi phí bảo trì bộ kiểm thử của nhóm đó liên tục leo thang. Cuối cùng, nó trở thành nỗi phàn nàn lớn nhất trong giới lập trình viên. Khi các nhà quản lý hỏi tại sao ước lượng thời gian thực hiện ngày càng lớn đến vậy, các lập trình viên liền đổ lỗi cho bộ kiểm thử. Cuối cùng, họ buộc phải vứt bỏ hoàn toàn bộ kiểm thử đó.

Thế nhưng, khi không còn bộ kiểm thử, họ mất đi khả năng đảm bảo rằng những thay đổi trong mã nguồn hoạt động đúng như mong đợi. Không có bộ kiểm thử, họ không thể chắc chắn rằng việc thay đổi một phần hệ thống không làm hỏng các phần khác. Do đó, tỷ lệ lỗi bắt đầu tăng lên. Khi số lượng lỗi phát sinh ngoài ý muốn ngày một nhiều, họ bắt đầu sợ thay đổi. Họ ngừng dọn dẹp mã sản phẩm vì lo rằng việc sửa đổi sẽ gây hại nhiều hơn lợi. Mã sản phẩm bắt đầu mục nát. Kết cục là họ không còn bài kiểm thử nào, đối mặt với một đống mã sản phẩm rối rắm đầy lỗi, khách hàng thất vọng và cảm giác rằng nỗ lực kiểm thử đã phản bội họ.

Theo một nghĩa nào đó, họ đã đúng: nỗ lực kiểm thử của họ đã thất bại. Nhưng chính quyết định cho phép mã kiểm thử trở nên lộn xộn mới là mầm mống của thất bại đó. Giá như họ giữ cho các bài kiểm thử luôn sạch sẽ, nỗ lực kiểm thử đã không thất bại. Tôi có thể khẳng định điều này một cách chắc chắn bởi tôi đã tham gia và huấn luyện rất nhiều nhóm đạt được thành công lớn với các bài kiểm thử đơn vị sạch.

Bài học rút ra rất đơn giản: **Mã kiểm thử cũng quan trọng ngang với mã sản phẩm.** Nó không phải là công dân hạng hai. Nó đòi hỏi sự suy ngẫm, thiết kế và chăm chút. Nó phải được giữ sạch sẽ không kém gì mã sản phẩm.

### Các bài kiểm thử giúp mở khóa khả năng thay đổi (Tests Enable the -ilities)

Nếu không giữ sạch các bài kiểm thử, bạn sẽ đánh mất chúng. Và khi không còn chúng, bạn cũng đánh mất chính thứ giúp mã sản phẩm luôn linh hoạt. Đúng vậy, bạn không đọc nhầm đâu: chính các bài kiểm thử đơn vị giữ cho mã của chúng ta có tính linh hoạt (*flexibility*), khả năng bảo trì (*maintainability*) và khả năng tái sử dụng (*reusability*). Lý do rất đơn giản: nếu có các bài kiểm thử, bạn không sợ thay đổi mã nguồn! Nếu không có kiểm thử, mọi thay đổi đều tiềm ẩn nguy cơ sinh ra lỗi. Dù kiến trúc của bạn linh hoạt đến đâu, dù thiết kế của bạn được phân tách khéo léo đến mức nào, nếu không có bài kiểm thử, bạn vẫn sẽ chần chừ khi thay đổi vì sợ vô tình đưa vào những lỗi không bị phát hiện.

Nhưng khi có bộ kiểm thử, nỗi sợ đó gần như biến mất. Độ bao phủ kiểm thử (test coverage) càng cao, nỗi lo lắng càng ít. Bạn có thể thực hiện thay đổi gần như không lo hậu quả ngay cả trên những đoạn mã có kiến trúc chưa xuất sắc và thiết kế rối rắm, khó hiểu. Thật vậy, bạn có thể **cải thiện** kiến trúc và thiết kế đó mà không hề sợ hãi!

Do đó, sở hữu một bộ kiểm thử đơn vị tự động bao phủ mã sản phẩm chính là chìa khóa để giữ cho thiết kế và kiến trúc của bạn sạch sẽ nhất có thể. Các bài kiểm thử mở khóa mọi đặc tính chất lượng (*-ilities*), bởi vì kiểm thử cho phép **thay đổi**.

Vì vậy, nếu các bài kiểm thử bị bẩn, khả năng thay đổi mã của bạn bị cản trở, và bạn bắt đầu mất đi khả năng cải thiện cấu trúc mã nguồn. Bài kiểm thử càng bẩn, mã sản phẩm càng trở nên bẩn hơn. Cuối cùng bạn đánh mất bộ kiểm thử, và mã nguồn của bạn sẽ mục nát.

## Kiểm thử sạch (Clean Tests)

Điều gì tạo nên một bài kiểm thử sạch? Ba thứ: khả năng đọc, khả năng đọc và khả năng đọc. Khả năng đọc có lẽ còn quan trọng hơn trong các bài kiểm thử đơn vị so với trong mã sản phẩm. Điều gì làm cho bài kiểm thử dễ đọc? Chính những yếu tố làm cho mọi đoạn mã trở nên dễ đọc: sự rõ ràng, tính đơn giản và mật độ biểu đạt cao. Trong một bài kiểm thử, bạn muốn diễn đạt thật nhiều ý nghĩa chỉ với càng ít câu lệnh càng tốt.

Hãy xem xét đoạn mã từ dự án FitNesse trong Listing 9-1. Ba bài kiểm thử này rất khó hiểu và chắc chắn có thể cải thiện nhiều. Trước hết, có một lượng lớn mã trùng lặp [G5] trong các lời gọi lặp đi lặp lại tới `addPage` và `assertSubString`. Quan trọng hơn, đoạn mã này chứa đầy những chi tiết gây nhiễu làm cản trở tính biểu đạt của bài kiểm thử.

**Listing 9-1**\
**SerializedPageResponderTest.java**

```java
public void testGetPageHieratchyAsXml() throws Exception {
    crawler.addPage(root, PathParser.parse("PageOne"));
    crawler.addPage(root, PathParser.parse("PageOne.ChildOne"));
    crawler.addPage(root, PathParser.parse("PageTwo"));

    request.setResource("root");
    request.addInput("type", "pages");
    Responder responder = new SerializedPageResponder();
    SimpleResponse response =
        (SimpleResponse) responder.makeResponse(
            new FitNesseContext(root), request);
    String xml = response.getContent();

    assertEquals("text/xml", response.getContentType());
    assertSubString("<name>PageOne</name>", xml);
    assertSubString("<name>PageTwo</name>", xml);
    assertSubString("<name>ChildOne</name>", xml);
}

public void testGetPageHieratchyAsXmlDoesntContainSymbolicLinks() throws Exception {
    WikiPage pageOne = crawler.addPage(root, PathParser.parse("PageOne"));
    crawler.addPage(root, PathParser.parse("PageOne.ChildOne"));
    crawler.addPage(root, PathParser.parse("PageTwo"));

    PageData data = pageOne.getData();
    WikiPageProperties properties = data.getProperties();
    WikiPageProperty symLinks = properties.set(SymbolicPage.PROPERTY_NAME);
    symLinks.set("SymPage", "PageTwo");
    pageOne.commit(data);

    request.setResource("root");
    request.addInput("type", "pages");
    Responder responder = new SerializedPageResponder();
    SimpleResponse response =
        (SimpleResponse) responder.makeResponse(
            new FitNesseContext(root), request);
    String xml = response.getContent();

    assertEquals("text/xml", response.getContentType());
    assertSubString("<name>PageOne</name>", xml);
    assertSubString("<name>PageTwo</name>", xml);
    assertSubString("<name>ChildOne</name>", xml);
    assertNotSubString("SymPage", xml);
}

public void testGetDataAsHtml() throws Exception {
    crawler.addPage(root, PathParser.parse("TestPageOne"), "test page");
    request.setResource("TestPageOne");
    request.addInput("type", "data");
    Responder responder = new SerializedPageResponder();
    SimpleResponse response =
        (SimpleResponse) responder.makeResponse(
            new FitNesseContext(root), request);
    String xml = response.getContent();

    assertEquals("text/xml", response.getContentType());
    assertSubString("test page", xml);
    assertSubString("<Test", xml);
}
```

Ví dụ, hãy nhìn các lời gọi `PathParser`. Chúng chuyển đổi chuỗi ký tự thành các thể hiện `PagePath` để crawler sử dụng. Phép chuyển đổi này hoàn toàn không liên quan đến mục đích của bài kiểm thử và chỉ làm lu mờ ý định ban đầu. Những chi tiết xoay quanh việc khởi tạo `responder`, thu thập và ép kiểu `response` cũng chỉ là nhiễu thông tin. Rồi còn cách xây dựng URL yêu cầu khá vụng về từ một `resource` và một tham số đầu vào. (Tôi từng góp phần viết đoạn mã này nên tôi hoàn toàn thoải mái phê bình thẳng thắn nó.)

Tóm lại, đoạn mã này không được thiết kế để đọc. Người đọc tội nghiệp bị nhấn chìm trong một biển chi tiết cần phải hiểu trước khi có thể nắm bắt ý nghĩa thực sự của bài kiểm thử.

Bây giờ, hãy xem xét các bài kiểm thử đã được cải thiện trong Listing 9-2. Những bài kiểm thử này làm chính xác cùng một công việc, nhưng chúng đã được tái cấu trúc thành một hình thức sạch sẽ và dễ hiểu hơn rất nhiều.

**Listing 9-2**\
**SerializedPageResponderTest.java (refactored)**

```java
public void testGetPageHierarchyAsXml() throws Exception {
    makePages("PageOne", "PageOne.ChildOne", "PageTwo");

    submitRequest("root", "type:pages");

    assertResponseIsXML();
    assertResponseContains(
        "<name>PageOne</name>", "<name>PageTwo</name>", "<name>ChildOne</name>"
    );
}

public void testSymbolicLinksAreNotInXmlPageHierarchy() throws Exception {
    WikiPage page = makePage("PageOne");
    makePages("PageOne.ChildOne", "PageTwo");

    addLinkTo(page, "PageTwo", "SymPage");

    submitRequest("root", "type:pages");

    assertResponseIsXML();
    assertResponseContains(
        "<name>PageOne</name>", "<name>PageTwo</name>", "<name>ChildOne</name>"
    );
    assertResponseDoesNotContain("SymPage");
}

public void testGetDataAsXml() throws Exception {
    makePageWithContent("TestPageOne", "test page");

    submitRequest("TestPageOne", "type:data");

    assertResponseIsXML();
    assertResponseContains("test page", "<Test");
}
```

Mô hình **XÂY DỰNG – VẬN HÀNH – KIỂM TRA (BUILD-OPERATE-CHECK)** được thể hiện rõ ràng qua cấu trúc của các bài kiểm thử này. Mỗi bài kiểm thử được chia thành ba phần tách bạch: phần đầu xây dựng dữ liệu kiểm thử, phần thứ hai thao tác trên dữ liệu kiểm thử đó, và phần thứ ba kiểm tra xem thao tác ấy có cho ra kết quả mong đợi hay không.

Lưu ý rằng phần lớn các chi tiết phiền toái đã bị loại bỏ. Các bài kiểm thử đi thẳng vào trọng tâm và chỉ sử dụng những kiểu dữ liệu cùng hàm mà chúng thực sự cần. Bất kỳ ai đọc các bài kiểm thử này đều có thể nhanh chóng hiểu chúng đang làm gì mà không bị đánh lạc hướng hay choáng ngợp bởi những chi tiết không liên quan.

### Ngôn ngữ kiểm thử chuyên biệt theo miền (Domain-Specific Testing Language)

Các bài kiểm thử trong Listing 9-2 minh họa kỹ thuật xây dựng một ngôn ngữ chuyên biệt theo miền (Domain-Specific Language) cho các bài kiểm thử của bạn. Thay vì gọi trực tiếp các API mà lập trình viên dùng để thao tác với hệ thống, chúng ta xây dựng một tập hợp các hàm và tiện ích bọc lấy các API đó, giúp việc viết bài kiểm thử trở nên thuận tiện và dễ đọc hơn. Những hàm và tiện ích này tạo thành một API chuyên biệt dành riêng cho các bài kiểm thử. Chúng chính là một *ngôn ngữ kiểm thử* mà lập trình viên dùng để hỗ trợ bản thân khi viết kiểm thử và giúp những người đọc lại các bài kiểm thử đó về sau.

API kiểm thử này không được thiết kế sẵn từ đầu; thay vào đó, nó tiến hóa dần từ quá trình liên tục tái cấu trúc mã kiểm thử khi mã bắt đầu bị vẩn đục bởi quá nhiều chi tiết gây rối. Cũng giống như bạn vừa thấy tôi tái cấu trúc Listing 9-1 thành Listing 9-2, các lập trình viên có kỷ luật sẽ luôn tái cấu trúc mã kiểm thử của mình thành những dạng ngắn gọn và giàu tính biểu đạt hơn.

### Tiêu chuẩn kép (A Dual Standard)

Ở một khía cạnh nào đó, nhóm phát triển mà tôi nhắc đến ở đầu chương cũng có phần đúng. Mã nằm bên trong API kiểm thử có một bộ tiêu chuẩn kỹ thuật khác với mã sản phẩm. Nó vẫn phải đơn giản, súc tích và giàu tính biểu đạt, nhưng không nhất thiết phải đạt hiệu năng cao như mã sản phẩm. Xét cho cùng, nó chạy trong môi trường kiểm thử chứ không phải môi trường production, và hai môi trường này có những yêu cầu rất khác nhau.

Hãy xem xét bài kiểm thử trong Listing 9-3. Tôi viết bài kiểm thử này như một phần của hệ thống điều khiển môi trường mà tôi đang xây dựng nguyên mẫu (prototype). Không cần đi sâu vào chi tiết, bạn có thể thấy bài kiểm thử này kiểm tra xem báo động nhiệt độ thấp, bộ sưởi và quạt gió có đều được bật lên khi nhiệt độ “quá lạnh” hay không.

**Listing 9-3**\
**EnvironmentControllerTest.java**

```java
@Test
public void turnOnLoTempAlarmAtThreashold() throws Exception {
    hw.setTemp(WAY_TOO_COLD);
    controller.tic();
    assertTrue(hw.heaterState());
    assertTrue(hw.blowerState());
    assertFalse(hw.coolerState());
    assertFalse(hw.hiTempAlarm());
    assertTrue(hw.loTempAlarm());
}
```

Tất nhiên, vẫn còn khá nhiều chi tiết ở đây. Chẳng hạn, hàm `tic` kia dùng để làm gì? Thực tế, tôi không muốn bạn phải bận tâm về điều đó khi đọc bài kiểm thử này. Tôi chỉ muốn bạn tập trung vào việc liệu bạn có đồng ý rằng trạng thái cuối cùng của hệ thống là hợp lý khi nhiệt độ “quá lạnh” hay không.

Hãy để ý rằng khi đọc bài kiểm thử này, mắt bạn phải đảo qua đảo lại giữa tên trạng thái đang kiểm tra và chiều đúng/sai của trạng thái đó. Bạn nhìn thấy `heaterState`, rồi mắt lại phải liếc sang trái để xem `assertTrue`. Bạn nhìn thấy `coolerState` và mắt lại phải dò sang trái để thấy `assertFalse`. Điều này vừa tẻ nhạt vừa dễ gây nhầm lẫn, khiến bài kiểm thử khó đọc.

Tôi đã cải thiện đáng kể khả năng đọc của bài kiểm thử này bằng cách chuyển đổi nó thành Listing 9-4.

**Listing 9-4**\
**EnvironmentControllerTest.java (refactored)**

```java
@Test
public void turnOnLoTempAlarmAtThreshold() throws Exception {
    wayTooCold();
    assertEquals("HBchL", hw.getState());
}
```

Tất nhiên tôi đã ẩn đi chi tiết của hàm `tic` bằng cách tạo ra hàm `wayTooCold`. Nhưng điểm đáng chú ý ở đây là chuỗi ký tự kỳ lạ trong `assertEquals`. Chữ in hoa nghĩa là “bật”, chữ thường nghĩa là “tắt”, và các chữ cái luôn đứng theo thứ tự cố định: `{heater, blower, cooler, hi-temp-alarm, lo-temp-alarm}`.

Dù cách làm này gần như chạm ranh giới vi phạm quy tắc tránh ánh xạ ngầm trong đầu (*mental mapping*), nó lại tỏ ra rất phù hợp trong trường hợp này. Hãy để ý rằng một khi đã nắm được quy ước, mắt bạn chỉ cần lướt qua chuỗi đó là có thể diễn giải kết quả ngay lập tức. Việc đọc bài kiểm thử gần như trở thành một niềm vui. Chỉ cần nhìn vào Listing 9-5 để thấy các bài kiểm thử này dễ hiểu đến nhường nào.

**Listing 9-5**\
**EnvironmentControllerTest.java (bigger selection)**

```java
@Test
public void turnOnCoolerAndBlowerIfTooHot() throws Exception {
    tooHot();
    assertEquals("hBChl", hw.getState());
}

@Test
public void turnOnHeaterAndBlowerIfTooCold() throws Exception {
    tooCold();
    assertEquals("HBchl", hw.getState());
}

@Test
public void turnOnHiTempAlarmAtThreshold() throws Exception {
    wayTooHot();
    assertEquals("hBCHl", hw.getState());
}

@Test
public void turnOnLoTempAlarmAtThreshold() throws Exception {
    wayTooCold();
    assertEquals("HBchL", hw.getState());
}
```

Hàm `getState` được trình bày trong Listing 9-6. Lưu ý rằng đoạn mã này không tối ưu về hiệu năng. Để đạt hiệu năng tốt hơn, lẽ ra tôi nên dùng `StringBuffer`.

**Listing 9-6**\
**MockControlHardware.java**

```java
public String getState() {
    String state = "";
    state += heater ? "H" : "h";
    state += blower ? "B" : "b";
    state += cooler ? "C" : "c";
    state += hiTempAlarm ? "H" : "h";
    state += loTempAlarm ? "L" : "l";
    return state;
}
```

`StringBuffer` trông hơi rườm rà. Ngay cả trong mã sản phẩm, tôi cũng sẽ tránh dùng chúng nếu chi phí rất nhỏ; và bạn có thể lập luận rằng chi phí của đoạn mã trong Listing 9-6 là không đáng kể. Tuy nhiên, ứng dụng này rõ ràng là một hệ thống nhúng thời gian thực, nơi tài nguyên tính toán và bộ nhớ có khả năng bị giới hạn rất chặt. Ngược lại, môi trường kiểm thử gần như không bị ràng buộc như vậy.

Đó chính là bản chất của tiêu chuẩn kép. Có những việc bạn sẽ không bao giờ làm trong môi trường production nhưng lại hoàn toàn ổn trong môi trường kiểm thử. Thông thường chúng liên quan đến vấn đề bộ nhớ hoặc hiệu suất CPU. Nhưng chúng **không bao giờ** liên quan đến vấn đề sự sạch sẽ của mã.

## Một câu lệnh Assert cho mỗi bài kiểm thử (One Assert per Test)

Có một trường phái tư tưởng cho rằng mỗi hàm kiểm thử trong JUnit chỉ nên có một và chỉ một câu lệnh `assert`. Quy tắc này nghe có vẻ khắt khe, nhưng lợi ích của nó có thể thấy rõ trong Listing 9-5: các bài kiểm thử đó đưa ra một kết luận duy nhất, nhanh gọn và dễ hiểu.

Thế còn Listing 9-2 thì sao? Có vẻ thật khiên cưỡng nếu cố gộp việc kiểm tra đầu ra là XML với việc kiểm tra nó chứa các chuỗi con nhất định thành một `assert` duy nhất. Tuy nhiên, chúng ta có thể tách bài kiểm thử đó thành hai bài kiểm thử riêng biệt, mỗi bài có câu lệnh `assert` riêng, như trong Listing 9-7.

**Listing 9-7**\
**SerializedPageResponderTest.java (Single Assert)**

```java
public void testGetPageHierarchyAsXml() throws Exception {
    givenPages("PageOne", "PageOne.ChildOne", "PageTwo");
    whenRequestIsIssued("root", "type:pages");
    thenResponseShouldBeXML();
}

public void testGetPageHierarchyHasRightTags() throws Exception {
    givenPages("PageOne", "PageOne.ChildOne", "PageTwo");
    whenRequestIsIssued("root", "type:pages");
    thenResponseShouldContain(
        "<name>PageOne</name>", "<name>PageTwo</name>", "<name>ChildOne</name>"
    );
}
```

Lưu ý rằng tôi đã đổi tên các hàm theo quy ước phổ biến `given-when-then` (*cho trước – khi – thì*). Điều này làm cho các bài kiểm thử thậm chí còn dễ đọc hơn. Đáng tiếc là việc tách nhỏ như vậy lại dẫn đến khá nhiều mã trùng lặp.

Chúng ta có thể loại bỏ sự trùng lặp này bằng cách áp dụng mẫu thiết kế **TEMPLATE METHOD**, đặt các phần `given`/`when` vào lớp cơ sở và các phần `then` vào các lớp con khác nhau. Hoặc chúng ta có thể tạo một lớp kiểm thử hoàn toàn riêng biệt, đặt các phần `given` và `when` trong hàm `@Before`, và phần `then` trong từng hàm `@Test`. Nhưng làm như vậy lại có vẻ quá cồng kềnh cho một vấn đề nhỏ. Cuối cùng, tôi vẫn thích dùng nhiều câu lệnh `assert` như trong Listing 9-2 hơn.

Tôi cho rằng quy tắc một `assert` duy nhất là một hướng dẫn tốt. Tôi thường cố gắng tạo ra một ngôn ngữ kiểm thử chuyên biệt theo miền hỗ trợ quy tắc này, như trong Listing 9-5. Tuy vậy, tôi không ngại đặt nhiều hơn một `assert` trong một bài kiểm thử. Điều tốt nhất chúng ta có thể đúc kết là: số lượng câu lệnh `assert` trong một bài kiểm thử nên được giữ ở mức tối thiểu.

### Một khái niệm duy nhất cho mỗi bài kiểm thử (Single Concept per Test)

Có lẽ một quy tắc tốt hơn nữa là chúng ta chỉ nên kiểm thử **một khái niệm duy nhất** trong mỗi hàm kiểm thử. Chúng ta không muốn những hàm kiểm thử dài lê thê kiểm tra hết thứ lặt vặt này đến thứ lặt vặt khác. Listing 9-8 là một ví dụ về kiểu kiểm thử như vậy. Bài kiểm thử này nên được tách thành ba bài kiểm thử độc lập vì nó đang kiểm tra ba điều hoàn toàn độc lập. Việc gộp tất cả vào cùng một hàm buộc người đọc phải tự suy luận xem tại sao từng đoạn lại ở đó và đoạn đó đang kiểm tra điều gì.

**Listing 9-8**

```java
/**
 * Miscellaneous tests for the addMonths() method.
 */
public void testAddMonths() {
    SerialDate d1 = SerialDate.createInstance(31, 5, 2004);

    SerialDate d2 = SerialDate.addMonths(1, d1);
    assertEquals(30, d2.getDayOfMonth());
    assertEquals(6, d2.getMonth());
    assertEquals(2004, d2.getYYYY());

    SerialDate d3 = SerialDate.addMonths(2, d1);
    assertEquals(31, d3.getDayOfMonth());
    assertEquals(7, d3.getMonth());
    assertEquals(2004, d3.getYYYY());

    SerialDate d4 = SerialDate.addMonths(1, SerialDate.addMonths(1, d1));
    assertEquals(30, d4.getDayOfMonth());
    assertEquals(7, d4.getMonth());
    assertEquals(2004, d4.getYYYY());
}
```

Ba hàm kiểm thử lẽ ra nên được tách ra như sau:

* Với ngày cuối cùng của một tháng có 31 ngày (như tháng 5):
  1. Khi cộng thêm một tháng sao cho ngày cuối cùng của tháng đích là ngày 30 (như tháng 6), kết quả phải là ngày 30 của tháng đó, không phải ngày 31.
  2. Khi cộng thêm hai tháng vào ngày đó sao cho tháng cuối cùng có 31 ngày, kết quả phải là ngày 31.
* Với ngày cuối cùng của một tháng có 30 ngày (như tháng 6):
  1. Khi cộng thêm một tháng sao cho ngày cuối cùng của tháng đích có 31 ngày, kết quả phải là ngày 30, không phải ngày 31.

Khi phát biểu rõ ràng như vậy, bạn có thể thấy có một quy tắc tổng quát ẩn đằng sau các bài kiểm thử rời rạc này: khi tăng tháng lên, ngày không được vượt quá ngày cuối cùng của tháng mới. Điều này cũng ngụ ý rằng tăng một tháng từ ngày 28 tháng 2 phải cho ra ngày 28 tháng 3. Bài kiểm thử đó đang bị thiếu và sẽ là một bài kiểm thử rất hữu ích cần bổ sung.

Như vậy, vấn đề của Listing 9-8 không nằm ở việc có nhiều câu lệnh `assert` trong mỗi phần, mà nằm ở chỗ có nhiều hơn một khái niệm đang được kiểm thử trong cùng một hàm. Vì thế, quy tắc tốt nhất có lẽ là: hãy giảm thiểu số lượng câu lệnh `assert` cho mỗi khái niệm và chỉ kiểm thử **một khái niệm duy nhất** trong mỗi hàm kiểm thử.

## F.I.R.S.T.

Các bài kiểm thử sạch tuân theo năm quy tắc khác ghép lại thành từ viết tắt ở trên:

* **Fast (Nhanh):** Bài kiểm thử phải nhanh. Chúng cần chạy thật nhanh. Khi các bài kiểm thử chạy chậm, bạn sẽ ngại chạy chúng thường xuyên. Nếu không chạy thường xuyên, bạn sẽ không phát hiện ra vấn đề đủ sớm để sửa một cách dễ dàng. Bạn cũng sẽ không cảm thấy thoải mái khi dọn dẹp mã nguồn. Cuối cùng, mã nguồn sẽ bắt đầu mục nát.
* **Independent (Độc lập):** Các bài kiểm thử không được phụ thuộc lẫn nhau. Một bài kiểm thử không nên thiết lập điều kiện cho bài kiểm thử tiếp theo. Bạn phải có thể chạy riêng từng bài kiểm thử độc lập và chạy chúng theo bất kỳ thứ tự nào bạn muốn. Khi các bài kiểm thử phụ thuộc nhau, bài đầu tiên thất bại sẽ kéo theo hàng loạt thất bại dây chuyền phía sau, gây khó khăn cho việc chẩn đoán và che khuất các lỗi thực sự phía sau.
* **Repeatable (Có thể lặp lại):** Các bài kiểm thử phải có thể chạy lặp lại trong mọi môi trường. Bạn phải có thể chạy chúng trong môi trường production, trong môi trường QA, và ngay trên chiếc laptop của mình khi đang ngồi tàu về nhà mà không có kết nối mạng. Nếu các bài kiểm thử không thể lặp lại trong mọi môi trường, bạn sẽ luôn có cái cớ biện minh cho việc chúng thất bại. Bạn cũng sẽ rơi vào cảnh không thể chạy kiểm thử khi một môi trường nào đó không sẵn sàng.
* **Self-Validating (Tự xác thực):** Các bài kiểm thử phải trả về kết quả boolean: đạt hoặc không đạt (pass hoặc fail). Bạn không nên phải đọc qua tệp nhật ký (log file) để đoán xem bài kiểm thử có đạt hay không. Bạn không nên phải so sánh thủ công hai tệp văn bản khác nhau để biết kết quả. Nếu các bài kiểm thử không tự xác thực, việc đánh giá thất bại có thể trở nên chủ quan và mỗi lần chạy kiểm thử sẽ tốn rất nhiều thời gian kiểm tra thủ công.
* **Timely (Kịp thời):** Các bài kiểm thử cần được viết đúng thời điểm. Bài kiểm thử đơn vị phải được viết *ngay trước* đoạn mã sản phẩm giúp nó chạy đạt. Nếu viết kiểm thử sau khi đã viết mã sản phẩm, bạn có thể sẽ thấy mã sản phẩm rất khó kiểm thử. Bạn có thể tự nhủ rằng một số đoạn mã quá khó để kiểm thử, và bạn cũng có thể đã không thiết kế mã sản phẩm theo hướng dễ kiểm thử ngay từ đầu.

## Kết luận

Chúng ta mới chỉ chạm đến bề mặt của chủ đề này. Thực sự, tôi nghĩ người ta có thể viết hẳn cả một cuốn sách về kiểm thử sạch. Các bài kiểm thử quan trọng đối với sức khỏe của dự án không kém gì mã sản phẩm — thậm chí còn quan trọng hơn, bởi chúng bảo vệ và nâng cao tính linh hoạt, khả năng bảo trì và khả năng tái sử dụng của mã sản phẩm. Vì vậy, hãy luôn giữ cho các bài kiểm thử của bạn sạch sẽ. Hãy trau chuốt để chúng giàu tính biểu đạt và súc tích. Hãy xây dựng các API kiểm thử đóng vai trò như một ngôn ngữ chuyên biệt theo miền để giúp việc viết kiểm thử trở nên dễ dàng hơn.

Nếu bạn để các bài kiểm thử mục nát, mã nguồn của bạn rồi cũng sẽ mục nát theo. Hãy giữ cho các bài kiểm thử luôn sạch.

## Tài liệu tham khảo

* **[RSpec]**: *RSpec: Behavior Driven Development for Ruby Programmers*, Aslak Hellesøy, David Chelimsky, Pragmatic Bookshelf, 2008.
* **[GOF]**: *Design Patterns: Elements of Reusable Object Oriented Software*, Gamma et al., Addison-Wesley, 1996.
