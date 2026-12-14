# CHƯƠNG 6: ĐỐI TƯỢNG VÀ CẤU TRÚC DỮ LIỆU

Chúng tôi có lý do khi muốn giữ các biến ở phạm vi `private`. Chúng tôi không muốn bất kỳ ai khác phụ thuộc vào chúng. Chúng tôi muốn giữ sự tự do để có thể thay đổi kiểu dữ liệu hoặc cách triển khai của chúng bất cứ lúc nào mình muốn. Vậy tại sao rất nhiều lập trình viên lại tự động thêm getter và setter vào các đối tượng của họ, để lộ các biến `private` chẳng khác nào biến `public`?

## Trừu tượng hóa dữ liệu

Hãy xem xét sự khác biệt giữa Listing 6-1 và Listing 6-2. Cả hai đều đại diện cho dữ liệu của một điểm trên mặt phẳng Descartes. Tuy nhiên, một cái để lộ cách triển khai trong khi cái còn lại hoàn toàn che giấu nó.

| Listing 6-1 **Concrete Point** |
| --- |
```java
public class Point {
    public double x;
    public double y;
}
```

| Listing 6-2 **Abstract Point** |
| --- |
```java
public interface Point {
    double getX();
    double getY();
    void setCartesian(double x, double y);
    double getR();
    double getTheta();
    void setPolar(double r, double theta);
}
```

Cái hay của Listing 6-2 là không có cách nào bạn biết được cách triển khai bên dưới dùng hệ tọa độ vuông góc (Descartes) hay hệ tọa độ cực (polar) — thậm chí có thể không dùng cả hai! Vậy mà interface này vẫn rõ ràng đại diện cho một cấu trúc dữ liệu.

Nhưng nó không chỉ đại diện cho một cấu trúc dữ liệu. Các phương thức còn áp đặt một chính sách truy cập. Bạn có thể đọc từng tọa độ riêng lẻ một cách độc lập, nhưng bạn phải thiết lập cả hai tọa độ cùng lúc như một thao tác nguyên tử (atomic operation).

Mặt khác, Listing 6-1 thể hiện rất rõ ràng rằng nó được triển khai theo hệ tọa độ vuông góc và buộc chúng ta phải thao tác với các tọa độ đó một cách độc lập. Điều này làm lộ cách triển khai. Quả thật, nó vẫn sẽ làm lộ cách triển khai ngay cả khi các biến là `private` và chúng ta sử dụng các getter/setter cho từng biến riêng lẻ.

Ẩn đi cách triển khai không chỉ đơn giản là đặt một lớp các hàm xen giữa các biến. Ẩn đi cách triển khai là câu chuyện về sự trừu tượng hóa! Một class không chỉ đơn thuần đẩy các biến của nó ra ngoài thông qua getter và setter. Thay vào đó, nó cung cấp các interface trừu tượng cho phép người dùng thao tác với _bản chất_ của dữ liệu mà không cần biết đến cách triển khai bên trong.

Hãy xem xét Listing 6-3 và Listing 6-4. Cái đầu tiên sử dụng các thuật ngữ cụ thể để chỉ ra mức nhiên liệu của một phương tiện (vehicle), trong khi cái thứ hai làm điều tương tự nhưng với tỉ lệ phần trăm. Trong trường hợp cụ thể, bạn có thể chắc chắn rằng đây chỉ là những truy xuất đến các biến. Trong trường hợp trừu tượng, bạn hoàn toàn không có manh mối nào về hình thức của dữ liệu.

| Listing 6-3 **Concrete Vehicle** |
| --- |
```java
public interface Vehicle {
    double getFuelTankCapacityInGallons();
    double getGallonsOfGasoline();
}
```

| Listing 6-4 **Abstract Vehicle** |
| --- |
```java
public interface Vehicle {
    double getPercentFuelRemaining();
}
```

Trong cả hai trường hợp trên, lựa chọn thứ hai đều tốt hơn. Chúng ta không muốn tiết lộ chi tiết dữ liệu của mình, mà muốn diễn đạt dữ liệu dưới dạng các khái niệm trừu tượng. Điều này không chỉ đơn thuần đạt được bằng cách sử dụng các interface và/hoặc getter và setter. Cần phải suy nghĩ nghiêm túc về cách tốt nhất để biểu diễn dữ liệu mà một đối tượng chứa đựng. Lựa chọn tệ nhất là cứ vô tư thêm các getter và setter.

## Tính bất đối xứng giữa Dữ liệu và Đối tượng

