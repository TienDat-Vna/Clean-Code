# CHƯƠNG 11: HỆ THỐNG (SYSTEMS)

*Tác giả: TS. Kevin Dean Wampler*

![Hình minh họa Chương 11: Hệ thống](../image/chap11_image01.png)

> “Sự phức tạp giết chết tất cả. Nó hút cạn sinh lực của các lập trình viên, khiến sản phẩm trở nên khó lập kế hoạch, khó xây dựng và khó kiểm thử.”\
> — *Ray Ozzie, CTO, Microsoft Corporation*

## Bạn sẽ xây dựng một thành phố như thế nào?

Liệu một mình bạn có thể tự quản lý mọi chi tiết của một thành phố không? Chắc chắn là không. Ngay cả việc vận hành một thành phố sẵn có cũng đã quá sức với một người. Thế nhưng các thành phố vẫn vận hành trơn tru (hầu hết thời gian). Chúng hoạt động được là nhờ có nhiều nhóm người khác nhau quản lý từng mảng cụ thể của thành phố: hệ thống cấp nước, hệ thống điện, giao thông, thực thi pháp luật, quy chuẩn xây dựng, v.v. Một số người chịu trách nhiệm về bức tranh toàn cảnh, trong khi những người khác tập trung vào các chi tiết.

Các thành phố cũng vận hành được nhờ đã tiến hóa được các cấp độ **trừu tượng (abstraction)** và **tính mô-đun (modularity)** phù hợp, cho phép các cá nhân cùng những “bộ phận” họ quản lý làm việc hiệu quả ngay cả khi không cần nắm toàn bộ bức tranh lớn.

Mặc dù các nhóm phát triển phần mềm cũng thường được tổ chức theo cách tương tự, các hệ thống mà họ xây dựng lại thường thiếu đi sự tách biệt mối quan tâm và các cấp độ trừu tượng tương xứng. Mã sạch giúp chúng ta đạt được điều đó ở các cấp độ trừu tượng thấp hơn. Trong chương này, hãy cùng xem cách duy trì sự sạch sẽ ở cấp độ trừu tượng cao hơn — cấp độ hệ thống.

## Tách biệt việc xây dựng một hệ thống với việc sử dụng nó

Trước hết, hãy nhớ rằng **xây dựng (construction)** là một quá trình rất khác với **sử dụng (use)**. Ngay lúc tôi viết những dòng này, có một khách sạn mới đang được xây dựng ngoài cửa sổ chỗ tôi ở Chicago. Hôm nay nó mới là một khối bê tông thô với cần trục xây dựng và thang máy công trường gắn bên ngoài; những người bận rộn ở đó đều đội mũ bảo hộ và mặc đồ lao động. Khoảng một năm nữa, khách sạn sẽ hoàn thành. Cần trục và thang máy công trường sẽ biến mất. Tòa nhà sẽ sạch đẹp, được bao bọc bởi những bức tường kính và lớp sơn bắt mắt. Những người làm việc và lưu trú tại đó cũng sẽ mang diện mạo hoàn toàn khác.

> Hệ thống phần mềm nên tách biệt quá trình khởi động — khi các đối tượng ứng dụng được khởi tạo và các phụ thuộc được “kết nối” (wired) với nhau — khỏi logic chạy thực tế (runtime logic) diễn ra sau khi khởi động.

Quá trình khởi động là một **mối quan tâm (concern)** mà bất kỳ ứng dụng nào cũng phải giải quyết, và cũng là mối quan tâm đầu tiên chúng ta xem xét trong chương này. **Tách biệt các mối quan tâm (separation of concerns)** là một trong những kỹ thuật thiết kế lâu đời và quan trọng nhất trong nghề phần mềm.

Đáng tiếc là hầu hết các ứng dụng đều không tách biệt mối quan tâm này. Mã dành cho quá trình khởi động thường được viết chắp vá (ad hoc) và trộn lẫn với logic runtime. Dưới đây là một ví dụ điển hình:

```java
public Service getService() {
    if (service == null)
        service = new MyServiceImpl(...); // Good enough default for most cases?
    return service;
}
```

Đây là kỹ thuật **KHỞI TẠO/ĐÁNH GIÁ LƯỜI (LAZY INITIALIZATION/EVALUATION)**, và nó có một số ưu điểm: ta không phải chịu chi phí khởi tạo nếu thực tế không dùng đến đối tượng, nhờ đó thời gian khởi động có thể nhanh hơn; đồng thời ta cũng đảm bảo phương thức không bao giờ trả về `null`.

Tuy nhiên, lúc này ta đã tạo ra một sự phụ thuộc cứng (hard-coded dependency) vào `MyServiceImpl` cùng mọi thứ mà hàm tạo của nó yêu cầu (phần tôi đã lược bỏ bằng dấu `...`). Ta không thể biên dịch nếu chưa giải quyết xong các phụ thuộc này, ngay cả khi lúc chạy thực tế chẳng bao giờ dùng đến một đối tượng thuộc kiểu này!

Việc kiểm thử cũng trở thành vấn đề. Nếu `MyServiceImpl` là một đối tượng nặng nề, ta phải đảm bảo gán sẵn một **TEST DOUBLE** hoặc **MOCK OBJECT** thích hợp cho trường `service` trước khi phương thức này được gọi trong quá trình kiểm thử đơn vị [Mezzaros07]. Bởi vì logic khởi tạo bị trộn lẫn với luồng xử lý runtime thông thường, ta còn phải kiểm thử mọi nhánh thực thi (ví dụ nhánh kiểm tra `null` và khối lệnh bên trong nó). Ôm cả hai trách nhiệm này đồng nghĩa với việc phương thức đang làm nhiều hơn một việc, tức là ta đang vi phạm **Nguyên tắc Trách nhiệm Duy nhất (SRP)** ở mức độ nhỏ.

Có lẽ tệ nhất là ta không thể biết liệu `MyServiceImpl` có phải đối tượng phù hợp trong *mọi* tình huống hay không — như tôi đã hàm ý trong dòng comment. Tại sao lớp chứa phương thức này lại phải biết về ngữ cảnh toàn cục? Liệu ta có *bao giờ* chắc chắn đâu là đối tượng đúng để dùng ở đây không? Liệu một kiểu cụ thể duy nhất có thể phù hợp với mọi ngữ cảnh có thể xảy ra không?

