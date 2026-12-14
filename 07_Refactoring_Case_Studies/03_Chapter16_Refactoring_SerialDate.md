# CHƯƠNG 16: TÁI CẤU TRÚC SERIALDATE (REFACTORING SERIALDATE)

Nếu bạn truy cập vào địa chỉ http://www.jfree.org/jcommon/index.php, bạn sẽ tìm thấy thư viện JCommon. Nằm sâu bên trong thư viện đó có một package tên là `org.jfree.date`. Trong package này có một lớp tên là `SerialDate`. Chúng ta sẽ cùng khám phá lớp đó.

Tác giả của `SerialDate` là David Gilbert. David rõ ràng là một lập trình viên dày dạn kinh nghiệm và có năng lực. Như chúng ta sẽ thấy, ông thể hiện mức độ chuyên nghiệp và tính kỷ luật đáng kể trong mã nguồn của mình. Xét trên mọi phương diện, đây là "mã tốt". Và tôi chuẩn bị xé nát nó ra từng mảnh.

Đây không phải là một hành động ác ý. Tôi cũng không nghĩ mình giỏi hơn David đến mức có quyền phán xét mã nguồn của ông. Thực tế là nếu bạn tìm đọc một vài đoạn mã của tôi, tôi chắc chắn bạn cũng có thể tìm ra hàng tá điểm để phàn nàn.

Không, đây không phải là hành động cay nghiệt hay ngạo mạn. Những gì tôi sắp làm đơn thuần chỉ là một buổi đánh giá chuyên môn (professional review). Đó là việc mà tất cả chúng ta đều nên cảm thấy thoải mái khi thực hiện, và cũng là điều chúng ta nên hoan nghênh khi người khác thực hiện đối với mã của mình. Chỉ thông qua những phê bình thẳng thắn như thế này, chúng ta mới có thể học hỏi. Bác sĩ làm điều đó. Phi công làm điều đó. Luật sư làm điều đó. Và các lập trình viên chúng ta cũng cần học cách làm điều đó.

Một điều nữa về David Gilbert: David không chỉ là một lập trình viên giỏi. Ông còn có lòng dũng cảm và thiện chí khi chia sẻ miễn phí mã nguồn của mình cho cả cộng đồng. Ông công khai nó ra trước mắt mọi người, sẵn sàng đón nhận việc sử dụng cũng như sự soi xét từ công chúng. Đó là một việc làm rất đáng trân trọng!

`SerialDate` (Listing B-1, trang 349) là một lớp biểu diễn ngày tháng (date) trong Java. Tại sao lại cần một lớp biểu diễn ngày tháng khi Java vốn đã có `java.util.Date`, `java.util.Calendar` và nhiều lớp khác? Tác giả đã viết lớp này để giải quyết một nỗi bức xúc mà chính tôi cũng thường xuyên gặp phải. Phần chú thích trong Javadoc mở đầu của ông (dòng 67) giải thích điều đó rất rõ. Chúng ta có thể tranh luận thêm về ý định của ông, nhưng tôi chắc chắn đã từng phải đối mặt với vấn đề này, và tôi hoàn toàn hoan nghênh một lớp chuyên xử lý về ngày tháng thay vì thời gian.

## Trước tiên, hãy làm cho nó hoạt động (First, Make It Work)

Có sẵn một số bài kiểm thử đơn vị (unit tests) trong một lớp tên là `SerialDateTests` (Listing B-2, trang 366). Tất cả các bài kiểm thử này đều vượt qua. Thật không may, chỉ cần xem qua một lượt cũng thấy chúng không kiểm thử mọi thứ [T1]. Ví dụ, thực hiện tìm kiếm "Find Usages" đối với phương thức `MonthCodeToQuarter` (dòng 334) cho thấy nó không hề được gọi ở đâu cả [F4]. Do đó, các bài kiểm thử đơn vị không hề kiểm thử phương thức này.

Vì vậy, tôi đã chạy Clover để xem bộ kiểm thử đơn vị bao phủ những phần nào và bỏ sót những phần nào. Clover báo cáo rằng các bài kiểm thử đơn vị chỉ thực thi 91 trên tổng số 185 câu lệnh có thể thực thi trong `SerialDate` (~50%) [T2]. Bản đồ độ bao phủ (coverage map) trông chẳng khác nào một tấm chăn chắp vá, với từng mảng lớn mã nguồn chưa từng được thực thi nằm rải rác khắp lớp.

Mục tiêu của tôi là hiểu thấu đáo đồng thời tái cấu trúc lớp này. Tôi không thể làm điều đó nếu không có độ bao phủ kiểm thử cao hơn nhiều. Thế nên tôi đã tự viết một bộ kiểm thử đơn vị hoàn toàn độc lập của riêng mình (Listing B-4, trang 374).

Khi đọc qua các bài kiểm thử này, bạn sẽ thấy khá nhiều đoạn bị comment lại. Những bài kiểm thử đó đã không vượt qua. Chúng thể hiện những hành vi mà tôi cho rằng `SerialDate` đáng ra phải có. Vì vậy, trong quá trình tái cấu trúc `SerialDate`, tôi cũng sẽ xử lý để các bài kiểm thử này đều vượt qua.

Ngay cả khi một số bài kiểm thử vẫn đang bị comment lại, Clover báo cáo rằng bộ kiểm thử đơn vị mới đã thực thi 170 (92%) trên tổng số 185 câu lệnh có thể thực thi. Con số này khá ổn, và tôi nghĩ chúng ta sẽ có thể nâng nó lên cao hơn nữa.

Một vài bài kiểm thử bị comment đầu tiên (dòng 23–63) phần nào xuất phát từ sự chủ quan của tôi. Chương trình vốn không được thiết kế để vượt qua những bài kiểm thử này, nhưng hành vi đó có vẻ là hiển nhiên [G2] đối với tôi. Tôi không rõ ban đầu tại sao phương thức `testWeekdayCodeToString` lại được viết, nhưng một khi nó đã tồn tại thì có vẻ hiển nhiên là nó không nên phân biệt chữ hoa chữ thường. Viết những bài kiểm thử này rất đơn giản [T3]. Làm cho chúng vượt qua còn dễ hơn nữa: tôi chỉ cần sửa dòng 259 và dòng 263 sang dùng `equalsIgnoreCase`.

Tôi vẫn giữ nguyên trạng thái comment cho hai bài kiểm thử ở dòng 32 và dòng 45 vì tôi không chắc các từ viết tắt `"tues"` và `"thurs"` có nên được hỗ trợ hay không.

Hai bài kiểm thử ở dòng 153 và dòng 154 không vượt qua. Rõ ràng là chúng phải vượt qua [G2]. Chúng ta có thể dễ dàng sửa lỗi này — cũng như các bài kiểm thử từ dòng 163 đến dòng 213 — bằng cách thực hiện các thay đổi sau đây trong hàm `stringToMonthCode`:

```java
457  if ((result < 1) || (result > 12)) {
         result = -1;
458      for (int i = 0; i < monthNames.length; i++) {
459          if (s.equalsIgnoreCase(shortMonthNames[i])) {
460              result = i + 1;
461              break;
462          }
463          if (s.equalsIgnoreCase(monthNames[i])) {
464              result = i + 1;
465              break;
466          }
467      }
468  }
```

