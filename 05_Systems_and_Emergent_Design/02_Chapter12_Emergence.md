# CHƯƠNG 12: THIẾT KẾ HÌNH THÀNH TỰ NHIÊN (EMERGENCE)

*bởi Jeff Langr*

## Đạt được mã sạch thông qua Thiết kế hình thành tự nhiên (Getting Clean via Emergent Design)

Điều gì sẽ xảy ra nếu có bốn quy tắc đơn giản mà bạn có thể tuân theo để giúp tạo ra các thiết kế tốt ngay trong lúc làm việc? Điều gì sẽ xảy ra nếu bằng cách tuân theo những quy tắc này, bạn có được cái nhìn sâu sắc hơn về cấu trúc và thiết kế mã nguồn của mình, giúp việc áp dụng các nguyên lý như SRP (Nguyên lý Trách nhiệm Đơn lẻ) và DIP (Nguyên lý Đảo ngược Phụ thuộc) trở nên dễ dàng hơn? Điều gì sẽ xảy ra nếu bốn quy tắc này thúc đẩy sự hình thành tự nhiên của các thiết kế tốt?

Nhiều người trong chúng tôi cảm thấy rằng bốn quy tắc về *Thiết kế Đơn giản* (Simple Design) của Kent Beck[^1] mang lại trợ giúp to lớn trong việc tạo ra phần mềm được thiết kế tốt.

Theo Kent, một thiết kế được gọi là “đơn giản” nếu nó tuân theo các quy tắc sau:

* Chạy qua tất cả các bài kiểm thử (Runs all the tests)
* Không chứa sự trùng lặp (Contains no duplication)
* Thể hiện rõ ý định của lập trình viên (Expresses the intent of the programmer)
* Giảm thiểu số lượng lớp và phương thức (Minimizes the number of classes and methods)

Các quy tắc này được sắp xếp theo thứ tự mức độ quan trọng.

## Quy tắc Thiết kế Đơn giản 1: Chạy qua tất cả các bài kiểm thử (Simple Design Rule 1: Runs All the Tests)

Trước hết và quan trọng nhất, một thiết kế phải tạo ra một hệ thống hoạt động đúng như dự định. Một hệ thống có thể có thiết kế hoàn hảo trên giấy, nhưng nếu không có cách nào đơn giản để xác minh rằng hệ thống thực sự vận hành đúng như mong muốn, thì toàn bộ công sức trên giấy tờ đó đều đáng nghi ngờ.

Một hệ thống được kiểm thử toàn diện và vượt qua tất cả các bài kiểm thử của nó vào mọi lúc là một hệ thống có khả năng kiểm thử (testable system). Đó là một phát biểu hiển nhiên, nhưng vô cùng quan trọng. Những hệ thống không thể kiểm thử thì không thể xác minh. Có thể lập luận rằng một hệ thống không thể xác minh thì không bao giờ nên được triển khai.

May mắn thay, việc làm cho hệ thống trở nên dễ kiểm thử sẽ tự động thúc đẩy chúng ta hướng tới một thiết kế nơi các lớp đều nhỏ gọn và chỉ đảm nhận một mục đích duy nhất. Đương nhiên việc viết kiểm thử cho các lớp tuân thủ SRP dễ dàng hơn nhiều. Càng viết nhiều bài kiểm thử, chúng ta càng tiếp tục hướng tới những cấu trúc đơn giản hơn để kiểm thử. Vì vậy, đảm bảo hệ thống hoàn toàn có thể kiểm thử giúp chúng ta tạo ra các thiết kế tốt hơn.

Sự gắn kết chặt chẽ (tight coupling) khiến việc viết kiểm thử trở nên khó khăn. Do đó, tương tự như vậy, càng viết nhiều kiểm thử, chúng ta càng vận dụng nhiều hơn các nguyên lý như DIP và các công cụ như tiêm phụ thuộc (dependency injection), giao diện (interfaces) và trừu tượng hóa (abstraction) để giảm thiểu sự phụ thuộc. Thiết kế của chúng ta lại càng được cải thiện hơn nữa.