Tất nhiên, chỉ một chỗ dùng `LAZY INITIALIZATION` chưa phải là thảm họa. Nhưng trên thực tế, trong một ứng dụng thường xuất hiện **rất nhiều** đoạn mã thiết lập nhỏ kiểu này. Hệ quả là chiến lược thiết lập toàn cục (nếu có) bị phân tán rải rác khắp ứng dụng, thiếu tính mô-đun và thường bị trùng lặp đáng kể.

Nếu nghiêm túc với việc xây dựng các hệ thống bài bản và vững chắc, chúng ta không bao giờ nên để những kỹ thuật tiện tay nhỏ nhặt làm phá vỡ tính mô-đun. Quá trình khởi động để khởi tạo và kết nối đối tượng cũng không ngoại lệ. Chúng ta nên mô-đun hóa quá trình này tách biệt hoàn toàn khỏi logic runtime thông thường, và đảm bảo có một chiến lược toàn cục, nhất quán để giải quyết các phụ thuộc chính.

### Tách biệt Main (Separation of Main)

Một cách để tách việc khởi tạo khỏi việc sử dụng là đơn giản chuyển toàn bộ khía cạnh khởi tạo sang `main` hoặc các mô-đun được `main` gọi, và thiết kế phần còn lại của hệ thống dựa trên giả định rằng mọi đối tượng đã được khởi tạo và kết nối đúng cách (xem Hình 11-1).

**Hình 11-1**\
**Tách biệt quá trình khởi tạo trong `main()` (Separating construction in `main()`)**

![Hình 11-1: Tách biệt quá trình khởi tạo trong main()](../image/chap11_image02.png)

Luồng điều khiển rất dễ theo dõi: hàm `main` khởi tạo các đối tượng cần thiết cho hệ thống rồi truyền chúng cho `application`, còn `application` chỉ việc sử dụng. Hãy chú ý hướng của các mũi tên phụ thuộc đi qua ranh giới giữa `main` và `application` — tất cả đều đi theo một chiều duy nhất, hướng ra xa `main`. Điều này có nghĩa là `application` hoàn toàn không biết gì về `main` hay về quá trình khởi tạo; nó chỉ mặc định rằng mọi thứ đã được xây dựng sẵn sàng đúng cách.

### Factories

Tất nhiên, đôi khi ta cần trao cho ứng dụng quyền quyết định *thời điểm* một đối tượng được tạo ra. Ví dụ, trong một hệ thống xử lý đơn hàng, ứng dụng phải tạo ra các đối tượng `LineItem` để thêm vào `Order`. Trong trường hợp này, ta có thể sử dụng mẫu thiết kế **ABSTRACT FACTORY** [GOF] để trao cho ứng dụng quyền kiểm soát thời điểm tạo `LineItem`, nhưng vẫn giữ các chi tiết về cách khởi tạo tách biệt khỏi mã nguồn ứng dụng (xem Hình 11-2).

**Hình 11-2**\
**Tách biệt quá trình khởi tạo bằng Factory (Separating construction with factory)**

![Hình 11-2: Tách biệt quá trình khởi tạo bằng Factory](../image/chap11_image03.png)

Một lần nữa, hãy để ý rằng mọi mũi tên phụ thuộc đều trỏ từ `main` sang ứng dụng `OrderProcessing`. Điều này có nghĩa là ứng dụng hoàn toàn tách rời khỏi chi tiết cách khởi tạo `LineItem` — khả năng đó nằm trong `LineItemFactoryImplementation` ở phía `main`. Dù vậy, ứng dụng vẫn nắm toàn quyền kiểm soát thời điểm các thể hiện `LineItem` được tạo ra và thậm chí có thể truyền các tham số hàm tạo đặc thù của ứng dụng.

### Dependency Injection

Một cơ chế mạnh mẽ để tách việc khởi tạo khỏi việc sử dụng là **Dependency Injection (DI)** — việc áp dụng nguyên lý **Đảo ngược Kiểm soát (Inversion of Control - IoC)** [Fowler] vào quản lý phụ thuộc. Đảo ngược kiểm soát chuyển các trách nhiệm thứ cấp từ một đối tượng sang các đối tượng khác được chuyên biệt hóa cho mục đích đó, qua đó hỗ trợ **Nguyên tắc Trách nhiệm Duy nhất (SRP)**. Trong bối cảnh quản lý phụ thuộc, một đối tượng không nên tự chịu trách nhiệm khởi tạo các phụ thuộc của chính mình; thay vào đó, nó nên giao trách nhiệm này cho một cơ chế “có thẩm quyền” khác, tức là đảo ngược quyền kiểm soát. Vì việc thiết lập hệ thống là một mối quan tâm toàn cục, cơ chế có thẩm quyền này thường là quy trình `main` hoặc một container chuyên dụng.

Tra cứu JNDI là một dạng triển khai “bán phần” của DI, trong đó một đối tượng yêu cầu một máy chủ thư mục (directory server) cung cấp một “dịch vụ” khớp với một tên cụ thể:

```java
MyService myService = (MyService) (jndiContext.lookup("NameOfMyService"));
```

Đối tượng gọi không kiểm soát kiểu cụ thể của đối tượng được trả về (tất nhiên miễn là nó triển khai đúng `interface`), nhưng đối tượng gọi vẫn đang **chủ động** tự đi tìm giải quyết phụ thuộc của mình.

**Dependency Injection đích thực (True Dependency Injection)** tiến thêm một bước nữa. Lớp không thực hiện bất kỳ bước trực tiếp nào để tự giải quyết các phụ thuộc — nó hoàn toàn thụ động. Thay vào đó, nó cung cấp các phương thức setter hoặc các tham số hàm tạo (hoặc cả hai) để *tiêm (inject)* các phụ thuộc vào. Trong quá trình khởi tạo, DI container sẽ khởi tạo các đối tượng cần thiết (thường là theo nhu cầu — on demand) và dùng các tham số hàm tạo hoặc setter đó để kết nối các phụ thuộc lại với nhau. Đối tượng phụ thuộc nào thực sự được sử dụng sẽ được chỉ định qua tệp cấu hình hoặc lập trình trong một mô-đun khởi tạo chuyên biệt.

