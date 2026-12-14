# CHƯƠNG 2: NHỮNG CÁI TÊN GIÀU Ý NGHĨA

*- Viết bởi Tim Ottinger*

## Giới thiệu

Tên gọi xuất hiện ở khắp mọi nơi trong phần mềm. Chúng ta đặt tên cho các biến, các hàm, các đối số, các lớp và các gói (package). Chúng ta đặt tên cho tệp mã nguồn và các thư mục chứa chúng. Chúng ta đặt tên cho tệp `.jar`, `.war` và `.ear`. Chúng ta liên tục đặt tên, đặt tên và đặt tên. Vì làm việc này nhiều đến thế, chúng ta nên làm thật tốt. Sau đây là một số quy tắc đơn giản để tạo nên những cái tên tốt.

## Dùng tên thể hiện rõ mục đích

Nói rằng tên gọi nên thể hiện rõ ý định thì dễ, nhưng điều chúng tôi muốn nhấn mạnh là chúng tôi hoàn toàn *nghiêm túc* về điều này. Chọn được một cái tên tốt tốn thời gian, nhưng về sau nó sẽ tiết kiệm nhiều thời gian hơn số đã bỏ ra. Vì vậy, hãy chăm chút cho các cái tên của bạn và thay đổi chúng ngay khi tìm thấy cái tên hay hơn. Mọi người đọc code của bạn (kể cả chính bạn) sẽ thấy hài lòng hơn nhiều khi bạn làm vậy.

Tên của biến, hàm hay lớp cần trả lời được mọi câu hỏi lớn: tại sao nó tồn tại, nó làm gì và nó được sử dụng như thế nào. Nếu một cái tên cần có chú thích đi kèm để giải thích, thì cái tên đó chưa thể hiện được ý định của nó.

```java
int d; // elapsed time in days
```

Tên `d` không tiết lộ điều gì cả. Nó không gợi lên khái niệm thời gian đã trôi qua, cũng chẳng gợi lên đơn vị ngày. Chúng ta nên chọn một cái tên nêu rõ thứ đang được đo lường và đơn vị đo của nó:

```java
int elapsedTimeInDays;
int daysSinceCreation;
int daysSinceModification;
int fileAgeInDays;
```

Chọn những cái tên thể hiện rõ ý định có thể giúp việc hiểu và chỉnh sửa code dễ dàng hơn rất nhiều. Đoạn code sau đây có mục đích gì?

```java
public List<int[]> getThem() {
    List<int[]> list1 = new ArrayList<int[]>();
    for (int[] x : theList)
        if (x[0] == 4)
            list1.add(x);
    return list1;
}
```

Tại sao lại khó biết đoạn code này đang làm gì? Không hề có biểu thức phức tạp nào. Khoảng trắng và thụt lề đều hợp lý. Chỉ có ba biến và hai hằng số được nhắc tới. Thậm chí chẳng có lớp phức tạp hay phương thức đa hình nào, chỉ có một danh sách các mảng (hoặc có vẻ là vậy).

Vấn đề không nằm ở tính đơn giản của code mà nằm ở *tính ngầm ẩn* (*implicity*) của nó: mức độ mà ngữ cảnh không được thể hiện tường minh ngay trong chính đoạn code. Đoạn code trên ngầm đòi hỏi chúng ta phải tự biết câu trả lời cho các câu hỏi sau:

1. `theList` chứa những loại phần tử gì?
2. Ý nghĩa của chỉ số `0` trong một phần tử của `theList` là gì?
3. Giá trị `4` có ý nghĩa gì?
4. Tôi sẽ sử dụng danh sách trả về như thế nào?

Câu trả lời không có mặt trong đoạn code mẫu, nhưng đáng lẽ phải có. Giả sử chúng ta đang viết trò chơi *Dò mìn* (*Minesweeper*). Ta biết rằng bàn chơi là một danh sách các ô vuông (*cell*) được đặt tên là `theList`. Hãy đổi tên nó thành `gameBoard`.

Mỗi ô trên bàn chơi được biểu diễn bằng một mảng đơn giản. Ta biết thêm rằng chỉ số `0` là vị trí lưu giá trị trạng thái (*status value*), và giá trị `4` nghĩa là ô đó "đã gắn cờ" (*flagged*). Chỉ bằng cách đặt tên cho những khái niệm này, chúng ta có thể cải thiện đoạn code lên đáng kể:

```java
public List<int[]> getFlaggedCells() {
    List<int[]> flaggedCells = new ArrayList<int[]>();
    for (int[] cell : gameBoard)
        if (cell[STATUS_VALUE] == FLAGGED)
            flaggedCells.add(cell);
    return flaggedCells;
}
```

Hãy để ý rằng tính đơn giản của đoạn code không hề thay đổi: nó vẫn có chính xác cùng số lượng toán tử, hằng số và mức độ lồng nhau. Nhưng đoạn code đã trở nên tường minh hơn rất nhiều.

Chúng ta có thể tiến xa hơn nữa bằng cách viết một lớp đơn giản cho các ô thay vì dùng mảng `int`. Lớp này có thể có một phương thức thể hiện rõ ý định (chẳng hạn `isFlagged`) để che giấu các con số ma thuật (*magic number*). Kết quả là phiên bản mới của hàm:

```java
public List<Cell> getFlaggedCells() {
    List<Cell> flaggedCells = new ArrayList<Cell>();
    for (Cell cell : gameBoard)
        if (cell.isFlagged())
            flaggedCells.add(cell);
    return flaggedCells;
}
```

Chỉ với những thay đổi tên gọi đơn giản này, không hề khó để hiểu điều gì đang diễn ra. Đó chính là sức mạnh của việc chọn tên tốt.

## Tránh gây sai lệch thông tin

Lập trình viên phải tránh để lại những manh mối sai lệch làm mờ đi ý nghĩa của code. Ta nên tránh những từ đã có nghĩa cố định khác với ý định của mình. Ví dụ, `hp`, `aix` và `sco` là những tên biến tồi vì chúng là tên các nền tảng hoặc biến thể Unix. Ngay cả khi bạn đang lập trình tính cạnh huyền (*hypotenuse*) và `hp` trông như một từ viết tắt hợp lý, nó vẫn có thể gây hiểu nhầm.

Đừng gọi một tập hợp các tài khoản là `accountList` trừ khi nó thực sự là một `List`.[^1] Từ `list` mang ý nghĩa rất cụ thể với các lập trình viên. Nếu cấu trúc chứa các tài khoản không thực sự là một `List`, cái tên đó có thể dẫn tới kết luận sai lầm. Do đó, `accountGroup`, `bunchOfAccounts` hoặc đơn giản là `accounts` sẽ tốt hơn.

[^1]: Như ta sẽ thấy ở phần sau, ngay cả khi cấu trúc chứa thực sự là một `List`, tốt hơn cũng không nên mã hóa kiểu cấu trúc dữ liệu vào tên biến.

Hãy cẩn trọng với những cái tên chỉ khác nhau một chút. Bạn mất bao lâu để nhận ra sự khác biệt tinh vi giữa `XYZControllerForEfficientHandlingOfStrings` ở một module và `XYZControllerForEfficientStorageOfStrings` ở một nơi khác xa hơn một chút? Hai cái tên này có hình dạng giống nhau đến đáng sợ.

Viết nhất quán cho các khái niệm tương tự là cung cấp thông tin; viết không nhất quán là gây sai lệch thông tin. Với các môi trường lập trình Java hiện đại, chúng ta được hỗ trợ tính năng tự động hoàn thành mã (*automatic code completion*). Ta chỉ cần gõ vài ký tự đầu của tên rồi nhấn tổ hợp phím tắt để nhận danh sách các gợi ý phù hợp. Sẽ rất hữu ích nếu tên của các khái niệm rất giống nhau được xếp cạnh nhau theo thứ tự bảng chữ cái và sự khác biệt giữa chúng thật rõ ràng, bởi lập trình viên thường chọn đối tượng chỉ dựa vào tên mà không xem tới các chú thích dài dòng hay thậm chí danh sách phương thức của lớp đó.

Một ví dụ thực sự tồi tệ khác về tên gây hiểu nhầm là việc dùng chữ `l` thường hoặc chữ `O` hoa làm tên biến, đặc biệt khi kết hợp với nhau. Vấn đề hiển nhiên là chúng trông gần như giống hệt hằng số `1` và `0`:

```java
int a = l;
if ( O == l )
    a = O1;
else
    l = 01;
```

Người đọc có thể nghĩ ví dụ này là bịa đặt, nhưng chúng tôi từng khảo sát những mã nguồn mà kiểu đặt tên như vậy xuất hiện nhan nhản. Trong một trường hợp, tác giả mã nguồn còn đề xuất dùng một phông chữ khác để sự khác biệt rõ hơn — một giải pháp buộc phải truyền miệng hoặc viết thành tài liệu cho mọi lập trình viên về sau. Trong khi vấn đề có thể được giải quyết dứt điểm mà không cần tạo thêm bất kỳ tài liệu thừa thãi nào chỉ bằng một việc đổi tên đơn giản.

## Tạo ra những sự khác biệt có ý nghĩa

Lập trình viên tự tạo ra rắc rối cho chính mình khi viết code chỉ để chiều lòng trình biên dịch hay trình thông dịch. Ví dụ, vì không thể dùng cùng một tên để chỉ hai thứ khác nhau trong cùng phạm vi, bạn có thể bị cám dỗ đổi tên một cách tùy tiện. Đôi khi việc này được thực hiện bằng cách cố tình viết sai chính tả một từ, dẫn đến tình huống trớ trêu là khi ai đó sửa lỗi chính tả thì chương trình lại không thể biên dịch được.[^2]

[^2]: Ví dụ như thói quen rất tệ là đặt tên biến `klass` chỉ vì từ `class` đã là từ khóa hoặc được dùng cho thứ khác.

Chỉ thêm các chuỗi số hay từ gây nhiễu là không đủ, cho dù trình biên dịch chấp nhận chúng. Nếu các cái tên phải khác nhau, thì chúng cũng phải mang ý nghĩa khác nhau.

