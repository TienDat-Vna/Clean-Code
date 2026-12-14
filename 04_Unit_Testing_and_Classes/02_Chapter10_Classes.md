# CHƯƠNG 10: LỚP (CLASSES)

*Đồng tác giả: Jeff Langr*

![Hình minh họa Chương 10: Lớp](../image/chap10_image01.png)

Cho đến thời điểm này trong cuốn sách, chúng ta mới chỉ tập trung vào cách viết tốt các dòng mã và khối mã. Chúng ta đã đi sâu vào cách tổ chức hợp lý các hàm cũng như cách chúng tương tác với nhau. Tuy nhiên, dù có chăm chút kỹ lưỡng đến đâu cho tính biểu đạt của từng câu lệnh và các hàm chứa chúng, ta vẫn chưa có mã sạch nếu chưa quan tâm đến các cấp độ tổ chức mã cao hơn. Hãy cùng nói về các lớp sạch (clean classes).

## Tổ chức lớp (Class Organization)

Theo quy ước chuẩn của Java, một lớp nên bắt đầu bằng danh sách các biến. Các hằng `public static`, nếu có, nên xuất hiện trước tiên. Tiếp theo là các biến `private static`, rồi đến các biến thực thể `private` (private instance variables). Rất hiếm khi có lý do chính đáng để khai báo một biến `public`.

Các hàm `public` nên nằm ngay sau danh sách biến. Chúng tôi muốn đặt các hàm tiện ích `private` được một hàm `public` gọi ngay phía sau chính hàm `public` đó. Điều này tuân theo **quy tắc đi xuống (stepdown rule)** và giúp chương trình có thể đọc trôi chảy như một bài báo.

### Đóng gói (Encapsulation)

Chúng ta muốn giữ các biến và hàm tiện ích ở phạm vi `private`, nhưng không nên cực đoan về điều đó. Đôi khi ta cần chuyển một biến hoặc hàm tiện ích sang `protected` để bài kiểm thử có thể truy cập được. Với chúng tôi, kiểm thử là ưu tiên hàng đầu. Nếu một bài kiểm thử trong cùng gói (package) cần gọi một hàm hoặc truy cập một biến, ta sẽ đặt nó là `protected` hoặc phạm vi gói (package scope). Tuy nhiên, trước hết ta vẫn sẽ tìm cách giữ nguyên tính riêng tư. Nới lỏng sự đóng gói luôn là phương án cuối cùng.

## Lớp nên nhỏ! (Classes Should Be Small!)

Quy tắc đầu tiên của lớp là nó phải nhỏ. Quy tắc thứ hai của lớp là nó phải nhỏ hơn thế nữa. Không, chúng tôi sẽ không lặp lại nguyên văn nội dung từ chương **Hàm** đâu. Nhưng cũng giống như hàm, nhỏ gọn là quy tắc tiên quyết khi thiết kế lớp. Và cũng như với hàm, câu hỏi đặt ra ngay lập tức luôn là: **“Nhỏ đến mức nào?”**

Với hàm, chúng ta đo kích thước bằng cách đếm số dòng mã vật lý. Với lớp, ta dùng một thước đo khác: **ta đếm số trách nhiệm (responsibilities)**.

Listing 10-1 phác thảo một lớp mang tên `SuperDashboard`, phơi bày khoảng 70 phương thức `public`. Hầu hết các lập trình viên đều sẽ đồng ý rằng nó hơi quá “siêu” về kích thước. Một số lập trình viên có thể gọi `SuperDashboard` là một **“lớp Thần thánh” (God class)**.

**Listing 10-1**\
**Quá nhiều trách nhiệm (Too Many Responsibilities)**

```java
public class SuperDashboard extends JFrame implements MetaDataUser {
    public String getCustomizerLanguagePath();
    public void setSystemConfigPath(String systemConfigPath);
    public String getSystemConfigDocument();
    public void setSystemConfigDocument(String systemConfigDocument);
    public boolean getGuruState();
    public boolean getNoviceState();
    public boolean getOpenSourceState();
    public void showObject(MetaObject object);
    public void showProgress(String s);
    public boolean isMetadataDirty();
    public void setIsMetadataDirty(boolean isMetadataDirty);
    public Component getLastFocusedComponent();
    public void setLastFocused(Component lastFocused);
    public void setMouseSelectState(boolean isMouseSelected);
    public boolean isMouseSelected();
    public LanguageManager getLanguageManager();
    public Project getProject();
    public Project getFirstProject();
    public Project getLastProject();
    public String getNewProjectName();
    public void setComponentSizes(Dimension dim);
    public String getCurrentDir();
    public void setCurrentDir(String newDir);
    public void updateStatus(int dotPos, int markPos);
    public Class[] getDataBaseClasses();
    public MetadataFeeder getMetadataFeeder();
    public void addProject(Project project);
    public boolean setCurrentProject(Project project);
    public boolean removeProject(Project project);
    public MetaProjectHeader getProgramMetadata();
    public void resetDashboard();
    public Project loadProject(String fileName, String projectName);
    public void setCanSaveMetadata(boolean canSave);
    public MetaObject getSelectedObject();
    public void deselectObjects();
    public void setProject(Project project);
    public void editorAction(String actionName, ActionEvent event);
    public void setMode(int mode);
    public FileManager getFileManager();
    public void setFileManager(FileManager fileManager);
    public ConfigManager getConfigManager();
    public void setConfigManager(ConfigManager configManager);
    public ClassLoader getClassLoader();
    public void setClassLoader(ClassLoader classLoader);
    public Properties getProps();
    public String getUserHome();
    public String getBaseDir();
    public int getMajorVersionNumber();
    public int getMinorVersionNumber();
    public int getBuildNumber();
    public MetaObject pasting(
        MetaObject target, MetaObject pasted, MetaProject project);
    public void processMenuItems(MetaObject metaObject);
    public void processMenuSeparators(MetaObject metaObject);
    public void processTabPages(MetaObject metaObject);
    public void processPlacement(MetaObject object);
    public void processCreateLayout(MetaObject object);
    public void updateDisplayLayer(MetaObject object, int layerIndex);
    public void propertyEditedRepaint(MetaObject object);
    public void processDeleteObject(MetaObject object);
    public boolean getAttachedToDesigner();
    public void processProjectChangedState(boolean hasProjectChanged);
    public void processObjectNameChanged(MetaObject object);
    public void runProject();
    public void setAllowDragging(boolean allowDragging);
    public boolean allowDragging();
    public boolean isCustomizing();
    public void setTitle(String title);
    public IdeMenuBar getIdeMenuBar();
    public void showHelper(MetaObject metaObject, String propertyName);
    // ... many non-public methods follow ...
}
```