Thật đáng kinh ngạc khi chỉ cần tuân theo một quy tắc đơn giản và hiển nhiên — rằng ta cần có các bài kiểm thử và chạy chúng liên tục — lại tác động mạnh mẽ đến việc hệ thống tuân thủ hai mục tiêu cốt lõi của lập trình hướng đối tượng: giảm sự phụ thuộc (low coupling) và tăng tính kết dính (high cohesion). Viết kiểm thử dẫn đến thiết kế tốt hơn.

## Các Quy tắc Thiết kế Đơn giản 2–4: Tái cấu trúc (Simple Design Rules 2–4: Refactoring)

Một khi đã có các bài kiểm thử, chúng ta có đủ tự tin và quyền chủ động để giữ cho mã nguồn và các lớp luôn sạch sẽ. Chúng ta thực hiện điều này bằng cách tái cấu trúc (refactoring) mã nguồn theo từng bước nhỏ tăng dần. Cứ sau mỗi vài dòng mã vừa thêm vào, ta tạm dừng lại và soi chiếu thiết kế mới. Liệu ta có vừa làm suy giảm chất lượng của nó không? Nếu có, ta dọn dẹp nó ngay lập tức rồi chạy lại các bài kiểm thử để chứng minh mình không làm hỏng bất cứ thứ gì. Chính sự hiện diện của các bài kiểm thử đã xóa bỏ nỗi sợ rằng việc dọn dẹp mã nguồn sẽ làm hỏng hệ thống!

Trong bước tái cấu trúc này, chúng ta có thể vận dụng bất cứ kiến thức nào từ toàn bộ kho tàng tri thức về thiết kế phần mềm tốt. Chúng ta có thể tăng tính kết dính, giảm sự phụ thuộc, tách biệt các mối quan tâm (separate concerns), mô-đun hóa các mối quan tâm cấp hệ thống, thu gọn các hàm và lớp, chọn những cái tên tốt hơn, v.v. Đây cũng chính là lúc chúng ta áp dụng ba quy tắc cuối cùng của thiết kế đơn giản: loại bỏ sự trùng lặp, đảm bảo tính biểu đạt, và giảm thiểu số lượng lớp cũng như phương thức.

## Không trùng lặp (No Duplication)

Sự trùng lặp (duplication) là kẻ thù hàng đầu của một hệ thống được thiết kế tốt. Nó đồng nghĩa với khối lượng công việc tăng thêm, rủi ro tăng thêm và sự phức tạp không cần thiết tăng thêm. Sự trùng lặp biểu hiện dưới nhiều hình thái khác nhau. Những dòng mã trông giống hệt nhau đương nhiên là trùng lặp. Những dòng mã na ná nhau thường có thể được điều chỉnh đôi chút để trông giống nhau hơn nữa, từ đó giúp việc tái cấu trúc trở nên dễ dàng hơn. Và sự trùng lặp còn có thể tồn tại ở những dạng khác, chẳng hạn như trùng lặp về mặt triển khai (duplication of implementation). Ví dụ, chúng ta có thể có hai phương thức trong một lớp tập hợp (collection):

**Listing 12-1: Hai phương thức có nguy cơ trùng lặp triển khai trong lớp tập hợp**
```java
int size() {}
boolean isEmpty() {}
```

Chúng ta có thể viết các phần triển khai tách biệt cho từng phương thức. Phương thức `isEmpty` có thể theo dõi một biến boolean, trong khi `size` theo dõi một biến đếm. Hoặc, chúng ta có thể loại bỏ sự trùng lặp này bằng cách gắn kết định nghĩa của `isEmpty` với `size`:

**Listing 12-2: Loại bỏ trùng lặp bằng cách gọi `size()` trong `isEmpty()`**
```java
boolean isEmpty() {
  return 0 == size();
}
```