Spring Framework [Spring] cung cấp DI container nổi tiếng nhất cho Java. Bạn định nghĩa các đối tượng cần kết nối với nhau trong một tệp cấu hình XML, sau đó yêu cầu các đối tượng cụ thể theo tên trong mã Java. Chúng ta sẽ xem một ví dụ ngay sau đây.

Thế còn ưu điểm của `LAZY INITIALIZATION` thì sao? Kỹ thuật này đôi khi vẫn hữu ích khi dùng DI. Thứ nhất, hầu hết các DI container sẽ không khởi tạo đối tượng cho đến khi thực sự cần đến. Thứ hai, nhiều container cung cấp cơ chế gọi factory hoặc tạo proxy, có thể dùng cho `LAZY EVALUATION` và các tối ưu hóa tương tự (tuy nhiên đừng quên rằng khởi tạo/đánh giá lười chỉ là một phép tối ưu hóa, và có thể là tối ưu hóa quá sớm!).

## Mở rộng quy mô (Scaling Up)

Các thành phố lớn lên từ những thị trấn, và thị trấn lớn lên từ các khu định cư nhỏ. Ban đầu, đường sá hẹp và gần như chưa hình thành, rồi chúng được trải nhựa và dần mở rộng theo thời gian. Các ngôi nhà nhỏ và bãi đất trống dần được lấp đầy bởi những tòa nhà lớn hơn, một số trong đó cuối cùng sẽ nhường chỗ cho các tòa nhà chọc trời.

Lúc đầu cũng chưa có các hạ tầng như điện, nước, thoát nước hay Internet. Những dịch vụ này chỉ dần được bổ sung khi dân số và mật độ xây dựng tăng lên.

Quá trình phát triển này không phải không có khó khăn. Đã bao nhiêu lần bạn lái xe nhích từng chút một qua một công trình “mở rộng” đường và tự hỏi: “Sao ngay từ đầu họ không xây con đường này đủ rộng luôn đi!?”

Nhưng điều đó không thể diễn ra theo cách nào khác được. Ai có thể biện minh cho chi phí xây một tuyến cao tốc sáu làn chạy xuyên qua giữa một thị trấn nhỏ chỉ vì dự đoán tương lai nó sẽ lớn lên? Và ai lại muốn một con đường như thế cắt ngang thị trấn của mình?

Việc nghĩ rằng chúng ta có thể làm ra một hệ thống hoàn hảo “ngay từ lần đầu tiên” chỉ là chuyện hoang đường. Thay vào đó, ta chỉ nên triển khai các yêu cầu (user stories) của ngày hôm nay, rồi tái cấu trúc và mở rộng hệ thống để triển khai các yêu cầu mới của ngày mai. Đó chính là bản chất của phát triển lặp và tăng dần trong Agile. Phát triển hướng kiểm thử (TDD), tái cấu trúc và mã sạch tạo ra từ đó giúp cách làm này vận hành trơn tru ở cấp độ mã nguồn.

Thế còn ở cấp độ hệ thống thì sao? Chẳng phải kiến trúc hệ thống cần phải được thiết kế trước sao? Chắc chắn nó không thể phát triển tăng dần từ đơn giản đến phức tạp được, đúng không?

> Hệ thống phần mềm có tính chất độc đáo so với các hệ thống vật lý. Kiến trúc của chúng **có thể** phát triển tăng dần, **miễn là** chúng ta duy trì được sự tách biệt mối quan tâm một cách đúng đắn.

Bản chất phi vật lý, dễ biến đổi của hệ thống phần mềm làm cho điều này trở nên khả thi, như ta sẽ thấy ngay sau đây. Trước tiên, hãy xét một phản ví dụ về một kiến trúc **không** tách biệt các mối quan tâm một cách thỏa đáng.

Các kiến trúc EJB1 và EJB2 đời đầu đã không tách biệt các mối quan tâm đúng mức và vì thế dựng lên những rào cản không cần thiết đối với sự phát triển tự nhiên của hệ thống. Hãy xét một **Entity Bean** cho lớp `Bank` cần lưu trữ bền vững. Một entity bean là biểu diễn trong bộ nhớ của dữ liệu quan hệ — nói cách khác, là một hàng trong bảng cơ sở dữ liệu.

Trước hết, bạn phải định nghĩa một giao diện cục bộ (trong cùng tiến trình - in-process) hoặc giao diện từ xa (JVM riêng biệt) để các client sử dụng. Listing 11-1 minh họa một giao diện cục bộ có thể có:

**Listing 11-1**\
**Một giao diện cục bộ EJB2 cho Bank EJB (An EJB2 local interface for a Bank EJB)**

```java
package com.example.banking;

import java.util.Collections;
import javax.ejb.*;

public interface BankLocal extends java.ejb.EJBLocalObject {
    String getStreetAddr1() throws EJBException;
    String getStreetAddr2() throws EJBException;
    String getCity() throws EJBException;
    String getState() throws EJBException;
    String getZipCode() throws EJBException;
    void setStreetAddr1(String street1) throws EJBException;
    void setStreetAddr2(String street2) throws EJBException;
    void setCity(String city) throws EJBException;
    void setState(String state) throws EJBException;
    void setZipCode(String zip) throws EJBException;
    Collection getAccounts() throws EJBException;
    void setAccounts(Collection accounts) throws EJBException;
    void addAccount(AccountDTO accountDTO) throws EJBException;
}
```

Tôi đã đưa vào vài thuộc tính cho địa chỉ của `Bank` và một tập hợp các tài khoản thuộc ngân hàng đó — mỗi tài khoản sẽ được quản lý dữ liệu bởi một `Account` EJB riêng biệt. Listing 11-2 trình bày lớp triển khai tương ứng cho bean `Bank`.

**Listing 11-2**\
**Lớp triển khai Entity Bean EJB2 tương ứng (The corresponding EJB2 Entity Bean Implementation)**