Bài kiểm thử bị comment ở dòng 318 phơi bày một lỗi trong phương thức `getFollowingDayOfWeek` (dòng 672). Ngày 25 tháng 12 năm 2004 là Thứ Bảy. Thứ Bảy kế tiếp phải là ngày 1 tháng 1 năm 2005. Tuy nhiên, khi chạy kiểm thử, ta thấy `getFollowingDayOfWeek` lại trả về chính ngày 25 tháng 12 là Thứ Bảy đứng sau ngày 25 tháng 12. Rõ ràng điều này là sai [G3],[T1]. Ta thấy nguyên nhân nằm ở dòng 685. Đây là một lỗi điều kiện biên kinh điển [T5]. Dòng đó phải được viết như sau:

```java
685  if (baseDOW >= targetWeekday) {
```

Thật thú vị khi nhận thấy hàm này từng là mục tiêu của một lần sửa lỗi trước đó. Lịch sử thay đổi (dòng 43) cho thấy nhiều "lỗi" đã từng được sửa trong `getPreviousDayOfWeek`, `getFollowingDayOfWeek`, và `getNearestDayOfWeek` [T6].

Bài kiểm thử đơn vị `testGetNearestDayOfWeek` (dòng 329) — dùng để kiểm thử phương thức `getNearestDayOfWeek` (dòng 705) — ban đầu không hề dài và vét cạn như hiện tại. Tôi đã bổ sung rất nhiều trường hợp kiểm thử cho nó vì các trường hợp ban đầu của tôi không vượt qua hết [T6]. Bạn có thể nhận ra quy luật thất bại khi nhìn vào những trường hợp kiểm thử đang bị comment. Quy luật đó nói lên rất nhiều điều [T7]: nó cho thấy thuật toán bị sai mỗi khi ngày gần nhất nằm ở tương lai. Rõ ràng tồn tại một dạng lỗi điều kiện biên nào đó [T5].

Quy luật độ bao phủ kiểm thử do Clover báo cáo cũng rất đáng chú ý [T8]. Dòng 719 không bao giờ được thực thi! Điều này có nghĩa là câu lệnh `if` ở dòng 718 luôn luôn sai (`false`). Quả đúng như vậy, nhìn vào mã nguồn ta thấy điều này chắc chắn phải xảy ra: biến `adjust` luôn luôn âm nên không thể nào lớn hơn hoặc bằng 4 được. Do đó, thuật toán này đơn giản là sai.

Thuật toán đúng được trình bày dưới đây:

```java
int delta = targetDOW - base.getDayOfWeek();
int positiveDelta = delta + 7;
int adjust = positiveDelta % 7;
if (adjust > 3)
    adjust -= 7;

return SerialDate.addDays(adjust, base);
```

Cuối cùng, hai bài kiểm thử ở dòng 417 và dòng 429 có thể vượt qua chỉ bằng cách ném ra một `IllegalArgumentException` thay vì trả về một chuỗi thông báo lỗi từ `weekInMonthToString` và `relativeToString`.

Với những thay đổi này, toàn bộ các bài kiểm thử đơn vị đều vượt qua, và tôi tin rằng `SerialDate` lúc này đã hoạt động đúng. Giờ là lúc làm cho nó trở nên "đúng đắn" hơn.

## Sau đó, hãy làm cho nó đúng đắn (Then Make It Right)

Chúng ta sẽ đi từ đầu đến cuối lớp `SerialDate`, vừa đi vừa cải thiện nó. Dù bạn không nhìn thấy điều này trong phần thảo luận, tôi vẫn chạy toàn bộ các bài kiểm thử đơn vị của JCommon — bao gồm cả bộ kiểm thử đơn vị đã cải tiến của tôi cho `SerialDate` — sau mỗi thay đổi mình thực hiện. Do đó, bạn hãy yên tâm rằng mọi thay đổi xuất hiện ở đây đều hoạt động tốt trên toàn bộ JCommon.

Bắt đầu từ dòng 1, ta thấy hàng loạt chú thích chứa thông tin giấy phép, bản quyền, tác giả và lịch sử thay đổi. Tôi thừa nhận có những vấn đề pháp lý nhất định cần được tuân thủ, nên phần bản quyền và giấy phép phải được giữ lại. Mặt khác, lịch sử thay đổi là tàn dư từ thập niên 1960. Ngày nay chúng ta đã có các công cụ quản lý mã nguồn làm việc đó thay cho mình. Phần lịch sử này nên bị xóa bỏ [C1].

Danh sách `import` bắt đầu từ dòng 61 có thể rút gọn bằng cách dùng `java.text.*` và `java.util.*` [J1].

Tôi hơi nhăn mặt trước phần định dạng HTML bên trong Javadoc (dòng 67). Một tệp mã nguồn chứa nhiều hơn một ngôn ngữ luôn khiến tôi thấy bất an. Đoạn chú thích này chứa tới *bốn* ngôn ngữ: Java, tiếng Anh, Javadoc và HTML [G1]. Khi dùng nhiều ngôn ngữ cùng lúc như vậy, rất khó để mọi thứ gọn gàng, mạch lạc. Chẳng hạn, cách căn chỉnh đẹp mắt ở dòng 71 và dòng 72 sẽ bị mất khi Javadoc được sinh ra, nhưng thử hỏi có ai muốn nhìn thấy `<ul>` và `<li>` trong mã nguồn đâu? Một chiến lược tốt hơn có thể là chỉ bọc toàn bộ chú thích trong thẻ `<pre>` để cách trình bày hiện có trong mã nguồn được giữ nguyên khi xuất ra Javadoc.[^1]

Dòng 86 là khai báo lớp. Tại sao lớp này lại có tên là `SerialDate`? Ý nghĩa của từ "serial" ở đây là gì? Có phải vì lớp này kế thừa từ `Serializable` không? Nghe có vẻ không hợp lý lắm.

Tôi sẽ không để bạn phải đoán nữa. Tôi biết lý do (hoặc ít nhất tôi nghĩ mình biết lý do) từ "serial" được sử dụng. Manh mối nằm ở hai hằng số `SERIAL_LOWER_BOUND` và `SERIAL_UPPER_BOUND` tại dòng 98 và dòng 101. Một manh mối rõ ràng hơn nữa nằm trong đoạn chú thích bắt đầu ở dòng 830. Lớp này có tên là `SerialDate` vì nó được cài đặt dựa trên một "số sê-ri" ("serial number"), thực chất là số ngày tính từ ngày 30 tháng 12 năm 1899.

Tôi thấy có hai vấn đề với điều này. Thứ nhất, thuật ngữ "serial number" không thực sự chính xác. Nghe có vẻ hơi bắt bẻ, nhưng cách biểu diễn này giống một độ lệch tương đối (relative offset) hơn là số sê-ri. Thuật ngữ "serial number" gắn với mã định danh sản phẩm hơn là ngày tháng. Vì vậy, tôi không thấy cái tên này có tính mô tả tốt [N1]. Một thuật ngữ mang tính mô tả hơn có thể là "ordinal" (số thứ tự).

Vấn đề thứ hai nghiêm trọng hơn nhiều. Cái tên `SerialDate` ngụ ý về chi tiết cài đặt. Đây là một lớp trừu tượng (abstract class). Không có lý do gì để ám chỉ bất cứ điều gì về cách cài đặt cả. Thực tế, có lý do rất chính đáng để che giấu phần cài đặt đi! Vì vậy tôi thấy tên này đang ở sai mức độ trừu tượng [N2]. Theo quan điểm của tôi, tên của lớp này đơn giản nên là `Date`.

