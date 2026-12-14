# CHƯƠNG 15: BÊN TRONG JUNIT (JUNIT INTERNALS)

JUnit là một trong những framework Java nổi tiếng nhất. Xét về mặt một framework, JUnit đơn giản trong ý tưởng, chuẩn xác trong định nghĩa và tinh tế trong cách cài đặt. Nhưng mã nguồn bên trong nó thực sự trông như thế nào? Trong chương này, chúng ta sẽ cùng đánh giá và phê bình một ví dụ được trích ra từ chính framework JUnit.

---

## Framework JUnit (The JUnit Framework)

JUnit có rất nhiều tác giả đóng góp, nhưng nó bắt đầu từ chuyến bay tới Atlanta của Kent Beck và Erich Gamma. Kent muốn học Java, còn Erich muốn tìm hiểu về framework kiểm thử trên Smalltalk của Kent. *"Còn điều gì tự nhiên hơn đối với hai gã mọt máy tính trong không gian chật hẹp hơn là mở laptop ra và bắt đầu viết code?"*[^1] Sau ba giờ làm việc trên độ cao hàng nghìn mét, họ đã viết xong phần nền tảng của JUnit.

Module mà chúng ta sẽ xem xét là một đoạn mã khéo léo giúp chỉ ra các lỗi so sánh chuỗi. Module này có tên là `ComparisonCompactor`. Khi nhận vào hai chuỗi khác nhau, chẳng hạn `ABCDE` và `ABXDE`, nó sẽ làm nổi bật điểm khác biệt bằng cách tạo ra một chuỗi như `<...B[X]D...>`.

Tôi có thể giải thích kỹ hơn nữa, nhưng chính các test case mới làm tốt công việc đó nhất. Vì vậy, hãy xem **Listing 15-1** và bạn sẽ hiểu sâu sắc các yêu cầu của module này. Nhân tiện, hãy thử đánh giá cấu trúc của các bài test đó. Liệu chúng có thể đơn giản hơn hay rõ ràng hơn không?

### Listing 15-1: `ComparisonCompactorTest.java`

```java
package junit.tests.framework;

import junit.framework.ComparisonCompactor;
import junit.framework.TestCase;

public class ComparisonCompactorTest extends TestCase {

  public void testMessage() {
    String failure= new ComparisonCompactor(0, "b", "c").compact("a");
    assertTrue("a expected:<[b]> but was:<[c]>".equals(failure));
  }

  public void testStartSame() {
    String failure= new ComparisonCompactor(1, "ba", "bc").compact(null);
    assertEquals("expected:<b[a]> but was:<b[c]>", failure);
  }

  public void testEndSame() {
    String failure= new ComparisonCompactor(1, "ab", "cb").compact(null);
    assertEquals("expected:<[a]b> but was:<[c]b>", failure);
  }

  public void testSame() {
    String failure= new ComparisonCompactor(1, "ab", "ab").compact(null);
    assertEquals("expected:<ab> but was:<ab>", failure);
  }

  public void testNoContextStartAndEndSame() {
    String failure= new ComparisonCompactor(0, "abc", "adc").compact(null);
    assertEquals("expected:<...[b]...> but was:<...[d]...>", failure);
  }

  public void testStartAndEndContext() {
    String failure= new ComparisonCompactor(1, "abc", "adc").compact(null);
    assertEquals("expected:<a[b]c> but was:<a[d]c>", failure);
  }

  public void testStartAndEndContextWithEllipses() {
    String failure=
      new ComparisonCompactor(1, "abcde", "abfde").compact(null);
    assertEquals("expected:<...b[c]d...> but was:<...b[f]d...>", failure);
  }

  public void testComparisonErrorStartSameComplete() {
    String failure= new ComparisonCompactor(2, "ab", "abc").compact(null);
    assertEquals("expected:<ab[]> but was:<ab[c]>", failure);
  }

  public void testComparisonErrorEndSameComplete() {
    String failure= new ComparisonCompactor(0, "bc", "abc").compact(null);
    assertEquals("expected:<[]...> but was:<[a]...>", failure);
  }

  public void testComparisonErrorEndSameCompleteContext() {
    String failure= new ComparisonCompactor(2, "bc", "abc").compact(null);
    assertEquals("expected:<[]bc> but was:<[a]bc>", failure);
  }

  public void testComparisonErrorOverlapingMatches() {
    String failure= new ComparisonCompactor(0, "abc", "abbc").compact(null);
    assertEquals("expected:<...[]...> but was:<...[b]...>", failure);
  }

  public void testComparisonErrorOverlapingMatchesContext() {
    String failure= new ComparisonCompactor(2, "abc", "abbc").compact(null);
    assertEquals("expected:<ab[]c> but was:<ab[b]c>", failure);
  }

  public void testComparisonErrorOverlapingMatches2() {
    String failure= new ComparisonCompactor(0, "abcdde",
      "abcde").compact(null);
    assertEquals("expected:<...[d]...> but was:<...[]...>", failure);
  }

  public void testComparisonErrorOverlapingMatches2Context() {
    String failure=
      new ComparisonCompactor(2, "abcdde", "abcde").compact(null);
    assertEquals("expected:<...cd[d]e> but was:<...cd[]e>", failure);
  }

  public void testComparisonErrorWithActualNull() {
    String failure= new ComparisonCompactor(0, "a", null).compact(null);
    assertEquals("expected:<a> but was:<null>", failure);
  }

  public void testComparisonErrorWithActualNullContext() {
    String failure= new ComparisonCompactor(2, "a", null).compact(null);
    assertEquals("expected:<a> but was:<null>", failure);
  }

  public void testComparisonErrorWithExpectedNull() {
    String failure= new ComparisonCompactor(0, null, "a").compact(null);
    assertEquals("expected:<null> but was:<a>", failure);
  }

  public void testComparisonErrorWithExpectedNullContext() {
    String failure= new ComparisonCompactor(2, null, "a").compact(null);
    assertEquals("expected:<null> but was:<a>", failure);
  }

  public void testBug609972() {
    String failure= new ComparisonCompactor(10, "S&P500", "0").compact(null);
    assertEquals("expected:<[S&P50]0> but was:<[]0>", failure);
  }
}
```