Đặt tên theo chuỗi số (`a1`, `a2`, ..., `aN`) đi ngược lại hoàn toàn với việc đặt tên thể hiện ý định. Những tên như vậy không hẳn gây hiểu nhầm — chúng đơn giản là *không có thông tin*; chúng không cung cấp manh mối nào về ý định của tác giả. Hãy xem:

```java
public static void copyChars(char a1[], char a2[]) {
    for (int i = 0; i < a1.length; i++) {
        a2[i] = a1[i];
    }
}
```

Hàm này sẽ dễ đọc hơn rất nhiều khi `source` và `destination` được dùng làm tên tham số.

Các từ gây nhiễu (*noise words*) là một kiểu phân biệt vô nghĩa khác. Giả sử bạn có một lớp `Product`. Nếu bạn có thêm một lớp khác tên `ProductInfo` hoặc `ProductData`, bạn đã làm cho tên gọi khác nhau mà không hề làm cho ý nghĩa khác nhau. `Info` và `Data` là những từ gây nhiễu mơ hồ, cũng giống như `a`, `an` và `the`.

Lưu ý rằng không có gì sai khi dùng các quy ước tiền tố như `a` và `the` miễn là chúng tạo ra sự phân biệt có ý nghĩa. Ví dụ, bạn có thể dùng `a` cho mọi biến cục bộ và `the` cho mọi đối số của hàm.[^3] Vấn đề chỉ xảy ra khi bạn quyết định đặt tên một biến là `theZork` chỉ vì trước đó đã có một biến tên `zork`.

[^3]: Uncle Bob từng làm vậy trong C++ nhưng đã từ bỏ thói quen này vì các IDE hiện đại khiến nó không còn cần thiết.

Các từ gây nhiễu là thừa thãi. Từ `variable` không bao giờ nên xuất hiện trong tên biến. Từ `table` không bao giờ nên xuất hiện trong tên bảng. `NameString` có gì tốt hơn `Name`? Liệu `Name` có bao giờ là một số dấu phẩy động không? Nếu có, nó đã vi phạm quy tắc trước đó về tránh sai lệch thông tin. Hãy tưởng tượng bạn bắt gặp một lớp tên `Customer` và một lớp khác tên `CustomerObject`. Bạn phải hiểu sự khác biệt giữa chúng là gì? Lớp nào đại diện cho đường dẫn đúng nhất đến lịch sử thanh toán của khách hàng?

Có một ứng dụng thực tế minh họa cho lỗi này — chúng tôi đã đổi tên một chút để giữ bí mật cho người viết, nhưng dạng lỗi chính xác như sau:

```java
getActiveAccount();
getActiveAccounts();
getActiveAccountInfo();
```

Làm sao các lập trình viên trong dự án này có thể biết phải gọi hàm nào trong số đó?

Khi không có quy ước cụ thể, biến `moneyAmount` không thể phân biệt với `money`, `customerInfo` không thể phân biệt với `customer`, `accountData` không thể phân biệt với `account`, và `theMessage` không thể phân biệt với `message`. Hãy phân biệt các cái tên theo cách giúp người đọc hiểu rõ mỗi tên mang lại điều gì khác biệt.

## Dùng tên phát âm được

Con người rất giỏi với từ ngữ. Một phần đáng kể bộ não của chúng ta được dành riêng cho khái niệm ngôn từ. Và từ ngữ, theo định nghĩa, là thứ có thể phát âm được. Thật đáng tiếc nếu không tận dụng phần lớn bộ não vốn đã tiến hóa để xử lý ngôn ngữ nói. Vậy nên hãy đặt những cái tên phát âm được.

Nếu bạn không thể phát âm một cái tên, bạn không thể thảo luận về nó mà không nghe thật ngớ ngẩn: "Này, chỗ biến *bee cee arr three cee enn tee* này chúng ta có một *pee ess zee kyew int*, thấy không?" Điều này rất quan trọng bởi lập trình là một hoạt động mang tính xã hội.

Một công ty tôi biết đặt tên biến là `genymdhms` (*generation date, year, month, day, hour, minute, and second* – ngày, năm, tháng, ngày, giờ, phút, giây khởi tạo), nên mọi người đi quanh văn phòng đọc là "gen why emm dee aich emm ess". Tôi có thói quen hay phát âm nguyên văn theo mặt chữ nên tôi bắt đầu đọc nó là "gen-yah-mudda-hims". Về sau, hàng loạt nhà thiết kế và chuyên viên phân tích cũng gọi theo như thế, nghe vẫn thật ngớ ngẩn. Nhưng vì tất cả cùng hiểu câu chuyện đùa nên thấy khá vui. Dù vui hay không, chúng tôi vẫn đang dung túng cho những cái tên tồi. Các lập trình viên mới vào đều phải được giải thích ý nghĩa các biến rồi lại trao đổi với nhau bằng những từ bịa đặt ngớ ngẩn thay vì dùng thuật ngữ tiếng Anh chuẩn mực. Hãy so sánh:

```java
class DtaRcrd102 {
    private Date genymdhms;
    private Date modymdhms;
    private final String pszqint = "102";
    /* ... */
};
```

và

```java
class Customer {
    private Date generationTimestamp;
    private Date modificationTimestamp;
    private final String recordId = "102";
    /* ... */
};
```