Tiếc là trong thư viện Java đã có quá nhiều lớp mang tên `Date`, nên đây có lẽ không phải lựa chọn tốt nhất. Vì lớp này hoàn toàn xoay quanh ngày (days) thay vì thời gian (time), tôi đã cân nhắc đặt tên là `Day`, nhưng cái tên này cũng được dùng rất nhiều ở nơi khác. Cuối cùng, tôi chọn `DayDate` như giải pháp dung hòa tốt nhất.

Từ đây trở đi trong phần thảo luận này, tôi sẽ sử dụng tên gọi `DayDate`. Bạn hãy lưu ý rằng các đoạn mã gốc trong phần Phụ lục vẫn giữ tên là `SerialDate`.

Tôi hiểu tại sao `DayDate` kế thừa từ `Comparable` và `Serializable`. Nhưng tại sao nó lại kế thừa từ `MonthConstants`? Lớp `MonthConstants` (Listing B-3, trang 372) chỉ là một tập hợp các hằng số `static final` định nghĩa các tháng. Việc kế thừa từ các lớp chứa hằng số là một mẹo cũ mà lập trình viên Java từng dùng để tránh phải viết những biểu thức kiểu `MonthConstants.January`, nhưng đó là một ý tưởng tồi [J2]. `MonthConstants` thực sự nên là một `enum`.

```java
public abstract class DayDate implements Comparable,
                                         Serializable {
  public static enum Month {
    JANUARY(1),
    FEBRUARY(2),
    MARCH(3),
    APRIL(4),
    MAY(5),
    JUNE(6),
    JULY(7),
    AUGUST(8),
    SEPTEMBER(9),
    OCTOBER(10),
    NOVEMBER(11),
    DECEMBER(12);

    Month(int index) {
      this.index = index;
    }

    public static Month make(int monthIndex) {
      for (Month m : Month.values()) {
        if (m.index == monthIndex)
          return m;
      }
      throw new IllegalArgumentException("Invalid month index " + monthIndex);
    }
    public final int index;
  }
```

Việc đổi `MonthConstants` sang `enum` này kéo theo khá nhiều thay đổi trong lớp `DayDate` và tất cả các nơi sử dụng nó. Tôi mất một giờ để thực hiện toàn bộ các thay đổi đó. Tuy nhiên, mọi hàm trước đây nhận một `int` đại diện cho tháng giờ đây đều nhận một giá trị kiểu `Month`. Điều này đồng nghĩa ta có thể loại bỏ phương thức `isValidMonthCode` (dòng 326) cùng toàn bộ phần kiểm tra lỗi mã tháng như đoạn trong `monthCodeToQuarter` (dòng 356) [G5].

Tiếp theo là dòng 91, `serialVersionUID`. Biến này dùng để kiểm soát bộ tuần tự hóa (serializer). Nếu ta thay đổi nó, bất kỳ đối tượng `DayDate` nào được ghi lại bởi phiên bản phần mềm cũ hơn sẽ không còn đọc được nữa và gây ra ngoại lệ `InvalidClassException`. Nếu bạn không khai báo biến `serialVersionUID`, trình biên dịch sẽ tự động sinh ra một giá trị cho bạn, và nó sẽ thay đổi mỗi khi bạn chỉnh sửa mô-đun. Tôi biết mọi tài liệu đều khuyến nghị kiểm soát thủ công biến này, nhưng đối với tôi việc kiểm soát tuần tự hóa tự động lại an toàn hơn nhiều [G4]. Xét cho cùng, tôi thà gỡ lỗi một ngoại lệ `InvalidClassException` còn hơn là xử lý những hành vi kỳ quặc phát sinh khi tôi lỡ quên cập nhật `serialVersionUID`.[^2] Vì thế tôi sẽ xóa biến này đi — ít nhất là vào lúc này.

Tôi thấy chú thích ở dòng 93 là dư thừa. Những chú thích dư thừa chỉ là nơi tích tụ sự dối trá và thông tin sai lệch [C2]. Nên tôi sẽ xóa nó cùng những chú thích tương tự.

Các chú thích ở dòng 97 và dòng 100 nói về số sê-ri, điều mà tôi đã bàn ở trên [C1]. Hai biến mà chúng mô tả là ngày sớm nhất và muộn nhất mà `DayDate` có thể biểu diễn. Điều này có thể được diễn đạt rõ ràng hơn một chút [N1]:

```java
public static final int EARLIEST_DATE_ORDINAL = 2;     // 1/1/1900
public static final int LATEST_DATE_ORDINAL = 2958465; // 12/31/9999
```

Tôi không rõ tại sao `EARLIEST_DATE_ORDINAL` lại là 2 thay vì 0. Có một gợi ý trong chú thích ở dòng 829 cho thấy điều này liên quan đến cách biểu diễn ngày tháng trong Microsoft Excel. Một lời giải thích sâu sắc hơn nhiều nằm trong lớp dẫn xuất của `DayDate` tên là `SpreadsheetDate` (Listing B-5, trang 382). Đoạn chú thích ở dòng 71 mô tả vấn đề này rất rõ.

Vấn đề tôi thấy ở đây là chi tiết này dường như chỉ liên quan đến phần cài đặt của `SpreadsheetDate` chứ chẳng ăn nhập gì với `DayDate`. Từ đó tôi kết luận rằng `EARLIEST_DATE_ORDINAL` và `LATEST_DATE_ORDINAL` thực chất không thuộc về `DayDate` mà nên được chuyển sang `SpreadsheetDate` [G6].

Quả thực, khi tìm kiếm trong toàn bộ mã nguồn, hai biến này chỉ được sử dụng bên trong `SpreadsheetDate`. Không có gì trong `DayDate`, hay trong bất kỳ lớp nào khác của framework JCommon, sử dụng chúng. Do đó, tôi sẽ chuyển chúng xuống `SpreadsheetDate`.

Hai biến tiếp theo, `MINIMUM_YEAR_SUPPORTED` và `MAXIMUM_YEAR_SUPPORTED` (dòng 104 và dòng 107), lại tạo ra một tình thế tiến thoái lưỡng nan. Có vẻ rõ ràng rằng nếu `DayDate` là một lớp trừu tượng không hề hé lộ chi tiết cài đặt, thì nó không nên cho ta biết năm tối thiểu hay tối đa là bao nhiêu. Một lần nữa, tôi rất muốn đẩy hai biến này xuống `SpreadsheetDate` [G6]. Tuy nhiên, một lượt tìm nhanh các nơi sử dụng hai biến này cho thấy có một lớp khác dùng chúng: `RelativeDayOfWeekRule` (Listing B-6, trang 390). Ta thấy cách sử dụng đó tại dòng 177 và dòng 178 trong hàm `getDate`, nơi chúng được dùng để kiểm tra xem đối số truyền vào `getDate` có phải là một năm hợp lệ hay không. Tình thế tiến thoái lưỡng nan ở đây là một đối tượng sử dụng lớp trừu tượng lại cần biết thông tin về phần cài đặt của nó.