```java
package com.example.banking;

import java.util.Collections;
import javax.ejb.*;

public abstract class Bank implements javax.ejb.EntityBean {
    // Business logic...
    public abstract String getStreetAddr1();
    public abstract String getStreetAddr2();
    public abstract String getCity();
    public abstract String getState();
    public abstract String getZipCode();
    public abstract void setStreetAddr1(String street1);
    public abstract void setStreetAddr2(String street1);
    public abstract void setCity(String city);
    public abstract void setState(String state);
    public abstract void setZipCode(String zip);
    public abstract Collection getAccounts();
    public abstract void setAccounts(Collection accounts);

    public void addAccount(AccountDTO accountDTO) {
        InitialContext context = new InitialContext();
        AccountHomeLocal accountHome = context.lookup("AccountHomeLocal");
        AccountLocal account = accountHome.create(accountDTO);
        Collection accounts = getAccounts();
        accounts.add(account);
    }

    // EJB container logic
    public abstract void setId(Integer id);
    public abstract Integer getId();
    public Integer ejbCreate(Integer id) { ... }
    public void ejbPostCreate(Integer id) { ... }

    // The rest had to be implemented but were usually empty:
    public void setEntityContext(EntityContext ctx) {}
    public void unsetEntityContext() {}
    public void ejbActivate() {}
    public void ejbPassivate() {}
    public void ejbLoad() {}
    public void ejbStore() {}
    public void ejbRemove() {}
}
```

Ở đây tôi còn chưa liệt kê giao diện `LocalHome` tương ứng — về bản chất là một factory dùng để tạo đối tượng — cũng như chưa liệt kê bất kỳ phương thức tìm kiếm (finder/query) nào mà bạn có thể cần thêm cho `Bank`.

Cuối cùng, bạn còn phải viết một hoặc nhiều tệp mô tả triển khai XML (deployment descriptors) để khai báo chi tiết ánh xạ đối tượng–quan hệ (ORM) xuống kho lưu trữ bền vững, hành vi giao dịch mong muốn, các ràng buộc bảo mật, v.v.

Logic nghiệp vụ bị gắn chặt vào “container” ứng dụng EJB2. Bạn buộc phải kế thừa các kiểu của container và phải cung cấp hàng loạt phương thức vòng đời (lifecycle methods) mà container yêu cầu.

Chính vì sự phụ thuộc chặt chẽ vào một container nặng nề như vậy, việc kiểm thử đơn vị độc lập trở nên cực kỳ khó khăn. Bạn buộc phải giả lập (mock) cả container — vốn rất phức tạp — hoặc tốn rất nhiều thời gian triển khai (deploy) các EJB và bài kiểm thử lên một máy chủ thật. Việc tái sử dụng mã bên ngoài kiến trúc EJB2 gần như là bất khả thi do sự gắn kết quá chặt này.

Cuối cùng, ngay cả lập trình hướng đối tượng cũng bị suy yếu: một bean không thể kế thừa từ một bean khác. Hãy chú ý phần logic thêm tài khoản mới: trong các bean EJB2, người ta thường phải định nghĩa các “đối tượng truyền dữ liệu” (Data Transfer Objects - DTO) vốn chỉ là các cấu trúc (`struct`) không có hành vi. Điều này thường dẫn đến những kiểu dữ liệu dư thừa chứa cùng một thông tin và đòi hỏi hàng đống mã khuôn mẫu (boilerplate code) chỉ để sao chép dữ liệu từ đối tượng này sang đối tượng khác.

### Các mối quan tâm xuyên suốt (Cross-Cutting Concerns)

Kiến trúc EJB2 thực ra đã tiến khá gần tới sự tách biệt mối quan tâm thực sự ở một số khía cạnh. Ví dụ, các hành vi giao dịch, bảo mật và một phần hành vi lưu trữ bền vững (persistence) được khai báo trong các tệp mô tả triển khai, độc lập với mã nguồn.

Hãy chú ý rằng những mối quan tâm như lưu trữ bền vững (persistence) có xu hướng cắt ngang qua ranh giới đối tượng tự nhiên của miền nghiệp vụ (domain). Bạn muốn lưu trữ tất cả các đối tượng của mình theo cùng một chiến lược chung — chẳng hạn dùng một hệ quản trị cơ sở dữ liệu (DBMS) cụ thể thay vì tệp phẳng, tuân thủ những quy ước đặt tên nhất định cho bảng và cột, sử dụng ngữ nghĩa giao dịch nhất quán, v.v.

Về nguyên tắc, bạn có thể suy luận về chiến lược lưu trữ của mình theo cách mô-đun hóa và đóng gói gọn gàng. Thế nhưng trên thực tế, bạn lại phải rải gần như cùng một đoạn mã thực thi chiến lược đó vào hàng loạt đối tượng khác nhau. Chúng tôi gọi những mối quan tâm kiểu này là **các mối quan tâm xuyên suốt (cross-cutting concerns)**. Một lần nữa, bản thân framework lưu trữ có thể rất mô-đun, và logic nghiệp vụ của chúng ta khi đứng riêng lẻ cũng có thể rất mô-đun; vấn đề nằm ở điểm giao thoa chi tiết giữa các miền đó.

Trên thực tế, cách kiến trúc EJB xử lý tính bền vững, bảo mật và giao dịch đã “báo trước” sự ra đời của **Lập trình hướng khía cạnh (Aspect-Oriented Programming - AOP)** [AOSD], một phương pháp tổng quát nhằm khôi phục tính mô-đun cho các mối quan tâm xuyên suốt.

Trong AOP, các cấu trúc mô-đun gọi là **khía cạnh (aspects)** sẽ chỉ định những điểm nào trong hệ thống cần được điều chỉnh hành vi theo một cách nhất quán nhằm phục vụ một mối quan tâm cụ thể. Việc đặc tả này được thực hiện bằng một cơ chế khai báo hoặc lập trình ngắn gọn.

Lấy persistence làm ví dụ: bạn chỉ cần khai báo những đối tượng và thuộc tính nào (hoặc các mẫu của chúng) cần được lưu trữ, rồi ủy quyền các tác vụ lưu trữ đó cho persistence framework. Các thay đổi về hành vi sẽ được AOP framework áp dụng một cách **không xâm lấn (noninvasively)** lên mã đích (nghĩa là không cần sửa thủ công mã nguồn đích). Hãy cùng xem xét ba cơ chế aspect hoặc tương tự aspect trong Java.