Tôi đã chạy phân tích độ bao phủ mã nguồn (*code coverage analysis*) trên `ComparisonCompactor` bằng bộ test này. Mã nguồn đạt độ bao phủ 100 phần trăm. Mọi dòng code, mọi câu lệnh `if` và vòng lặp `for` đều được thực thi qua các bài test. Điều này mang lại cho tôi sự tin tưởng rất cao rằng đoạn mã hoạt động đúng đắn, đồng thời thể hiện sự tôn trọng lớn đối với tay nghề thủ công (*craftsmanship*) của các tác giả.

Mã nguồn của `ComparisonCompactor` nằm trong **Listing 15-2**. Hãy dành một chút thời gian xem qua đoạn code này. Tôi nghĩ bạn sẽ thấy nó được phân chia rất hợp lý, có khả năng diễn đạt khá tốt và cấu trúc đơn giản. Khi bạn xem xong, chúng ta sẽ cùng nhau soi xét và nhặt sạn từng chi tiết nhỏ.

### Listing 15-2: `ComparisonCompactor.java` (Bản gốc)

```java
package junit.framework;

public class ComparisonCompactor {

  private static final String ELLIPSIS = "...";
  private static final String DELTA_END = "]";
  private static final String DELTA_START = "[";

  private int fContextLength;
  private String fExpected;
  private String fActual;
  private int fPrefix;
  private int fSuffix;

  public ComparisonCompactor(int contextLength,
                             String expected,
                             String actual) {
    fContextLength = contextLength;
    fExpected = expected;
    fActual = actual;
  }

  public String compact(String message) {
    if (fExpected == null || fActual == null || areStringsEqual())
      return Assert.format(message, fExpected, fActual);

    findCommonPrefix();
    findCommonSuffix();
    String expected = compactString(fExpected);
    String actual = compactString(fActual);
    return Assert.format(message, expected, actual);
  }

  private String compactString(String source) {
    String result = DELTA_START +
                    source.substring(fPrefix, source.length() -
                      fSuffix + 1) + DELTA_END;
    if (fPrefix > 0)
      result = computeCommonPrefix() + result;
    if (fSuffix > 0)
      result = result + computeCommonSuffix();
    return result;
  }

  private void findCommonPrefix() {
    fPrefix = 0;
    int end = Math.min(fExpected.length(), fActual.length());
    for (; fPrefix < end; fPrefix++) {
      if (fExpected.charAt(fPrefix) != fActual.charAt(fPrefix))
        break;
    }
  }

  private void findCommonSuffix() {
    int expectedSuffix = fExpected.length() - 1;
    int actualSuffix = fActual.length() - 1;
    for (;
         actualSuffix >= fPrefix && expectedSuffix >= fPrefix;
         actualSuffix--, expectedSuffix--) {
      if (fExpected.charAt(expectedSuffix) != fActual.charAt(actualSuffix))
        break;
    }
    fSuffix = fExpected.length() - expectedSuffix;
  }

  private String computeCommonPrefix() {
    return (fPrefix > fContextLength ? ELLIPSIS : "") +
           fExpected.substring(Math.max(0, fPrefix - fContextLength),
                               fPrefix);
  }

  private String computeCommonSuffix() {
    int end = Math.min(fExpected.length() - fSuffix + 1 + fContextLength,
                       fExpected.length());
    return fExpected.substring(fExpected.length() - fSuffix + 1, end) +
           (fExpected.length() - fSuffix + 1 < fExpected.length() -
            fContextLength ? ELLIPSIS : "");
  }

  private boolean areStringsEqual() {
    return fExpected.equals(fActual);
  }
}
```