Điều chúng ta cần làm là cung cấp thông tin này mà không làm ô nhiễm chính `DayDate`. Thông thường, ta sẽ lấy thông tin cài đặt từ một thực thể (instance) của lớp dẫn xuất. Thế nhưng hàm `getDate` không được truyền vào một thực thể `DayDate`. Tuy vậy, nó lại *trả về* một thực thể như vậy, nghĩa là ở đâu đó nó chắc chắn phải tự khởi tạo thực thể đó. Từ dòng 187 đến dòng 205 hé lộ manh mối: thực thể `DayDate` được tạo ra bởi một trong ba hàm `getPreviousDayOfWeek`, `getNearestDayOfWeek`, hoặc `getFollowingDayOfWeek`. Nhìn lại mã nguồn của `DayDate`, ta thấy các hàm này (dòng 638–724) đều trả về một ngày được tạo bởi `addDays` (dòng 571), hàm này lại gọi `createInstance` (dòng 808), và `createInstance` thì khởi tạo một `SpreadsheetDate`! [G7]

Việc lớp cơ sở (base class) biết về các lớp dẫn xuất của nó nói chung là một ý tưởng tồi. Để khắc phục điều này, chúng ta nên áp dụng mẫu thiết kế ABSTRACT FACTORY[^3] và tạo ra một `DayDateFactory`. Factory này sẽ tạo ra các thực thể `DayDate` mà ta cần, đồng thời có thể trả lời các câu hỏi liên quan đến phần cài đặt, chẳng hạn như năm tối thiểu và năm tối đa.

```java
public abstract class DayDateFactory {
  private static DayDateFactory factory = new SpreadsheetDateFactory();
  public static void setInstance(DayDateFactory factory) {
    DayDateFactory.factory = factory;
  }

  protected abstract DayDate _makeDate(int ordinal);
  protected abstract DayDate _makeDate(int day, DayDate.Month month, int year);
  protected abstract DayDate _makeDate(int day, int month, int year);
  protected abstract DayDate _makeDate(java.util.Date date);
  protected abstract int _getMinimumYear();
  protected abstract int _getMaximumYear();

  public static DayDate makeDate(int ordinal) {
    return factory._makeDate(ordinal);
  }

  public static DayDate makeDate(int day, DayDate.Month month, int year) {
    return factory._makeDate(day, month, year);
  }

  public static DayDate makeDate(int day, int month, int year) {
    return factory._makeDate(day, month, year);
  }

  public static DayDate makeDate(java.util.Date date) {
    return factory._makeDate(date);
  }

  public static int getMinimumYear() {
    return factory._getMinimumYear();
  }

  public static int getMaximumYear() {
    return factory._getMaximumYear();
  }
}
```

Lớp factory này thay thế các phương thức `createInstance` bằng các phương thức `makeDate`, giúp cải thiện tên gọi khá nhiều [N1]. Mặc định nó dùng `SpreadsheetDateFactory`, nhưng có thể được thay đổi bất cứ lúc nào để sử dụng một factory khác. Các phương thức `static` ủy quyền sang các phương thức trừu tượng ở trên là sự kết hợp giữa các mẫu SINGLETON,[^4] DECORATOR,[^5] và ABSTRACT FACTORY mà tôi thấy rất hữu ích.

Lớp `SpreadsheetDateFactory` trông như sau:

```java
public class SpreadsheetDateFactory extends DayDateFactory {
  public DayDate _makeDate(int ordinal) {
    return new SpreadsheetDate(ordinal);
  }

  public DayDate _makeDate(int day, DayDate.Month month, int year) {
    return new SpreadsheetDate(day, month, year);
  }

  public DayDate _makeDate(int day, int month, int year) {
    return new SpreadsheetDate(day, month, year);
  }

  public DayDate _makeDate(Date date) {
    final GregorianCalendar calendar = new GregorianCalendar();
    calendar.setTime(date);
    return new SpreadsheetDate(
      calendar.get(Calendar.DATE),
      DayDate.Month.make(calendar.get(Calendar.MONTH) + 1),
      calendar.get(Calendar.YEAR));
  }

  protected int _getMinimumYear() {
    return SpreadsheetDate.MINIMUM_YEAR_SUPPORTED;
  }

  protected int _getMaximumYear() {
    return SpreadsheetDate.MAXIMUM_YEAR_SUPPORTED;
  }
}
```

Như bạn có thể thấy, tôi đã chuyển hai biến `MINIMUM_YEAR_SUPPORTED` và `MAXIMUM_YEAR_SUPPORTED` vào trong `SpreadsheetDate`, đúng nơi chúng thuộc về [G6].

Vấn đề tiếp theo trong `DayDate` là các hằng số đại diện cho các ngày trong tuần bắt đầu ở dòng 109. Chúng thực sự nên là một `enum` khác [J3]. Chúng ta đã thấy khuôn mẫu này trước đó rồi nên tôi sẽ không lặp lại ở đây; bạn sẽ thấy nó trong các đoạn mã cuối cùng.

Tiếp đến, ta gặp một loạt bảng tra cứu bắt đầu với `LAST_DAY_OF_MONTH` tại dòng 140. Vấn đề đầu tiên của tôi với các bảng này là các chú thích mô tả chúng đều dư thừa [C3]. Bản thân tên của chúng đã đủ rõ nghĩa rồi. Vì vậy tôi sẽ xóa các chú thích đó.

Cũng không có lý do chính đáng nào để bảng này không được đặt là `private` [G8], vì đã có sẵn hàm tĩnh `lastDayOfMonth` cung cấp cùng dữ liệu đó.

Bảng tiếp theo, `AGGREGATE_DAYS_TO_END_OF_MONTH`, hơi bí ẩn hơn một chút vì nó không hề được dùng ở bất kỳ đâu trong framework JCommon [G9]. Vì vậy tôi đã xóa nó.

Điều tương tự cũng đúng với `LEAP_YEAR_AGGREGATE_DAYS_TO_END_OF_MONTH`.

Bảng kế tiếp, `AGGREGATE_DAYS_TO_END_OF_PRECEDING_MONTH`, chỉ được dùng trong `SpreadsheetDate` (dòng 434 và dòng 473). Điều này đặt ra câu hỏi liệu có nên chuyển nó sang `SpreadsheetDate` hay không. Lập luận để giữ nguyên là bảng này không phụ thuộc vào bất kỳ cài đặt cụ thể nào [G6]. Mặt khác, trên thực tế không tồn tại bản cài đặt nào khác ngoài `SpreadsheetDate`, do đó bảng này nên được đặt gần nơi sử dụng nó [G10].

Điều giúp tôi dứt khoát quyết định là để đảm bảo tính nhất quán [G11], ta sẽ phải đặt bảng đó là `private` rồi công khai nó qua một hàm kiểu như `julianDateOfLastDayOfMonth`. Dường như chẳng ai cần một hàm như vậy cả. Hơn nữa, bảng này có thể dễ dàng được chuyển ngược lại `DayDate` nếu về sau có một lớp cài đặt mới của `DayDate` cần tới nó. Vậy nên tôi đã chuyển nó đi.

Điều tương tự cũng áp dụng cho bảng `LEAP_YEAR_AGGREGATE_DAYS_TO_END_OF_MONTH`.

Tiếp theo, ta thấy ba nhóm hằng số có thể chuyển thành `enum` (dòng 162–205). Nhóm đầu tiên chọn một tuần cụ thể trong tháng. Tôi chuyển nó thành một `enum` tên là `WeekInMonth`.