Nhưng nếu `SuperDashboard` chỉ chứa các phương thức như trong Listing 10-2 thì sao?

**Listing 10-2**\
**Đã đủ nhỏ chưa? (Small Enough?)**

```java
public class SuperDashboard extends JFrame implements MetaDataUser {
    public Component getLastFocusedComponent();
    public void setLastFocused(Component lastFocused);
    public int getMajorVersionNumber();
    public int getMinorVersionNumber();
    public int getBuildNumber();
}
```

Năm phương thức không phải là quá nhiều, đúng không? Trong trường hợp này lại **là quá nhiều**, bởi dù số lượng phương thức ít, `SuperDashboard` vẫn mang quá nhiều **trách nhiệm**.

Tên của một lớp phải mô tả đúng trách nhiệm mà nó đảm nhận. Thực tế, đặt tên có lẽ là bước đầu tiên giúp xác định kích thước hợp lý của lớp. Nếu không thể nghĩ ra một cái tên súc tích cho một lớp, nhiều khả năng lớp đó quá lớn. Tên lớp càng mơ hồ thì càng có nhiều khả năng nó đang ôm đồm quá nhiều trách nhiệm. Ví dụ, những tên lớp chứa các từ chung chung như `Processor`, `Manager` hay `Super` thường là dấu hiệu cho thấy sự gom góp thiếu hợp lý của nhiều trách nhiệm.

Chúng ta cũng nên có thể viết một đoạn mô tả ngắn gọn về lớp trong khoảng 25 từ mà không cần dùng các từ **“nếu”**, **“và”**, **“hoặc”** hay **“nhưng”**. Ta sẽ mô tả `SuperDashboard` thế nào? “`SuperDashboard` cung cấp quyền truy cập vào thành phần giữ tiêu điểm gần nhất **và** nó cũng cho phép ta theo dõi số phiên bản và số bản dựng.” Chữ **“và”** đầu tiên chính là dấu hiệu cho thấy `SuperDashboard` đang có quá nhiều trách nhiệm.

### Nguyên tắc Trách nhiệm Duy nhất (The Single Responsibility Principle)

**Nguyên tắc Trách nhiệm Duy nhất (SRP)** phát biểu rằng một lớp hoặc mô-đun chỉ nên có **một, và chỉ một, lý do để thay đổi**. Nguyên tắc này vừa định nghĩa thế nào là một trách nhiệm, vừa đưa ra kim chỉ nam cho kích thước của lớp: mỗi lớp chỉ nên có một trách nhiệm — tức một lý do để thay đổi.

Lớp `SuperDashboard` trông có vẻ nhỏ gọn trong Listing 10-2 nhưng thực chất lại có hai lý do để thay đổi. **Thứ nhất**, nó theo dõi thông tin phiên bản — thứ gần như phải cập nhật mỗi khi phát hành phần mềm. **Thứ hai**, nó quản lý các thành phần Java Swing (nó kế thừa từ `JFrame`, lớp đại diện cho cửa sổ GUI cấp cao nhất trong Swing). Chắc chắn ta sẽ muốn cập nhật số phiên bản mỗi khi thay đổi bất kỳ đoạn mã Swing nào, nhưng chiều ngược lại không nhất thiết đúng: ta có thể phải thay đổi thông tin phiên bản chỉ vì các phần mã khác trong hệ thống thay đổi.

Nỗ lực xác định các trách nhiệm (lý do để thay đổi) thường giúp chúng ta nhận ra và xây dựng các lớp trừu tượng (abstractions) tốt hơn trong mã nguồn. Ta có thể dễ dàng tách cả ba phương thức của `SuperDashboard` liên quan đến thông tin phiên bản sang một lớp riêng tên là `Version` (xem Listing 10-3). Lớp `Version` là một cấu trúc có tiềm năng tái sử dụng rất cao trong các ứng dụng khác!