## Java Proxies

Java proxy phù hợp với những tình huống đơn giản, chẳng hạn bao bọc (wrap) các lời gọi phương thức trên từng đối tượng hoặc lớp riêng lẻ. Tuy nhiên, các dynamic proxy có sẵn trong JDK chỉ hoạt động với **interface**. Để tạo proxy cho các **lớp (class)**, bạn phải dùng đến một thư viện thao tác bytecode như CGLIB, ASM hoặc Javassist [CGLIB], [ASM], [Javassist].

Listing 11-3 trình bày khung sườn của một JDK proxy dùng để bổ sung hỗ trợ lưu trữ (persistence) cho ứng dụng `Bank`, chỉ xét hai phương thức lấy và thiết lập danh sách tài khoản.

**Listing 11-3**\
**Ví dụ về JDK Proxy (JDK Proxy Example)**

```java
// Bank.java (suppressing package names...)
import java.util.*;

// The abstraction of a bank.
public interface Bank {
    Collection<Account> getAccounts();
    void setAccounts(Collection<Account> accounts);
}

// BankImpl.java
import java.util.*;

// The "Plain Old Java Object" (POJO) implementing the abstraction.
public class BankImpl implements Bank {
    private List<Account> accounts;

    public Collection<Account> getAccounts() {
        return accounts;
    }

    public void setAccounts(Collection<Account> accounts) {
        this.accounts = new ArrayList<Account>();
        for (Account account : accounts) {
            this.accounts.add(account);
        }
    }
}

// BankProxyHandler.java
import java.lang.reflect.*;
import java.util.*;

// "InvocationHandler" required by the proxy API.
public class BankProxyHandler implements InvocationHandler {
    private Bank bank;

    public BankProxyHandler(Bank bank) {
        this.bank = bank;
    }

    // Method defined in InvocationHandler
    public Object invoke(Object proxy, Method method, Object[] args)
            throws Throwable {
        String methodName = method.getName();
        if (methodName.equals("getAccounts")) {
            bank.setAccounts(getAccountsFromDatabase());
            return bank.getAccounts();
        } else if (methodName.equals("setAccounts")) {
            bank.setAccounts((Collection<Account>) args[0]);
            setAccountsToDatabase(bank.getAccounts());
            return null;
        } else {
            // ...
        }
    }

    // Lots of details here:
    protected Collection<Account> getAccountsFromDatabase() { ... }
    protected void setAccountsToDatabase(Collection<Account> accounts) { ... }
}

// Somewhere else...
Bank bank = (Bank) Proxy.newProxyInstance(
    Bank.class.getClassLoader(),
    new Class[] { Bank.class },
    new BankProxyHandler(new BankImpl())
);
```

Chúng ta đã định nghĩa một giao diện `Bank` sẽ được proxy bao bọc, và một *Plain Old Java Object (POJO)* là `BankImpl` để triển khai logic nghiệp vụ (chúng ta sẽ sớm bàn sâu hơn về POJO).

Proxy API yêu cầu một đối tượng `InvocationHandler` để nó gọi tới nhằm thực thi bất kỳ lời gọi phương thức `Bank` nào gửi đến proxy. Lớp `BankProxyHandler` của chúng ta sử dụng Java Reflection API để ánh xạ các lời gọi phương thức tổng quát tới các phương thức tương ứng trong `BankImpl`, v.v. [Goetz].

Có khá nhiều mã ở đây và nó tương đối phức tạp ngay cả với một trường hợp đơn giản như thế này. Việc dùng các thư viện thao tác bytecode cũng phức tạp tương tự. “Khối lượng” và độ phức tạp của mã chính là hai hạn chế lớn của proxy — chúng khiến việc tạo ra mã sạch trở nên khó khăn! Ngoài ra, proxy không cung cấp cơ chế để chỉ định các “điểm” thực thi trên phạm vi toàn hệ thống — thứ rất cần thiết cho một giải pháp AOP đích thực.

## Các Framework AOP thuần Java (Pure Java AOP Frameworks)

May mắn thay, hầu hết phần mã khuôn mẫu (boilerplate) của proxy có thể được xử lý tự động nhờ công cụ. Proxy được sử dụng ngầm bên trong nhiều framework Java — chẳng hạn Spring AOP và JBoss AOP [Spring], [JBoss] — để triển khai các aspect hoàn toàn bằng Java thuần (không cần dùng AspectJ). Trong Spring, bạn viết logic nghiệp vụ dưới dạng **Plain Old Java Objects (POJOs)**. Các POJO chỉ tập trung thuần túy vào miền nghiệp vụ của mình; chúng không hề phụ thuộc vào các framework doanh nghiệp (hay bất kỳ miền nào khác). Nhờ vậy, chúng đơn giản hơn về mặt khái niệm và dễ phát triển hướng kiểm thử (test drive) hơn. Tính đơn giản tương đối này giúp bạn dễ dàng đảm bảo mình đang triển khai đúng các yêu cầu người dùng, cũng như dễ bảo trì và mở rộng mã cho các yêu cầu tương lai.

Bạn tích hợp phần hạ tầng ứng dụng cần thiết — bao gồm các mối quan tâm xuyên suốt như lưu trữ bền vững, giao dịch, bảo mật, bộ nhớ đệm (caching), dự phòng lỗi (failover), v.v. — thông qua các tệp cấu hình khai báo hoặc API. Trong nhiều trường hợp, bạn thực chất đang cấu hình các aspect có sẵn trong thư viện Spring hoặc JBoss, nơi framework xử lý hoàn toàn minh bạch cơ chế dùng Java proxy hoặc thư viện bytecode phía sau. Những khai báo này điều khiển DI container khởi tạo các đối tượng chính và kết nối chúng lại với nhau khi cần.

Listing 11-4 trình bày một đoạn tiêu biểu trong tệp cấu hình Spring V2.5 (`app.xml`):

**Listing 11-4**\
**Tệp cấu hình Spring 2.X (Spring 2.X configuration file)**