Bạn có thể có vài điểm không hài lòng với module này. Có một vài biểu thức hơi dài và vài phép `+ 1` khá kỳ lạ cùng vài thứ lặt vặt khác. Nhưng nhìn chung module này khá tốt. Dù sao đi nữa, nó hoàn toàn có thể đã trông tệ như **Listing 15-3**.

### Listing 15-3: `ComparisonCompactor.java` (Bản giải cấu trúc / defactored)

```java
package junit.framework;

public class ComparisonCompactor {
  private int ctxt;
  private String s1;
  private String s2;
  private int pfx;
  private int sfx;

  public ComparisonCompactor(int ctxt, String s1, String s2) {
    this.ctxt = ctxt;
    this.s1 = s1;
    this.s2 = s2;
  }

  public String compact(String msg) {
    if (s1 == null || s2 == null || s1.equals(s2))
      return Assert.format(msg, s1, s2);

    pfx = 0;
    for (; pfx < Math.min(s1.length(), s2.length()); pfx++) {
      if (s1.charAt(pfx) != s2.charAt(pfx))
        break;
    }
    int sfx1 = s1.length() - 1;
    int sfx2 = s2.length() - 1;
    for (; sfx2 >= pfx && sfx1 >= pfx; sfx2--, sfx1--) {
      if (s1.charAt(sfx1) != s2.charAt(sfx2))
        break;
    }
    sfx = s1.length() - sfx1;
    String cmp1 = compactString(s1);
    String cmp2 = compactString(s2);
    return Assert.format(msg, cmp1, cmp2);
  }

  private String compactString(String s) {
    String result =
      "[" + s.substring(pfx, s.length() - sfx + 1) + "]";
    if (pfx > 0)
      result = (pfx > ctxt ? "..." : "") +
        s1.substring(Math.max(0, pfx - ctxt), pfx) + result;
    if (sfx > 0) {
      int end = Math.min(s1.length() - sfx + 1 + ctxt, s1.length());
      result = result + (s1.substring(s1.length() - sfx + 1, end) +
        (s1.length() - sfx + 1 < s1.length() - ctxt ? "..." : ""));
    }
    return result;
  }
}
```

---

## Tái cấu trúc từng bước (Step-by-Step Refactoring)

Mặc dù các tác giả đã để lại module này trong tình trạng rất tốt, nhưng **Quy tắc Hướng đạo sinh** (*The Boy Scout Rule*)[^2] nhắc nhở chúng ta rằng phải rời đi và để lại mã nguồn sạch hơn lúc chúng ta tìm thấy nó. Vậy làm thế nào để chúng ta có thể cải thiện mã nguồn gốc trong **Listing 15-2**?

### 1. Loại bỏ tiền tố `f` ở các biến thành viên