Tạo dựng một hệ thống sạch đòi hỏi ý chí loại bỏ trùng lặp, ngay cả khi chỉ ở một vài dòng mã. Ví dụ, hãy xem xét đoạn mã sau:

**Listing 12-3: Đoạn mã có trùng lặp nhỏ giữa `scaleToOneDimension` và `rotate`**
```java
public void scaleToOneDimension(
    float desiredDimension, float imageDimension) {
  if (Math.abs(desiredDimension - imageDimension) < errorThreshold)
    return;
  float scalingFactor = desiredDimension / imageDimension;
  scalingFactor = (float)(Math.floor(scalingFactor * 100) * 0.01f);

  RenderedOp newImage = ImageUtilities.getScaledImage(
    image, scalingFactor, scalingFactor);
  image.dispose();
  System.gc();
  image = newImage;
}

public synchronized void rotate(int degrees) {
  RenderedOp newImage = ImageUtilities.getRotatedImage(
    image, degrees);
  image.dispose();
  System.gc();
  image = newImage;
}
```

Để giữ cho hệ thống này sạch sẽ, chúng ta nên loại bỏ phần trùng lặp nhỏ giữa hai phương thức `scaleToOneDimension` và `rotate`:

**Listing 12-4: Tách đoạn mã trùng lặp thành phương thức riêng `replaceImage`**
```java
public void scaleToOneDimension(
    float desiredDimension, float imageDimension) {
  if (Math.abs(desiredDimension - imageDimension) < errorThreshold)
    return;
  float scalingFactor = desiredDimension / imageDimension;
  scalingFactor = (float)(Math.floor(scalingFactor * 100) * 0.01f);
  replaceImage(ImageUtilities.getScaledImage(
    image, scalingFactor, scalingFactor));
}

public synchronized void rotate(int degrees) {
  replaceImage(ImageUtilities.getRotatedImage(image, degrees));
}

private void replaceImage(RenderedOp newImage) {
  image.dispose();
  System.gc();
  image = newImage;
}
```

Khi chúng ta trích xuất các điểm chung ngay ở cấp độ siêu nhỏ như thế này, ta bắt đầu nhận ra các vi phạm nguyên lý SRP. Khi ấy, ta có thể di chuyển phương thức vừa tách sang một lớp khác. Điều đó nâng tầm mức độ hiển thị (visibility) của nó lên. Một thành viên khác trong nhóm có thể nhận ra cơ hội tiếp tục trừu tượng hóa phương thức mới đó và tái sử dụng nó trong một ngữ cảnh khác. Việc “tái sử dụng ở quy mô nhỏ” (*reuse in the small*) này có thể khiến độ phức tạp của toàn hệ thống thu nhỏ lại một cách đáng kể. Hiểu cách đạt được tái sử dụng ở quy mô nhỏ là yếu tố thiết yếu để tiến tới tái sử dụng ở quy mô lớn (*reuse in the large*).

Mẫu thiết kế TEMPLATE METHOD[^2] là một kỹ thuật phổ biến để loại bỏ sự trùng lặp ở mức cao hơn. Ví dụ:

**Listing 12-5: Lớp `VacationPolicy` chứa trùng lặp cấu trúc thuật toán**
```java
public class VacationPolicy {
  public void accrueUSDivisionVacation() {
    // code to calculate vacation based on hours worked to date
    // ...
    // code to ensure vacation meets US minimums
    // ...
    // code to apply vaction to payroll record
    // ...
  }
  public void accrueEUDivisionVacation() {
    // code to calculate vacation based on hours worked to date
    // ...
    // code to ensure vacation meets EU minimums
    // ...
    // code to apply vaction to payroll record
    // ...
  }
}
```

Mã nguồn trong cả `accrueUSDivisionVacation` và `accrueEuropeanDivisionVacation` phần lớn là giống hệt nhau, ngoại trừ phần tính toán mức tối thiểu theo quy định pháp luật. Phần nhỏ đó của thuật toán thay đổi tùy thuộc vào loại nhân viên.