```xml
<beans>
    ...
    <bean id="appDataSource"
          class="org.apache.commons.dbcp.BasicDataSource"
          destroy-method="close"
          p:driverClassName="com.mysql.jdbc.Driver"
          p:url="jdbc:mysql://localhost:3306/mydb"
          p:username="me"/>

    <bean id="bankDataAccessObject"
          class="com.example.banking.persistence.BankDataAccessObject"
          p:dataSource-ref="appDataSource"/>

    <bean id="bank"
          class="com.example.banking.model.Bank"
          p:dataAccessObject-ref="bankDataAccessObject"/>
    ...
</beans>
```

Mỗi “bean” giống như một lớp trong con “búp bê Nga” (Russian doll) lồng vào nhau: đối tượng nghiệp vụ `Bank` được bao bọc (proxy) bởi một đối tượng truy cập dữ liệu (DAO), và bản thân DAO lại được bao bọc bởi một nguồn dữ liệu trình điều khiển JDBC (xem Hình 11-3).

**Hình 11-3**\
**Mô hình “búp bê Nga” của các Decorator (The “Russian doll” of decorators)**

![Hình 11-3: Mô hình "búp bê Nga" của các Decorator](../image/chap11_image04.png)

Phía gọi (client) tưởng rằng mình đang gọi `getAccounts()` trực tiếp trên một đối tượng `Bank`, nhưng thực tế nó đang giao tiếp với lớp vỏ ngoài cùng của một chuỗi đối tượng **DECORATOR** [GOF] lồng nhau nhằm mở rộng hành vi cơ bản của `Bank` POJO. Ta hoàn toàn có thể bổ sung thêm các decorator khác cho giao dịch, caching, v.v.

Trong ứng dụng, ta chỉ cần vài dòng mã để yêu cầu DI container trả về các đối tượng cấp cao nhất của hệ thống như đã khai báo trong tệp XML:

```java
XmlBeanFactory bf =
    new XmlBeanFactory(new ClassPathResource("app.xml", getClass()));
Bank bank = (Bank) bf.getBean("bank");
```

Vì chỉ cần rất ít dòng mã Java phụ thuộc vào Spring, ứng dụng gần như được tách rời hoàn toàn khỏi Spring, loại bỏ toàn bộ vấn đề phụ thuộc chặt chẽ từng gặp ở các hệ thống như EJB2.

Dù XML có thể dài dòng và hơi khó đọc, “chính sách” khai báo trong các tệp cấu hình này vẫn đơn giản hơn nhiều so với logic proxy và aspect phức tạp vốn được ẩn đi và sinh tự động. Kiểu kiến trúc này hấp dẫn đến mức các framework như Spring đã thúc đẩy một cuộc đại tu toàn diện chuẩn EJB cho phiên bản 3. EJB3 phần lớn đi theo mô hình của Spring: hỗ trợ khai báo các mối quan tâm xuyên suốt bằng tệp cấu hình XML và/hoặc các annotation của Java 5.

Listing 11-5 minh họa đối tượng `Bank` của chúng ta được viết lại bằng EJB3:

**Listing 11-5**\
**Một Bank EJB viết bằng EJB3 (An EJB3 Bank EJB)**

```java
package com.example.banking.model;

import javax.persistence.*;
import java.util.ArrayList;
import java.util.Collection;

@Entity
@Table(name = "BANKS")
public class Bank implements java.io.Serializable {
    @Id
    @GeneratedValue(strategy = GenerationType.AUTO)
    private int id;

    @Embeddable // An object "inlined" in Bank's DB row
    public class Address {
        protected String streetAddr1;
        protected String streetAddr2;
        protected String city;
        protected String state;
        protected String zipCode;
    }

    @Embedded
    private Address address;

    @OneToMany(cascade = CascadeType.ALL, fetch = FetchType.EAGER,
               mappedBy = "bank")
    private Collection<Account> accounts = new ArrayList<Account>();

    public int getId() {
        return id;
    }

    public void setId(int id) {
        this.id = id;
    }

    public void addAccount(Account account) {
        account.setBank(this);
        accounts.add(account);
    }

    public Collection<Account> getAccounts() {
        return accounts;
    }

    public void setAccounts(Collection<Account> accounts) {
        this.accounts = accounts;
    }
}
```

Đoạn mã này sạch hơn rất nhiều so với mã EJB2 ban đầu. Một vài chi tiết về thực thể vẫn xuất hiện ở đây, nhưng nằm gọn bên trong các annotation. Vì không có thông tin nào bị trộn lẫn ra ngoài các annotation đó, mã nguồn vẫn sạch sẽ, rõ ràng, và do đó dễ dàng phát triển hướng kiểm thử (test drive), bảo trì, v.v.

Một phần hoặc toàn bộ thông tin lưu trữ trong các annotation này đều có thể chuyển sang tệp mô tả triển khai XML nếu muốn, để lại một POJO thực sự thuần túy. Nếu chi tiết ánh xạ lưu trữ không thường xuyên thay đổi, nhiều nhóm có thể chọn giữ nguyên các annotation, bởi chúng ít gây ra hệ lụy tiêu cực hơn rất nhiều so với sự xâm lấn của EJB2.

## AspectJ Aspects

Cuối cùng, công cụ đầy đủ tính năng nhất để tách biệt các mối quan tâm thông qua aspect là ngôn ngữ **AspectJ** [AspectJ], [Colyer] — một phần mở rộng của Java cung cấp hỗ trợ “hạng nhất” cho aspect như một cấu trúc mô-đun hóa. Các cách tiếp cận thuần Java do Spring AOP và JBoss AOP cung cấp đã đủ cho 80–90% các trường hợp mà aspect phát huy hiệu quả nhất. Tuy nhiên, AspectJ cung cấp một bộ công cụ vô cùng phong phú và mạnh mẽ để tách biệt mối quan tâm. Nhược điểm của AspectJ là bạn phải chấp nhận thêm một số công cụ mới cũng như học các cấu trúc ngôn ngữ và cách dùng đặc thù mới.

Những rào cản trong việc áp dụng AspectJ đã được giảm bớt phần nào nhờ “dạng annotation” được giới thiệu gần đây, cho phép dùng các annotation của Java 5 để định nghĩa aspect ngay bằng mã Java thuần. Ngoài ra, Spring Framework cũng cung cấp nhiều tính năng giúp việc tích hợp các aspect dựa trên annotation trở nên dễ dàng hơn nhiều đối với các nhóm có ít kinh nghiệm về AspectJ.