Giờ đây một cuộc trao đổi mạch lạc đã trở nên khả thi: "Này Mikey, xem bản ghi này đi! Dấu thời gian khởi tạo (*generation timestamp*) lại được đặt là ngày mai! Sao lại thế được nhỉ?"

## Dùng tên tìm kiếm được

Các tên một chữ cái và các hằng số dạng số có một vấn đề đặc trưng: chúng không dễ tìm thấy trong một khối mã nguồn lớn.

Ta có thể dễ dàng dùng `grep` để tìm `MAX_CLASSES_PER_STUDENT`, nhưng con số `7` thì rắc rối hơn nhiều. Kết quả tìm kiếm có thể trả về chữ số `7` nằm trong tên tệp, trong các định nghĩa hằng số khác và trong vô số biểu thức mang mục đích hoàn toàn khác. Thậm chí còn tệ hơn khi hằng số là một con số dài và ai đó vô tình gõ đảo vị trí hai chữ số, vừa tạo ra lỗi vừa lọt khỏi kết quả tìm kiếm của lập trình viên.

Tương tự, tên `e` là lựa chọn tồi cho bất kỳ biến nào mà lập trình viên có thể cần tìm kiếm. Nó là chữ cái phổ biến nhất trong tiếng Anh và gần như xuất hiện trong mọi đoạn văn bản của mọi chương trình. Xét trên khía cạnh này, tên dài thắng thế tên ngắn, và bất kỳ tên tìm kiếm được nào cũng tốt hơn một hằng số trần trong code.

Quan điểm cá nhân của tôi là các tên một chữ cái CHỈ nên được dùng làm biến cục bộ bên trong các phương thức ngắn. *Độ dài của tên nên tương ứng với kích thước phạm vi sử dụng của nó* [N5]. Nếu một biến hoặc hằng số có thể xuất hiện hay được sử dụng ở nhiều nơi trong mã nguồn, bắt buộc phải đặt cho nó một cái tên thân thiện với việc tìm kiếm. Hãy so sánh:

```java
for (int j=0; j<34; j++) {
    s += (t[j]*4)/5;
}
```

và

```java
int realDaysPerIdealDay = 4;
const int WORK_DAYS_PER_WEEK = 5;
int sum = 0;
for (int j=0; j < NUMBER_OF_TASKS; j++) {
    int realTaskDays = taskEstimate[j] * realDaysPerIdealDay;
    int realTaskWeeks = (realdays / WORK_DAYS_PER_WEEK);
    sum += realTaskWeeks;
}
```

Lưu ý rằng `sum` ở ví dụ trên không phải là một cái tên quá đặc sắc nhưng ít nhất vẫn tìm kiếm được. Đoạn code đặt tên có ý định làm hàm dài hơn, nhưng hãy nghĩ xem việc tìm kiếm `WORK_DAYS_PER_WEEK` dễ dàng hơn biết bao nhiêu so với việc tìm mọi chỗ xuất hiện số `5` rồi lọc lại danh sách để tìm đúng những chỗ mang ý nghĩa mong muốn.

## Tránh mã hóa trong tên

Chúng ta đã có đủ thứ mã hóa phải xử lý rồi, đừng tự thêm gánh nặng cho mình. Việc mã hóa thông tin kiểu dữ liệu hay phạm vi vào tên biến chỉ làm tăng thêm công sức giải mã. Thật vô lý khi yêu cầu mỗi nhân viên mới phải học thêm một "ngôn ngữ" mã hóa nữa bên cạnh khối mã nguồn (vốn đã đồ sộ) mà họ phải làm quen. Đó là một gánh nặng tinh thần không cần thiết khi đang cố giải quyết bài toán. Các tên bị mã hóa hiếm khi phát âm được và rất dễ gõ sai.

### Ký pháp Hungary

Ngày trước, khi làm việc với những ngôn ngữ bị giới hạn độ dài tên gọi, chúng ta buộc phải vi phạm quy tắc này một cách bất đắc dĩ và đầy tiếc nuối. Fortran ép buộc mã hóa kiểu dữ liệu bằng chữ cái đầu tiên. Các phiên bản BASIC đời đầu chỉ cho phép một chữ cái đi kèm một chữ số. Ký pháp Hungary (*Hungarian Notation – HN*) đã đẩy cách làm này lên một tầm cao mới.

Ký pháp Hungary từng được xem là khá quan trọng ở thời Windows C API, khi mọi thứ đều là một integer handle, một con trỏ dài (long pointer), một con trỏ `void`, hoặc một trong nhiều cách cài đặt khác nhau của "chuỗi" (với công dụng và thuộc tính khác nhau). Trình biên dịch thời đó không kiểm tra kiểu dữ liệu, nên lập trình viên cần một cái nạng giúp họ nhớ kiểu dữ liệu.

Trong các ngôn ngữ hiện đại, chúng ta có hệ thống kiểu dữ liệu phong phú hơn nhiều, và trình biên dịch sẽ ghi nhớ cũng như cưỡng chế kiểm tra kiểu. Hơn nữa, xu hướng hiện nay là viết các lớp nhỏ hơn và các hàm ngắn hơn, giúp lập trình viên dễ dàng nhìn thấy ngay vị trí khai báo của từng biến mình đang dùng.