```java
public enum WeekInMonth {
  FIRST(1), SECOND(2), THIRD(3), FOURTH(4), LAST(0);
  public final int index;

  WeekInMonth(int index) {
    this.index = index;
  }
}
```

Nhóm hằng số thứ hai (dòng 177–187) hơi khó hiểu hơn một chút. Các hằng số `INCLUDE_NONE`, `INCLUDE_FIRST`, `INCLUDE_SECOND` và `INCLUDE_BOTH` được dùng để chỉ ra liệu các mốc ngày đầu mút của một khoảng có được tính vào khoảng đó hay không. Trong toán học, khái niệm này được gọi bằng các thuật ngữ "khoảng mở" ("open interval"), "khoảng nửa mở" ("half-open interval") và "khoảng đóng" ("closed interval"). Tôi cho rằng dùng thuật ngữ toán học sẽ rõ ràng hơn [N3], nên tôi đổi nó thành một `enum` tên là `DateInterval` với các giá trị `CLOSED`, `CLOSED_LEFT`, `CLOSED_RIGHT` và `OPEN`.

Nhóm hằng số thứ ba (dòng 18–205) mô tả xem việc tìm kiếm một thứ cụ thể trong tuần nên trả về ngày trước đó, ngày kế tiếp hay ngày gần nhất. Đặt tên cho khái niệm này quả thực không dễ chút nào. Cuối cùng, tôi chọn tên `WeekdayRange` với các giá trị `LAST`, `NEXT` và `NEAREST`.

Có thể bạn không đồng tình với những cái tên tôi đã chọn. Chúng có nghĩa đối với tôi, nhưng biết đâu lại không hợp lý với bạn. Điểm mấu chốt là giờ đây chúng đã ở một dạng thức rất dễ thay đổi [J3]. Chúng không còn được truyền dưới dạng số nguyên nữa, mà được truyền dưới dạng ký hiệu có kiểu rõ ràng. Tôi có thể dùng chức năng đổi tên ("change name") của IDE để thay đổi tên hoặc kiểu của chúng mà không phải lo lắng mình bỏ sót một số `-1` hay `2` nào đó trong mã nguồn, hay để sót một tham số kiểu `int` mô tả mập mờ.

Trường `description` ở dòng 208 dường như không được ai sử dụng. Tôi đã xóa nó cùng với các phương thức getter và setter của nó [G9].

Tôi cũng xóa luôn hàm tạo mặc định rỗng ở dòng 213 [G12]. Trình biên dịch sẽ tự động sinh nó cho chúng ta.

Ta có thể bỏ qua phương thức `isValidWeekdayCode` (dòng 216–238) vì ta đã xóa nó khi tạo enum `Day`.

Điều này đưa ta đến với phương thức `stringToWeekdayCode` (dòng 242–270). Những đoạn Javadoc không bổ sung thêm gì nhiều so với chữ ký phương thức chỉ làm rối mã nguồn [C3],[G12]. Giá trị duy nhất mà đoạn Javadoc này mang lại là phần mô tả giá trị trả về `-1`. Tuy nhiên, vì ta đã chuyển sang dùng enum `Day`, chú thích đó thực ra đã bị sai [C2]. Phương thức này giờ đây ném ra `IllegalArgumentException`. Vì vậy tôi đã xóa đoạn Javadoc đó.

Tôi cũng xóa toàn bộ các từ khóa `final` trong tham số và khai báo biến cục bộ. Theo những gì tôi thấy, chúng không mang lại giá trị thực sự nào mà chỉ gây thêm sự rườm rà [G12]. Việc loại bỏ `final` đi ngược lại một số quan điểm phổ biến. Chẳng hạn, Robert Simmons[^6] khuyến nghị mạnh mẽ rằng hãy "... rải `final` khắp mã nguồn của bạn." Rõ ràng tôi không đồng ý. Tôi nghĩ có một vài trường hợp dùng `final` rất hợp lý, chẳng hạn như các hằng số `final`, nhưng ngoài những trường hợp đó ra thì từ khóa này mang lại rất ít lợi ích mà lại tạo ra nhiều nhiễu. Có lẽ tôi cảm thấy như vậy là bởi những loại lỗi mà `final` có thể bắt được thì vốn đã bị các bài kiểm thử đơn vị của tôi phát hiện rồi.

Tôi không thích hai câu lệnh `if` trùng lặp [G5] bên trong vòng lặp `for` (dòng 259 và dòng 263), nên tôi gộp chúng lại thành một câu lệnh `if` duy nhất dùng toán tử `||`. Tôi cũng dùng enum `Day` để điều khiển vòng lặp `for` và chỉnh sửa thêm một vài chi tiết nhỏ về mặt trình bày.

Tôi chợt nhận ra phương thức này thực chất không thuộc về `DayDate`. Nó thực sự là hàm `parse` của `Day`. Vì vậy tôi chuyển nó vào trong enum `Day`. Tuy nhiên, điều đó làm cho enum `Day` trở nên khá lớn. Vì khái niệm `Day` không phụ thuộc vào `DayDate`, tôi đã tách enum `Day` ra khỏi lớp `DayDate` thành một tệp mã nguồn riêng [G13].

Tôi cũng chuyển hàm kế tiếp, `weekdayCodeToString` (dòng 272–286), vào trong enum `Day` và đổi tên nó thành `toString`.

```java
public enum Day {
  MONDAY(Calendar.MONDAY),
  TUESDAY(Calendar.TUESDAY),
  WEDNESDAY(Calendar.WEDNESDAY),
  THURSDAY(Calendar.THURSDAY),
  FRIDAY(Calendar.FRIDAY),
  SATURDAY(Calendar.SATURDAY),
  SUNDAY(Calendar.SUNDAY);

  public final int index;
  private static DateFormatSymbols dateSymbols = new DateFormatSymbols();

  Day(int day) {
    index = day;
  }

  public static Day make(int index) throws IllegalArgumentException {
    for (Day d : Day.values())
      if (d.index == index)
        return d;
    throw new IllegalArgumentException(
      String.format("Illegal day index: %d.", index));
  }

  public static Day parse(String s) throws IllegalArgumentException {
    String[] shortWeekdayNames =
      dateSymbols.getShortWeekdays();
    String[] weekDayNames =
      dateSymbols.getWeekdays();

    s = s.trim();
    for (Day day : Day.values()) {
      if (s.equalsIgnoreCase(shortWeekdayNames[day.index]) ||
          s.equalsIgnoreCase(weekDayNames[day.index])) {
        return day;
      }
    }
    throw new IllegalArgumentException(
      String.format("%s is not a valid weekday string", s));
  }

  public String toString() {
    return dateSymbols.getWeekdays()[index];
  }
}
```

Có hai hàm `getMonths` (dòng 288–316). Hàm thứ nhất gọi hàm thứ hai. Hàm thứ hai không bao giờ được gọi bởi bất kỳ ai khác ngoài hàm thứ nhất. Do đó, tôi gộp cả hai thành một và đơn giản hóa chúng đi rất nhiều [G9],[G12],[F4]. Cuối cùng, tôi đổi tên hàm để nó tự mô tả rõ hơn một chút [N1].

```java
public static String[] getMonthNames() {
  return dateFormatSymbols.getMonths();
}
```