Một thảo luận đầy đủ về AspectJ nằm ngoài phạm vi của cuốn sách này. Bạn có thể tham khảo [AspectJ], [Colyer] và [Spring] để tìm hiểu thêm.

## Phát triển kiến trúc hệ thống theo hướng kiểm thử (Test Drive the System Architecture)

Không thể đánh giá thấp sức mạnh của việc tách biệt các mối quan tâm thông qua các cách tiếp cận giống aspect. Nếu bạn có thể viết logic miền nghiệp vụ của ứng dụng bằng các POJO — tách rời khỏi mọi mối quan tâm về kiến trúc ở cấp độ mã nguồn — thì bạn hoàn toàn có thể **phát triển kiến trúc của mình theo hướng kiểm thử (test drive)**. Bạn có thể cho kiến trúc tiến hóa từ đơn giản lên tinh vi khi cần, bằng cách áp dụng thêm các công nghệ mới đúng lúc có nhu cầu. Không nhất thiết phải làm **Thiết kế lớn ngay từ đầu (Big Design Up Front - BDUF)**. Trên thực tế, BDUF thậm chí còn có hại vì nó kìm hãm khả năng thích ứng với thay đổi — do tâm lý ngại vứt bỏ công sức đã bỏ ra trước đó và do các lựa chọn kiến trúc ban đầu chi phối lối suy nghĩ thiết kế về sau.

Các kiến trúc sư xây dựng buộc phải làm BDUF vì không thể thực hiện những thay đổi kiến trúc triệt để trên một công trình vật lý lớn một khi quá trình thi công đã tiến triển sâu. Mặc dù phần mềm cũng có “vật lý” riêng của nó (*software physics*) [Kolence], việc thực hiện thay đổi triệt để trong phần mềm hoàn toàn khả thi về mặt kinh tế **nếu** cấu trúc phần mềm tách biệt hiệu quả các mối quan tâm của nó.

Điều này đồng nghĩa ta có thể bắt đầu một dự án phần mềm bằng một kiến trúc “đơn giản đến ngây thơ” nhưng được tách rời khéo léo, nhanh chóng bàn giao các user story hoạt động được, rồi bổ sung dần hạ tầng khi mở rộng quy mô. Một số trang web lớn nhất thế giới đã đạt được độ sẵn sàng và hiệu năng cực cao — sử dụng các kỹ thuật data caching, bảo mật, ảo hóa rất phức tạp — một cách hiệu quả và linh hoạt chính nhờ các thiết kế ít ràng buộc và đơn giản hợp lý ở từng cấp độ trừu tượng và phạm vi.

Tất nhiên, điều này không có nghĩa là ta bước vào dự án “không có bánh lái”. Ta vẫn có những định hướng về phạm vi, mục tiêu, tiến độ chung của dự án, cũng như cấu trúc tổng thể dự kiến của hệ thống. Tuy nhiên, ta phải duy trì được khả năng xoay chuyển hướng đi để thích ứng với hoàn cảnh thay đổi.

Kiến trúc EJB đời đầu chỉ là một trong rất nhiều API nổi tiếng bị thiết kế quá mức cần thiết (over-engineered) và làm tổn hại sự tách biệt các mối quan tâm. Ngay cả những API được thiết kế tốt cũng có thể trở nên dư thừa khi chưa thực sự cần đến. Một API tốt phần lớn nên “biến mất” khỏi tầm nhìn trong hầu hết thời gian, để nhóm phát triển dồn phần lớn nỗ lực sáng tạo vào các user story đang triển khai. Nếu không, những ràng buộc kiến trúc sẽ cản trở việc mang lại giá trị tối ưu cho khách hàng một cách hiệu quả.

Tóm lại sau cuộc thảo luận dài này:

> Một kiến trúc hệ thống tối ưu bao gồm các miền mối quan tâm được mô-đun hóa, mỗi miền được triển khai bằng các Plain Old Java Objects (hoặc các đối tượng thuần tương đương). Các miền khác nhau được tích hợp lại với nhau bằng các Aspect hoặc các công cụ tương tự Aspect ít xâm lấn nhất. Kiến trúc như vậy có thể được phát triển hướng kiểm thử (test-driven), giống hệt như mã nguồn.

## Tối ưu hóa việc ra quyết định (Optimize Decision Making)

Tính mô-đun hóa và sự tách biệt các mối quan tâm cho phép quản lý và ra quyết định phi tập trung. Trong một hệ thống đủ lớn — dù là một thành phố hay một dự án phần mềm — không một cá nhân nào có thể đưa ra mọi quyết định.

Tất cả chúng ta đều biết tốt nhất là nên giao trách nhiệm cho những người có năng lực phù hợp nhất. Nhưng ta thường quên rằng **trì hoãn quyết định đến thời điểm muộn nhất có thể** cũng là điều tốt nhất. Đây không phải là sự lười biếng hay vô trách nhiệm; nó cho phép ta đưa ra những lựa chọn sáng suốt dựa trên thông tin đầy đủ nhất có thể. Một quyết định quá sớm là một quyết định dựa trên lượng kiến thức chưa tối ưu: ta sẽ có ít phản hồi từ khách hàng hơn, ít thời gian chiêm nghiệm về dự án hơn và ít trải nghiệm thực tế với các phương án triển khai của mình hơn.

> Sự linh hoạt mà một hệ thống POJO với các mối quan tâm được mô-đun hóa mang lại cho phép chúng ta đưa ra các quyết định tối ưu, đúng lúc (just-in-time), dựa trên tri thức mới nhất. Độ phức tạp của chính các quyết định này cũng được giảm bớt.

## Sử dụng các tiêu chuẩn một cách khôn ngoan, khi chúng mang lại giá trị rõ ràng

Xây dựng công trình là một kỳ quan đáng chiêm ngưỡng vì tốc độ thi công các tòa nhà mới (ngay cả giữa mùa đông khắc nghiệt) và vì những thiết kế phi thường có thể đạt được nhờ công nghệ ngày nay. Xây dựng là một ngành công nghiệp trưởng thành với các bộ phận, phương pháp và tiêu chuẩn được tối ưu hóa cao độ, đã tiến hóa dưới áp lực thực tế qua hàng thế kỷ.