Lập trình viên Java không cần mã hóa kiểu dữ liệu. Các đối tượng được định kiểu mạnh (*strongly typed*), và các môi trường lập trình đã tiên tiến đến mức phát hiện lỗi kiểu dữ liệu từ rất lâu trước khi bạn chạy biên dịch! Do đó, ngày nay ký pháp Hungary và các dạng mã hóa kiểu khác đơn thuần chỉ là chướng ngại vật. Chúng khiến việc đổi tên hoặc đổi kiểu của biến, hàm, lớp trở nên khó khăn hơn; khiến code khó đọc hơn; và tạo ra nguy cơ hệ thống mã hóa đánh lừa chính người đọc:

```java
PhoneNumber phoneString;
// name not changed when type changed!
```

### Tiền tố cho biến thành viên

Bạn cũng không cần thêm tiền tố như `m_` vào biến thành viên (*member variable*) nữa. Các lớp và hàm của bạn nên đủ nhỏ để bạn không cần tới chúng. Đồng thời, bạn nên dùng một môi trường soạn thảo có khả năng tô màu hoặc làm nổi bật các biến thành viên để phân biệt chúng rõ ràng.

```java
public class Part {
    private String m_dsc; // The textual description
    void setName(String name) {
        m_dsc = name;
    }
}
```

Cải thiện thành:

```java
public class Part {
    String description;
    void setDescription(String description) {
        this.description = description;
    }
}
```

Bên cạnh đó, con người nhanh chóng học cách lờ đi tiền tố (hoặc hậu tố) để nhìn vào phần có ý nghĩa của tên. Càng đọc nhiều code, ta càng ít để ý tới tiền tố. Cuối cùng, các tiền tố trở thành rác thị giác vô hình và là dấu hiệu của những đoạn code lỗi thời.

### Giao diện và Lớp cài đặt

Đây đôi khi là một trường hợp đặc biệt cho việc mã hóa. Ví dụ, giả sử bạn đang xây dựng một ABSTRACT FACTORY để tạo các hình khối. Factory này là một giao diện (*interface*) và được hiện thực bởi một lớp cụ thể (*concrete class*). Bạn nên đặt tên chúng là gì? `IShapeFactory` và `ShapeFactory` ư? Tôi thích giữ cho các giao diện không bị trang trí thừa. Tiền tố `I` rất phổ biến trong các hệ thống cũ, nhẹ thì gây mất tập trung, nặng thì tiết lộ quá nhiều chi tiết. Tôi không muốn người dùng phải biết tôi đang trao cho họ một giao diện; tôi chỉ muốn họ biết đó là một `ShapeFactory`. Vì vậy, nếu bắt buộc phải mã hóa tên cho giao diện hoặc lớp cài đặt, tôi sẽ chọn mã hóa lớp cài đặt. Gọi nó là `ShapeFactoryImp`, hay thậm chí cái tên xấu xí `CShapeFactory`, vẫn tốt hơn là mã hóa tên giao diện.

## Tránh ép người đọc phải tự ánh xạ trong đầu (Mental Mapping)

Người đọc không nên phải tự dịch thầm trong đầu các cái tên của bạn sang những cái tên khác mà họ đã quen thuộc. Vấn đề này thường nảy sinh khi bạn không dùng thuật ngữ của miền bài toán lẫn thuật ngữ của miền giải pháp.

Đây chính là vấn đề của các tên biến một chữ cái. Tất nhiên, một biến đếm vòng lặp có thể được đặt là `i`, `j` hoặc `k` (nhưng đừng bao giờ dùng `l`!) nếu phạm vi của nó rất nhỏ và không xung đột với tên nào khác. Điều này chấp nhận được vì các tên một chữ cái cho biến đếm vòng lặp đã là truyền thống. Tuy nhiên, trong hầu hết các ngữ cảnh khác, tên một chữ cái là lựa chọn tồi; nó chỉ là một ký hiệu giữ chỗ buộc người đọc phải tự ánh xạ trong đầu sang khái niệm thực sự. Không có lý do nào tệ hơn cho việc đặt tên biến là `c` chỉ vì `a` và `b` đã bị dùng mất.

Nhìn chung, lập trình viên là những người khá thông minh. Và người thông minh đôi khi thích phô diễn trí tuệ bằng cách thể hiện khả năng ghi nhớ và xoay xở trong đầu. Xét cho cùng, nếu bạn có thể nhớ chắc chắn rằng `r` là *phiên bản viết thường của URL đã loại bỏ host và scheme*, rõ ràng bạn rất thông minh.

Một điểm khác biệt giữa lập trình viên thông minh và lập trình viên chuyên nghiệp là người chuyên nghiệp hiểu rằng *sự rõ ràng là tối thượng*. Người chuyên nghiệp dùng trí tuệ của mình vì mục đích tốt đẹp và viết ra những dòng code mà người khác có thể hiểu được.

## Tên lớp

Tên lớp và đối tượng nên là danh từ hoặc cụm danh từ, như `Customer`, `WikiPage`, `Account` và `AddressParser`. Tránh các từ như `Manager`, `Processor`, `Data` hay `Info` trong tên lớp. Tên lớp không nên là động từ.