Hàm `isValidMonthCode` (dòng 326–346) đã trở nên thừa thãi nhờ enum `Month`, nên tôi xóa nó [G9].

Hàm `monthCodeToQuarter` (dòng 356–375) có mùi FEATURE ENVY (ghen tị tính năng)[^7] [G14] và rõ ràng nên nằm trong enum `Month` dưới dạng một phương thức tên là `quarter`. Vì vậy tôi đã thay thế nó:

```java
public int quarter() {
  return 1 + (index-1)/3;
}
```

Điều này làm cho enum `Month` đủ lớn để đứng thành một lớp riêng. Do đó tôi đã tách nó ra khỏi `DayDate` để nhất quán với enum `Day` [G11],[G13].

Hai phương thức tiếp theo cùng có tên `monthCodeToString` (dòng 377–426). Một lần nữa, ta lại thấy kiểu một phương thức gọi bản sao của nó kèm theo một tham số cờ (flag). Truyền một cờ làm đối số cho hàm thường là một ý tưởng tồi, đặc biệt khi cờ đó chỉ đơn thuần dùng để chọn định dạng đầu ra [G15]. Tôi đã đổi tên, đơn giản hóa, cấu trúc lại các hàm này và chuyển chúng vào trong enum `Month` [N1],[N3],[C3],[G14].

```java
public String toString() {
  return dateFormatSymbols.getMonths()[index - 1];
}

public String toShortString() {
  return dateFormatSymbols.getShortMonths()[index - 1];
}
```

Phương thức tiếp theo là `stringToMonthCode` (dòng 428–472). Tôi đổi tên nó, chuyển vào trong enum `Month` và đơn giản hóa nó [N1],[N3],[C3],[G14],[G12].

```java
public static Month parse(String s) {
  s = s.trim();
  for (Month m : Month.values())
    if (m.matches(s))
      return m;

  try {
    return make(Integer.parseInt(s));
  }
  catch (NumberFormatException e) {}
  throw new IllegalArgumentException("Invalid month " + s);
}

private boolean matches(String s) {
  return s.equalsIgnoreCase(toString()) ||
         s.equalsIgnoreCase(toShortString());
}
```

Phương thức `isLeapYear` (dòng 495–517) có thể được viết sao cho giàu tính biểu đạt hơn một chút [G16].

```java
public static boolean isLeapYear(int year) {
  boolean fourth = year % 4 == 0;
  boolean hundredth = year % 100 == 0;
  boolean fourHundredth = year % 400 == 0;
  return fourth && (!hundredth || fourHundredth);
}
```

Hàm tiếp theo, `leapYearCount` (dòng 519–536), thực chất không thuộc về `DayDate`. Không có nơi nào gọi nó ngoài hai phương thức trong `SpreadsheetDate`. Vì vậy tôi đẩy nó xuống lớp con [G6].

Hàm `lastDayOfMonth` (dòng 538–560) sử dụng mảng `LAST_DAY_OF_MONTH`. Mảng này thực sự thuộc về enum `Month` [G17], nên tôi chuyển nó vào đó. Tôi cũng đơn giản hóa hàm này và làm cho nó giàu tính biểu đạt hơn [G16].

```java
public static int lastDayOfMonth(Month month, int year) {
  if (month == Month.FEBRUARY && isLeapYear(year))
    return month.lastDay() + 1;
  else
    return month.lastDay();
}
```

Giờ mọi thứ bắt đầu trở nên thú vị hơn một chút. Hàm tiếp theo là `addDays` (dòng 562–576). Trước hết, vì hàm này thao tác trên các biến của `DayDate`, nó không nên là `static` [G18]. Do đó tôi chuyển nó thành một phương thức thực thể (instance method). Thứ hai, nó gọi hàm `toSerial`. Hàm này nên được đổi tên thành `toOrdinal` [N1]. Cuối cùng, phương thức này có thể được đơn giản hóa.

```java
public DayDate addDays(int days) {
  return DayDateFactory.makeDate(toOrdinal() + days);
}
```

Điều tương tự cũng đúng với `addMonths` (dòng 578–602). Nó nên là một phương thức thực thể [G18]. Thuật toán có phần phức tạp, nên tôi đã dùng kỹ thuật EXPLAINING TEMPORARY VARIABLES (biến tạm giải thích)[^8] [G19] để làm nó sáng tỏ hơn. Tôi cũng đổi tên phương thức `getYYYY` thành `getYear` [N1].

```java
public DayDate addMonths(int months) {
  int thisMonthAsOrdinal = 12 * getYear() + getMonth().index - 1;
  int resultMonthAsOrdinal = thisMonthAsOrdinal + months;
  int resultYear = resultMonthAsOrdinal / 12;
  Month resultMonth = Month.make(resultMonthAsOrdinal % 12 + 1);

  int lastDayOfResultMonth = lastDayOfMonth(resultMonth, resultYear);
  int resultDay = Math.min(getDayOfMonth(), lastDayOfResultMonth);
  return DayDateFactory.makeDate(resultDay, resultMonth, resultYear);
}
```

Hàm `addYears` (dòng 604–626) không có gì bất ngờ so với hai hàm kia.

```java
public DayDate plusYears(int years) {
  int resultYear = getYear() + years;
  int lastDayOfMonthInResultYear = lastDayOfMonth(getMonth(), resultYear);
  int resultDay = Math.min(getDayOfMonth(), lastDayOfMonthInResultYear);
  return DayDateFactory.makeDate(resultDay, getMonth(), resultYear);
}
```

Có một điều hơi lấn cấn trong đầu tôi khi chuyển các phương thức này từ `static` sang phương thức thực thể. Liệu biểu thức `date.addDays(5)` có thể hiện rõ ràng rằng đối tượng `date` không bị thay đổi và một thực thể `DayDate` mới được trả về không? Hay nó lại gây hiểu lầm rằng ta đang cộng thêm năm ngày vào chính đối tượng `date` đó? Bạn có thể nghĩ đây chẳng phải vấn đề lớn, nhưng một đoạn mã trông như dưới đây có thể cực kỳ dễ gây nhầm lẫn [G20]:

```java
DayDate date = DateFactory.makeDate(5, Month.DECEMBER, 1952);
date.addDays(7); // bump date by one week.
```

Ai đó đọc đoạn mã này rất có thể sẽ mặc nhiên tin rằng `addDays` đang sửa đổi đối tượng `date`. Do vậy ta cần một cái tên xóa bỏ sự nhập nhằng này [N4]. Thế nên tôi đã đổi tên chúng thành `plusDays` và `plusMonths`. Đối với tôi, ý định của phương thức được diễn đạt rất tự nhiên qua câu lệnh:

```java
DayDate date = oldDate.plusDays(5);
```

trong khi dòng dưới đây nghe không đủ trôi chảy để người đọc dễ dàng tin rằng đối tượng `date` bị biến đổi:

```java
date.plusDays(5);
```

Các thuật toán tiếp tục trở nên thú vị hơn. `getPreviousDayOfWeek` (dòng 628–660) chạy đúng nhưng hơi phức tạp. Sau khi suy ngẫm một chút về điều thực sự đang diễn ra [G21], tôi đã có thể đơn giản hóa nó và dùng kỹ thuật EXPLAINING TEMPORARY VARIABLES [G19] để làm nó rõ ràng hơn. Tôi cũng đổi nó từ phương thức `static` sang phương thức thực thể [G18], đồng thời loại bỏ phương thức thực thể bị trùng lặp [G5] (dòng 997–1008).