Điều đầu tiên tôi không thích là tiền tố `f` cho các biến thành viên (*member variables*) `[N6]`. Các môi trường phát triển (IDE) ngày nay khiến kiểu mã hóa phạm vi (*scope encoding*) như vậy trở nên dư thừa. Vì vậy, hãy loại bỏ tất cả các chữ `f`:

```java
private int contextLength;
private String expected;
private String actual;
private int prefix;
private int suffix;
```

### 2. Đóng gói biểu thức điều kiện trong hàm `compact`

Tiếp theo, chúng ta có một biểu thức điều kiện chưa được đóng gói (*unencapsulated conditional*) ở ngay đầu hàm `compact` `[G28]`:

```java
public String compact(String message) {
  if (expected == null || actual == null || areStringsEqual())
    return Assert.format(message, expected, actual);

  findCommonPrefix();
  findCommonSuffix();
  String expected = compactString(this.expected);
  String actual = compactString(this.actual);
  return Assert.format(message, expected, actual);
}
```

Biểu thức điều kiện này nên được đóng gói (*encapsulation*) lại để làm rõ ý định của chúng ta. Vậy hãy tách ra một phương thức giải thích điều kiện đó:

```java
public String compact(String message) {
  if (shouldNotCompact())
    return Assert.format(message, expected, actual);

  findCommonPrefix();
  findCommonSuffix();
  String expected = compactString(this.expected);
  String actual = compactString(this.actual);
  return Assert.format(message, expected, actual);
}

private boolean shouldNotCompact() {
  return expected == null || actual == null || areStringsEqual();
}
```

### 3. Loại bỏ việc trùng tên giữa biến cục bộ và biến thành viên

Tôi không thích cách viết `this.expected` và `this.actual` trong hàm `compact`. Chuyện này phát sinh khi chúng ta đổi tên `fExpected` thành `expected`. Tại sao trong hàm này lại có các biến cục bộ trùng tên với các biến thành viên? Chẳng phải chúng đại diện cho những thứ khác nhau sao `[N4]`? Chúng ta nên đặt tên rõ ràng, không gây nhập nhằng:

```java
String compactExpected = compactString(expected);
String compactActual = compactString(actual);
```

### 4. Đảo điều kiện phủ định sang khẳng định

Các điều kiện phủ định thường hơi khó hiểu hơn một chút so với các điều kiện khẳng định `[G29]`. Vì vậy, hãy lật ngược câu lệnh `if` đó lại và đảo chiều ý nghĩa của biểu thức điều kiện:

```java
public String compact(String message) {
  if (canBeCompacted()) {
    findCommonPrefix();
    findCommonSuffix();
    String compactExpected = compactString(expected);
    String compactActual = compactString(actual);
    return Assert.format(message, compactExpected, compactActual);
  } else {
    return Assert.format(message, expected, actual);
  }
}

private boolean canBeCompacted() {
  return expected != null && actual != null && !areStringsEqual();
}
```

### 5. Đổi tên hàm `compact` cho đúng trách nhiệm thực tế

Tên của hàm `compact` khá kỳ lạ `[N7]`. Mặc dù nó có thực hiện việc rút gọn chuỗi, nhưng thực ra nó có thể *không* rút gọn chuỗi nếu `canBeCompacted` trả về `false`. Do đó, việc đặt tên hàm là `compact` đã che giấu tác dụng phụ (*side effect*) là bước kiểm tra lỗi. Cũng hãy chú ý rằng hàm này trả về một thông báo đã được định dạng (*formatted message*), chứ không chỉ riêng các chuỗi đã rút gọn. Vì thế, tên của hàm thực sự nên là `formatCompactedComparison`. Cái tên đó đọc lên tự nhiên hơn nhiều khi ghép cùng tham số của hàm:

```java
public String formatCompactedComparison(String message) {
```

### 6. Tách phần rút gọn thành phương thức riêng `compactExpectedAndActual`

Phần thân của câu lệnh `if` mới là nơi việc rút gọn thực sự của chuỗi `expected` và `actual` diễn ra. Chúng ta nên tách phần đó ra thành một phương thức có tên là `compactExpectedAndActual`. Tuy nhiên, chúng ta muốn hàm `formatCompactedComparison` đảm nhận toàn bộ công việc định dạng. Hàm `compact...` không nên làm gì khác ngoài việc rút gọn `[G30]`. Vì vậy, hãy tách chúng ra như sau:

```java
...
private String compactExpected;
private String compactActual;
...
public String formatCompactedComparison(String message) {
  if (canBeCompacted()) {
    compactExpectedAndActual();
    return Assert.format(message, compactExpected, compactActual);
  } else {
    return Assert.format(message, expected, actual);
  }
}

private void compactExpectedAndActual() {
  findCommonPrefix();
  findCommonSuffix();
  compactExpected = compactString(expected);
  compactActual = compactString(actual);
}
```

### 7. Thống nhất quy ước trả về giá trị và đặt tên chỉ số

Hãy chú ý rằng bước trên buộc chúng ta phải nâng `compactExpected` và `compactActual` thành các biến thành viên. Tôi không thích việc hai dòng cuối của hàm mới trả về giá trị gán cho biến, trong khi hai dòng đầu thì không. Chúng không tuân theo cùng một quy ước nhất quán `[G11]`. Vì vậy, chúng ta nên sửa `findCommonPrefix` và `findCommonSuffix` để trả về giá trị tiền tố và hậu tố:

```java
private void compactExpectedAndActual() {
  prefixIndex = findCommonPrefix();
  suffixIndex = findCommonSuffix();
  compactExpected = compactString(expected);
  compactActual = compactString(actual);
}

private int findCommonPrefix() {
  int prefixIndex = 0;
  int end = Math.min(expected.length(), actual.length());
  for (; prefixIndex < end; prefixIndex++) {
    if (expected.charAt(prefixIndex) != actual.charAt(prefixIndex))
      break;
  }
  return prefixIndex;
}

private int findCommonSuffix() {
  int expectedSuffix = expected.length() - 1;
  int actualSuffix = actual.length() - 1;
  for (; actualSuffix >= prefixIndex && expectedSuffix >= prefixIndex;
       actualSuffix--, expectedSuffix--) {
    if (expected.charAt(expectedSuffix) != actual.charAt(actualSuffix))
      break;
  }
  return expected.length() - expectedSuffix;
}
```

Chúng ta cũng nên đổi tên các biến thành viên sao cho chính xác hơn một chút `[N1]`; xét cho cùng, cả hai đều là các chỉ số (*indices*): `prefixIndex` và `suffixIndex`.

### 8. Phơi bày sự phụ thuộc ẩn theo thời gian (*hidden temporal coupling*)

Khi kiểm tra kỹ hàm `findCommonSuffix`, ta phát hiện ra một **sự phụ thuộc ẩn theo thời gian** (*hidden temporal coupling*) `[G31]`: nó phụ thuộc vào việc `prefixIndex` đã phải được tính toán trước đó bởi `findCommonPrefix`. Nếu hai hàm này bị gọi sai thứ tự, người lập trình sẽ phải đối mặt với một buổi gỡ lỗi (*debugging*) rất vất vả. Vì vậy, để làm lộ rõ sự phụ thuộc theo thời gian này, hãy thử cho `findCommonSuffix` nhận `prefixIndex` làm tham số:

```java
private void compactExpectedAndActual() {
  prefixIndex = findCommonPrefix();
  suffixIndex = findCommonSuffix(prefixIndex);
  compactExpected = compactString(expected);
  compactActual = compactString(actual);
}

private int findCommonSuffix(int prefixIndex) {
  int expectedSuffix = expected.length() - 1;
  int actualSuffix = actual.length() - 1;
  for (; actualSuffix >= prefixIndex && expectedSuffix >= prefixIndex;
       actualSuffix--, expectedSuffix--) {
    if (expected.charAt(expectedSuffix) != actual.charAt(actualSuffix))
      break;
  }
  return expected.length() - expectedSuffix;
}
```

Tôi không thực sự hài lòng với cách này. Việc truyền tham số `prefixIndex` có phần hơi tùy tiện `[G32]`. Nó có tác dụng thiết lập thứ tự gọi hàm nhưng lại không hề giải thích tại sao thứ tự đó lại cần thiết. Một lập trình viên khác rất có thể sẽ xóa bỏ những gì chúng ta vừa làm vì không thấy dấu hiệu nào cho thấy tham số này thực sự cần thiết. Do đó, hãy thử một hướng tiếp cận khác:

```java
private void compactExpectedAndActual() {
  findCommonPrefixAndSuffix();
  compactExpected = compactString(expected);
  compactActual = compactString(actual);
}

private void findCommonPrefixAndSuffix() {
  findCommonPrefix();
  int expectedSuffix = expected.length() - 1;
  int actualSuffix = actual.length() - 1;
  for (;
       actualSuffix >= prefixIndex && expectedSuffix >= prefixIndex;
       actualSuffix--, expectedSuffix--
      ) {
    if (expected.charAt(expectedSuffix) != actual.charAt(actualSuffix))
      break;
  }
  suffixIndex = expected.length() - expectedSuffix;
}

private void findCommonPrefix() {
  prefixIndex = 0;
  int end = Math.min(expected.length(), actual.length());
  for (; prefixIndex < end; prefixIndex++)
    if (expected.charAt(prefixIndex) != actual.charAt(prefixIndex))
      break;
}
```

Chúng ta đưa `findCommonPrefix` và `findCommonSuffix` trở lại dạng ban đầu, đổi tên `findCommonSuffix` thành `findCommonPrefixAndSuffix` và cho nó gọi `findCommonPrefix` trước khi làm bất kỳ việc gì khác. Cách này xác lập bản chất phụ thuộc theo thứ tự thời gian giữa hai hàm một cách rõ rệt hơn nhiều so với giải pháp trước. Nó cũng đồng thời phơi bày việc hàm `findCommonPrefixAndSuffix` xấu xí đến mức nào. Hãy dọn dẹp nó ngay bây giờ:

```java
private void findCommonPrefixAndSuffix() {
  findCommonPrefix();
  int suffixLength = 1;
  for (; !suffixOverlapsPrefix(suffixLength); suffixLength++) {
    if (charFromEnd(expected, suffixLength) !=
        charFromEnd(actual, suffixLength))
      break;
  }
  suffixIndex = suffixLength;
}

private char charFromEnd(String s, int i) {
  return s.charAt(s.length() - i);
}

private boolean suffixOverlapsPrefix(int suffixLength) {
  return actual.length() - suffixLength < prefixLength ||
    expected.length() - suffixLength < prefixLength;
}
```

### 9. Sửa lỗi lệch chỉ số (+1) và đổi tên thành `prefixLength`, `suffixLength`

Đoạn mã trên đã tốt hơn nhiều. Nó cho thấy `suffixIndex` thực chất là *độ dài* của phần hậu tố và đã bị đặt tên chưa chuẩn. Điều tương tự cũng đúng với `prefixIndex`, dù trong trường hợp đó "index" (chỉ số) và "length" (độ dài) là đồng nghĩa. Ngay cả vậy, dùng từ "length" vẫn nhất quán hơn. Vấn đề ở đây là biến `suffixIndex` không bắt đầu từ 0 (*zero-based*), mà bắt đầu từ 1 (*1-based*), do đó không phải là một độ dài thực thụ. Đây cũng chính là nguyên nhân tồn tại hàng loạt phép `+ 1` trong `computeCommonSuffix` `[G33]`. Hãy sửa điều đó. Kết quả được trình bày trong **Listing 15-4**.

### Listing 15-4: `ComparisonCompactor.java` (Bản trung gian / interim)

```java
public class ComparisonCompactor {
  ...
  private int suffixLength;
  ...
  private void findCommonPrefixAndSuffix() {
    findCommonPrefix();
    suffixLength = 0;
    for (; !suffixOverlapsPrefix(suffixLength); suffixLength++) {
      if (charFromEnd(expected, suffixLength) !=
          charFromEnd(actual, suffixLength))
        break;
    }
  }

  private char charFromEnd(String s, int i) {
    return s.charAt(s.length() - i - 1);
  }

  private boolean suffixOverlapsPrefix(int suffixLength) {
    return actual.length() - suffixLength <= prefixLength ||
      expected.length() - suffixLength <= prefixLength;
  }
  ...
  private String compactString(String source) {
    String result =
      DELTA_START +
      source.substring(prefixLength, source.length() - suffixLength) +
      DELTA_END;
    if (prefixLength > 0)
      result = computeCommonPrefix() + result;
    if (suffixLength > 0)
      result = result + computeCommonSuffix();
    return result;
  }
  ...
  private String computeCommonSuffix() {
    int end = Math.min(expected.length() - suffixLength +
      contextLength, expected.length()
    );
    return
      expected.substring(expected.length() - suffixLength, end) +
      (expected.length() - suffixLength <
       expected.length() - contextLength ?
       ELLIPSIS : "");
  }
}
```