**Listing 10-3**\
**Một lớp có trách nhiệm duy nhất (A single-responsibility class)**

```java
public class Version {
    public int getMajorVersionNumber();
    public int getMinorVersionNumber();
    public int getBuildNumber();
}
```

SRP là một trong những khái niệm quan trọng nhất của thiết kế hướng đối tượng (OO design). Đây cũng là một trong những khái niệm dễ hiểu và dễ tuân theo nhất. Vậy mà thật kỳ lạ, SRP lại thường là nguyên tắc thiết kế lớp bị vi phạm nhiều nhất. Chúng ta liên tục bắt gặp những lớp làm quá nhiều thứ. Tại sao lại như vậy?

Làm cho phần mềm chạy được và làm cho phần mềm sạch sẽ là hai hoạt động hoàn toàn khác nhau. Hầu hết chúng ta đều có dung lượng tập trung có hạn trong đầu, vì thế ta thường dồn sức làm sao cho mã chạy đúng trước thay vì lo về tính tổ chức và sự sạch sẽ. Điều đó là hoàn toàn hợp lý. Duy trì sự tách biệt mối quan tâm (separation of concerns) trong hoạt động lập trình cũng quan trọng không kém gì trong chính chương trình của chúng ta.

Vấn đề nằm ở chỗ quá nhiều người nghĩ rằng công việc đã xong ngay khi chương trình chạy được. Chúng ta quên chuyển sang mối quan tâm thứ hai là tổ chức mã và làm sạch mã. Ta lập tức lao sang bài toán tiếp theo thay vì quay lại **tách các lớp bị nhồi nhét quá tải thành những đơn vị độc lập nhỏ hơn với một trách nhiệm duy nhất**.

Đồng thời, nhiều lập trình viên e ngại rằng việc có quá nhiều lớp nhỏ đơn mục đích sẽ khiến bức tranh tổng thể trở nên khó nắm bắt hơn. Họ lo rằng mình sẽ phải nhảy qua nhảy lại giữa hết lớp này sang lớp khác để hiểu cách một công việc lớn được hoàn thành.

Tuy nhiên, một hệ thống gồm nhiều lớp nhỏ không hề có nhiều thành phần vận hành (moving parts) hơn một hệ thống gồm vài lớp lớn. Lượng kiến thức cần học trong một hệ thống chỉ có vài lớp lớn cũng tương đương như vậy. Câu hỏi thực sự ở đây là: Bạn muốn dụng cụ của mình được sắp xếp trong một tủ đồ nghề gồm nhiều ngăn kéo nhỏ, mỗi ngăn chứa các món đồ rõ ràng và được dán nhãn cẩn thận? Hay bạn muốn chỉ có vài ngăn kéo lớn rồi ném tất cả mọi thứ vào trong đó?

Bất kỳ hệ thống đủ lớn nào cũng sẽ chứa một khối lượng lớn logic và độ phức tạp. Mục tiêu hàng đầu trong việc quản lý độ phức tạp đó là tổ chức nó sao cho lập trình viên biết chính xác cần tìm ở đâu, và tại bất kỳ thời điểm nào chỉ cần hiểu đúng phần độ phức tạp bị ảnh hưởng trực tiếp. Ngược lại, một hệ thống với các lớp khổng lồ đa năng luôn cản trở chúng ta bằng cách bắt ta phải lội qua vô số thứ không hề liên quan đến việc đang làm.

Xin nhấn mạnh lại điểm cốt lõi: Chúng ta muốn hệ thống của mình được cấu thành từ **nhiều lớp nhỏ**, chứ không phải vài lớp lớn. Mỗi lớp nhỏ đóng gói **một** trách nhiệm duy nhất, có **một** lý do duy nhất để thay đổi, và cộng tác với một vài lớp khác để tạo nên hành vi mong muốn của hệ thống.

### Tính gắn kết (Cohesion)

Một lớp chỉ nên có một số lượng nhỏ biến thực thể (instance variables). Mỗi phương thức trong lớp nên thao tác trên một hoặc nhiều biến đó. Nói chung, một phương thức thao tác trên càng nhiều biến thì nó càng gắn kết với lớp của mình. Một lớp mà mọi biến đều được sử dụng bởi mọi phương thức sẽ đạt mức gắn kết tối đa.

Nhìn chung, việc tạo ra những lớp gắn kết tối đa như vậy vừa không nên vừa không khả thi; tuy nhiên, chúng ta luôn hướng tới **tính gắn kết cao (high cohesion)**. Tính gắn kết cao có nghĩa là các phương thức và biến của lớp phụ thuộc lẫn nhau và kết nối chặt chẽ thành một chỉnh thể logic thống nhất.

Hãy xem phần triển khai lớp `Stack` trong Listing 10-4. Đây là một lớp có tính gắn kết rất cao: trong ba phương thức, chỉ duy nhất `size()` không sử dụng cả hai biến thực thể.

**Listing 10-4**\
**Stack.java — Một lớp có tính gắn kết cao (A cohesive class)**