Chúng ta có thể loại bỏ sự trùng lặp rõ rệt này bằng cách áp dụng mẫu TEMPLATE METHOD:

**Listing 12-6: Áp dụng TEMPLATE METHOD để loại bỏ trùng lặp trong `VacationPolicy`**
```java
abstract public class VacationPolicy {
  public void accrueVacation() {
    calculateBaseVacationHours();
    alterForLegalMinimums();
    applyToPayroll();
  }
  private void calculateBaseVacationHours() { /* ... */ };
  abstract protected void alterForLegalMinimums();
  private void applyToPayroll() { /* ... */ };
}

public class USVacationPolicy extends VacationPolicy {
  @Override protected void alterForLegalMinimums() {
    // US specific logic
  }
}

public class EUVacationPolicy extends VacationPolicy {
  @Override protected void alterForLegalMinimums() {
    // EU specific logic
  }
}
```

Các lớp con sẽ lấp đầy “khoảng trống” trong thuật toán `accrueVacation`, chỉ cung cấp đúng những mảnh thông tin không bị trùng lặp.

## Tính biểu đạt (Expressive)

Hầu hết chúng ta đều từng có trải nghiệm làm việc trên những đoạn mã rắc rối, rối rắm. Nhiều người trong chúng ta cũng từng tự tay tạo ra không ít đoạn mã rối rắm như thế. Viết ra đoạn mã mà *chính mình* hiểu thì rất dễ, bởi vào đúng thời điểm viết mã, ta đang đắm chìm sâu trong sự thấu hiểu về bài toán mình đang giải quyết. Nhưng những người bảo trì mã nguồn về sau sẽ không có được sự thấu hiểu sâu sắc đó ngay lập tức.

Phần lớn chi phí của một dự án phần mềm nằm ở công tác bảo trì dài hạn. Để giảm thiểu khả năng phát sinh lỗi khi đưa vào thay đổi mới, điều tối quan trọng là chúng ta phải hiểu được hệ thống đang làm gì. Khi các hệ thống ngày càng phức tạp, lập trình viên sẽ tốn ngày càng nhiều thời gian để hiểu chúng, và nguy cơ hiểu nhầm cũng ngày một lớn hơn. Do đó, mã nguồn phải thể hiện rõ ràng ý định của tác giả. Tác giả làm cho mã nguồn càng rõ ràng bao nhiêu, người khác càng tốn ít thời gian đọc hiểu bấy nhiêu. Điều này sẽ làm giảm số lượng lỗi và cắt giảm chi phí bảo trì.

Bạn có thể tăng tính biểu đạt bằng cách chọn những cái tên tốt. Chúng ta muốn khi nghe thấy tên của một lớp hoặc một hàm, ta sẽ không phải ngạc nhiên khi khám phá ra các trách nhiệm thực sự của nó.

Bạn cũng có thể tăng tính biểu đạt bằng cách giữ cho các hàm và lớp luôn nhỏ gọn. Các lớp và hàm nhỏ thường rất dễ đặt tên, dễ viết và dễ hiểu.

Bạn cũng có thể tăng tính biểu đạt bằng cách sử dụng hệ thống danh pháp chuẩn mực (standard nomenclature). Chẳng hạn, các mẫu thiết kế (design patterns) phần lớn phục vụ mục đích giao tiếp và biểu đạt ý đồ. Bằng cách sử dụng tên mẫu thiết kế chuẩn, như COMMAND hay VISITOR, ngay trong tên các lớp triển khai những mẫu đó, bạn có thể mô tả ngắn gọn và súc tích thiết kế của mình cho các lập trình viên khác.

Các bài kiểm thử đơn vị (unit tests) được viết tốt cũng mang tính biểu đạt rất cao. Một mục tiêu chính của kiểm thử là đóng vai trò như tài liệu hướng dẫn thông qua ví dụ (documentation by example). Một người đọc các bài kiểm thử của chúng ta phải có thể nhanh chóng nắm bắt được mục đích và hành vi của một lớp.