Hai ví dụ trên cho thấy sự khác biệt giữa đối tượng (object) và cấu trúc dữ liệu (data structure). Đối tượng ẩn dữ liệu của chúng đằng sau các lớp trừu tượng và công khai các hàm thao tác trên dữ liệu đó. Cấu trúc dữ liệu phơi bày dữ liệu của chúng và không có các hàm mang nhiều ý nghĩa. Hãy quay lại và đọc câu đó một lần nữa. Lưu ý bản chất bổ sung cho nhau của hai định nghĩa này — chúng gần như hoàn toàn đối lập nhau. Sự khác biệt này có vẻ nhỏ nhặt, nhưng lại có những hệ quả rất sâu rộng.

Ví dụ, hãy xem đoạn code hình học theo kiểu hướng thủ tục trong Listing 6-5. Class `Geometry` thao tác trên ba class hình học. Các class hình học này là những cấu trúc dữ liệu đơn giản không có hành vi nào. Toàn bộ hành vi đều nằm trong class `Geometry`.

| Listing 6-5 **Procedural Shape** |
| --- |
```java
public class Square {
    public Point topLeft;
    public double side;
}

public class Rectangle {
    public Point topLeft;
    public double height;
    public double width;
}

public class Circle {
    public Point center;
    public double radius;
}

public class Geometry {
    public final double PI = 3.141592653589793;

    public double area(Object shape) throws NoSuchShapeException
    {
        if (shape instanceof Square) {
            Square s = (Square)shape;
            return s.side * s.side;
        }else if (shape instanceof Rectangle) {
            Rectangle r = (Rectangle)shape;
            return r.height * r.width;
        }
        else if (shape instanceof Circle) {
            Circle c = (Circle)shape;
            return PI * c.radius * c.radius;
        }
        throw new NoSuchShapeException();
    }
}
```

Các lập trình viên hướng đối tượng có thể nhăn mặt trước đoạn code này và phàn nàn rằng nó mang tính hướng thủ tục (procedural) — và họ nói đúng. Tuy nhiên, sự chê bai đó chưa chắc đã thỏa đáng. Hãy xem chuyện gì xảy ra nếu ta thêm một hàm `perimeter()` (tính chu vi) vào class `Geometry`: các class hình học sẽ hoàn toàn không bị ảnh hưởng! Mọi class khác phụ thuộc vào các hình này cũng không bị ảnh hưởng! Mặt khác, nếu tôi thêm một hình mới (chẳng hạn `Triangle`), tôi phải sửa tất cả các hàm trong `Geometry` để xử lý nó. Hãy đọc lại điều đó một lần nữa. Lưu ý rằng hai tình huống này hoàn toàn đối lập nhau.

Bây giờ hãy xem giải pháp hướng đối tượng trong Listing 6-6. Phương thức `area()` ở đây có tính đa hình, không cần class `Geometry`. Vì vậy nếu tôi thêm một hình mới, không có hàm hiện có nào bị ảnh hưởng; nhưng nếu tôi thêm một hàm mới, tất cả các class hình học đều phải thay đổi! (Có một số cách giải quyết quen thuộc với các nhà thiết kế hướng đối tượng giàu kinh nghiệm như mẫu VISITOR hay dual-dispatch, nhưng các kỹ thuật này có chi phí riêng và thường đưa cấu trúc trở lại gần giống chương trình hướng thủ tục.)

| Listing 6-6 **Polymorphic Shapes** |
| --- |
```java
public class Square implements Shape {
    private Point topLeft;
    private double side;

    public double area() {
        return side*side;
    }
}

public class Rectangle implements Shape {
    private Point topLeft;
    private double height;
    private double width;

    public double area() {
        return height * width;
    }
}

public class Circle implements Shape {
    private Point center;
    private double radius;
    public final double PI = 3.141592653589793;

    public double area() {
        return PI * radius * radius;
    }
}
```

Một lần nữa, chúng ta thấy bản chất bổ sung cho nhau của hai định nghĩa này; chúng gần như hoàn toàn đối lập nhau! Điều này phơi bày sự phân đôi cơ bản giữa đối tượng và cấu trúc dữ liệu:

>_Mã nguồn hướng thủ tục (code sử dụng cấu trúc dữ liệu) giúp dễ dàng thêm các hàm mới mà không cần phải thay đổi các cấu trúc dữ liệu hiện có. Mặt khác, mã nguồn hướng đối tượng (OO) giúp dễ dàng thêm các class mới mà không cần thay đổi các hàm hiện có._