```java
public class Stack {
    private int topOfStack = 0;
    List<Integer> elements = new LinkedList<Integer>();

    public int size() {
        return topOfStack;
    }

    public void push(int element) {
        topOfStack++;
        elements.add(element);
    }

    public int pop() throws PoppedWhenEmpty {
        if (topOfStack == 0)
            throw new PoppedWhenEmpty();
        int element = elements.get(--topOfStack);
        elements.remove(topOfStack);
        return element;
    }
}
```

Chiến lược giữ cho hàm nhỏ và danh sách tham số ngắn đôi khi có thể dẫn đến tình trạng gia tăng các biến thực thể chỉ được dùng bởi một tập con các phương thức. Khi điều này xảy ra, gần như chắc chắn đang có ít nhất một lớp khác muốn tách ra từ lớp lớn hiện tại. Bạn nên tách các biến và phương thức đó thành hai hoặc nhiều lớp để các lớp mới có tính gắn kết cao hơn.

### Duy trì tính gắn kết dẫn đến nhiều lớp nhỏ (Maintaining Cohesion Results in Many Small Classes)

Chỉ riêng việc chia nhỏ các hàm lớn thành các hàm nhỏ hơn cũng tự nhiên làm nảy sinh nhiều lớp hơn. Hãy xét một hàm lớn có nhiều biến cục bộ được khai báo bên trong nó. Giả sử bạn muốn tách một phần nhỏ của hàm đó thành một hàm riêng, nhưng đoạn mã muốn tách lại dùng đến 4 biến cục bộ của hàm lớn. Bạn có nhất thiết phải truyền cả 4 biến đó làm tham số vào hàm mới không?

Hoàn toàn không! Nếu ta nâng 4 biến đó lên thành biến thực thể của lớp, ta có thể tách đoạn mã đó ra mà không cần truyền thêm *bất kỳ* tham số nào. Việc chia nhỏ hàm lớn thành nhiều mảnh nhỏ sẽ trở nên rất dễ dàng.

Đáng tiếc là điều này cũng khiến lớp của chúng ta mất đi tính gắn kết, bởi nó tích tụ ngày càng nhiều biến thực thể chỉ tồn tại để vài hàm dùng chung với nhau. Nhưng khoan đã! Nếu có một nhóm hàm muốn dùng chung một số biến nhất định, chẳng phải chính chúng đã đủ tư cách trở thành một lớp riêng rồi sao? Tất nhiên là vậy! **Khi một lớp mất tính gắn kết, hãy tách nó ra!**

Vì thế, việc chia một hàm lớn thành nhiều hàm nhỏ thường mở ra cơ hội để tách thêm nhiều lớp nhỏ hơn nữa. Điều này mang lại cho chương trình của chúng ta một tổ chức chặt chẽ hơn và một cấu trúc minh bạch hơn nhiều.

Để minh họa cho điều này, hãy lấy một ví dụ kinh điển từ cuốn sách tuyệt vời *Literate Programming* của Donald Knuth [Knuth92]. Listing 10-5 là bản chuyển thể sang Java của chương trình `PrintPrimes` của Knuth. Công bằng mà nói với Knuth, đây không phải là mã nguồn nguyên bản do ông viết mà là kết quả xuất ra từ công cụ WEB của ông. Tôi dùng nó vì đây là điểm khởi đầu tuyệt vời để minh họa cách chia một hàm lớn thành nhiều hàm và lớp nhỏ hơn.

**Listing 10-5**\
**PrintPrimes.java**

```java
package literatePrimes;

public class PrintPrimes {
    public static void main(String[] args) {
        final int M = 1000;
        final int RR = 50;
        final int CC = 4;
        final int WW = 10;
        final int ORDMAX = 30;
        int P[] = new int[M + 1];
        int PAGENUMBER;
        int PAGEOFFSET;
        int ROWOFFSET;
        int C;
        int J;
        int K;
        boolean JPRIME;
        int ORD;
        int SQUARE;
        int N;
        int MULT[] = new int[ORDMAX + 1];

        J = 1;
        K = 1;
        P[1] = 2;
        ORD = 2;
        SQUARE = 9;

        while (K < M) {
            do {
                J = J + 2;
                if (J == SQUARE) {
                    ORD = ORD + 1;
                    SQUARE = P[ORD] * P[ORD];
                    MULT[ORD - 1] = J;
                }
                N = 2;
                JPRIME = true;
                while (N < ORD && JPRIME) {
                    while (MULT[N] < J)
                        MULT[N] = MULT[N] + P[N] + P[N];
                    if (MULT[N] == J)
                        JPRIME = false;
                    N = N + 1;
                }
            } while (!JPRIME);
            K = K + 1;
            P[K] = J;
        }
        {
            PAGENUMBER = 1;
            PAGEOFFSET = 1;
            while (PAGEOFFSET <= M) {
                System.out.println("The First " + M +
                    " Prime Numbers --- Page " + PAGENUMBER);
                System.out.println("");
                for (ROWOFFSET = PAGEOFFSET; ROWOFFSET < PAGEOFFSET + RR; ROWOFFSET++) {
                    for (C = 0; C < CC; C++)
                        if (ROWOFFSET + C * RR <= M)
                            System.out.format("%10d", P[ROWOFFSET + C * RR]);
                    System.out.println("");
                }
                System.out.println("\f");
                PAGENUMBER = PAGENUMBER + 1;
                PAGEOFFSET = PAGEOFFSET + RR * CC;
            }
        }
    }
}
```