```java
public DayDate getPreviousDayOfWeek(Day targetDayOfWeek) {
  int offsetToTarget = targetDayOfWeek.index - getDayOfWeek().index;
  if (offsetToTarget >= 0)
    offsetToTarget -= 7;
  return plusDays(offsetToTarget);
}
```

Phân tích và kết quả hoàn toàn tương tự cũng áp dụng cho `getFollowingDayOfWeek` (dòng 662–693).

```java
public DayDate getFollowingDayOfWeek(Day targetDayOfWeek) {
  int offsetToTarget = targetDayOfWeek.index - getDayOfWeek().index;
  if (offsetToTarget <= 0)
    offsetToTarget += 7;
  return plusDays(offsetToTarget);
}
```

Hàm kế tiếp là `getNearestDayOfWeek` (dòng 695–726), hàm mà ta đã sửa lỗi ở trang 270. Tuy nhiên, những thay đổi tôi làm khi đó không nhất quán với khuôn mẫu hiện tại của hai hàm vừa rồi [G11]. Vì vậy tôi điều chỉnh lại cho nhất quán và dùng thêm một vài EXPLAINING TEMPORARY VARIABLES [G19] để làm rõ thuật toán.

```java
public DayDate getNearestDayOfWeek(final Day targetDay) {
  int offsetToThisWeeksTarget = targetDay.index - getDayOfWeek().index;
  int offsetToFutureTarget = (offsetToThisWeeksTarget + 7) % 7;
  int offsetToPreviousTarget = offsetToFutureTarget - 7;

  if (offsetToFutureTarget > 3)
    return plusDays(offsetToPreviousTarget);
  else
    return plusDays(offsetToFutureTarget);
}
```

Phương thức `getEndOfCurrentMonth` (dòng 728–740) hơi kỳ lạ ở chỗ nó là một phương thức thực thể nhưng lại ghen tị [G14] với chính lớp của mình khi nhận vào một tham số `DayDate`. Tôi biến nó thành một phương thức thực thể đúng nghĩa và làm rõ thêm vài cái tên.

```java
public DayDate getEndOfMonth() {
  Month month = getMonth();
  int year = getYear();
  int lastDay = lastDayOfMonth(month, year);
  return DayDateFactory.makeDate(lastDay, month, year);
}
```

Việc tái cấu trúc `weekInMonthToString` (dòng 742–761) hóa ra lại cực kỳ thú vị. Dùng các công cụ tái cấu trúc của IDE, đầu tiên tôi chuyển phương thức này sang enum `WeekInMonth` mà tôi đã tạo ở trang 275. Sau đó tôi đổi tên phương thức thành `toString`. Kế tiếp, tôi chuyển nó từ phương thức `static` thành phương thức thực thể. Tất cả các bài kiểm thử vẫn vượt qua. (Bạn có đoán được tôi đang định làm gì tiếp theo không?)

Tiếp theo, tôi xóa hẳn phương thức đó đi! Năm câu lệnh `assert` bị lỗi (dòng 411–415, Listing B-4, trang 374). Tôi sửa các dòng này sang sử dụng tên các hằng số enum (`FIRST`, `SECOND`, ...). Toàn bộ bài kiểm thử lại vượt qua. Bạn có thấy tại sao không? Và bạn có thấy tại sao từng bước trên lại cần thiết không? Công cụ tái cấu trúc đã đảm bảo rằng mọi nơi gọi `weekInMonthToString` trước đây giờ đều chuyển sang gọi `toString` trên hằng số của `WeekInMonth`, bởi vì mọi hằng số enum đều cài đặt sẵn `toString` để trả về chính tên của chúng...

Tiếc thay, tôi đã hơi quá "thông minh". Chuỗi tái cấu trúc tuyệt đẹp kia thanh thoát là thế, nhưng cuối cùng tôi mới nhận ra rằng những nơi duy nhất gọi hàm này lại chính là các bài kiểm thử mà tôi vừa sửa, thế nên tôi xóa luôn các bài kiểm thử đó.

Bị lừa một lần thì lỗi ở người, bị lừa lần hai thì lỗi ở mình! Vậy nên sau khi xác định rằng không có ai ngoài các bài kiểm thử gọi `relativeToString` (dòng 765–781), tôi đơn giản xóa luôn hàm đó cùng các bài kiểm thử của nó.

Cuối cùng chúng ta cũng đi tới các phương thức trừu tượng của lớp trừu tượng này. Và phương thức đầu tiên hoàn toàn xứng đáng là trừu tượng: `toSerial` (dòng 838–844). Ở trang 279 tôi đã đổi tên nó thành `toOrdinal`. Khi nhìn lại nó trong ngữ cảnh này, tôi quyết định nên đổi tên thành `getOrdinalDay`.

Phương thức trừu tượng kế tiếp là `toDate` (dòng 838–844). Nó chuyển đổi một `DayDate` thành `java.util.Date`. Tại sao phương thức này lại là trừu tượng? Nếu xem phần cài đặt của nó trong `SpreadsheetDate` (dòng 198–207, Listing B-5, trang 382), ta thấy nó không hề phụ thuộc vào bất cứ điều gì trong phần cài đặt của lớp đó [G6]. Vì vậy tôi đẩy nó lên lớp cha.

Các phương thức `getYYYY`, `getMonth` và `getDayOfMonth` đều được đặt trừu tượng rất hợp lý. Tuy nhiên, phương thức `getDayOfWeek` lại là một phương thức khác nên được kéo lên từ `SpreadsheetDate` vì nó không phụ thuộc vào thứ gì mà `DayDate` không có [G6]. Hay thực ra là có?

Nếu nhìn kỹ (dòng 247, Listing B-5, trang 382), bạn sẽ thấy thuật toán này phụ thuộc ngầm vào gốc của số ngày thứ tự (nói cách khác là thứ trong tuần của ngày 0). Vậy nên dù hàm này không có phụ thuộc vật lý nào ngăn cản việc đưa lên `DayDate`, nó lại có một phụ thuộc logic.

Những phụ thuộc logic kiểu này luôn làm tôi thấy khó chịu [G22]. Nếu một thứ gì đó phụ thuộc về mặt logic vào phần cài đặt, thì về mặt vật lý nó cũng nên thể hiện sự phụ thuộc đó. Ngoài ra, đối với tôi, bản thân thuật toán hoàn toàn có thể tổng quát hóa sao cho chỉ một phần nhỏ hơn nhiều phải phụ thuộc vào phần cài đặt [G6].

Vì thế tôi đã tạo một phương thức trừu tượng trong `DayDate` tên là `getDayOfWeekForOrdinalZero` và cài đặt nó trong `SpreadsheetDate` để trả về `Day.SATURDAY`. Sau đó tôi đưa phương thức `getDayOfWeek` lên `DayDate` và sửa nó để gọi `getOrdinalDay` và `getDayOfWeekForOrdinalZero`.

```java
public Day getDayOfWeek() {
  Day startingDay = getDayOfWeekForOrdinalZero();
  int startingOffset = startingDay.index - Day.SUNDAY.index;
  return Day.make((getOrdinalDay() + startingOffset) % 7 + 1);
}
```