Chiều ngược lại cũng đúng:

>_Mã nguồn hướng thủ tục khiến việc thêm cấu trúc dữ liệu mới trở nên khó khăn vì phải thay đổi tất cả các hàm. Mã nguồn hướng đối tượng khiến việc thêm hàm mới trở nên khó khăn vì phải thay đổi tất cả các class._

Vậy là những việc khó với hướng đối tượng thì lại dễ với hướng thủ tục, và những việc khó với hướng thủ tục thì lại dễ với hướng đối tượng!

Trong bất kỳ hệ thống phức tạp nào, sẽ có những lúc chúng ta muốn thêm các kiểu dữ liệu mới thay vì các hàm mới. Trong những trường hợp đó, đối tượng và lập trình hướng đối tượng là phù hợp nhất. Mặt khác, cũng có những lúc chúng ta muốn thêm các hàm mới thay vì kiểu dữ liệu mới. Trong trường hợp đó, mã nguồn hướng thủ tục và cấu trúc dữ liệu sẽ phù hợp hơn.

Các lập trình viên giàu kinh nghiệm biết rằng quan niệm _mọi thứ đều là đối tượng_ chỉ là chuyện hoang đường. Đôi khi bạn thực sự cần các cấu trúc dữ liệu đơn giản cùng với các hàm thủ tục thao tác trên chúng.

## Định luật Demeter (The Law of Demeter)

Có một nguyên tắc nổi tiếng được gọi là _Định luật Demeter_ (Law of Demeter), nói rằng một module không nên biết về cấu trúc bên trong của các đối tượng mà nó thao tác. Như chúng ta đã thấy trong phần trước, đối tượng ẩn dữ liệu của chúng và công khai các thao tác. Điều này có nghĩa là một đối tượng không nên phơi bày cấu trúc bên trong thông qua các hàm truy cập (accessor), vì làm vậy là phơi bày chứ không phải che giấu cấu trúc bên trong của nó.

Chính xác hơn, Định luật Demeter phát biểu rằng một phương thức _f_ của class _C_ chỉ nên gọi các phương thức của:

- _C_
- Một đối tượng được tạo bởi _f_
- Một đối tượng được truyền vào dưới dạng đối số của _f_
- Một đối tượng được lưu giữ trong một biến thực thể (instance variable) của _C_

Phương thức _f_ **không** nên gọi các phương thức trên những đối tượng được trả về bởi bất kỳ hàm nào trong số các hàm được phép nêu trên. Nói cách khác, chỉ nói chuyện với bạn bè, không nói chuyện với người lạ.

Đoạn code sau dường như vi phạm Định luật Demeter (cùng một số vấn đề khác) vì nó gọi hàm `getScratchDir()` trên giá trị trả về của `getOptions()`, rồi sau đó lại gọi `getAbsolutePath()` trên giá trị trả về của `getScratchDir()`.

```java
final String outputDir = ctxt.getOptions().getScratchDir().getAbsolutePath();
```

### Đắm tàu (Train Wrecks)

Dạng code này thường được gọi là _train wreck_ (đắm tàu) vì nó trông giống như một loạt các toa tàu nối đuôi nhau. Những chuỗi lời gọi hàm như thế này thường bị coi là phong cách cẩu thả và nên tránh [G36]. Thông thường tốt nhất là nên tách chúng ra như sau:

```java
Options opts = ctxt.getOptions();
File scratchDir = opts.getScratchDir();
final String outputDir = scratchDir.getAbsolutePath();
```

![Minh họa Train Wreck](../image/chap06_img01.png)

Hai đoạn code trên có vi phạm Định luật Demeter (LoD) không? Chắc chắn module chứa chúng biết rằng đối tượng `ctxt` chứa `options`, bên trong chứa thư mục tạm (`scratchDir`), và thư mục đó có đường dẫn tuyệt đối (`absolutePath`). Đó là quá nhiều kiến thức mà một hàm phải biết. Hàm gọi biết cách điều hướng qua rất nhiều đối tượng khác nhau.

Nhưng việc này có vi phạm LoD hay không còn phụ thuộc vào việc `ctxt`, `Options` và `ScratchDir` là các đối tượng hay chỉ đơn thuần là các cấu trúc dữ liệu. Nếu chúng là đối tượng, thì cấu trúc bên trong chúng phải được ẩn đi chứ không phải phơi bày, nên việc biết cấu trúc bên trong của chúng rõ ràng là vi phạm Định luật Demeter. Mặt khác, nếu `ctxt`, `Options` và `ScratchDir` chỉ là các cấu trúc dữ liệu không có hành vi, thì chúng vốn tự nhiên phơi bày cấu trúc bên trong và Định luật Demeter không áp dụng trong trường hợp này.