Chương trình này — khi được viết gói gọn trong một hàm duy nhất — thực sự là một mớ hỗn độn. Nó có cấu trúc thụt lề quá sâu, vô số biến đặt tên khó hiểu và sự ràng buộc chặt chẽ. Ít nhất thì hàm lớn duy nhất này cũng cần được tách thành vài hàm nhỏ hơn.

Từ Listing 10-6 đến Listing 10-8 cho thấy kết quả sau khi tách đoạn mã ở Listing 10-5 thành các lớp và hàm nhỏ hơn, đồng thời đặt những cái tên có ý nghĩa cho các lớp, hàm và biến đó.

**Listing 10-6**\
**PrimePrinter.java (refactored)**

```java
package literatePrimes;

public class PrimePrinter {
    public static void main(String[] args) {
        final int NUMBER_OF_PRIMES = 1000;
        int[] primes = PrimeGenerator.generate(NUMBER_OF_PRIMES);

        final int ROWS_PER_PAGE = 50;
        final int COLUMNS_PER_PAGE = 4;
        RowColumnPagePrinter tablePrinter =
            new RowColumnPagePrinter(ROWS_PER_PAGE,
                                     COLUMNS_PER_PAGE,
                                     "The First " + NUMBER_OF_PRIMES +
                                     " Prime Numbers");

        tablePrinter.print(primes);
    }
}
```

**Listing 10-7**\
**RowColumnPagePrinter.java**

```java
package literatePrimes;

import java.io.PrintStream;

public class RowColumnPagePrinter {
    private int rowsPerPage;
    private int columnsPerPage;
    private int numbersPerPage;
    private String pageHeader;
    private PrintStream printStream;

    public RowColumnPagePrinter(int rowsPerPage,
                                int columnsPerPage,
                                String pageHeader) {
        this.rowsPerPage = rowsPerPage;
        this.columnsPerPage = columnsPerPage;
        this.pageHeader = pageHeader;
        numbersPerPage = rowsPerPage * columnsPerPage;
        printStream = System.out;
    }

    public void print(int data[]) {
        int pageNumber = 1;
        for (int firstIndexOnPage = 0;
             firstIndexOnPage < data.length;
             firstIndexOnPage += numbersPerPage) {
            int lastIndexOnPage =
                Math.min(firstIndexOnPage + numbersPerPage - 1,
                         data.length - 1);
            printPageHeader(pageHeader, pageNumber);
            printPage(firstIndexOnPage, lastIndexOnPage, data);
            printStream.println("\f");
            pageNumber++;
        }
    }

    private void printPage(int firstIndexOnPage,
                           int lastIndexOnPage,
                           int[] data) {
        int firstIndexOfLastRowOnPage =
            firstIndexOnPage + rowsPerPage - 1;
        for (int firstIndexInRow = firstIndexOnPage;
             firstIndexInRow <= firstIndexOfLastRowOnPage;
             firstIndexInRow++) {
            printRow(firstIndexInRow, lastIndexOnPage, data);
            printStream.println("");
        }
    }

    private void printRow(int firstIndexInRow,
                          int lastIndexOnPage,
                          int[] data) {
        for (int column = 0; column < columnsPerPage; column++) {
            int index = firstIndexInRow + column * rowsPerPage;
            if (index <= lastIndexOnPage)
                printStream.format("%10d", data[index]);
        }
    }

    private void printPageHeader(String pageHeader,
                                 int pageNumber) {
        printStream.println(pageHeader + " --- Page " + pageNumber);
        printStream.println("");
    }

    public void setOutput(PrintStream printStream) {
        this.printStream = printStream;
    }
}
```

**Listing 10-8**\
**PrimeGenerator.java**

```java
package literatePrimes;

import java.util.ArrayList;

public class PrimeGenerator {
    private static int[] primes;
    private static ArrayList<Integer> multiplesOfPrimeFactors;

    protected static int[] generate(int n) {
        primes = new int[n];
        multiplesOfPrimeFactors = new ArrayList<Integer>();
        set2AsFirstPrime();
        checkOddNumbersForSubsequentPrimes();
        return primes;
    }

    private static void set2AsFirstPrime() {
        primes[0] = 2;
        multiplesOfPrimeFactors.add(2);
    }

    private static void checkOddNumbersForSubsequentPrimes() {
        int primeIndex = 1;
        for (int candidate = 3;
             primeIndex < primes.length;
             candidate += 2) {
            if (isPrime(candidate))
                primes[primeIndex++] = candidate;
        }
    }

    private static boolean isPrime(int candidate) {
        if (isLeastRelevantMultipleOfNextLargerPrimeFactor(candidate)) {
            multiplesOfPrimeFactors.add(candidate);
            return false;
        }
        return isNotMultipleOfAnyPreviousPrimeFactor(candidate);
    }

    private static boolean
    isLeastRelevantMultipleOfNextLargerPrimeFactor(int candidate) {
        int nextLargerPrimeFactor = primes[multiplesOfPrimeFactors.size()];
        int leastRelevantMultiple = nextLargerPrimeFactor * nextLargerPrimeFactor;
        return candidate == leastRelevantMultiple;
    }

    private static boolean
    isNotMultipleOfAnyPreviousPrimeFactor(int candidate) {
        for (int n = 1; n < multiplesOfPrimeFactors.size(); n++) {
            if (isMultipleOfNthPrimeFactor(candidate, n))
                return false;
        }
        return true;
    }

    private static boolean
    isMultipleOfNthPrimeFactor(int candidate, int n) {
        return
            candidate == smallestOddNthMultipleNotLessThanCandidate(candidate, n);
    }

    private static int
    smallestOddNthMultipleNotLessThanCandidate(int candidate, int n) {
        int multiple = multiplesOfPrimeFactors.get(n);
        while (multiple < candidate)
            multiple += 2 * primes[n];
        multiplesOfPrimeFactors.set(n, multiple);
        return multiple;
    }
}
```