Chúng ta đã thay thế toàn bộ các phép `+ 1` trong `computeCommonSuffix` bằng một phép `- 1` duy nhất trong `charFromEnd` — nơi nó hoàn toàn có lý — và hai toán tử `<=` trong `suffixOverlapsPrefix` — nơi chúng cũng hoàn toàn hợp lý. Việc này cho phép ta đổi tên `suffixIndex` thành `suffixLength`, cải thiện đáng kể khả năng đọc hiểu của mã nguồn.

### 10. Phát hiện và loại bỏ các câu lệnh `if` dư thừa trong `compactString`

Tuy nhiên, có một vấn đề nảy sinh. Khi đang loại bỏ các phép `+ 1`, tôi để ý thấy dòng sau trong `compactString`:

```java
if (suffixLength > 0)
```

Hãy xem lại dòng này trong **Listing 15-4**. Đúng lý ra, vì `suffixLength` giờ nhỏ hơn trước 1 đơn vị, tôi phải đổi toán tử `>` thành `>=`. Nhưng làm vậy thì thật vô nghĩa. Nó chỉ có nghĩa *ở thời điểm hiện tại*! Điều này đồng nghĩa trước đây nó vốn không có nghĩa và có lẽ từng là một bug. À, thực ra không hẳn là bug. Khi phân tích kỹ hơn, ta thấy câu lệnh `if` hiện giờ ngăn việc nối thêm một hậu tố có độ dài bằng 0. Còn trước khi ta thay đổi, câu lệnh `if` đó hoàn toàn *không có tác dụng* vì `suffixIndex` không bao giờ có thể nhỏ hơn 1!

Phát hiện này đặt dấu hỏi lớn lên *cả hai* câu lệnh `if` trong `compactString`! Có vẻ như ta có thể loại bỏ cả hai câu lệnh đó. Vậy hãy thử comment chúng lại và chạy bộ test. Toàn bộ test đều vượt qua! Vì thế, hãy cấu trúc lại `compactString` để loại bỏ các câu lệnh `if` thừa thãi và làm hàm này đơn giản hơn nhiều `[G9]`:

```java
private String compactString(String source) {
  return
    computeCommonPrefix() +
    DELTA_START +
    source.substring(prefixLength, source.length() - suffixLength) +
    DELTA_END +
    computeCommonSuffix();
}
```

Tốt hơn nhiều rồi! Giờ ta có thể thấy ngay hàm `compactString` đơn giản chỉ là ghép nối các mảnh thành phần lại với nhau. Chúng ta có thể làm cho nó thậm chí còn rõ ràng hơn nữa. Thực tế là còn rất nhiều bước dọn dẹp nhỏ khác chúng ta có thể thực hiện. Nhưng thay vì kéo bạn đi qua từng thay đổi lặt vặt còn lại, tôi sẽ trình bày luôn kết quả cuối cùng trong **Listing 15-5**.

---

## Phiên bản hoàn chỉnh cuối cùng

### Listing 15-5: `ComparisonCompactor.java` (Bản cuối cùng / final)