## Tên phương thức

Tên phương thức nên là động từ hoặc cụm động từ như `postPayment`, `deletePage` hay `save`. Các phương thức truy cập (*accessor*), chỉnh sửa (*mutator*) và kiểm tra (*predicate*) nên được đặt tên theo giá trị của chúng với tiền tố `get`, `set` và `is` theo chuẩn JavaBean.[^4]

[^4]: http://java.sun.com/products/javabeans/docs/spec.html

```java
string name = employee.getName();
customer.setName("mike");
if (paycheck.isPosted())...
```

Khi các hàm khởi tạo (*constructor*) bị nạp chồng (*overloaded*), hãy sử dụng các phương thức khởi tạo tĩnh (*static factory method*) có tên mô tả rõ các đối số. Ví dụ:

```java
Complex fulcrumPoint = Complex.FromRealNumber(23.0);
```

nhìn chung tốt hơn:

```java
Complex fulcrumPoint = new Complex(23.0);
```

Hãy cân nhắc ép buộc việc sử dụng các phương thức tĩnh này bằng cách đặt các hàm khởi tạo tương ứng ở mức `private`.

## Đừng cố tỏ ra dí dỏm

Nếu các cái tên quá hóm hỉnh, chúng sẽ chỉ dễ nhớ đối với những người cùng gu hài hước với tác giả — và chỉ trong lúc họ còn nhớ câu chuyện đùa đó. Liệu họ có biết hàm tên `HolyHandGrenade` dùng để làm gì không? Nghe thì vui tai đấy, nhưng trong trường hợp này `DeleteItems` hẳn là cái tên tốt hơn nhiều. Hãy chọn sự rõ ràng thay vì giá trị giải trí.

Sự dí dỏm quá đà trong code thường xuất hiện dưới dạng khẩu ngữ hoặc tiếng lóng. Ví dụ, đừng dùng `whack()` để chỉ `kill()`. Đừng đưa những câu đùa mang tính văn hóa địa phương như `eatMyShorts()` để thay cho `abort()`.

*Hãy nói đúng điều bạn muốn nói. Hãy nghĩ đúng điều bạn nói ra.*

## Chọn một từ cho mỗi khái niệm

Hãy chọn một từ duy nhất cho một khái niệm trừu tượng và kiên trì sử dụng nó. Ví dụ, thật rối rắm khi có cả `fetch`, `retrieve` và `get` làm các phương thức tương đương nhau ở các lớp khác nhau. Làm sao bạn nhớ được tên phương thức nào đi với lớp nào? Đáng buồn là bạn thường phải nhớ công ty, nhóm hay cá nhân nào đã viết thư viện hay lớp đó để đoán xem thuật ngữ nào đã được dùng. Nếu không, bạn sẽ tốn rất nhiều thời gian tra cứu các tệp khai báo và các đoạn code mẫu trước đó.

Các môi trường soạn thảo hiện đại như Eclipse và IntelliJ cung cấp gợi ý theo ngữ cảnh, chẳng hạn danh sách các phương thức bạn có thể gọi trên một đối tượng nhất định. Nhưng lưu ý rằng danh sách đó thường không hiển thị các chú thích bạn viết quanh tên hàm và danh sách tham số. May mắn lắm nó mới hiển thị tên tham số từ khai báo hàm. Các tên hàm phải tự đứng vững một mình và phải nhất quán để bạn có thể chọn đúng phương thức mà không cần dò tìm thêm.

Tương tự, thật khó hiểu khi có cả `controller`, `manager` và `driver` trong cùng một mã nguồn. Sự khác biệt cốt lõi giữa `DeviceManager` và `ProtocolController` là gì? Tại sao cả hai không cùng là `controller` hay cùng là `manager`? Hay thực ra cả hai đều là `Driver`? Tên gọi khác nhau khiến bạn mặc định rằng hai đối tượng đó thuộc hai loại hoàn toàn khác nhau ngoài việc thuộc hai lớp khác nhau.

Một hệ thống từ vựng nhất quán là món quà vô giá cho những lập trình viên phải sử dụng code của bạn.

## Đừng chơi chữ

Tránh sử dụng cùng một từ cho hai mục đích khác nhau. Dùng cùng một thuật ngữ cho hai ý tưởng khác nhau về bản chất chính là một kiểu chơi chữ (*pun*).

Nếu bạn tuân theo quy tắc *Chọn một từ cho mỗi khái niệm*, có thể bạn sẽ có nhiều lớp cùng sở hữu một phương thức `add`. Miễn là danh sách tham số và giá trị trả về của các phương thức `add` này tương đương nhau về mặt ngữ nghĩa thì mọi thứ đều ổn.

Tuy nhiên, ai đó có thể quyết định dùng từ `add` vì muốn "nhất quán" ngay cả khi nó không thực sự thực hiện phép cộng/thêm theo cùng một nghĩa. Giả sử ta có nhiều lớp trong đó `add` tạo ra một giá trị mới bằng cách cộng hoặc nối hai giá trị hiện có. Bây giờ, giả sử ta viết một lớp mới có phương thức đưa tham số duy nhất của nó vào một tập hợp (*collection*). Ta có nên gọi phương thức này là `add` không? Nghe có vẻ nhất quán vì có nhiều phương thức `add` khác, nhưng trong trường hợp này ngữ nghĩa đã khác hẳn, nên ta nên dùng một cái tên như `insert` hoặc `append`. Gọi phương thức mới này là `add` sẽ trở thành một phép chơi chữ gây hiểu nhầm.