Việc sử dụng các hàm truy cập (getter/setter) khiến vấn đề trở nên mập mờ. Nếu code được viết như sau thì có lẽ chúng ta sẽ không đặt câu hỏi về việc vi phạm Định luật Demeter nữa:

```java
final String outputDir = ctxt.options.scratchDir.absolutePath;
```

Vấn đề này sẽ ít gây nhầm lẫn hơn nếu các cấu trúc dữ liệu đơn giản chỉ có biến `public` và không có hàm, trong khi các đối tượng có các biến `private` và các hàm `public`. Tuy nhiên, có những framework và tiêu chuẩn (ví dụ như "bean") đòi hỏi ngay cả các cấu trúc dữ liệu đơn giản cũng phải có các hàm truy cập (accessor và mutator).

### Cấu trúc lai (Hybrids)

Sự nhầm lẫn này đôi khi dẫn đến các cấu trúc lai không mong muốn: nửa đối tượng, nửa cấu trúc dữ liệu. Chúng có các hàm thực hiện những công việc quan trọng, đồng thời cũng có các biến `public` hoặc các hàm getter/setter `public` vốn về thực chất biến các biến `private` thành `public`, dụ dỗ các hàm bên ngoài sử dụng những biến đó theo cách một chương trình hướng thủ tục sử dụng cấu trúc dữ liệu (đôi khi hiện tượng này được gọi là Feature Envy trong [Refactoring]).

Những cấu trúc lai như vậy khiến việc thêm hàm mới trở nên khó khăn, đồng thời việc thêm cấu trúc dữ liệu mới cũng khó khăn không kém. Chúng gom lấy mặt tệ nhất của cả hai thế giới — hãy tránh tạo ra chúng. Chúng là dấu hiệu của một thiết kế rối rắm, nơi tác giả không chắc chắn — hoặc tệ hơn là không hề biết — liệu mình cần bảo vệ mã nguồn trước sự thay đổi của các hàm hay của các kiểu dữ liệu.

### Ẩn cấu trúc

Điều gì xảy ra nếu `ctxt`, `options` và `scratchDir` là các đối tượng có hành vi thực sự? Nếu vậy, vì đối tượng phải che giấu cấu trúc bên trong nên chúng ta không được phép điều hướng xuyên qua chúng. Vậy thì chúng ta lấy đường dẫn tuyệt đối của thư mục tạm bằng cách nào?

```java
ctxt.getAbsolutePathOfScratchDirectoryOption();
```

hay

```java
ctx.getScratchDirectoryOption().getAbsolutePath();
```

Lựa chọn đầu tiên có thể dẫn đến sự bùng nổ hàng loạt phương thức bên trong đối tượng `ctxt`. Lựa chọn thứ hai ngầm giả định rằng `getScratchDirectoryOption()` trả về một cấu trúc dữ liệu chứ không phải một đối tượng. Không lựa chọn nào thực sự ổn.

Nếu `ctxt` là một đối tượng, chúng ta nên bảo nó làm một việc gì đó, chứ không nên hỏi nó về cấu trúc bên trong. Vậy tại sao chúng ta lại cần đường dẫn tuyệt đối của thư mục tạm? Chúng ta định làm gì với nó? Hãy xem đoạn code (nằm cách đó nhiều dòng bên dưới) trong cùng một module:

```java
String outFile = outputDir + "/" + className.replace('.', '/') + ".class";
FileOutputStream fout = new FileOutputStream(outFile);
BufferedOutputStream bos = new BufferedOutputStream(fout);
```

Sự pha trộn giữa các mức độ chi tiết khác nhau [G34][G6] ở đây có phần đáng lo ngại. Dấu chấm, dấu gạch chéo, phần mở rộng tệp và các đối tượng `File` không nên bị trộn lẫn một cách cẩu thả với nhau cũng như trộn lẫn với đoạn mã bao quanh. Tuy nhiên, tạm bỏ qua điều đó, chúng ta thấy rằng mục đích của việc lấy đường dẫn tuyệt đối của thư mục tạm là để tạo một tệp tạm với tên cho trước.

Vậy điều gì sẽ xảy ra nếu ta bảo đối tượng `ctxt` thực hiện việc này?