```java
package junit.framework;

public class ComparisonCompactor {

  private static final String ELLIPSIS = "...";
  private static final String DELTA_END = "]";
  private static final String DELTA_START = "[";

  private int contextLength;
  private String expected;
  private String actual;
  private int prefixLength;
  private int suffixLength;

  public ComparisonCompactor(
    int contextLength, String expected, String actual
  ) {
    this.contextLength = contextLength;
    this.expected = expected;
    this.actual = actual;
  }

  public String formatCompactedComparison(String message) {
    String compactExpected = expected;
    String compactActual = actual;
    if (shouldBeCompacted()) {
      findCommonPrefixAndSuffix();
      compactExpected = compact(expected);
      compactActual = compact(actual);
    }
    return Assert.format(message, compactExpected, compactActual);
  }

  private boolean shouldBeCompacted() {
    return !shouldNotBeCompacted();
  }

  private boolean shouldNotBeCompacted() {
    return expected == null ||
           actual == null ||
           expected.equals(actual);
  }

  private void findCommonPrefixAndSuffix() {
    findCommonPrefix();
    suffixLength = 0;
    for (; !suffixOverlapsPrefix(); suffixLength++) {
      if (charFromEnd(expected, suffixLength) !=
          charFromEnd(actual, suffixLength)
      )
        break;
    }
  }

  private char charFromEnd(String s, int i) {
    return s.charAt(s.length() - i - 1);
  }

  private boolean suffixOverlapsPrefix() {
    return actual.length() - suffixLength <= prefixLength ||
      expected.length() - suffixLength <= prefixLength;
  }

  private void findCommonPrefix() {
    prefixLength = 0;
    int end = Math.min(expected.length(), actual.length());
    for (; prefixLength < end; prefixLength++)
      if (expected.charAt(prefixLength) != actual.charAt(prefixLength))
        break;
  }

  private String compact(String s) {
    return new StringBuilder()
      .append(startingEllipsis())
      .append(startingContext())
      .append(DELTA_START)
      .append(delta(s))
      .append(DELTA_END)
      .append(endingContext())
      .append(endingEllipsis())
      .toString();
  }

  private String startingEllipsis() {
    return prefixLength > contextLength ? ELLIPSIS : "";
  }

  private String startingContext() {
    int contextStart = Math.max(0, prefixLength - contextLength);
    int contextEnd = prefixLength;
    return expected.substring(contextStart, contextEnd);
  }

  private String delta(String s) {
    int deltaStart = prefixLength;
    int deltaEnd = s.length() - suffixLength;
    return s.substring(deltaStart, deltaEnd);
  }

  private String endingContext() {
    int contextStart = expected.length() - suffixLength;
    int contextEnd =
      Math.min(contextStart + contextLength, expected.length());
    return expected.substring(contextStart, contextEnd);
  }

  private String endingEllipsis() {
    return (suffixLength > contextLength ? ELLIPSIS : "");
  }
}
```

Đoạn mã này thực sự khá đẹp mắt. Module đã được tách thành một nhóm các **hàm phân tích** (*analysis functions*) và một nhóm khác gồm các **hàm tổng hợp** (*synthesis functions*). Chúng được sắp xếp theo thứ tự tô-pô (*topologically sorted*) sao cho phần định nghĩa của mỗi hàm xuất hiện ngay sau nơi nó được sử dụng. Toàn bộ các hàm phân tích xuất hiện trước, còn toàn bộ các hàm tổng hợp nằm ở phần sau.

Nếu nhìn kỹ, bạn sẽ nhận ra tôi đã đảo ngược một vài quyết định mình đưa ra ở phần trước của chương này. Ví dụ, tôi đã gộp ngược (*inline*) một số phương thức vừa tách trở lại vào trong `formatCompactedComparison`, và tôi lại đổi chiều ý nghĩa của biểu thức `shouldNotBeCompacted`. Đây là chuyện rất bình thường. Thường thì một bước tái cấu trúc sẽ dẫn tới bước tiếp theo, và bước đó lại khiến ta hoàn tác bước đầu tiên. Tái cấu trúc (*refactoring*) là một quá trình lặp đi lặp lại chứa đầy những lần thử và sai (*trial and error*), để rồi cuối cùng hội tụ về một kết quả mà chúng ta cảm thấy xứng đáng với một lập trình viên chuyên nghiệp.

---

## Kết luận (Conclusion)

Và như vậy chúng ta đã thỏa mãn **Quy tắc Hướng đạo sinh** (*Boy Scout Rule*). Chúng ta đã để lại module này sạch hơn một chút so với lúc tìm thấy nó. Không phải trước đó nó không sạch — các tác giả vốn đã làm rất xuất sắc rồi. Nhưng không có module nào là miễn nhiễm với việc cải tiến, và mỗi người trong chúng ta đều có trách nhiệm để lại mã nguồn tốt hơn một chút so với khi ta nhận nó.

---

[^1]: *JUnit Pocket Guide*, Kent Beck, O’Reilly, 2004, trang 43.
[^2]: Xem mục "Quy tắc Hướng đạo sinh" (*The Boy Scout Rule*) ở trang 14.