Nói thêm một chút, hãy nhìn kỹ đoạn chú thích từ dòng 895 đến dòng 899. Sự lặp lại này có thực sự cần thiết không? Như thường lệ, tôi đã xóa đoạn chú thích này cùng tất cả những đoạn tương tự khác.

Phương thức tiếp theo là `compare` (dòng 902–913). Một lần nữa, phương thức này được khai báo trừu tượng một cách không phù hợp [G6], nên tôi kéo phần cài đặt lên `DayDate`. Ngoài ra, cái tên của nó không truyền tải đủ ý nghĩa [N1]. Phương thức này thực chất trả về hiệu số ngày tính từ đối số truyền vào. Vì vậy tôi đổi tên nó thành `daysSince`. Tôi cũng nhận thấy chưa có bài kiểm thử nào cho phương thức này, nên tôi đã viết bổ sung.

Sáu hàm tiếp theo (dòng 915–980) đều là các phương thức trừu tượng mà đáng ra phải được cài đặt ngay trong `DayDate`. Do đó tôi kéo tất cả chúng từ `SpreadsheetDate` lên.

Hàm cuối cùng, `isInRange` (dòng 982–995), cũng cần được kéo lên và tái cấu trúc. Câu lệnh `switch` ở đó khá xấu xí [G23] và có thể được thay thế bằng cách chuyển các nhánh `case` vào trong enum `DateInterval`.

```java
public enum DateInterval {
  OPEN {
    public boolean isIn(int d, int left, int right) {
      return d > left && d < right;
    }
  },
  CLOSED_LEFT {
    public boolean isIn(int d, int left, int right) {
      return d >= left && d < right;
    }
  },
  CLOSED_RIGHT {
    public boolean isIn(int d, int left, int right) {
      return d > left && d <= right;
    }
  },
  CLOSED {
    public boolean isIn(int d, int left, int right) {
      return d >= left && d <= right;
    }
  };

  public abstract boolean isIn(int d, int left, int right);
}

public boolean isInRange(DayDate d1, DayDate d2, DateInterval interval) {
  int left = Math.min(d1.getOrdinalDay(), d2.getOrdinalDay());
  int right = Math.max(d1.getOrdinalDay(), d2.getOrdinalDay());
  return interval.isIn(getOrdinalDay(), left, right);
}
```

Thế là chúng ta đã đi đến cuối lớp `DayDate`. Giờ hãy rà soát lại toàn bộ lớp thêm một lượt nữa để xem dòng chảy của mã nguồn đã mượt mà chưa.

Đầu tiên, đoạn chú thích mở đầu đã lỗi thời từ lâu, nên tôi rút ngắn và cải thiện nó [C2].

Tiếp theo, tôi tách toàn bộ các enum còn lại ra thành các tệp riêng [G12].

Kế tiếp, tôi chuyển biến tĩnh (`dateFormatSymbols`) cùng ba phương thức tĩnh (`getMonthNames`, `isLeapYear`, `lastDayOfMonth`) sang một lớp mới tên là `DateUtil` [G6].

Tôi đưa các phương thức trừu tượng lên đầu lớp, đúng vị trí của chúng [G24].

Tôi đổi `Month.make` thành `Month.fromInt` [N1] và làm tương tự cho tất cả các enum khác. Tôi cũng tạo thêm phương thức truy cập `toInt()` cho mọi enum và đặt trường `index` thành `private`.

Có một sự trùng lặp khá thú vị [G5] giữa `plusYears` và `plusMonths` mà tôi đã loại bỏ được bằng cách trích xuất ra một phương thức mới tên là `correctLastDayOfMonth`, khiến cả ba phương thức đều rõ ràng hơn nhiều.

Tôi loại bỏ con số ma thuật `1` [G25], thay nó bằng `Month.JANUARY.toInt()` hoặc `Day.SUNDAY.toInt()` tùy ngữ cảnh. Tôi dành thêm một chút thời gian cho `SpreadsheetDate`, dọn dẹp lại các thuật toán cho gọn gàng hơn. Kết quả cuối cùng nằm từ Listing B-7 (trang 394) đến Listing B-16 (trang 405).

Điều thú vị là độ bao phủ mã nguồn (code coverage) trong `DayDate` lại *giảm* xuống còn 84,9%! Điều này không phải vì ít chức năng được kiểm thử hơn; đúng hơn là vì lớp này đã thu gọn đi quá nhiều đến mức vài dòng chưa được bao phủ nay chiếm tỷ trọng lớn hơn. `DayDate` giờ chỉ còn 45 trên tổng số 53 câu lệnh thực thi được kiểm thử bao phủ. Những dòng chưa được bao phủ đều quá tầm thường đến mức không đáng phải viết kiểm thử.

## Kết luận (Conclusion)

Vậy là một lần nữa chúng ta đã tuân thủ Quy tắc Hướng đạo sinh (Boy Scout Rule): trả lại mã nguồn sạch sẽ hơn một chút so với lúc ta nhận nó. Quá trình này tốn một ít thời gian, nhưng hoàn toàn xứng đáng. Độ bao phủ kiểm thử được nâng cao, một số lỗi đã được sửa, mã nguồn trở nên sáng rõ và gọn gàng hơn. Hy vọng rằng người tiếp theo đọc đến đoạn mã này sẽ thấy dễ làm việc với nó hơn so với chúng ta trước đây. Và có lẽ người đó cũng sẽ còn có thể làm sạch nó hơn nữa so với những gì ta vừa làm.

## Tài liệu tham khảo (Bibliography)

- **[GOF]**: *Design Patterns: Elements of Reusable Object Oriented Software*, Gamma et al., Addison-Wesley, 1996.
- **[Simmons04]**: *Hardcore Java*, Robert Simmons, Jr., O’Reilly, 2004.
- **[Refactoring]**: *Refactoring: Improving the Design of Existing Code*, Martin Fowler et al., Addison-Wesley, 1999.
- **[Beck97]**: *Smalltalk Best Practice Patterns*, Kent Beck, Prentice Hall, 1997.

---

[^1]: Một giải pháp thậm chí còn tốt hơn lẽ ra là Javadoc trình bày toàn bộ chú thích ở dạng định dạng sẵn (preformatted), để chú thích xuất hiện giống hệt nhau cả trong mã nguồn lẫn trong tài liệu.
[^2]: Một số người phản biện bản thảo này đã không đồng tình với quyết định đó. Họ cho rằng trong một framework mã nguồn mở, tốt hơn hết là kiểm soát thủ công `serialVersionUID` để những thay đổi nhỏ trong phần mềm không làm các đối tượng ngày đã tuần tự hóa trước đó bị lỗi. Đây là một lập luận xác đáng. Tuy nhiên, ít ra thì lỗi xảy ra — dù bất tiện — vẫn có nguyên nhân rõ ràng. Ngược lại, nếu tác giả của lớp quên cập nhật ID này, kiểu lỗi xảy ra sẽ không xác định và rất có thể diễn ra âm thầm. Tôi nghĩ bài học thực sự của câu chuyện này là bạn không nên kỳ vọng việc giải tuần tự hóa (deserialize) xuyên suốt các phiên bản khác nhau.
[^3]: [GOF].
[^4]: Sđd. (*Ibid.* — [GOF]).
[^5]: Sđd. (*Ibid.* — [GOF]).
[^6]: [Simmons04], tr. 73.
[^7]: [Refactoring].
[^8]: [Beck97].