Nhưng cách quan trọng nhất để viết mã giàu tính biểu đạt là hãy *thực sự cố gắng*. Quá thường xuyên, chúng ta chỉ làm cho mã chạy được rồi vội vàng chuyển sang bài toán tiếp theo mà không dành đủ tâm trí để làm cho đoạn mã ấy dễ đọc với người kế tiếp. Hãy nhớ rằng, người kế tiếp có khả năng cao nhất phải đọc lại đoạn mã đó chính là bạn.

Vì vậy, hãy giữ một chút niềm tự hào về tay nghề của mình. Hãy dành thêm một chút thời gian cho từng hàm và từng lớp của bạn. Chọn những cái tên tốt hơn, chia nhỏ những hàm lớn thành các hàm nhỏ hơn, và nói chung là hãy chăm chút cho những gì bạn tạo ra. Sự tận tâm là một tài nguyên quý giá.

## Giảm thiểu số lượng lớp và phương thức (Minimal Classes and Methods)

Ngay cả những khái niệm cốt lõi như loại bỏ trùng lặp, tính biểu đạt của mã nguồn và nguyên lý SRP cũng có thể bị đẩy đi quá đà. Trong nỗ lực làm cho các lớp và phương thức trở nên nhỏ gọn, chúng ta có thể vô tình tạo ra quá nhiều lớp và phương thức vụn vặt. Vì vậy, quy tắc này khuyến nghị chúng ta đồng thời giữ cho tổng số lượng hàm và lớp ở mức thấp.

Số lượng lớp và phương thức phình to đôi khi là hệ quả của chủ nghĩa giáo điều vô nghĩa. Chẳng hạn, hãy xét một quy chuẩn lập trình khăng khăng đòi phải tạo một interface cho từng lớp một. Hoặc xét những lập trình viên luôn khăng khăng rằng dữ liệu (fields) và hành vi (behavior) lúc nào cũng phải tách rời thành các lớp dữ liệu và lớp hành vi riêng biệt. Những lối tư duy giáo điều như vậy cần bị phản đối, và thay vào đó ta nên áp dụng một cách tiếp cận thực tế (pragmatic) hơn.

Mục tiêu của chúng ta là giữ cho tổng thể hệ thống nhỏ gọn ngay trong khi vẫn giữ từng hàm và từng lớp nhỏ gọn. Tuy nhiên, hãy nhớ rằng đây là quy tắc có mức độ ưu tiên thấp nhất trong bốn quy tắc của Thiết kế Đơn giản. Vì thế, mặc dù việc giữ số lượng lớp và hàm ở mức thấp là quan trọng, nhưng có đầy đủ bài kiểm thử, loại bỏ sự trùng lặp và viết mã giàu tính biểu đạt vẫn quan trọng hơn.

## Kết luận (Conclusion)

Liệu có một tập hợp thực hành đơn giản nào có thể thay thế được kinh nghiệm không? Chắc chắn là không. Mặt khác, những thực hành được mô tả trong chương này và trong suốt cuốn sách này chính là dạng kết tinh từ hàng thập kỷ kinh nghiệm mà các tác giả đã tích lũy. Tuân theo thực hành thiết kế đơn giản có thể — và thực tế đã — khuyến khích, đồng thời giúp các lập trình viên tuân thủ những nguyên lý và mẫu thiết kế tốt đẹp mà nếu không có chúng, ta phải mất nhiều năm trời mới học được.

## Tài liệu tham khảo (Bibliography)

* **[XPE]**: *Extreme Programming Explained: Embrace Change*, Kent Beck, Addison-Wesley, 1999.
* **[GOF]**: *Design Patterns: Elements of Reusable Object Oriented Software*, Gamma et al., Addison-Wesley, 1996.

---

[^1]: [XPE].
[^2]: [GOF].