Điều đầu tiên bạn có thể nhận thấy là chương trình dài hơn đáng kể: từ hơn một trang tăng lên gần ba trang. Có một số lý do cho sự gia tăng này. Thứ nhất, chương trình sau khi tái cấu trúc sử dụng các tên biến dài hơn và giàu tính mô tả hơn. Thứ hai, nó sử dụng các khai báo hàm và lớp như một cách để tự diễn giải cho mã nguồn. Thứ ba, chúng tôi áp dụng các kỹ thuật định dạng và khoảng trắng để giữ chương trình luôn dễ đọc.

Hãy chú ý cách chương trình đã được tách thành ba trách nhiệm chính. Chương trình chính nằm trọn trong lớp `PrimePrinter`. Trách nhiệm của nó là xử lý môi trường thực thi; nó chỉ thay đổi nếu phương thức gọi chương trình thay đổi. Ví dụ, nếu chương trình này được chuyển thành một dịch vụ SOAP thì đây chính là lớp bị ảnh hưởng.

`RowColumnPagePrinter` biết toàn bộ cách định dạng một danh sách số thành các trang với số hàng và số cột nhất định. Nếu cần thay đổi định dạng đầu ra, đây là lớp bị ảnh hưởng.

Lớp `PrimeGenerator` biết cách sinh ra danh sách các số nguyên tố. Lưu ý rằng lớp này không được thiết kế để khởi tạo thành đối tượng; nó chỉ đóng vai trò một phạm vi (scope) hữu ích để khai báo và che giấu các biến của mình. Lớp này chỉ thay đổi nếu thuật toán tính số nguyên tố thay đổi.

Đây **không phải là viết lại từ đầu**! Chúng tôi không hề xóa đi làm lại chương trình. Thật vậy, nếu nhìn kỹ hai phiên bản, bạn sẽ thấy chúng sử dụng đúng cùng một thuật toán và cơ chế để hoàn thành công việc.

Sự chuyển đổi này được thực hiện bằng cách viết một bộ kiểm thử xác minh *chính xác* hành vi của chương trình ban đầu. Sau đó, vô số thay đổi cực nhỏ được thực hiện lần lượt từng bước một. Sau mỗi bước, chương trình lại được chạy kiểm thử để đảm bảo hành vi không đổi. Từng bước nhỏ một, chương trình đầu tiên đã được dọn dẹp và biến đổi thành chương trình thứ hai.

## Tổ chức để thích ứng với thay đổi (Organizing for Change)

Với hầu hết các hệ thống, thay đổi là điều diễn ra liên tục. Mỗi thay đổi đều đặt chúng ta trước rủi ro rằng phần còn lại của hệ thống sẽ không còn hoạt động đúng như mong đợi. Trong một hệ thống sạch, chúng ta tổ chức các lớp sao cho giảm thiểu rủi ro khi có thay đổi.

Lớp `Sql` trong Listing 10-9 được dùng để tạo các chuỗi SQL hợp lệ từ siêu dữ liệu (metadata) phù hợp. Nó vẫn đang trong quá trình phát triển nên chưa hỗ trợ những câu lệnh SQL như `update`. Khi đến lúc lớp `Sql` cần hỗ trợ câu lệnh `update`, chúng ta sẽ phải “mở” lớp này ra để chỉnh sửa. Vấn đề của việc mở một lớp ra sửa là nó mang lại rủi ro: bất kỳ sửa đổi nào cũng có khả năng làm hỏng các phần mã khác trong lớp, và cả lớp phải được kiểm thử lại hoàn toàn.

**Listing 10-9**\
**Một lớp phải mở ra để sửa đổi (A class that must be opened for change)**

```java
public class Sql {
    public Sql(String table, Column[] columns);
    public String create();
    public String insert(Object[] fields);
    public String selectAll();
    public String findByKey(String keyColumn, String keyValue);
    public String select(Column column, String pattern);
    public String select(Criteria criteria);
    public String preparedInsert();
    private String columnList(Column[] columns);
    private String valuesList(Object[] fields, final Column[] columns);
    private String selectWithCriteria(String criteria);
    private String placeholderList(Column[] columns);
}
```