Mục tiêu của chúng ta, với tư cách là tác giả, là làm cho code dễ hiểu nhất có thể. Chúng ta muốn code của mình là thứ có thể đọc lướt nhanh mà hiểu ngay, chứ không phải một đề tài nghiên cứu chuyên sâu. Chúng ta muốn theo mô hình sách phổ thông — nơi tác giả chịu trách nhiệm diễn đạt sao cho thật rõ ràng — chứ không phải mô hình học thuật, nơi học giả phải tự đào bới ý nghĩa từ bài báo.

## Dùng tên trong miền giải pháp

Hãy nhớ rằng người đọc code của bạn sẽ là các lập trình viên. Vì vậy, hãy mạnh dạn dùng các thuật ngữ khoa học máy tính (CS), tên thuật toán, tên mẫu thiết kế (*pattern*), thuật ngữ toán học, v.v. Không khôn ngoan chút nào nếu lấy mọi cái tên từ miền bài toán nghiệp vụ, bởi ta không muốn đồng nghiệp phải chạy đi chạy lại hỏi khách hàng xem từng cái tên nghĩa là gì khi họ vốn đã biết khái niệm đó dưới một cái tên kỹ thuật khác.

Cái tên `AccountVisitor` mang lại rất nhiều thông tin cho lập trình viên quen thuộc với mẫu thiết kế VISITOR. Có lập trình viên nào không biết `JobQueue` là gì không? Có rất nhiều công việc thuần túy kỹ thuật mà lập trình viên phải làm. Chọn tên kỹ thuật trong miền giải pháp cho những thứ đó thường là lựa chọn hợp lý nhất.

## Dùng tên trong miền bài toán

Khi không có "ngôn ngữ lập trình viên" nào tương ứng với việc bạn đang làm, hãy lấy tên từ miền bài toán (*problem domain*). Ít nhất thì lập trình viên bảo trì code của bạn sau này có thể hỏi một chuyên gia nghiệp vụ xem nó có nghĩa là gì.

Tách biệt các khái niệm thuộc miền giải pháp và miền bài toán là một phần công việc của lập trình viên và nhà thiết kế giỏi. Phần mã nguồn gắn liền hơn với các khái niệm thuộc miền bài toán nên sử dụng tên gọi lấy từ miền bài toán.

## Thêm ngữ cảnh có ý nghĩa

Chỉ có rất ít cái tên tự thân đã rõ nghĩa — phần lớn thì không. Thay vào đó, bạn cần đặt các cái tên vào trong ngữ cảnh cho người đọc bằng cách gói chúng trong các lớp, hàm hoặc không gian tên (*namespace*) được đặt tên tốt. Khi mọi cách khác đều không khả thi, thêm tiền tố vào tên có thể là giải pháp cuối cùng.

Hãy tưởng tượng bạn có các biến tên là `firstName`, `lastName`, `street`, `houseNumber`, `city`, `state` và `zipcode`. Khi đứng cùng nhau, rõ ràng chúng tạo thành một địa chỉ. Nhưng nếu bạn chỉ thấy biến `state` đứng một mình trong một phương thức thì sao? Liệu bạn có tự động suy ra được nó là một phần của địa chỉ không?

Bạn có thể bổ sung ngữ cảnh bằng cách dùng tiền tố: `addrFirstName`, `addrLastName`, `addrState`, v.v. Ít nhất người đọc sẽ hiểu các biến này thuộc về một cấu trúc lớn hơn. Tất nhiên, giải pháp tốt hơn nhiều là tạo một lớp tên là `Address`. Khi đó, ngay cả trình biên dịch cũng biết các biến này thuộc về một khái niệm lớn hơn.

Hãy xem phương thức trong *Listing 2-1*. Các biến có cần một ngữ cảnh rõ nghĩa hơn không? Tên hàm chỉ cung cấp một phần ngữ cảnh; phần còn lại nằm trong thuật toán. Sau khi đọc hết hàm, bạn mới thấy ba biến `number`, `verb` và `pluralModifier` là một phần của thông báo "thống kê phỏng đoán" (*guess statistics*). Đáng tiếc là ngữ cảnh này phải suy luận mới ra. Khi mới nhìn vào phương thức, ý nghĩa của các biến khá mờ mịt.

**Listing 2-1: Các biến với ngữ cảnh không rõ ràng**

```java
private void printGuessStatistics(char candidate, int count) {
    String number;
    String verb;
    String pluralModifier;
    if (count == 0) {
        number = "no";
        verb = "are";
        pluralModifier = "s";
    } else if (count == 1) {
        number = "1";
        verb = "is";
        pluralModifier = "";
    } else {
        number = Integer.toString(count);
        verb = "are";
        pluralModifier = "s";
    }
    String guessMessage = String.format(
        "There %s %s %s%s", verb, number, candidate, pluralModifier
    );
    print(guessMessage);
}
```