Rất nhiều nhóm phát triển đã dùng kiến trúc EJB2 chỉ vì nó là một “tiêu chuẩn”, ngay cả khi những thiết kế nhẹ nhàng và trực tiếp hơn đã là quá đủ. Tôi từng chứng kiến nhiều nhóm bị ám ảnh bởi các tiêu chuẩn được thổi phồng mạnh mẽ mà đánh mất sự tập trung vào việc tạo ra giá trị cho khách hàng.

> Các tiêu chuẩn giúp việc tái sử dụng ý tưởng và thành phần trở nên dễ dàng hơn, dễ tuyển dụng nhân sự có kinh nghiệm phù hợp, đóng gói những ý tưởng hay và kết nối các thành phần với nhau. Tuy nhiên, quá trình xây dựng tiêu chuẩn đôi khi kéo dài quá lâu khiến ngành công nghiệp khó lòng chờ đợi, và một số tiêu chuẩn đánh mất sự gắn kết với nhu cầu thực sự của những người mà chúng được sinh ra để phục vụ.

## Hệ thống cần các ngôn ngữ chuyên biệt theo miền (Systems Need Domain-Specific Languages)

Ngành xây dựng, giống như hầu hết các lĩnh vực khác [Alexander], đã phát triển một ngôn ngữ giàu sắc thái với vốn từ vựng, thành ngữ và các mẫu giúp truyền tải thông tin cốt lõi một cách rõ ràng và súc tích. Trong lĩnh vực phần mềm, gần đây đã xuất hiện làn sóng quan tâm trở lại đối với việc tạo ra các **Ngôn ngữ chuyên biệt theo miền (Domain-Specific Languages - DSLs)** [DSL], [JMock] — đó là các ngôn ngữ kịch bản nhỏ độc lập hoặc các API viết trong ngôn ngữ chuẩn cho phép mã nguồn được viết sao cho đọc lên giống như một dạng văn xuôi có cấu trúc mà một chuyên gia trong miền nghiệp vụ có thể viết ra.

Một DSL tốt sẽ thu hẹp “khoảng cách giao tiếp” giữa khái niệm nghiệp vụ và đoạn mã triển khai nó, tương tự cách các thực hành Agile tối ưu hóa giao tiếp nội bộ trong nhóm và với các bên liên quan của dự án. Nếu bạn triển khai logic miền bằng chính ngôn ngữ mà chuyên gia miền sử dụng, rủi ro dịch sai yêu cầu nghiệp vụ sang mã triển khai sẽ giảm đi đáng kể.

Khi được dùng hiệu quả, DSL nâng cấp độ trừu tượng lên cao hơn cả các thành ngữ mã nguồn lẫn mẫu thiết kế. Chúng cho phép lập trình viên bộc lộ ý định của mã nguồn ở đúng cấp độ trừu tượng phù hợp.

> Ngôn ngữ chuyên biệt theo miền cho phép mọi cấp độ trừu tượng và mọi miền trong ứng dụng đều có thể được biểu diễn dưới dạng POJO, từ chính sách cấp cao cho tới các chi tiết cấp thấp.

## Kết luận

Hệ thống cũng phải sạch. Một kiến trúc xâm lấn sẽ lấn át logic miền nghiệp vụ và làm suy giảm tính linh hoạt (agility). Khi logic nghiệp vụ bị che khuất, chất lượng sẽ đi xuống vì lỗi dễ ẩn náu hơn và các user story trở nên khó triển khai hơn. Khi tính linh hoạt bị tổn hại, năng suất sẽ sụt giảm và những lợi ích của TDD cũng biến mất.

Ở mọi cấp độ trừu tượng, ý định phải thật rõ ràng. Điều này chỉ xảy ra khi bạn viết các POJO và sử dụng các cơ chế giống aspect để tích hợp các mối quan tâm triển khai khác một cách không xâm lấn.

Dù bạn đang thiết kế cả hệ thống hay từng mô-đun riêng lẻ, đừng bao giờ quên **sử dụng thứ đơn giản nhất có thể hoạt động được**.

## Tài liệu tham khảo

* **[Alexander]**: Christopher Alexander, *A Timeless Way of Building*, Oxford University Press, New York, 1979.
* **[AOSD]**: Aspect-Oriented Software Development portal, http://aosd.net
* **[ASM]**: ASM Home Page, http://asm.objectweb.org/
* **[AspectJ]**: http://eclipse.org/aspectj
* **[CGLIB]**: Code Generation Library, http://cglib.sourceforge.net/
* **[Colyer]**: Adrian Colyer, Andy Clement, George Hurley, Mathew Webster, *Eclipse AspectJ*, Pearson Education, Inc., Upper Saddle River, NJ, 2005.
* **[DSL]**: Domain-specific programming language, http://en.wikipedia.org/wiki/Domain-specific_programming_language
* **[Fowler]**: *Inversion of Control Containers and the Dependency Injection pattern*, http://martinfowler.com/articles/injection.html
* **[Goetz]**: Brian Goetz, *Java Theory and Practice: Decorating with Dynamic Proxies*, http://www.ibm.com/developerworks/java/library/j-jtp08305.html
* **[Javassist]**: Javassist Home Page, http://www.csg.is.titech.ac.jp/~chiba/javassist/
* **[JBoss]**: JBoss Home Page, http://jboss.org
* **[JMock]**: JMock — A Lightweight Mock Object Library for Java, http://jmock.org
* **[Kolence]**: Kenneth W. Kolence, *Software physics and computer performance measurements*, Proceedings of the ACM Annual Conference — Volume 2, Boston, Massachusetts, pp. 1024–1040, 1972.
* **[Spring]**: The Spring Framework, http://www.springframework.org
* **[Mezzaros07]**: *XUnit Patterns*, Gerard Mezzaros, Addison-Wesley, 2007.
* **[GOF]**: *Design Patterns: Elements of Reusable Object Oriented Software*, Gamma et al., Addison-Wesley, 1996.