Lớp `Sql` phải thay đổi mỗi khi ta thêm một loại câu lệnh mới. Nó cũng phải thay đổi khi ta điều chỉnh chi tiết của một loại câu lệnh riêng lẻ — ví dụ, nếu cần sửa tính năng `select` để hỗ trợ các truy vấn con (`subselect`). Hai lý do thay đổi này cho thấy lớp `Sql` đã vi phạm SRP.

Ta có thể nhận ra vi phạm SRP này ngay từ góc độ tổ chức đơn giản. Nhìn sơ qua danh sách phương thức của `Sql`, ta thấy có những phương thức `private` như `selectWithCriteria` dường như chỉ liên quan đến các câu lệnh `select`.

Những hành vi `private` chỉ phục vụ cho một tập con nhỏ của lớp là một dấu hiệu (heuristic) hữu ích để phát hiện các điểm tiềm năng cần cải thiện. Tuy nhiên, động lực chính để hành động phải là chính sự thay đổi của hệ thống. Nếu lớp `Sql` được coi là đã hoàn chỉnh về mặt logic, ta không cần bận tâm tách nhỏ trách nhiệm của nó. Nếu trong tương lai gần ta không cần tính năng `update`, hãy cứ để yên lớp `Sql`. Nhưng ngay khi nhận thấy mình phải “mở” lớp ra để sửa, ta nên cân nhắc sửa lại thiết kế.

Hãy thử xem xét giải pháp như trong Listing 10-10. Mỗi phương thức thuộc giao diện `public` của lớp `Sql` cũ trong Listing 10-9 được tái cấu trúc thành một lớp con riêng kế thừa từ `Sql`. Lưu ý rằng các phương thức `private`, chẳng hạn `valuesList`, được chuyển thẳng vào đúng nơi cần dùng. Các hành vi `private` dùng chung được cô lập vào một cặp lớp tiện ích là `Where` và `ColumnList`.

**Listing 10-10**\
**Một tập hợp các lớp đóng (A set of closed classes)**

```java
abstract public class Sql {
    public Sql(String table, Column[] columns);
    abstract public String generate();
}

public class CreateSql extends Sql {
    public CreateSql(String table, Column[] columns);
    @Override public String generate();
}

public class SelectSql extends Sql {
    public SelectSql(String table, Column[] columns);
    @Override public String generate();
}

public class InsertSql extends Sql {
    public InsertSql(String table, Column[] columns, Object[] fields);
    @Override public String generate();
    private String valuesList(Object[] fields, final Column[] columns);
}

public class SelectWithCriteriaSql extends Sql {
    public SelectWithCriteriaSql(
        String table, Column[] columns, Criteria criteria);
    @Override public String generate();
}

public class SelectWithMatchSql extends Sql {
    public SelectWithMatchSql(
        String table, Column[] columns, Column column, String pattern);
    @Override public String generate();
}

public class FindByKeySql extends Sql {
    public FindByKeySql(
        String table, Column[] columns, String keyColumn, String keyValue);
    @Override public String generate();
}

public class PreparedInsertSql extends Sql {
    public PreparedInsertSql(String table, Column[] columns);
    @Override public String generate();
    private String placeholderList(Column[] columns);
}

public class Where {
    public Where(String criteria);
    public String generate();
}

public class ColumnList {
    public ColumnList(Column[] columns);
    public String generate();
}
```

Mã nguồn trong từng lớp trở nên cực kỳ đơn giản. Thời gian cần thiết để đọc hiểu bất kỳ lớp nào giảm xuống gần như bằng không. Rủi ro một hàm làm hỏng một hàm khác trở nên nhỏ không đáng kể. Dưới góc độ kiểm thử, việc chứng minh tính đúng đắn của mọi mảnh logic trong giải pháp này trở nên dễ dàng hơn nhiều vì các lớp hoàn toàn cô lập với nhau.

Quan trọng không kém, khi đến lúc cần bổ sung câu lệnh `update`, **không có bất kỳ lớp hiện có nào phải thay đổi**! Ta chỉ việc viết logic xây dựng câu lệnh `update` trong một lớp con mới của `Sql` đặt tên là `UpdateSql`. Không một đoạn mã nào khác trong hệ thống có thể bị hỏng bởi thay đổi này.

Thiết kế `Sql` sau tái cấu trúc hội tụ những ưu điểm tốt nhất: nó tuân thủ SRP, đồng thời tuân thủ một nguyên tắc thiết kế lớp hướng đối tượng quan trọng khác là **Nguyên tắc Đóng/Mở (Open-Closed Principle - OCP)** [PPP]: **Các lớp nên mở cho việc mở rộng nhưng đóng với việc sửa đổi**. Lớp `Sql` mới của chúng ta mở để cho phép bổ sung tính năng mới thông qua kế thừa, nhưng ta có thể làm điều đó trong khi giữ đóng mọi lớp khác — chỉ cần thêm lớp `UpdateSql` vào đúng chỗ.

Chúng ta muốn cấu trúc hệ thống sao cho phải đụng chạm ít nhất có thể mỗi khi cập nhật tính năng mới hay thay đổi tính năng cũ. Trong một hệ thống lý tưởng, ta bổ sung tính năng mới bằng cách mở rộng hệ thống, chứ không phải bằng cách sửa đổi mã nguồn sẵn có.