Hàm này hơi dài và các biến được dùng xuyên suốt bên trong. Để tách hàm thành những phần nhỏ hơn, ta cần tạo một lớp `GuessStatisticsMessage` và biến ba biến đó thành các trường (*field*) của lớp này. Cách này cung cấp ngữ cảnh rõ ràng cho cả ba biến: chúng chắc chắn là một phần của `GuessStatisticsMessage`. Việc cải thiện ngữ cảnh cũng cho phép thuật toán trở nên sạch sẽ hơn nhiều bằng cách chia nhỏ thành nhiều hàm ngắn hơn. *(Xem Listing 2-2.)*

**Listing 2-2: Các biến đã có ngữ cảnh rõ ràng**

```java
public class GuessStatisticsMessage {
    private String number;
    private String verb;
    private String pluralModifier;

    public String make(char candidate, int count) {
        createPluralDependentMessageParts(count);
        return String.format(
            "There %s %s %s%s",
            verb, number, candidate, pluralModifier
        );
    }

    private void createPluralDependentMessageParts(int count) {
        if (count == 0) {
            thereAreNoLetters();
        } else if (count == 1) {
            thereIsOneLetter();
        } else {
            thereAreManyLetters(count);
        }
    }

    private void thereAreManyLetters(int count) {
        number = Integer.toString(count);
        verb = "are";
        pluralModifier = "s";
    }

    private void thereIsOneLetter() {
        number = "1";
        verb = "is";
        pluralModifier = "";
    }

    private void thereAreNoLetters() {
        number = "no";
        verb = "are";
        pluralModifier = "s";
    }
}
```

## Đừng thêm ngữ cảnh thừa thãi

Trong một ứng dụng giả tưởng có tên "Gas Station Deluxe", việc thêm tiền tố `GSD` vào mọi lớp là một ý tưởng tồi. Thẳng thắn mà nói, bạn đang tự chống lại công cụ của mình. Bạn gõ chữ `G` rồi nhấn phím tự động hoàn thành và nhận lại một danh sách dài dằng dặc mọi lớp trong cả hệ thống. Làm vậy có khôn ngoan không? Tại sao lại gây khó dễ cho IDE khi nó đang cố giúp bạn?

Tương tự, giả sử bạn tạo ra một lớp `MailingAddress` trong module kế toán của `GSD` và đặt tên nó là `GSDAccountAddress`. Sau này, bạn cần một địa chỉ gửi thư cho ứng dụng liên hệ khách hàng. Bạn có dùng `GSDAccountAddress` không? Nghe có hợp lý không? Mười trên mười bảy ký tự là thừa thãi hoặc không liên quan.

Tên ngắn nhìn chung tốt hơn tên dài, miễn là chúng rõ ràng. Đừng thêm ngữ cảnh vào tên nhiều hơn mức cần thiết.

Các tên `accountAddress` và `customerAddress` là những cái tên tốt cho các thể hiện (*instance*) của lớp `Address`, nhưng lại là những cái tên tồi nếu dùng làm tên lớp. `Address` là một tên lớp rất tốt. Nếu cần phân biệt giữa địa chỉ MAC, địa chỉ cổng và địa chỉ web, tôi có thể cân nhắc dùng `PostalAddress`, `MAC` và `URI`. Kết quả là các cái tên chính xác hơn — và đó chính là mục đích cốt lõi của mọi việc đặt tên.

## Lời kết

Điều khó nhất khi chọn những cái tên tốt là nó đòi hỏi kỹ năng mô tả tốt và một nền tảng văn hóa chung. Đây là vấn đề về đào tạo và rèn luyện hơn là vấn đề kỹ thuật, kinh doanh hay quản lý. Kết quả là nhiều người trong ngành này chưa học được cách làm tốt điều đó.

Nhiều người cũng ngại đổi tên mọi thứ vì sợ các lập trình viên khác phản đối. Chúng tôi không chia sẻ nỗi sợ đó; thực tế chúng tôi rất biết ơn khi các cái tên được đổi (theo hướng tốt hơn). Phần lớn thời gian chúng ta không thực sự ghi nhớ thuộc lòng tên các lớp và phương thức. Chúng ta dùng các công cụ hiện đại để xử lý những chi tiết đó, để có thể tập trung xem liệu code có đọc trôi chảy như các đoạn văn và câu chữ — hay ít nhất như các bảng biểu và cấu trúc dữ liệu — hay không (không phải lúc nào một câu văn cũng là cách tốt nhất để trình bày dữ liệu). Có thể bạn sẽ khiến ai đó bất ngờ khi đổi tên, cũng giống như khi bạn thực hiện bất kỳ cải tiến code nào khác. Đừng để điều đó cản bước bạn.

Hãy áp dụng một vài quy tắc trên và xem khả năng đọc hiểu code của bạn được cải thiện ra sao. Nếu bạn đang bảo trì code của người khác, hãy tận dụng các công cụ tái cấu trúc (*refactoring*) để xử lý các vấn đề này. Nó sẽ mang lại lợi ích ngay trong ngắn hạn và tiếp tục đền đáp xứng đáng về lâu dài.