```java
BufferedOutputStream bos = ctxt.createScratchFileStream(classFileName);
```

Trông rất hợp lý cho một đối tượng! Điều này cho phép `ctxt` che giấu cấu trúc bên trong và ngăn hàm hiện tại vi phạm Định luật Demeter bằng cách điều hướng qua những đối tượng mà nó không nên biết tới.

## Đối tượng truyền dữ liệu (Data Transfer Objects)

Dạng thuần túy nhất của cấu trúc dữ liệu là một class có các biến `public` và không có hàm. Dạng này đôi khi được gọi là đối tượng truyền dữ liệu (Data Transfer Object), hay DTO. DTO là các cấu trúc rất hữu ích, đặc biệt khi giao tiếp với cơ sở dữ liệu hoặc phân tích thông điệp từ socket, v.v. Chúng thường là bước đầu tiên trong chuỗi các giai đoạn chuyển đổi dữ liệu thô từ cơ sở dữ liệu thành các đối tượng trong mã nguồn ứng dụng.

Phổ biến hơn một chút là dạng "bean" như minh họa trong Listing 6-7. Bean có các biến `private` được thao tác bởi getter và setter. Tính bao đóng nửa vời (quasi-encapsulation) của bean có vẻ khiến một số người theo chủ nghĩa hướng đối tượng thuần túy cảm thấy yên tâm hơn, nhưng thường không mang lại lợi ích nào khác.

| Listing 6-7 **address.java** |
| --- |
```java
public class Address {
    private String street;
    private String streetExtra;
    private String city;
    private String state;
    private String zip;

    public Address(String street, String streetExtra,
                    String city, String state, String zip) {
        this.street = street;
        this.streetExtra = streetExtra;
        this.city = city;
        this.state = state;
        this.zip = zip;
    }

    public String getStreet() {
        return street;
    }

    public String getStreetExtra() {
        return streetExtra;
    }

    public String getCity() {
        return city;
    }

    public String getState() {
        return state;
    }

    public String getZip() {
        return zip;
    }
}
```

### Active Record

Active Record là một dạng đặc biệt của DTO. Chúng là các cấu trúc dữ liệu có biến `public` (hoặc truy cập kiểu bean), nhưng thường đi kèm các phương thức điều hướng như `save` và `find`. Thông thường các Active Record được ánh xạ trực tiếp từ các bảng trong cơ sở dữ liệu hoặc các nguồn dữ liệu khác.

Thật không may, chúng ta thường thấy các lập trình viên đối xử với những cấu trúc dữ liệu này như thể chúng là đối tượng bằng cách đưa các phương thức quy tắc nghiệp vụ vào chúng. Điều này rất bất tiện vì nó tạo ra một cấu trúc lai giữa cấu trúc dữ liệu và đối tượng.

Giải pháp tất nhiên là coi Active Record như một cấu trúc dữ liệu, đồng thời tạo các đối tượng riêng biệt chứa các quy tắc nghiệp vụ và ẩn dữ liệu bên trong của chúng đi (vốn có thể chỉ là các thực thể của Active Record).

## Kết luận

Đối tượng công khai hành vi và ẩn dữ liệu, giúp dễ dàng thêm các loại đối tượng mới mà không thay đổi các hành vi hiện có, nhưng lại khiến việc thêm hành vi mới vào các đối tượng hiện có trở nên khó khăn. Cấu trúc dữ liệu phơi bày dữ liệu và không có hành vi đáng kể nào, giúp dễ dàng thêm các hành vi mới cho các cấu trúc dữ liệu hiện có nhưng lại khiến việc thêm cấu trúc dữ liệu mới vào các hàm hiện có trở nên khó khăn.

Trong bất kỳ hệ thống nào, đôi khi chúng ta sẽ cần sự linh hoạt để thêm các kiểu dữ liệu mới, vì vậy ta ưu tiên dùng đối tượng cho phần đó của hệ thống. Những lúc khác, chúng ta lại cần sự linh hoạt để thêm các hành vi mới, và khi đó ta ưu tiên dùng kiểu dữ liệu và lập trình hướng thủ tục. Các nhà phát triển phần mềm giỏi hiểu rõ những vấn đề này mà không mang định kiến, từ đó chọn ra cách tiếp cận phù hợp nhất cho bài toán trước mắt.

## Tham khảo

[Refactoring]: _Refactoring: Improving the Design of Existing Code_, Martin Fowler et al., Addison-Wesley, 1999.