### Cô lập khỏi sự thay đổi (Isolating from Change)

Nhu cầu chắc chắn sẽ thay đổi, và vì thế mã nguồn cũng sẽ thay đổi. Ngay từ môn nhập môn lập trình hướng đối tượng (OO 101), ta đã học rằng có hai loại lớp: lớp cụ thể (concrete classes) chứa chi tiết triển khai (mã thực thi), và lớp trừu tượng (abstract classes) chỉ đại diện cho khái niệm. Một lớp gọi (client class) phụ thuộc vào các chi tiết cụ thể sẽ gặp rủi ro khi các chi tiết đó thay đổi. Ta có thể đưa vào các `interface` và lớp `abstract` để cô lập tác động của những chi tiết đó.

Sự phụ thuộc vào chi tiết cụ thể cũng gây ra thách thức lớn cho việc kiểm thử hệ thống. Nếu ta đang xây dựng lớp `Portfolio` và nó phụ thuộc trực tiếp vào API bên ngoài `TokyoStockExchange` để tính giá trị danh mục đầu tư, thì các ca kiểm thử của ta sẽ bị ảnh hưởng bởi sự biến động liên tục của phép tra cứu đó. Thật khó viết một bài kiểm thử khi cứ năm phút kết quả lại thay đổi một lần!

Thay vì thiết kế `Portfolio` phụ thuộc trực tiếp vào `TokyoStockExchange`, ta tạo một `interface` tên là `StockExchange` chỉ khai báo duy nhất một phương thức:

```java
public interface StockExchange {
    Money currentPrice(String symbol);
}
```

Ta thiết kế `TokyoStockExchange` triển khai `interface` này, đồng thời đảm bảo hàm tạo (constructor) của `Portfolio` nhận một tham chiếu `StockExchange` làm tham số:

```java
public class Portfolio {
    private StockExchange exchange;

    public Portfolio(StockExchange exchange) {
        this.exchange = exchange;
    }
    // ...
}
```

Bây giờ, bài kiểm thử của ta có thể tạo một bản triển khai dễ kiểm thử cho `interface` `StockExchange` nhằm giả lập `TokyoStockExchange`. Bản triển khai kiểm thử này sẽ cố định giá hiện tại cho bất kỳ mã cổ phiếu nào ta dùng trong kiểm thử. Nếu bài kiểm thử mô phỏng việc mua 5 cổ phiếu Microsoft cho danh mục đầu tư, ta lập trình cho bản triển khai kiểm thử luôn trả về 100 USD cho mỗi cổ phiếu Microsoft. Bản triển khai kiểm thử cho `StockExchange` lúc này rút gọn thành một bảng tra cứu đơn giản. Sau đó ta có thể dễ dàng viết bài kiểm thử kỳ vọng tổng giá trị danh mục đầu tư là 500 USD.

```java
public class PortfolioTest {
    private FixedStockExchangeStub exchange;
    private Portfolio portfolio;

    @Before
    protected void setUp() throws Exception {
        exchange = new FixedStockExchangeStub();
        exchange.fix("MSFT", 100);
        portfolio = new Portfolio(exchange);
    }

    @Test
    public void GivenFiveMSFTTotalShouldBe500() throws Exception {
        portfolio.add(5, "MSFT");
        Assert.assertEquals(500, portfolio.value());
    }
}
```

Nếu một hệ thống được tách rời đủ tốt để kiểm thử theo cách này, nó cũng sẽ linh hoạt hơn và dễ tái sử dụng hơn. Sự giảm thiểu kết nối chặt (coupling) đồng nghĩa với việc các thành phần trong hệ thống được cô lập tốt hơn khỏi nhau và khỏi sự thay đổi. Sự cô lập này giúp việc hiểu từng phần tử trong hệ thống trở nên dễ dàng hơn nhiều.

Bằng cách giảm thiểu sự phụ thuộc theo cách này, các lớp của chúng ta tuân thủ một nguyên tắc thiết kế lớp khác gọi là **Nguyên tắc Đảo ngược Phụ thuộc (Dependency Inversion Principle - DIP)** [PPP]. Về bản chất, DIP nói rằng **các lớp của chúng ta nên phụ thuộc vào các thành phần trừu tượng, không nên phụ thuộc vào các chi tiết cụ thể**.

Thay vì phụ thuộc vào chi tiết triển khai của lớp `TokyoStockExchange`, lớp `Portfolio` giờ đây phụ thuộc vào `interface` `StockExchange`. Giao diện `StockExchange` đại diện cho khái niệm trừu tượng về việc truy vấn giá hiện tại của một mã cổ phiếu. Lớp trừu tượng này cô lập toàn bộ các chi tiết cụ thể về cách lấy giá, kể cả việc lấy mức giá đó từ đâu.

## Tài liệu tham khảo

* **[RDD]**: *Object Design: Roles, Responsibilities, and Collaborations*, Rebecca Wirfs-Brock et al., Addison-Wesley, 2002.
* **[PPP]**: *Agile Software Development: Principles, Patterns, and Practices*, Robert C. Martin, Prentice Hall, 2002.
* **[Knuth92]**: *Literate Programming*, Donald E. Knuth, Center for the Study of Language and Information, Leland Stanford Junior University, 1992.
