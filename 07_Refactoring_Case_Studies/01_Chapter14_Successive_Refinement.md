# CHƯƠNG 14: TINH CHỈNH TỪNG BƯỚC (SUCCESSIVE REFINEMENT)

*Nghiên cứu tình huống về một bộ phân tích tham số dòng lệnh (Case Study of a Command-Line Argument Parser)*

Chương này là một nghiên cứu tình huống về tinh chỉnh từng bước (*successive refinement*). Bạn sẽ thấy một module khởi đầu khá tốt nhưng không thể mở rộng quy mô. Sau đó, bạn sẽ thấy module đó được tái cấu trúc và làm sạch như thế nào.

Hầu hết chúng ta đều thỉnh thoảng phải phân tích các tham số dòng lệnh (*command-line arguments*). Nếu không có sẵn một tiện ích thuận tiện, chúng ta chỉ đơn giản duyệt qua mảng chuỗi được truyền vào hàm `main`. Có khá nhiều tiện ích tốt từ nhiều nguồn khác nhau, nhưng không cái nào làm chính xác những gì tôi muốn. Vì vậy, tất nhiên, tôi quyết định tự viết một cái cho riêng mình. Tôi gọi nó là: `Args`.

`Args` rất đơn giản để sử dụng. Bạn chỉ cần khởi tạo lớp `Args` với các tham số đầu vào và một chuỗi định dạng (*format string*), sau đó truy vấn đối tượng `Args` để lấy giá trị của các tham số. Hãy xem ví dụ đơn giản sau:

**Listing 14-1** *Cách sử dụng đơn giản của `Args`*

```java
public static void main(String[] args) {
  try {
    Args arg = new Args("l,p#,d*", args);
    boolean logging = arg.getBoolean('l');
    int port = arg.getInt('p');
    String directory = arg.getString('d');
    executeApplication(logging, port, directory);
  } catch (ArgsException e) {
    System.out.printf("Argument error: %s\n", e.errorMessage());
  }
}
```

Bạn có thể thấy điều này đơn giản đến mức nào. Chúng ta chỉ tạo một thể hiện (*instance*) của lớp `Args` với hai tham số. Tham số thứ nhất là chuỗi định dạng, hay lược đồ (*schema*): `"l,p#,d*"`. Nó định nghĩa ba tham số dòng lệnh. Tham số đầu tiên, `-l`, là tham số boolean. Tham số thứ hai, `-p`, là tham số số nguyên (*integer*). Tham số thứ ba, `-d`, là tham số chuỗi (*string*). Tham số thứ hai truyền vào constructor của `Args` chỉ đơn giản là mảng các tham số dòng lệnh được truyền vào hàm `main`.

Nếu constructor trả về mà không ném ra ngoại lệ `ArgsException`, điều đó có nghĩa là dòng lệnh đầu vào đã được phân tích xong, và đối tượng `Args` đã sẵn sàng để truy vấn. Các phương thức như `getBoolean`, `getInteger` và `getString` cho phép chúng ta truy cập giá trị của các tham số theo tên của chúng.

Nếu có sự cố, dù là trong chuỗi định dạng hay trong chính các tham số dòng lệnh, một ngoại lệ `ArgsException` sẽ được ném ra. Một mô tả thuận tiện về nguyên nhân lỗi có thể được lấy từ phương thức `errorMessage` của ngoại lệ đó.

## Cài đặt lớp Args (Args Implementation)

Listing 14-2 là phần cài đặt của lớp `Args`. Xin hãy đọc thật kỹ. Tôi đã dồn nhiều tâm sức vào phong cách và cấu trúc của nó, và hy vọng nó xứng đáng để bạn học hỏi.

**Listing 14-2** *`Args.java`*

```java
package com.objectmentor.utilities.args;

import static com.objectmentor.utilities.args.ArgsException.ErrorCode.*;
import java.util.*;

public class Args {
  private Map<Character, ArgumentMarshaler> marshalers;
  private Set<Character> argsFound;
  private ListIterator<String> currentArgument;

  public Args(String schema, String[] args) throws ArgsException {
    marshalers = new HashMap<Character, ArgumentMarshaler>();
    argsFound = new HashSet<Character>();

    parseSchema(schema);
    parseArgumentStrings(Arrays.asList(args));
  }

  private void parseSchema(String schema) throws ArgsException {
    for (String element : schema.split(","))
      if (element.length() > 0)
        parseSchemaElement(element.trim());
  }

  private void parseSchemaElement(String element) throws ArgsException {
    char elementId = element.charAt(0);
    String elementTail = element.substring(1);
    validateSchemaElementId(elementId);
    if (elementTail.length() == 0)
      marshalers.put(elementId, new BooleanArgumentMarshaler());
    else if (elementTail.equals("*"))
      marshalers.put(elementId, new StringArgumentMarshaler());
    else if (elementTail.equals("#"))
      marshalers.put(elementId, new IntegerArgumentMarshaler());
    else if (elementTail.equals("##"))
      marshalers.put(elementId, new DoubleArgumentMarshaler());
    else if (elementTail.equals("[*]"))
      marshalers.put(elementId, new StringArrayArgumentMarshaler());
    else
      throw new ArgsException(INVALID_ARGUMENT_FORMAT, elementId, elementTail);
  }

  private void validateSchemaElementId(char elementId) throws ArgsException {
    if (!Character.isLetter(elementId))
      throw new ArgsException(INVALID_ARGUMENT_NAME, elementId, null);
  }

  private void parseArgumentStrings(List<String> argsList) throws ArgsException {
    for (currentArgument = argsList.listIterator(); currentArgument.hasNext();) {
      String argString = currentArgument.next();
      if (argString.startsWith("-")) {
        parseArgumentCharacters(argString.substring(1));
      } else {
        currentArgument.previous();
        break;
      }
    }
  }

  private void parseArgumentCharacters(String argChars) throws ArgsException {
    for (int i = 0; i < argChars.length(); i++)
      parseArgumentCharacter(argChars.charAt(i));
  }

  private void parseArgumentCharacter(char argChar) throws ArgsException {
    ArgumentMarshaler m = marshalers.get(argChar);
    if (m == null) {
      throw new ArgsException(UNEXPECTED_ARGUMENT, argChar, null);
    } else {
      argsFound.add(argChar);
      try {
        m.set(currentArgument);
      } catch (ArgsException e) {
        e.setErrorArgumentId(argChar);
        throw e;
      }
    }
  }

  public boolean has(char arg) {
    return argsFound.contains(arg);
  }

  public int nextArgument() {
    return currentArgument.nextIndex();
  }

  public boolean getBoolean(char arg) {
    return BooleanArgumentMarshaler.getValue(marshalers.get(arg));
  }

  public String getString(char arg) {
    return StringArgumentMarshaler.getValue(marshalers.get(arg));
  }

  public int getInt(char arg) {
    return IntegerArgumentMarshaler.getValue(marshalers.get(arg));
  }

  public double getDouble(char arg) {
    return DoubleArgumentMarshaler.getValue(marshalers.get(arg));
  }

  public String[] getStringArray(char arg) {
    return StringArrayArgumentMarshaler.getValue(marshalers.get(arg));
  }
}
```

Hãy để ý rằng bạn có thể đọc đoạn code này từ trên xuống dưới mà không phải nhảy qua nhảy lại hay tìm đọc trước quá nhiều. Thứ duy nhất bạn có thể phải nhìn trước là định nghĩa của `ArgumentMarshaler`, thứ mà tôi đã cố ý để ra sau. Sau khi đọc kỹ đoạn code này, hẳn bạn đã hiểu interface `ArgumentMarshaler` là gì và các lớp dẫn xuất của nó làm gì. Bây giờ tôi sẽ trình bày một vài lớp trong số đó (từ Listing 14-3 đến Listing 14-6).

**Listing 14-3** *`ArgumentMarshaler.java`*

```java
public interface ArgumentMarshaler {
  void set(Iterator<String> currentArgument) throws ArgsException;
}
```

**Listing 14-4** *`BooleanArgumentMarshaler.java`*

```java
public class BooleanArgumentMarshaler implements ArgumentMarshaler {
  private boolean booleanValue = false;

  public void set(Iterator<String> currentArgument) throws ArgsException {
    booleanValue = true;
  }

  public static boolean getValue(ArgumentMarshaler am) {
    if (am != null && am instanceof BooleanArgumentMarshaler)
      return ((BooleanArgumentMarshaler) am).booleanValue;
    else
      return false;
  }
}
```

**Listing 14-5** *`StringArgumentMarshaler.java`*

```java
import static com.objectmentor.utilities.args.ArgsException.ErrorCode.*;

public class StringArgumentMarshaler implements ArgumentMarshaler {
  private String stringValue = "";

  public void set(Iterator<String> currentArgument) throws ArgsException {
    try {
      stringValue = currentArgument.next();
    } catch (NoSuchElementException e) {
      throw new ArgsException(MISSING_STRING);
    }
  }

  public static String getValue(ArgumentMarshaler am) {
    if (am != null && am instanceof StringArgumentMarshaler)
      return ((StringArgumentMarshaler) am).stringValue;
    else
      return "";
  }
}
```

**Listing 14-6** *`IntegerArgumentMarshaler.java`*

```java
import static com.objectmentor.utilities.args.ArgsException.ErrorCode.*;

public class IntegerArgumentMarshaler implements ArgumentMarshaler {
  private int intValue = 0;

  public void set(Iterator<String> currentArgument) throws ArgsException {
    String parameter = null;
    try {
      parameter = currentArgument.next();
      intValue = Integer.parseInt(parameter);
    } catch (NoSuchElementException e) {
      throw new ArgsException(MISSING_INTEGER);
    } catch (NumberFormatException e) {
      throw new ArgsException(INVALID_INTEGER, parameter);
    }
  }

  public static int getValue(ArgumentMarshaler am) {
    if (am != null && am instanceof IntegerArgumentMarshaler)
      return ((IntegerArgumentMarshaler) am).intValue;
    else
      return 0;
  }
}
```

Các lớp dẫn xuất `ArgumentMarshaler` khác chỉ đơn giản lặp lại mẫu này cho kiểu số thực (`double`) và mảng chuỗi (`String[]`), nên đưa vào sẽ chỉ làm rườm rà thêm chương này. Tôi sẽ để chúng lại cho bạn như một bài tập.

Có một mảnh thông tin khác có thể đang làm bạn băn khoăn: định nghĩa của các hằng số mã lỗi (*error code constants*). Chúng nằm trong lớp `ArgsException` (Listing 14-7).

**Listing 14-7** *`ArgsException.java`*

```java
import static com.objectmentor.utilities.args.ArgsException.ErrorCode.*;

public class ArgsException extends Exception {
  private char errorArgumentId = '\0';
  private String errorParameter = null;
  private ErrorCode errorCode = OK;

  public ArgsException() {}

  public ArgsException(String message) {super(message);}

  public ArgsException(ErrorCode errorCode) {
    this.errorCode = errorCode;
  }

  public ArgsException(ErrorCode errorCode, String errorParameter) {
    this.errorCode = errorCode;
    this.errorParameter = errorParameter;
  }

  public ArgsException(ErrorCode errorCode,
                       char errorArgumentId, String errorParameter) {
    this.errorCode = errorCode;
    this.errorParameter = errorParameter;
    this.errorArgumentId = errorArgumentId;
  }

  public char getErrorArgumentId() {
    return errorArgumentId;
  }

  public void setErrorArgumentId(char errorArgumentId) {
    this.errorArgumentId = errorArgumentId;
  }

  public String getErrorParameter() {
    return errorParameter;
  }

  public void setErrorParameter(String errorParameter) {
    this.errorParameter = errorParameter;
  }

  public ErrorCode getErrorCode() {
    return errorCode;
  }

  public void setErrorCode(ErrorCode errorCode) {
    this.errorCode = errorCode;
  }

  public String errorMessage() {
    switch (errorCode) {
      case OK:
        return "TILT: Should not get here.";
      case UNEXPECTED_ARGUMENT:
        return String.format("Argument -%c unexpected.", errorArgumentId);
      case MISSING_STRING:
        return String.format("Could not find string parameter for -%c.",
                             errorArgumentId);
      case INVALID_INTEGER:
        return String.format("Argument -%c expects an integer but was '%s'.",
                             errorArgumentId, errorParameter);
      case MISSING_INTEGER:
        return String.format("Could not find integer parameter for -%c.",
                             errorArgumentId);
      case INVALID_DOUBLE:
        return String.format("Argument -%c expects a double but was '%s'.",
                             errorArgumentId, errorParameter);
      case MISSING_DOUBLE:
        return String.format("Could not find double parameter for -%c.",
                             errorArgumentId);
      case INVALID_ARGUMENT_NAME:
        return String.format("'%c' is not a valid argument name.",
                             errorArgumentId);
      case INVALID_ARGUMENT_FORMAT:
        return String.format("'%s' is not a valid argument format.",
                             errorParameter);
    }
    return "";
  }

  public enum ErrorCode {
    OK, INVALID_ARGUMENT_FORMAT, UNEXPECTED_ARGUMENT, INVALID_ARGUMENT_NAME,
    MISSING_STRING,
    MISSING_INTEGER, INVALID_INTEGER,
    MISSING_DOUBLE, INVALID_DOUBLE
  }
}
```

Thật đáng ngạc nhiên khi cần nhiều code đến vậy để hiện thực hóa chi tiết một khái niệm đơn giản như thế. Một trong những lý do là chúng ta đang sử dụng một ngôn ngữ đặc biệt dài dòng. Java, với tư cách là một ngôn ngữ định kiểu tĩnh (*statically typed language*), đòi hỏi rất nhiều từ ngữ để thỏa mãn hệ thống kiểu của nó. Trong một ngôn ngữ như Ruby, Python, hoặc Smalltalk, chương trình này sẽ nhỏ gọn hơn rất nhiều.[^1]

Xin hãy đọc lại đoạn code thêm một lần nữa. Đặc biệt chú ý đến cách đặt tên, kích thước của các hàm và cách định dạng code. Nếu bạn là một lập trình viên dày dạn kinh nghiệm, có thể bạn sẽ có vài điểm chưa hoàn toàn ưng ý ở chỗ này hay chỗ kia về phong cách hoặc cấu trúc. Tuy nhiên, nhìn chung, tôi hy vọng bạn sẽ kết luận rằng chương trình này được viết tốt và có một cấu trúc sạch sẽ.

Ví dụ, hẳn sẽ rất hiển nhiên nếu bạn muốn thêm một kiểu tham số mới, chẳng hạn như tham số ngày tháng (*date*) hay tham số số phức (*complex number*), và việc bổ sung đó chỉ đòi hỏi một lượng công sức không đáng kể. Nói ngắn gọn, nó chỉ cần thêm một lớp dẫn xuất mới của `ArgumentMarshaler`, một hàm `getXXX` mới, và một nhánh `else if` / `case` mới trong hàm `parseSchemaElement`. Có thể cũng sẽ cần thêm một `ArgsException.ErrorCode` mới và một thông báo lỗi mới.

## Tôi đã làm điều này như thế nào? (How Did I Do This?)

Hãy để tôi trấn an bạn. Tôi không hề viết thẳng chương trình này từ đầu đến cuối theo đúng hình hài hiện tại của nó. Quan trọng hơn, tôi không kỳ vọng bạn có thể viết ra những chương trình sạch sẽ và tinh tế chỉ trong một lượt duy nhất. Nếu chúng ta học được điều gì đó trong vài thập kỷ qua, thì đó là lập trình mang tính nghề thủ công (*craft*) nhiều hơn là một môn khoa học. Để viết được code sạch, trước hết bạn phải viết code bẩn, rồi sau đó làm sạch nó.

Điều này không nên khiến bạn ngạc nhiên. Chúng ta đã học được chân lý này từ hồi tiểu học khi thầy cô cố gắng (thường là vô ích) yêu cầu chúng ta viết nháp các bài tập làm văn. Quy trình, theo lời thầy cô, là chúng ta nên viết một bản nháp thô, rồi bản nháp thứ hai, rồi nhiều bản nháp kế tiếp cho đến khi có được phiên bản cuối cùng. Viết những bài văn mạch lạc, như thầy cô đã cố dạy chúng ta, là vấn đề của việc tinh chỉnh từng bước (*successive refinement*).

Hầu hết các lập trình viên mới vào nghề (cũng giống như phần lớn học sinh tiểu học) không tuân theo lời khuyên này cho lắm. Họ tin rằng mục tiêu chính là làm sao cho chương trình chạy được. Một khi nó đã “chạy được”, họ lập tức chuyển sang nhiệm vụ tiếp theo, bỏ mặc chương trình “chạy được” đó trong bất kỳ tình trạng nào mà họ vừa chật vật ép nó “chạy được”. Hầu hết các lập trình viên lão luyện đều biết rằng đó là hành động tự sát nghề nghiệp.

## Args: Bản nháp thô (Args: The Rough Draft)

Listing 14-8 trình bày một phiên bản sớm hơn của lớp `Args`. Nó “chạy được”. Và nó rất lộn xộn.

**Listing 14-8** *`Args.java` (bản nháp đầu tiên)*

```java
import java.text.ParseException;
import java.util.*;

public class Args {
  private String schema;
  private String[] args;
  private boolean valid = true;
  private Set<Character> unexpectedArguments = new TreeSet<Character>();
  private Map<Character, Boolean> booleanArgs =
    new HashMap<Character, Boolean>();
  private Map<Character, String> stringArgs = new HashMap<Character, String>();
  private Map<Character, Integer> intArgs = new HashMap<Character, Integer>();
  private Set<Character> argsFound = new HashSet<Character>();
  private int currentArgument;
  private char errorArgumentId = '\0';
  private String errorParameter = "TILT";
  private ErrorCode errorCode = ErrorCode.OK;

  private enum ErrorCode {
    OK, MISSING_STRING, MISSING_INTEGER, INVALID_INTEGER, UNEXPECTED_ARGUMENT}

  public Args(String schema, String[] args) throws ParseException {
    this.schema = schema;
    this.args = args;
    valid = parse();
  }

  private boolean parse() throws ParseException {
    if (schema.length() == 0 && args.length == 0)
      return true;
    parseSchema();
    try {
      parseArguments();
    } catch (ArgsException e) {
    }
    return valid;
  }

  private boolean parseSchema() throws ParseException {
    for (String element : schema.split(",")) {
      if (element.length() > 0) {
        String trimmedElement = element.trim();
        parseSchemaElement(trimmedElement);
      }
    }
    return true;
  }

  private void parseSchemaElement(String element) throws ParseException {
    char elementId = element.charAt(0);
    String elementTail = element.substring(1);
    validateSchemaElementId(elementId);
    if (isBooleanSchemaElement(elementTail))
      parseBooleanSchemaElement(elementId);
    else if (isStringSchemaElement(elementTail))
      parseStringSchemaElement(elementId);
    else if (isIntegerSchemaElement(elementTail)) {
      parseIntegerSchemaElement(elementId);
    } else {
      throw new ParseException(
        String.format("Argument: %c has invalid format: %s.",
                      elementId, elementTail), 0);
    }
  }

  private void validateSchemaElementId(char elementId) throws ParseException {
    if (!Character.isLetter(elementId)) {
      throw new ParseException(
        "Bad character:" + elementId + "in Args format: " + schema, 0);
    }
  }

  private void parseBooleanSchemaElement(char elementId) {
    booleanArgs.put(elementId, false);
  }

  private void parseIntegerSchemaElement(char elementId) {
    intArgs.put(elementId, 0);
  }

  private void parseStringSchemaElement(char elementId) {
    stringArgs.put(elementId, "");
  }

  private boolean isStringSchemaElement(String elementTail) {
    return elementTail.equals("*");
  }

  private boolean isBooleanSchemaElement(String elementTail) {
    return elementTail.length() == 0;
  }

  private boolean isIntegerSchemaElement(String elementTail) {
    return elementTail.equals("#");
  }

  private boolean parseArguments() throws ArgsException {
    for (currentArgument = 0; currentArgument < args.length; currentArgument++)
    {
      String arg = args[currentArgument];
      parseArgument(arg);
    }
    return true;
  }

  private void parseArgument(String arg) throws ArgsException {
    if (arg.startsWith("-"))
      parseElements(arg);
  }

  private void parseElements(String arg) throws ArgsException {
    for (int i = 1; i < arg.length(); i++)
      parseElement(arg.charAt(i));
  }

  private void parseElement(char argChar) throws ArgsException {
    if (setArgument(argChar))
      argsFound.add(argChar);
    else {
      unexpectedArguments.add(argChar);
      errorCode = ErrorCode.UNEXPECTED_ARGUMENT;
      valid = false;
    }
  }

  private boolean setArgument(char argChar) throws ArgsException {
    if (isBooleanArg(argChar))
      setBooleanArg(argChar, true);
    else if (isStringArg(argChar))
      setStringArg(argChar);
    else if (isIntArg(argChar))
      setIntArg(argChar);
    else
      return false;
    return true;
  }

  private boolean isIntArg(char argChar) {return intArgs.containsKey(argChar);}

  private void setIntArg(char argChar) throws ArgsException {
    currentArgument++;
    String parameter = null;
    try {
      parameter = args[currentArgument];
      intArgs.put(argChar, new Integer(parameter));
    } catch (ArrayIndexOutOfBoundsException e) {
      valid = false;
      errorArgumentId = argChar;
      errorCode = ErrorCode.MISSING_INTEGER;
      throw new ArgsException();
    } catch (NumberFormatException e) {
      valid = false;
      errorArgumentId = argChar;
      errorParameter = parameter;
      errorCode = ErrorCode.INVALID_INTEGER;
      throw new ArgsException();
    }
  }

  private void setStringArg(char argChar) throws ArgsException {
    currentArgument++;
    try {
      stringArgs.put(argChar, args[currentArgument]);
    } catch (ArrayIndexOutOfBoundsException e) {
      valid = false;
      errorArgumentId = argChar;
      errorCode = ErrorCode.MISSING_STRING;
      throw new ArgsException();
    }
  }

  private boolean isStringArg(char argChar) {
    return stringArgs.containsKey(argChar);
  }

  private void setBooleanArg(char argChar, boolean value) {
    booleanArgs.put(argChar, value);
  }

  private boolean isBooleanArg(char argChar) {
    return booleanArgs.containsKey(argChar);
  }

  public int cardinality() {
    return argsFound.size();
  }

  public String usage() {
    if (schema.length() > 0)
      return "-[" + schema + "]";
    else
      return "";
  }

  public String errorMessage() throws Exception {
    switch (errorCode) {
      case OK:
        throw new Exception("TILT: Should not get here.");
      case UNEXPECTED_ARGUMENT:
        return unexpectedArgumentMessage();
      case MISSING_STRING:
        return String.format("Could not find string parameter for -%c.",
                             errorArgumentId);
      case INVALID_INTEGER:
        return String.format("Argument -%c expects an integer but was '%s'.",
                             errorArgumentId, errorParameter);
      case MISSING_INTEGER:
        return String.format("Could not find integer parameter for -%c.",
                             errorArgumentId);
    }
    return "";
  }

  private String unexpectedArgumentMessage() {
    StringBuffer message = new StringBuffer("Argument(s) -");
    for (char c : unexpectedArguments) {
      message.append(c);
    }
    message.append(" unexpected.");
    return message.toString();
  }

  private boolean falseIfNull(Boolean b) {
    return b != null && b;
  }

  private int zeroIfNull(Integer i) {
    return i == null ? 0 : i;
  }

  private String blankIfNull(String s) {
    return s == null ? "" : s;
  }

  public String getString(char arg) {
    return blankIfNull(stringArgs.get(arg));
  }

  public int getInt(char arg) {
    return zeroIfNull(intArgs.get(arg));
  }

  public boolean getBoolean(char arg) {
    return falseIfNull(booleanArgs.get(arg));
  }

  public boolean has(char arg) {
    return argsFound.contains(arg);
  }

  public boolean isValid() {
    return valid;
  }

  private class ArgsException extends Exception {
  }
}
```

Tôi hy vọng phản ứng đầu tiên của bạn trước mớ code hỗn độn này là: “Thật may là ông ấy đã không để nguyên nó như thế!” Nếu bạn cảm thấy như vậy, thì hãy nhớ rằng những người khác cũng sẽ cảm thấy y hệt thế về đoạn code mà bạn bỏ mặc ở trạng thái bản nháp thô.

Thực ra, gọi là “bản nháp thô” có lẽ là lời nói tử tế nhất bạn có thể dành cho đoạn code này. Nó rõ ràng vẫn đang dang dở. Riêng số lượng biến thể hiện (*instance variables*) đã đủ gây choáng ngợp. Những chuỗi kỳ quặc như `"TILT"`, các `HashSet` và `TreeSet`, cùng những khối `try-catch-catch` chồng chéo cộng dồn lại thành một đống bầy nhầy đang phân hủy.

Tôi không hề muốn viết ra một đống bầy nhầy như thế. Thực tế, tôi đã cố gắng giữ mọi thứ được sắp xếp tương đối ngăn nắp. Bạn có thể thấy điều đó qua cách tôi đặt tên hàm, tên biến và việc chương trình vẫn có một cấu trúc thô sơ nào đó. Nhưng rõ ràng, tôi đã để bài toán tuột khỏi tầm kiểm soát.

Sự lộn xộn tích tụ dần dần. Các phiên bản trước đó không hề tệ đến mức này. Ví dụ, Listing 14-9 cho thấy một phiên bản sớm hơn khi mới chỉ có các tham số Boolean hoạt động.

**Listing 14-9** *`Args.java` (chỉ có Boolean)*

```java
package com.objectmentor.utilities.getopts;

import java.util.*;

public class Args {
  private String schema;
  private String[] args;
  private boolean valid;
  private Set<Character> unexpectedArguments = new TreeSet<Character>();
  private Map<Character, Boolean> booleanArgs =
    new HashMap<Character, Boolean>();
  private int numberOfArguments = 0;

  public Args(String schema, String[] args) {
    this.schema = schema;
    this.args = args;
    valid = parse();
  }

  public boolean isValid() {
    return valid;
  }

  private boolean parse() {
    if (schema.length() == 0 && args.length == 0)
      return true;
    parseSchema();
    parseArguments();
    return unexpectedArguments.size() == 0;
  }

  private boolean parseSchema() {
    for (String element : schema.split(",")) {
      parseSchemaElement(element);
    }
    return true;
  }

  private void parseSchemaElement(String element) {
    if (element.length() == 1) {
      parseBooleanSchemaElement(element);
    }
  }

  private void parseBooleanSchemaElement(String element) {
    char c = element.charAt(0);
    if (Character.isLetter(c)) {
      booleanArgs.put(c, false);
    }
  }

  private boolean parseArguments() {
    for (String arg : args)
      parseArgument(arg);
    return true;
  }

  private void parseArgument(String arg) {
    if (arg.startsWith("-"))
      parseElements(arg);
  }

  private void parseElements(String arg) {
    for (int i = 1; i < arg.length(); i++)
      parseElement(arg.charAt(i));
  }

  private void parseElement(char argChar) {
    if (isBoolean(argChar)) {
      numberOfArguments++;
      setBooleanArg(argChar, true);
    } else
      unexpectedArguments.add(argChar);
  }

  private void setBooleanArg(char argChar, boolean value) {
    booleanArgs.put(argChar, value);
  }

  private boolean isBoolean(char argChar) {
    return booleanArgs.containsKey(argChar);
  }

  public int cardinality() {
    return numberOfArguments;
  }

  public String usage() {
    if (schema.length() > 0)
      return "-[" + schema + "]";
    else
      return "";
  }

  public String errorMessage() {
    if (unexpectedArguments.size() > 0) {
      return unexpectedArgumentMessage();
    } else
      return "";
  }

  private String unexpectedArgumentMessage() {
    StringBuffer message = new StringBuffer("Argument(s) -");
    for (char c : unexpectedArguments) {
      message.append(c);
    }
    message.append(" unexpected.");
    return message.toString();
  }

  public boolean getBoolean(char arg) {
    return booleanArgs.get(arg);
  }
}
```

Mặc dù bạn có thể tìm thấy rất nhiều điểm để phàn nàn trong đoạn code này, nó thực sự không đến nỗi tệ. Nó nhỏ gọn, đơn giản và dễ hiểu. Tuy nhiên, ẩn bên trong đoạn code này, rất dễ nhận ra mầm mống của đống bầy nhầy sau này. Rất rõ ràng để thấy nó đã phình to thành mớ hỗn độn phía trên như thế nào.

Hãy để ý rằng mớ hỗn độn phía trên chỉ có thêm đúng hai kiểu tham số nữa so với bản này: `String` và số nguyên (`integer`). Việc bổ sung chỉ hai kiểu tham số thôi đã gây ra tác động tiêu cực khổng lồ lên đoạn code. Nó biến một thứ vốn có thể bảo trì ở mức chấp nhận được thành một thứ mà tôi dự đoán sẽ đầy rẫy lỗi và khuyết tật.

Tôi đã thêm hai kiểu tham số đó một cách tăng dần. Trước hết, tôi thêm tham số kiểu `String`, cho ra kết quả như sau:

**Listing 14-10** *`Args.java` (Boolean và String)*

```java
package com.objectmentor.utilities.getopts;

import java.text.ParseException;
import java.util.*;

public class Args {
  private String schema;
  private String[] args;
  private boolean valid = true;
  private Set<Character> unexpectedArguments = new TreeSet<Character>();
  private Map<Character, Boolean> booleanArgs =
    new HashMap<Character, Boolean>();
  private Map<Character, String> stringArgs =
    new HashMap<Character, String>();
  private Set<Character> argsFound = new HashSet<Character>();
  private int currentArgument;
  private char errorArgument = '\0';

  enum ErrorCode {
    OK, MISSING_STRING}

  private ErrorCode errorCode = ErrorCode.OK;

  public Args(String schema, String[] args) throws ParseException {
    this.schema = schema;
    this.args = args;
    valid = parse();
  }

  private boolean parse() throws ParseException {
    if (schema.length() == 0 && args.length == 0)
      return true;
    parseSchema();
    parseArguments();
    return valid;
  }

  private boolean parseSchema() throws ParseException {
    for (String element : schema.split(",")) {
      if (element.length() > 0) {
        String trimmedElement = element.trim();
        parseSchemaElement(trimmedElement);
      }
    }
    return true;
  }

  private void parseSchemaElement(String element) throws ParseException {
    char elementId = element.charAt(0);
    String elementTail = element.substring(1);
    validateSchemaElementId(elementId);
    if (isBooleanSchemaElement(elementTail))
      parseBooleanSchemaElement(elementId);
    else if (isStringSchemaElement(elementTail))
      parseStringSchemaElement(elementId);
  }

  private void validateSchemaElementId(char elementId) throws ParseException {
    if (!Character.isLetter(elementId)) {
      throw new ParseException(
        "Bad character:" + elementId + "in Args format: " + schema, 0);
    }
  }

  private void parseStringSchemaElement(char elementId) {
    stringArgs.put(elementId, "");
  }

  private boolean isStringSchemaElement(String elementTail) {
    return elementTail.equals("*");
  }

  private boolean isBooleanSchemaElement(String elementTail) {
    return elementTail.length() == 0;
  }

  private void parseBooleanSchemaElement(char elementId) {
    booleanArgs.put(elementId, false);
  }

  private boolean parseArguments() {
    for (currentArgument = 0; currentArgument < args.length; currentArgument++)
    {
      String arg = args[currentArgument];
      parseArgument(arg);
    }
    return true;
  }

  private void parseArgument(String arg) {
    if (arg.startsWith("-"))
      parseElements(arg);
  }

  private void parseElements(String arg) {
    for (int i = 1; i < arg.length(); i++)
      parseElement(arg.charAt(i));
  }

  private void parseElement(char argChar) {
    if (setArgument(argChar))
      argsFound.add(argChar);
    else {
      unexpectedArguments.add(argChar);
      valid = false;
    }
  }

  private boolean setArgument(char argChar) {
    boolean set = true;
    if (isBoolean(argChar))
      setBooleanArg(argChar, true);
    else if (isString(argChar))
      setStringArg(argChar, "");
    else
      set = false;
    return set;
  }

  private void setStringArg(char argChar, String s) {
    currentArgument++;
    try {
      stringArgs.put(argChar, args[currentArgument]);
    } catch (ArrayIndexOutOfBoundsException e) {
      valid = false;
      errorArgument = argChar;
      errorCode = ErrorCode.MISSING_STRING;
    }
  }

  private boolean isString(char argChar) {
    return stringArgs.containsKey(argChar);
  }

  private void setBooleanArg(char argChar, boolean value) {
    booleanArgs.put(argChar, value);
  }

  private boolean isBoolean(char argChar) {
    return booleanArgs.containsKey(argChar);
  }

  public int cardinality() {
    return argsFound.size();
  }

  public String usage() {
    if (schema.length() > 0)
      return "-[" + schema + "]";
    else
      return "";
  }

  public String errorMessage() throws Exception {
    if (unexpectedArguments.size() > 0) {
      return unexpectedArgumentMessage();
    } else
      switch (errorCode) {
        case MISSING_STRING:
          return String.format("Could not find string parameter for -%c.",
                               errorArgument);
        case OK:
          throw new Exception("TILT: Should not get here.");
      }
    return "";
  }

  private String unexpectedArgumentMessage() {
    StringBuffer message = new StringBuffer("Argument(s) -");
    for (char c : unexpectedArguments) {
      message.append(c);
    }
    message.append(" unexpected.");
    return message.toString();
  }

  public boolean getBoolean(char arg) {
    return falseIfNull(booleanArgs.get(arg));
  }

  private boolean falseIfNull(Boolean b) {
    return b == null ? false : b;
  }

  public String getString(char arg) {
    return blankIfNull(stringArgs.get(arg));
  }

  private String blankIfNull(String s) {
    return s == null ? "" : s;
  }

  public boolean has(char arg) {
    return argsFound.contains(arg);
  }

  public boolean isValid() {
    return valid;
  }
}
```

Bạn có thể thấy mọi thứ đang bắt đầu vượt ngoài tầm kiểm soát. Nó vẫn chưa đến mức kinh khủng, nhưng sự lộn xộn chắc chắn đang lớn dần. Nó đã thành một đống ngổn ngang, dù chưa thực sự thối rữa. Phải đến khi thêm kiểu tham số số nguyên (`integer`), đống này mới thực sự lên men và bầy nhầy hẳn.

### Vì vậy tôi đã dừng lại (So I Stopped)

Tôi vẫn còn ít nhất hai kiểu tham số nữa cần thêm, và tôi có thể thấy trước rằng chúng sẽ làm mọi thứ tệ hơn nhiều. Nếu cứ cố đâm đầu làm tiếp, có lẽ tôi vẫn làm cho chúng chạy được, nhưng tôi sẽ để lại một mớ hỗn độn quá lớn để có thể sửa chữa. Nếu cấu trúc của đoạn code này còn muốn bảo trì được, thì ngay lúc này chính là thời điểm phải sửa nó.

Vì thế tôi dừng việc thêm tính năng và bắt đầu tái cấu trúc (*refactoring*). Vừa mới thêm các tham số `String` và `integer` xong, tôi biết rõ rằng mỗi kiểu tham số đòi hỏi phải thêm code mới ở ba vị trí chính. Thứ nhất, mỗi kiểu tham số cần cách nào đó để phân tích phần tử lược đồ (*schema element*) của nó nhằm chọn ra `HashMap` tương ứng cho kiểu đó. Thứ hai, mỗi kiểu tham số cần được phân tích từ các chuỗi dòng lệnh và chuyển đổi sang kiểu dữ liệu thật của nó. Cuối cùng, mỗi kiểu tham số cần một phương thức `getXXX` để trả về cho bên gọi đúng kiểu dữ liệu thật.

Nhiều kiểu khác nhau, nhưng đều có các phương thức tương tự nhau — với tôi, điều đó nghe rất giống một lớp (*class*). Và thế là khái niệm `ArgumentMarshaler` ra đời.

### Về tính tăng dần (On Incrementalism)

Một trong những cách nhanh nhất để hủy hoại một chương trình là thực hiện những thay đổi cấu trúc ồ ạt nhân danh sự cải tiến. Một số chương trình không bao giờ phục hồi được sau những “cải tiến” kiểu đó. Vấn đề nằm ở chỗ rất khó để làm chương trình hoạt động trở lại đúng như cách nó từng hoạt động trước cuộc “cải tiến”.

Để tránh điều này, tôi sử dụng kỷ luật Phát triển Hướng Kiểm thử (*Test-Driven Development* - TDD). Một trong những nguyên lý cốt lõi của phương pháp này là giữ cho hệ thống luôn chạy được mọi lúc. Nói cách khác, khi áp dụng TDD, tôi không được phép thực hiện một thay đổi nào làm hỏng hệ thống. Mọi thay đổi tôi thực hiện đều phải giữ cho hệ thống hoạt động y như trước đó.

Để đạt được điều này, tôi cần một bộ kiểm thử tự động (*automated tests*) có thể chạy bất cứ lúc nào tôi muốn để xác minh rằng hành vi của hệ thống không thay đổi. Đối với lớp `Args`, tôi đã tạo sẵn một bộ kiểm thử đơn vị (*unit tests*) và kiểm thử chấp nhận (*acceptance tests*) ngay trong lúc đang xây dựng đống code bầy nhầy kia. Các bài unit test được viết bằng Java và quản lý bởi JUnit. Các bài acceptance test được viết dưới dạng các trang wiki trong FitNesse. Tôi có thể chạy các bài kiểm thử này bất cứ khi nào mình muốn, và nếu chúng vượt qua, tôi hoàn toàn tin tưởng rằng hệ thống đang hoạt động đúng như đặc tả.

Vì vậy tôi tiến hành thực hiện một số lượng lớn các thay đổi cực nhỏ. Mỗi thay đổi đều đưa cấu trúc hệ thống nhích gần hơn về phía khái niệm `ArgumentMarshaler`. Tuy nhiên, mỗi thay đổi đều giữ cho hệ thống tiếp tục hoạt động. Thay đổi đầu tiên tôi thực hiện là thêm khung sườn của `ArgumentMarshaler` vào cuối đống code bầy nhầy (Listing 14-11).

**Listing 14-11** *`ArgumentMarshaler` được thêm vào cuối `Args.java`*

```java
  private class ArgumentMarshaler {
    private boolean booleanValue = false;

    public void setBoolean(boolean value) {
      booleanValue = value;
    }

    public boolean getBoolean() {return booleanValue;}
  }

  private class BooleanArgumentMarshaler extends ArgumentMarshaler {
  }

  private class StringArgumentMarshaler extends ArgumentMarshaler {
  }

  private class IntegerArgumentMarshaler extends ArgumentMarshaler {
  }
}
```

Rõ ràng, thay đổi này sẽ không làm hỏng bất cứ thứ gì. Vì vậy tiếp theo tôi thực hiện chỉnh sửa đơn giản nhất có thể, thứ ít gây đổ vỡ nhất. Tôi đổi `HashMap` dành cho các tham số `Boolean` sang nhận một `ArgumentMarshaler`.

```java
private Map<Character, ArgumentMarshaler> booleanArgs =
  new HashMap<Character, ArgumentMarshaler>();
```

Việc này làm lỗi biên dịch một vài câu lệnh, và tôi nhanh chóng sửa chúng.

```java
...
private void parseBooleanSchemaElement(char elementId) {
  booleanArgs.put(elementId, new BooleanArgumentMarshaler());
}
...
private void setBooleanArg(char argChar, boolean value) {
  booleanArgs.get(argChar).setBoolean(value);
}
...
public boolean getBoolean(char arg) {
  return falseIfNull(booleanArgs.get(arg).getBoolean());
}
```

Hãy để ý rằng các thay đổi này nằm ở đúng những khu vực mà tôi đã nhắc đến trước đó: phần `parse`, `set` và `get` cho kiểu tham số. Đáng tiếc là dù thay đổi nhỏ như vậy, một số bài kiểm thử vẫn bắt đầu thất bại. Nếu nhìn kỹ hàm `getBoolean`, bạn sẽ thấy nếu bạn gọi nó với `'y'`, nhưng không có tham số `y` nào, thì `booleanArgs.get('y')` sẽ trả về `null`, và hàm sẽ ném ra `NullPointerException`. Hàm `falseIfNull` trước đây được dùng để phòng vệ điều này, nhưng thay đổi tôi vừa thực hiện đã làm cho hàm đó trở nên vô nghĩa.

Nguyên tắc làm việc tăng dần đòi hỏi tôi phải làm cho đoạn này chạy lại nhanh chóng trước khi thực hiện bất kỳ thay đổi nào khác. Thực tế, cách sửa không quá khó. Tôi chỉ cần dời chỗ kiểm tra `null`. Thứ tôi cần kiểm tra `null` không còn là giá trị `boolean` nữa mà là đối tượng `ArgumentMarshaler`.

Trước hết, tôi bỏ lời gọi `falseIfNull` trong hàm `getBoolean`. Vì nó giờ đã vô dụng nên tôi cũng xóa luôn chính hàm đó. Các bài kiểm thử vẫn thất bại theo đúng cách cũ, nên tôi tin chắc mình không đưa thêm lỗi mới nào vào.

```java
public boolean getBoolean(char arg) {
  return booleanArgs.get(arg).getBoolean();
}
```

Tiếp theo, tôi tách hàm thành hai dòng và đưa `ArgumentMarshaler` vào một biến riêng tên là `argumentMarshaler`. Tôi không thích cái tên biến dài dòng đó; nó dư thừa một cách tệ hại và làm rối mắt hàm. Thế nên tôi rút gọn nó thành `am` [N5].

```java
public boolean getBoolean(char arg) {
  Args.ArgumentMarshaler am = booleanArgs.get(arg);
  return am.getBoolean();
}
```

Và sau đó tôi thêm logic phát hiện `null`.

```java
public boolean getBoolean(char arg) {
  Args.ArgumentMarshaler am = booleanArgs.get(arg);
  return am != null && am.getBoolean();
}
```

## Tham số kiểu String (String Arguments)

Việc xử lý tham số kiểu `String` rất giống với tham số kiểu `boolean`. Tôi phải đổi `HashMap` và làm cho các hàm `parse`, `set` và `get` hoạt động. Sẽ không có gì bất ngờ trong những bước tiếp theo ngoại trừ, có lẽ là, trông có vẻ như tôi đang dồn toàn bộ phần cài đặt *marshaling* vào lớp cơ sở `ArgumentMarshaler` thay vì phân tán nó xuống các lớp dẫn xuất.

```java
private Map<Character, ArgumentMarshaler> stringArgs =
  new HashMap<Character, ArgumentMarshaler>();
...
private void parseStringSchemaElement(char elementId) {
  stringArgs.put(elementId, new StringArgumentMarshaler());
}
...
private void setStringArg(char argChar) throws ArgsException {
  currentArgument++;
  try {
    stringArgs.get(argChar).setString(args[currentArgument]);
  } catch (ArrayIndexOutOfBoundsException e) {
    valid = false;
    errorArgumentId = argChar;
    errorCode = ErrorCode.MISSING_STRING;
    throw new ArgsException();
  }
}
...
public String getString(char arg) {
  Args.ArgumentMarshaler am = stringArgs.get(arg);
  return am == null ? "" : am.getString();
}
...
private class ArgumentMarshaler {
  private boolean booleanValue = false;
  private String stringValue;

  public void setBoolean(boolean value) {
    booleanValue = value;
  }

  public boolean getBoolean() {
    return booleanValue;
  }

  public void setString(String s) {
    stringValue = s;
  }

  public String getString() {
    return stringValue == null ? "" : stringValue;
  }
}
```

Một lần nữa, các thay đổi này được thực hiện từng bước một sao cho các bài kiểm thử vẫn luôn chạy được, ngay cả khi chưa vượt qua. Khi một bài kiểm thử bị hỏng, tôi đảm bảo sửa nó vượt qua trở lại trước khi tiếp tục thay đổi tiếp theo.

Đến đây hẳn bạn đã nhìn ra ý định của tôi. Một khi tôi đã đưa được toàn bộ hành vi *marshaling* hiện có vào lớp cơ sở `ArgumentMarshaler`, tôi sẽ bắt đầu đẩy các hành vi đó xuống các lớp dẫn xuất. Điều này cho phép tôi giữ cho mọi thứ luôn chạy được trong khi dần dần thay đổi hình dáng của chương trình.

Bước tiếp theo hiển nhiên là di chuyển chức năng tham số kiểu `int` vào `ArgumentMarshaler`. Một lần nữa, không có gì bất ngờ.

```java
private Map<Character, ArgumentMarshaler> intArgs =
  new HashMap<Character, ArgumentMarshaler>();
...
private void parseIntegerSchemaElement(char elementId) {
  intArgs.put(elementId, new IntegerArgumentMarshaler());
}
...
private void setIntArg(char argChar) throws ArgsException {
  currentArgument++;
  String parameter = null;
  try {
    parameter = args[currentArgument];
    intArgs.get(argChar).setInteger(Integer.parseInt(parameter));
  } catch (ArrayIndexOutOfBoundsException e) {
    valid = false;
    errorArgumentId = argChar;
    errorCode = ErrorCode.MISSING_INTEGER;
    throw new ArgsException();
  } catch (NumberFormatException e) {
    valid = false;
    errorArgumentId = argChar;
    errorParameter = parameter;
    errorCode = ErrorCode.INVALID_INTEGER;
    throw new ArgsException();
  }
}
...
public int getInt(char arg) {
  Args.ArgumentMarshaler am = intArgs.get(arg);
  return am == null ? 0 : am.getInteger();
}
...
private class ArgumentMarshaler {
  private boolean booleanValue = false;
  private String stringValue;
  private int integerValue;

  public void setBoolean(boolean value) {
    booleanValue = value;
  }

  public boolean getBoolean() {
    return booleanValue;
  }

  public void setString(String s) {
    stringValue = s;
  }

  public String getString() {
    return stringValue == null ? "" : stringValue;
  }

  public void setInteger(int i) {
    integerValue = i;
  }

  public int getInteger() {
    return integerValue;
  }
}
```

Sau khi toàn bộ phần *marshaling* đã được dời vào `ArgumentMarshaler`, tôi bắt đầu đẩy từng chức năng xuống các lớp dẫn xuất. Bước đầu tiên là di chuyển hàm `setBoolean` xuống `BooleanArgumentMarshaler` và đảm bảo nó được gọi chính xác. Vì vậy tôi tạo một phương thức trừu tượng `set`.

```java
private abstract class ArgumentMarshaler {
  protected boolean booleanValue = false;
  private String stringValue;
  private int integerValue;

  public void setBoolean(boolean value) {
    booleanValue = value;
  }

  public boolean getBoolean() {
    return booleanValue;
  }

  public void setString(String s) {
    stringValue = s;
  }

  public String getString() {
    return stringValue == null ? "" : stringValue;
  }

  public void setInteger(int i) {
    integerValue = i;
  }

  public int getInteger() {
    return integerValue;
  }

  public abstract void set(String s);
}
```

Sau đó tôi cài đặt phương thức `set` trong `BooleanArgumentMarshaler`.

```java
private class BooleanArgumentMarshaler extends ArgumentMarshaler {
  public void set(String s) {
    booleanValue = true;
  }
}
```

Và cuối cùng tôi thay thế lời gọi `setBoolean` bằng lời gọi `set`.

```java
private void setBooleanArg(char argChar, boolean value) {
  booleanArgs.get(argChar).set("true");
}
```

Tất cả các bài kiểm thử vẫn vượt qua. Vì thay đổi này đã đẩy phương thức `set` xuống `BooleanArgumentMarshaler`, tôi xóa phương thức `setBoolean` khỏi lớp cơ sở `ArgumentMarshaler`.

Hãy chú ý rằng hàm trừu tượng `set` nhận vào một tham số kiểu `String`, nhưng phần cài đặt trong `BooleanArgumentMarshaler` lại không dùng tới nó. Tôi đưa tham số đó vào vì tôi biết `StringArgumentMarshaler` và `IntegerArgumentMarshaler` sẽ cần dùng đến nó.

Tiếp theo, tôi muốn đẩy phương thức `get` xuống `BooleanArgumentMarshaler`. Việc triển khai các hàm `get` đa hình luôn khá xấu xí vì kiểu trả về buộc phải là `Object`, và trong trường hợp này cần phải ép kiểu (*cast*) về `Boolean`.

```java
public boolean getBoolean(char arg) {
  Args.ArgumentMarshaler am = booleanArgs.get(arg);
  return am != null && (Boolean) am.get();
}
```

Chỉ để đoạn code này biên dịch được, tôi thêm hàm `get` vào `ArgumentMarshaler`.

```java
private abstract class ArgumentMarshaler {
  ...
  public Object get() {
    return null;
  }
}
```

Đoạn code biên dịch thành công và hiển nhiên làm các bài kiểm thử thất bại. Làm cho kiểm thử chạy lại đơn giản chỉ là biến `get` thành `abstract` và cài đặt nó trong `BooleanArgumentMarshaler`.

```java
private abstract class ArgumentMarshaler {
  protected boolean booleanValue = false;
  ...
  public abstract Object get();
}

private class BooleanArgumentMarshaler extends ArgumentMarshaler {
  public void set(String s) {
    booleanValue = true;
  }

  public Object get() {
    return booleanValue;
  }
}
```

Một lần nữa các bài kiểm thử lại vượt qua. Vậy là cả `get` và `set` đều đã được triển khai xuống `BooleanArgumentMarshaler`! Điều này cho phép tôi xóa hàm `getBoolean` cũ khỏi `ArgumentMarshaler`, dời biến `protected booleanValue` xuống `BooleanArgumentMarshaler`, và đổi nó thành `private`.

Tôi áp dụng đúng mẫu thay đổi tương tự cho kiểu `String`. Tôi đẩy cả `set` và `get` xuống, xóa các hàm không còn dùng đến, và dời các biến đi.

```java
private void setStringArg(char argChar) throws ArgsException {
  currentArgument++;
  try {
    stringArgs.get(argChar).set(args[currentArgument]);
  } catch (ArrayIndexOutOfBoundsException e) {
    valid = false;
    errorArgumentId = argChar;
    errorCode = ErrorCode.MISSING_STRING;
    throw new ArgsException();
  }
}
...
public String getString(char arg) {
  Args.ArgumentMarshaler am = stringArgs.get(arg);
  return am == null ? "" : (String) am.get();
}
...
private abstract class ArgumentMarshaler {
  private int integerValue;

  public void setInteger(int i) {
    integerValue = i;
  }

  public int getInteger() {
    return integerValue;
  }

  public abstract void set(String s);
  public abstract Object get();
}

private class BooleanArgumentMarshaler extends ArgumentMarshaler {
  private boolean booleanValue = false;

  public void set(String s) {
    booleanValue = true;
  }

  public Object get() {
    return booleanValue;
  }
}

private class StringArgumentMarshaler extends ArgumentMarshaler {
  private String stringValue = "";

  public void set(String s) {
    stringValue = s;
  }

  public Object get() {
    return stringValue;
  }
}

private class IntegerArgumentMarshaler extends ArgumentMarshaler {
  public void set(String s) {
  }

  public Object get() {
    return null;
  }
}
```

Cuối cùng, tôi lặp lại quy trình đó cho kiểu số nguyên (`integer`). Bước này phức tạp hơn một chút vì số nguyên cần được phân tích cú pháp (*parse*), và thao tác phân tích có thể ném ra ngoại lệ. Nhưng kết quả thu được lại tốt hơn nhiều vì toàn bộ khái niệm `NumberFormatException` đã được giấu kín bên trong `IntegerArgumentMarshaler`.

```java
private boolean isIntArg(char argChar) {return intArgs.containsKey(argChar);}

private void setIntArg(char argChar) throws ArgsException {
  currentArgument++;
  String parameter = null;
  try {
    parameter = args[currentArgument];
    intArgs.get(argChar).set(parameter);
  } catch (ArrayIndexOutOfBoundsException e) {
    valid = false;
    errorArgumentId = argChar;
    errorCode = ErrorCode.MISSING_INTEGER;
    throw new ArgsException();
  } catch (ArgsException e) {
    valid = false;
    errorArgumentId = argChar;
    errorParameter = parameter;
    errorCode = ErrorCode.INVALID_INTEGER;
    throw e;
  }
}
...
private void setBooleanArg(char argChar) {
  try {
    booleanArgs.get(argChar).set("true");
  } catch (ArgsException e) {
  }
}
...
public int getInt(char arg) {
  Args.ArgumentMarshaler am = intArgs.get(arg);
  return am == null ? 0 : (Integer) am.get();
}
...
private abstract class ArgumentMarshaler {
  public abstract void set(String s) throws ArgsException;
  public abstract Object get();
}
...
private class IntegerArgumentMarshaler extends ArgumentMarshaler {
  private int intValue = 0;

  public void set(String s) throws ArgsException {
    try {
      intValue = Integer.parseInt(s);
    } catch (NumberFormatException e) {
      throw new ArgsException();
    }
  }

  public Object get() {
    return intValue;
  }
}
```

Tất nhiên, các bài kiểm thử vẫn tiếp tục vượt qua. Tiếp theo, tôi loại bỏ ba bản đồ (`Map`) riêng biệt ở phía trên thuật toán. Điều này làm cho toàn bộ hệ thống trở nên tổng quát hơn nhiều. Tuy nhiên, tôi không thể loại bỏ chúng chỉ bằng cách xóa phăng đi vì làm vậy sẽ phá hỏng hệ thống. Thay vào đó, tôi thêm một `Map` mới cho `ArgumentMarshaler` rồi lần lượt từng phương thức một chuyển sang dùng nó thay cho ba `Map` ban đầu.

```java
public class Args {
  ...
  private Map<Character, ArgumentMarshaler> booleanArgs =
    new HashMap<Character, ArgumentMarshaler>();
  private Map<Character, ArgumentMarshaler> stringArgs =
    new HashMap<Character, ArgumentMarshaler>();
  private Map<Character, ArgumentMarshaler> intArgs =
    new HashMap<Character, ArgumentMarshaler>();
  private Map<Character, ArgumentMarshaler> marshalers =
    new HashMap<Character, ArgumentMarshaler>();
  ...
  private void parseBooleanSchemaElement(char elementId) {
    ArgumentMarshaler m = new BooleanArgumentMarshaler();
    booleanArgs.put(elementId, m);
    marshalers.put(elementId, m);
  }

  private void parseIntegerSchemaElement(char elementId) {
    ArgumentMarshaler m = new IntegerArgumentMarshaler();
    intArgs.put(elementId, m);
    marshalers.put(elementId, m);
  }

  private void parseStringSchemaElement(char elementId) {
    ArgumentMarshaler m = new StringArgumentMarshaler();
    stringArgs.put(elementId, m);
    marshalers.put(elementId, m);
  }
```

Tất nhiên tất cả các bài kiểm thử vẫn vượt qua. Tiếp theo, tôi đổi `isBooleanArg` từ:

```java
private boolean isBooleanArg(char argChar) {
  return booleanArgs.containsKey(argChar);
}
```

thành:

```java
private boolean isBooleanArg(char argChar) {
  ArgumentMarshaler m = marshalers.get(argChar);
  return m instanceof BooleanArgumentMarshaler;
}
```

Các bài kiểm thử vẫn vượt qua. Vì vậy tôi thực hiện thay đổi tương tự cho `isIntArg` và `isStringArg`.

```java
private boolean isIntArg(char argChar) {
  ArgumentMarshaler m = marshalers.get(argChar);
  return m instanceof IntegerArgumentMarshaler;
}

private boolean isStringArg(char argChar) {
  ArgumentMarshaler m = marshalers.get(argChar);
  return m instanceof StringArgumentMarshaler;
}
```

Các bài kiểm thử vẫn vượt qua. Thế nên tôi loại bỏ tất cả các lời gọi trùng lặp đến `marshalers.get` như sau:

```java
private boolean setArgument(char argChar) throws ArgsException {
  ArgumentMarshaler m = marshalers.get(argChar);
  if (isBooleanArg(m))
    setBooleanArg(argChar);
  else if (isStringArg(m))
    setStringArg(argChar);
  else if (isIntArg(m))
    setIntArg(argChar);
  else
    return false;
  return true;
}

private boolean isIntArg(ArgumentMarshaler m) {
  return m instanceof IntegerArgumentMarshaler;
}

private boolean isStringArg(ArgumentMarshaler m) {
  return m instanceof StringArgumentMarshaler;
}

private boolean isBooleanArg(ArgumentMarshaler m) {
  return m instanceof BooleanArgumentMarshaler;
}
```

Điều này khiến ba phương thức `isxxxArg` không còn lý do chính đáng nào để tồn tại nữa. Vì vậy tôi gộp nội tuyến (*inline*) chúng:

```java
private boolean setArgument(char argChar) throws ArgsException {
  ArgumentMarshaler m = marshalers.get(argChar);
  if (m instanceof BooleanArgumentMarshaler)
    setBooleanArg(argChar);
  else if (m instanceof StringArgumentMarshaler)
    setStringArg(argChar);
  else if (m instanceof IntegerArgumentMarshaler)
    setIntArg(argChar);
  else
    return false;
  return true;
}
```

Tiếp theo, tôi bắt đầu dùng `marshalers` trong các hàm `set`, cắt đứt sự phụ thuộc vào ba `Map` kia. Tôi bắt đầu với kiểu `boolean`.

```java
private boolean setArgument(char argChar) throws ArgsException {
  ArgumentMarshaler m = marshalers.get(argChar);
  if (m instanceof BooleanArgumentMarshaler)
    setBooleanArg(m);
  else if (m instanceof StringArgumentMarshaler)
    setStringArg(argChar);
  else if (m instanceof IntegerArgumentMarshaler)
    setIntArg(argChar);
  else
    return false;
  return true;
}
...
private void setBooleanArg(ArgumentMarshaler m) {
  try {
    m.set("true");  // was: booleanArgs.get(argChar).set("true");
  } catch (ArgsException e) {
  }
}
```

Các bài kiểm thử vẫn vượt qua, nên tôi làm điều tương tự với `String` và `Integer`. Điều này cho phép tôi gộp một phần đoạn code quản lý ngoại lệ xấu xí vào trong hàm `setArgument`.

```java
private boolean setArgument(char argChar) throws ArgsException {
  ArgumentMarshaler m = marshalers.get(argChar);
  try {
    if (m instanceof BooleanArgumentMarshaler)
      setBooleanArg(m);
    else if (m instanceof StringArgumentMarshaler)
      setStringArg(m);
    else if (m instanceof IntegerArgumentMarshaler)
      setIntArg(m);
    else
      return false;
  } catch (ArgsException e) {
    valid = false;
    errorArgumentId = argChar;
    throw e;
  }
  return true;
}

private void setIntArg(ArgumentMarshaler m) throws ArgsException {
  currentArgument++;
  String parameter = null;
  try {
    parameter = args[currentArgument];
    m.set(parameter);
  } catch (ArrayIndexOutOfBoundsException e) {
    errorCode = ErrorCode.MISSING_INTEGER;
    throw new ArgsException();
  } catch (ArgsException e) {
    errorParameter = parameter;
    errorCode = ErrorCode.INVALID_INTEGER;
    throw e;
  }
}

private void setStringArg(ArgumentMarshaler m) throws ArgsException {
  currentArgument++;
  try {
    m.set(args[currentArgument]);
  } catch (ArrayIndexOutOfBoundsException e) {
    errorCode = ErrorCode.MISSING_STRING;
    throw new ArgsException();
  }
}
```

Tôi đã gần đến lúc có thể xóa bỏ ba `Map` cũ. Trước tiên, tôi cần đổi hàm `getBoolean` từ:

```java
public boolean getBoolean(char arg) {
  Args.ArgumentMarshaler am = booleanArgs.get(arg);
  return am != null && (Boolean) am.get();
}
```

thành:

```java
public boolean getBoolean(char arg) {
  Args.ArgumentMarshaler am = marshalers.get(arg);
  boolean b = false;
  try {
    b = am != null && (Boolean) am.get();
  } catch (ClassCastException e) {
    b = false;
  }
  return b;
}
```

Thay đổi cuối cùng này có thể gây bất ngờ. Tại sao tôi đột nhiên lại quyết định xử lý `ClassCastException`? Lý do là tôi có một bộ unit test và một bộ acceptance test riêng được viết trong FitNesse. Hóa ra các bài test FitNesse có kiểm tra đảm bảo rằng nếu bạn gọi `getBoolean` trên một tham số không phải boolean, bạn sẽ nhận về `false`. Các bài unit test thì không kiểm tra điều đó. Cho đến thời điểm này, tôi mới chỉ chạy các bài unit test.[^2]

Thay đổi cuối này cho phép tôi gỡ bỏ thêm một chỗ sử dụng nữa của `booleanArgs`:

```java
private void parseBooleanSchemaElement(char elementId) {
  ArgumentMarshaler m = new BooleanArgumentMarshaler();
  // booleanArgs.put(elementId, m); // (đã xóa)
  marshalers.put(elementId, m);
}
```

Và bây giờ chúng ta có thể xóa bỏ `booleanArgs`:

```java
public class Args {
  ...
  // private Map<Character, ArgumentMarshaler> booleanArgs =
  //   new HashMap<Character, ArgumentMarshaler>(); // (đã xóa)
  private Map<Character, ArgumentMarshaler> stringArgs =
    new HashMap<Character, ArgumentMarshaler>();
  private Map<Character, ArgumentMarshaler> intArgs =
    new HashMap<Character, ArgumentMarshaler>();
  private Map<Character, ArgumentMarshaler> marshalers =
    new HashMap<Character, ArgumentMarshaler>();
  ...
```

Tiếp theo, tôi chuyển đổi các tham số `String` và `Integer` theo đúng cách tương tự và dọn dẹp thêm một chút với kiểu `boolean`.

```java
private void parseBooleanSchemaElement(char elementId) {
  marshalers.put(elementId, new BooleanArgumentMarshaler());
}

private void parseIntegerSchemaElement(char elementId) {
  marshalers.put(elementId, new IntegerArgumentMarshaler());
}

private void parseStringSchemaElement(char elementId) {
  marshalers.put(elementId, new StringArgumentMarshaler());
}
...
public String getString(char arg) {
  Args.ArgumentMarshaler am = marshalers.get(arg);
  try {
    return am == null ? "" : (String) am.get();
  } catch (ClassCastException e) {
    return "";
  }
}

public int getInt(char arg) {
  Args.ArgumentMarshaler am = marshalers.get(arg);
  try {
    return am == null ? 0 : (Integer) am.get();
  } catch (Exception e) {
    return 0;
  }
}
...
public class Args {
  ...
  // private Map<Character, ArgumentMarshaler> stringArgs =
  //   new HashMap<Character, ArgumentMarshaler>(); // (đã xóa)
  // private Map<Character, ArgumentMarshaler> intArgs =
  //   new HashMap<Character, ArgumentMarshaler>(); // (đã xóa)
  private Map<Character, ArgumentMarshaler> marshalers =
    new HashMap<Character, ArgumentMarshaler>();
  ...
```

Tiếp theo, tôi gộp nội tuyến (*inline*) ba phương thức `parse` vì chúng không còn làm được mấy việc nữa:

```java
private void parseSchemaElement(String element) throws ParseException {
  char elementId = element.charAt(0);
  String elementTail = element.substring(1);
  validateSchemaElementId(elementId);
  if (isBooleanSchemaElement(elementTail))
    marshalers.put(elementId, new BooleanArgumentMarshaler());
  else if (isStringSchemaElement(elementTail))
    marshalers.put(elementId, new StringArgumentMarshaler());
  else if (isIntegerSchemaElement(elementTail)) {
    marshalers.put(elementId, new IntegerArgumentMarshaler());
  } else {
    throw new ParseException(String.format(
      "Argument: %c has invalid format: %s.", elementId, elementTail), 0);
  }
}
```

Được rồi, bây giờ hãy cùng nhìn lại toàn cảnh một lần nữa. Listing 14-12 trình bày hình dáng hiện tại của lớp `Args`.

**Listing 14-12** *`Args.java` (Sau đợt tái cấu trúc đầu tiên)*

```java
package com.objectmentor.utilities.getopts;

import java.text.ParseException;
import java.util.*;

public class Args {
  private String schema;
  private String[] args;
  private boolean valid = true;
  private Set<Character> unexpectedArguments = new TreeSet<Character>();
  private Map<Character, ArgumentMarshaler> marshalers =
    new HashMap<Character, ArgumentMarshaler>();
  private Set<Character> argsFound = new HashSet<Character>();
  private int currentArgument;
  private char errorArgumentId = '\0';
  private String errorParameter = "TILT";
  private ErrorCode errorCode = ErrorCode.OK;

  private enum ErrorCode {
    OK, MISSING_STRING, MISSING_INTEGER, INVALID_INTEGER, UNEXPECTED_ARGUMENT}

  public Args(String schema, String[] args) throws ParseException {
    this.schema = schema;
    this.args = args;
    valid = parse();
  }

  private boolean parse() throws ParseException {
    if (schema.length() == 0 && args.length == 0)
      return true;
    parseSchema();
    try {
      parseArguments();
    } catch (ArgsException e) {
    }
    return valid;
  }

  private boolean parseSchema() throws ParseException {
    for (String element : schema.split(",")) {
      if (element.length() > 0) {
        String trimmedElement = element.trim();
        parseSchemaElement(trimmedElement);
      }
    }
    return true;
  }

  private void parseSchemaElement(String element) throws ParseException {
    char elementId = element.charAt(0);
    String elementTail = element.substring(1);
    validateSchemaElementId(elementId);
    if (isBooleanSchemaElement(elementTail))
      marshalers.put(elementId, new BooleanArgumentMarshaler());
    else if (isStringSchemaElement(elementTail))
      marshalers.put(elementId, new StringArgumentMarshaler());
    else if (isIntegerSchemaElement(elementTail)) {
      marshalers.put(elementId, new IntegerArgumentMarshaler());
    } else {
      throw new ParseException(String.format(
        "Argument: %c has invalid format: %s.", elementId, elementTail), 0);
    }
  }

  private void validateSchemaElementId(char elementId) throws ParseException {
    if (!Character.isLetter(elementId)) {
      throw new ParseException(
        "Bad character:" + elementId + "in Args format: " + schema, 0);
    }
  }

  private boolean isStringSchemaElement(String elementTail) {
    return elementTail.equals("*");
  }

  private boolean isBooleanSchemaElement(String elementTail) {
    return elementTail.length() == 0;
  }

  private boolean isIntegerSchemaElement(String elementTail) {
    return elementTail.equals("#");
  }

  private boolean parseArguments() throws ArgsException {
    for (currentArgument = 0; currentArgument < args.length; currentArgument++) {
      String arg = args[currentArgument];
      parseArgument(arg);
    }
    return true;
  }

  private void parseArgument(String arg) throws ArgsException {
    if (arg.startsWith("-"))
      parseElements(arg);
  }

  private void parseElements(String arg) throws ArgsException {
    for (int i = 1; i < arg.length(); i++)
      parseElement(arg.charAt(i));
  }

  private void parseElement(char argChar) throws ArgsException {
    if (setArgument(argChar))
      argsFound.add(argChar);
    else {
      unexpectedArguments.add(argChar);
      errorCode = ErrorCode.UNEXPECTED_ARGUMENT;
      valid = false;
    }
  }

  private boolean setArgument(char argChar) throws ArgsException {
    ArgumentMarshaler m = marshalers.get(argChar);
    try {
      if (m instanceof BooleanArgumentMarshaler)
        setBooleanArg(m);
      else if (m instanceof StringArgumentMarshaler)
        setStringArg(m);
      else if (m instanceof IntegerArgumentMarshaler)
        setIntArg(m);
      else
        return false;
    } catch (ArgsException e) {
      valid = false;
      errorArgumentId = argChar;
      throw e;
    }
    return true;
  }

  private void setIntArg(ArgumentMarshaler m) throws ArgsException {
    currentArgument++;
    String parameter = null;
    try {
      parameter = args[currentArgument];
      m.set(parameter);
    } catch (ArrayIndexOutOfBoundsException e) {
      errorCode = ErrorCode.MISSING_INTEGER;
      throw new ArgsException();
    } catch (ArgsException e) {
      errorParameter = parameter;
      errorCode = ErrorCode.INVALID_INTEGER;
      throw e;
    }
  }

  private void setStringArg(ArgumentMarshaler m) throws ArgsException {
    currentArgument++;
    try {
      m.set(args[currentArgument]);
    } catch (ArrayIndexOutOfBoundsException e) {
      errorCode = ErrorCode.MISSING_STRING;
      throw new ArgsException();
    }
  }

  private void setBooleanArg(ArgumentMarshaler m) {
    try {
      m.set("true");
    } catch (ArgsException e) {
    }
  }

  public int cardinality() {
    return argsFound.size();
  }

  public String usage() {
    if (schema.length() > 0)
      return "-[" + schema + "]";
    else
      return "";
  }

  public String errorMessage() throws Exception {
    switch (errorCode) {
      case OK:
        throw new Exception("TILT: Should not get here.");
      case UNEXPECTED_ARGUMENT:
        return unexpectedArgumentMessage();
      case MISSING_STRING:
        return String.format("Could not find string parameter for -%c.",
                             errorArgumentId);
      case INVALID_INTEGER:
        return String.format("Argument -%c expects an integer but was '%s'.",
                             errorArgumentId, errorParameter);
      case MISSING_INTEGER:
        return String.format("Could not find integer parameter for -%c.",
                             errorArgumentId);
    }
    return "";
  }

  private String unexpectedArgumentMessage() {
    StringBuffer message = new StringBuffer("Argument(s) -");
    for (char c : unexpectedArguments) {
      message.append(c);
    }
    message.append(" unexpected.");
    return message.toString();
  }

  public boolean getBoolean(char arg) {
    Args.ArgumentMarshaler am = marshalers.get(arg);
    boolean b = false;
    try {
      b = am != null && (Boolean) am.get();
    } catch (ClassCastException e) {
      b = false;
    }
    return b;
  }

  public String getString(char arg) {
    Args.ArgumentMarshaler am = marshalers.get(arg);
    try {
      return am == null ? "" : (String) am.get();
    } catch (ClassCastException e) {
      return "";
    }
  }

  public int getInt(char arg) {
    Args.ArgumentMarshaler am = marshalers.get(arg);
    try {
      return am == null ? 0 : (Integer) am.get();
    } catch (Exception e) {
      return 0;
    }
  }

  public boolean has(char arg) {
    return argsFound.contains(arg);
  }

  public boolean isValid() {
    return valid;
  }

  private class ArgsException extends Exception {
  }

  private abstract class ArgumentMarshaler {
    public abstract void set(String s) throws ArgsException;
    public abstract Object get();
  }

  private class BooleanArgumentMarshaler extends ArgumentMarshaler {
    private boolean booleanValue = false;

    public void set(String s) {
      booleanValue = true;
    }

    public Object get() {
      return booleanValue;
    }
  }

  private class StringArgumentMarshaler extends ArgumentMarshaler {
    private String stringValue = "";

    public void set(String s) {
      stringValue = s;
    }

    public Object get() {
      return stringValue;
    }
  }

  private class IntegerArgumentMarshaler extends ArgumentMarshaler {
    private int intValue = 0;

    public void set(String s) throws ArgsException {
      try {
        intValue = Integer.parseInt(s);
      } catch (NumberFormatException e) {
        throw new ArgsException();
      }
    }

    public Object get() {
      return intValue;
    }
  }
}
```

Sau chừng ấy công sức, kết quả này có phần hơi đáng thất vọng. Cấu trúc đã tốt hơn một chút, nhưng chúng ta vẫn còn nguyên hàng tá biến ở phía trên; vẫn còn câu lệnh phân nhánh theo kiểu (*type-case*) kinh khủng trong `setArgument`; và tất cả những hàm `set` kia trông thật sự rất xấu xí. Chưa kể toàn bộ phần xử lý lỗi nữa. Chúng ta vẫn còn rất nhiều việc phải làm phía trước.

Tôi thực sự muốn loại bỏ cấu trúc rẽ nhánh theo kiểu trong `setArgument` [G23]. Thứ tôi muốn trong `setArgument` chỉ là một lời gọi duy nhất tới `ArgumentMarshaler.set`. Điều này có nghĩa là tôi cần đẩy `setIntArg`, `setStringArg` và `setBooleanArg` xuống các lớp dẫn xuất `ArgumentMarshaler` tương ứng. Nhưng có một vấn đề.

Nếu nhìn kỹ `setIntArg`, bạn sẽ thấy nó sử dụng hai biến thể hiện: `args` và `currentArg`. Để di chuyển `setIntArg` xuống `BooleanArgumentMarshaler` *(nguyên văn sách ghi vậy, thực tế là `IntegerArgumentMarshaler`)*, tôi sẽ phải truyền cả `args` lẫn `currentArgs` làm tham số hàm. Như vậy là bẩn [F1]. Tôi thà chỉ truyền một tham số thay vì hai. May mắn thay, có một giải pháp đơn giản. Chúng ta có thể chuyển mảng `args` thành một `List` và truyền một `Iterator` xuống các hàm `set`. Đoạn thay đổi dưới đây tốn của tôi mười bước, với tất cả các bài kiểm thử đều vượt qua sau mỗi bước. Nhưng tôi sẽ chỉ cho bạn xem kết quả. Hẳn bạn có thể tự hình dung ra hầu hết những bước nhỏ li ti đó là gì.

```java
public class Args {
  private String schema;
  // private String[] args; // (đã xóa)
  private boolean valid = true;
  private Set<Character> unexpectedArguments = new TreeSet<Character>();
  private Map<Character, ArgumentMarshaler> marshalers =
    new HashMap<Character, ArgumentMarshaler>();
  private Set<Character> argsFound = new HashSet<Character>();
  private Iterator<String> currentArgument;
  private char errorArgumentId = '\0';
  private String errorParameter = "TILT";
  private ErrorCode errorCode = ErrorCode.OK;
  private List<String> argsList;

  private enum ErrorCode {
    OK, MISSING_STRING, MISSING_INTEGER, INVALID_INTEGER, UNEXPECTED_ARGUMENT}

  public Args(String schema, String[] args) throws ParseException {
    this.schema = schema;
    argsList = Arrays.asList(args);
    valid = parse();
  }

  private boolean parse() throws ParseException {
    if (schema.length() == 0 && argsList.size() == 0)
      return true;
    parseSchema();
    try {
      parseArguments();
    } catch (ArgsException e) {
    }
    return valid;
  }
  ...
  private boolean parseArguments() throws ArgsException {
    for (currentArgument = argsList.iterator(); currentArgument.hasNext();) {
      String arg = currentArgument.next();
      parseArgument(arg);
    }
    return true;
  }
  ...
  private void setIntArg(ArgumentMarshaler m) throws ArgsException {
    String parameter = null;
    try {
      parameter = currentArgument.next();
      m.set(parameter);
    } catch (NoSuchElementException e) {
      errorCode = ErrorCode.MISSING_INTEGER;
      throw new ArgsException();
    } catch (ArgsException e) {
      errorParameter = parameter;
      errorCode = ErrorCode.INVALID_INTEGER;
      throw e;
    }
  }

  private void setStringArg(ArgumentMarshaler m) throws ArgsException {
    try {
      m.set(currentArgument.next());
    } catch (NoSuchElementException e) {
      errorCode = ErrorCode.MISSING_STRING;
      throw new ArgsException();
    }
  }
```

Đây đều là những thay đổi đơn giản giữ cho mọi bài kiểm thử tiếp tục vượt qua. Giờ chúng ta có thể bắt đầu di chuyển các hàm `set` xuống các lớp dẫn xuất tương ứng. Trước hết, tôi cần thực hiện thay đổi sau trong `setArgument`:

```java
private boolean setArgument(char argChar) throws ArgsException {
  ArgumentMarshaler m = marshalers.get(argChar);
  if (m == null)
    return false;
  try {
    if (m instanceof BooleanArgumentMarshaler)
      setBooleanArg(m);
    else if (m instanceof StringArgumentMarshaler)
      setStringArg(m);
    else if (m instanceof IntegerArgumentMarshaler)
      setIntArg(m);
    // else
    //   return false; // (đã xóa)
  } catch (ArgsException e) {
    valid = false;
    errorArgumentId = argChar;
    throw e;
  }
  return true;
}
```

Thay đổi này rất quan trọng vì chúng ta muốn loại bỏ hoàn toàn chuỗi `if-else`. Do đó, chúng ta cần tách điều kiện lỗi ra khỏi chuỗi đó.

Bây giờ chúng ta có thể bắt đầu di chuyển các hàm `set`. Hàm `setBooleanArg` rất đơn giản, nên ta sẽ chuẩn bị nó trước tiên. Mục tiêu của chúng ta là đổi hàm `setBooleanArg` thành chỉ đơn giản chuyển tiếp lời gọi sang `BooleanArgumentMarshaler`.

```java
private boolean setArgument(char argChar) throws ArgsException {
  ArgumentMarshaler m = marshalers.get(argChar);
  if (m == null)
    return false;
  try {
    if (m instanceof BooleanArgumentMarshaler)
      setBooleanArg(m, currentArgument);
    else if (m instanceof StringArgumentMarshaler)
      setStringArg(m);
    else if (m instanceof IntegerArgumentMarshaler)
      setIntArg(m);
  } catch (ArgsException e) {
    valid = false;
    errorArgumentId = argChar;
    throw e;
  }
  return true;
}
...
private void setBooleanArg(ArgumentMarshaler m,
                           Iterator<String> currentArgument)
                           throws ArgsException {
  // try { // (đã xóa)
  m.set("true");
  // } catch (ArgsException e) { // (đã xóa)
  // }
}
```

Chẳng phải chúng ta vừa mới thêm đoạn xử lý ngoại lệ đó vào hay sao? Việc thêm thứ gì đó vào để rồi lại gỡ nó ra rất phổ biến khi tái cấu trúc. Tính nhỏ bé của từng bước đi và yêu cầu phải giữ cho các bài kiểm thử luôn chạy được khiến bạn phải dịch chuyển code qua lại khá nhiều. Tái cấu trúc rất giống với việc xoay khối lập phương Rubik. Cần rất nhiều bước nhỏ để đạt được một mục tiêu lớn. Mỗi bước lại mở đường cho bước kế tiếp.

Tại sao chúng ta lại truyền `iterator` đó vào trong khi `setBooleanArg` chắc chắn chẳng cần tới nó? Bởi vì `setIntArg` và `setStringArg` sẽ cần! Và bởi vì tôi muốn triển khai cả ba hàm này thông qua một phương thức trừu tượng trong `ArgumentMarshaler`, tôi cần phải truyền nó vào `setBooleanArg`.

Vậy nên giờ `setBooleanArg` đã trở nên vô dụng. Nếu có một hàm `set` trong `ArgumentMarshaler`, ta có thể gọi thẳng nó. Thế nên đã đến lúc tạo ra hàm đó! Bước đầu tiên là thêm phương thức trừu tượng mới vào `ArgumentMarshaler`.

```java
private abstract class ArgumentMarshaler {
  public abstract void set(Iterator<String> currentArgument)
    throws ArgsException;
  public abstract void set(String s) throws ArgsException;
  public abstract Object get();
}
```

Tất nhiên điều này làm hỏng biên dịch của tất cả các lớp dẫn xuất. Vì vậy hãy cài đặt phương thức mới này trong từng lớp.

```java
private class BooleanArgumentMarshaler extends ArgumentMarshaler {
  private boolean booleanValue = false;

  public void set(Iterator<String> currentArgument) throws ArgsException {
    booleanValue = true;
  }

  public void set(String s) {
    booleanValue = true;
  }

  public Object get() {
    return booleanValue;
  }
}

private class StringArgumentMarshaler extends ArgumentMarshaler {
  private String stringValue = "";

  public void set(Iterator<String> currentArgument) throws ArgsException {
  }

  public void set(String s) {
    stringValue = s;
  }

  public Object get() {
    return stringValue;
  }
}

private class IntegerArgumentMarshaler extends ArgumentMarshaler {
  private int intValue = 0;

  public void set(Iterator<String> currentArgument) throws ArgsException {
  }

  public void set(String s) throws ArgsException {
    try {
      intValue = Integer.parseInt(s);
    } catch (NumberFormatException e) {
      throw new ArgsException();
    }
  }

  public Object get() {
    return intValue;
  }
}
```

Và bây giờ ta có thể loại bỏ `setBooleanArg`!

```java
private boolean setArgument(char argChar) throws ArgsException {
  ArgumentMarshaler m = marshalers.get(argChar);
  if (m == null)
    return false;
  try {
    if (m instanceof BooleanArgumentMarshaler)
      m.set(currentArgument);
    else if (m instanceof StringArgumentMarshaler)
      setStringArg(m);
    else if (m instanceof IntegerArgumentMarshaler)
      setIntArg(m);
  } catch (ArgsException e) {
    valid = false;
    errorArgumentId = argChar;
    throw e;
  }
  return true;
}
```

Tất cả các bài kiểm thử đều vượt qua, và hàm `set` đã được triển khai xuống `BooleanArgumentMarshaler`! Giờ ta có thể làm điều tương tự cho `String` và `Integer`.

```java
private boolean setArgument(char argChar) throws ArgsException {
  ArgumentMarshaler m = marshalers.get(argChar);
  if (m == null)
    return false;
  try {
    if (m instanceof BooleanArgumentMarshaler)
      m.set(currentArgument);
    else if (m instanceof StringArgumentMarshaler)
      m.set(currentArgument);
    else if (m instanceof IntegerArgumentMarshaler)
      m.set(currentArgument);
  } catch (ArgsException e) {
    valid = false;
    errorArgumentId = argChar;
    throw e;
  }
  return true;
}
...
private class StringArgumentMarshaler extends ArgumentMarshaler {
  private String stringValue = "";

  public void set(Iterator<String> currentArgument) throws ArgsException {
    try {
      stringValue = currentArgument.next();
    } catch (NoSuchElementException e) {
      errorCode = ErrorCode.MISSING_STRING;
      throw new ArgsException();
    }
  }

  public void set(String s) {
  }

  public Object get() {
    return stringValue;
  }
}

private class IntegerArgumentMarshaler extends ArgumentMarshaler {
  private int intValue = 0;

  public void set(Iterator<String> currentArgument) throws ArgsException {
    String parameter = null;
    try {
      parameter = currentArgument.next();
      set(parameter);
    } catch (NoSuchElementException e) {
      errorCode = ErrorCode.MISSING_INTEGER;
      throw new ArgsException();
    } catch (ArgsException e) {
      errorParameter = parameter;
      errorCode = ErrorCode.INVALID_INTEGER;
      throw e;
    }
  }

  public void set(String s) throws ArgsException {
    try {
      intValue = Integer.parseInt(s);
    } catch (NumberFormatException e) {
      throw new ArgsException();
    }
  }

  public Object get() {
    return intValue;
  }
}
```

Và thế là đòn kết liễu (*coup de grâce*): Chuỗi rẽ nhánh theo kiểu đã có thể được gỡ bỏ! Tuyệt vời (*Touché*)!

```java
private boolean setArgument(char argChar) throws ArgsException {
  ArgumentMarshaler m = marshalers.get(argChar);
  if (m == null)
    return false;
  try {
    m.set(currentArgument);
    return true;
  } catch (ArgsException e) {
    valid = false;
    errorArgumentId = argChar;
    throw e;
  }
}
```

Bây giờ ta có thể loại bỏ một số hàm thừa thãi trong `IntegerArgumentMarshaler` và dọn dẹp nó gọn gàng hơn một chút.

```java
private class IntegerArgumentMarshaler extends ArgumentMarshaler {
  private int intValue = 0;

  public void set(Iterator<String> currentArgument) throws ArgsException {
    String parameter = null;
    try {
      parameter = currentArgument.next();
      intValue = Integer.parseInt(parameter);
    } catch (NoSuchElementException e) {
      errorCode = ErrorCode.MISSING_INTEGER;
      throw new ArgsException();
    } catch (NumberFormatException e) {
      errorParameter = parameter;
      errorCode = ErrorCode.INVALID_INTEGER;
      throw new ArgsException();
    }
  }

  public Object get() {
    return intValue;
  }
}
```

Chúng ta cũng có thể biến `ArgumentMarshaler` thành một `interface`.

```java
private interface ArgumentMarshaler {
  void set(Iterator<String> currentArgument) throws ArgsException;
  Object get();
}
```

Bây giờ hãy xem việc thêm một kiểu tham số mới vào cấu trúc của chúng ta dễ dàng đến mức nào. Nó chỉ nên đòi hỏi rất ít thay đổi, và các thay đổi đó phải được cô lập. Trước hết, chúng ta bắt đầu bằng cách thêm một test case mới để kiểm tra rằng tham số kiểu `double` hoạt động chính xác.

```java
public void testSimpleDoublePresent() throws Exception {
  Args args = new Args("x##", new String[] {"-x", "42.3"});
  assertTrue(args.isValid());
  assertEquals(1, args.cardinality());
  assertTrue(args.has('x'));
  assertEquals(42.3, args.getDouble('x'), .001);
}
```

Giờ chúng ta dọn dẹp code phân tích lược đồ và thêm nhánh nhận diện `##` cho kiểu tham số `double`.

```java
private void parseSchemaElement(String element) throws ParseException {
  char elementId = element.charAt(0);
  String elementTail = element.substring(1);
  validateSchemaElementId(elementId);
  if (elementTail.length() == 0)
    marshalers.put(elementId, new BooleanArgumentMarshaler());
  else if (elementTail.equals("*"))
    marshalers.put(elementId, new StringArgumentMarshaler());
  else if (elementTail.equals("#"))
    marshalers.put(elementId, new IntegerArgumentMarshaler());
  else if (elementTail.equals("##"))
    marshalers.put(elementId, new DoubleArgumentMarshaler());
  else
    throw new ParseException(String.format(
      "Argument: %c has invalid format: %s.", elementId, elementTail), 0);
}
```

Tiếp theo, chúng ta viết lớp `DoubleArgumentMarshaler`.

```java
private class DoubleArgumentMarshaler implements ArgumentMarshaler {
  private double doubleValue = 0;

  public void set(Iterator<String> currentArgument) throws ArgsException {
    String parameter = null;
    try {
      parameter = currentArgument.next();
      doubleValue = Double.parseDouble(parameter);
    } catch (NoSuchElementException e) {
      errorCode = ErrorCode.MISSING_DOUBLE;
      throw new ArgsException();
    } catch (NumberFormatException e) {
      errorParameter = parameter;
      errorCode = ErrorCode.INVALID_DOUBLE;
      throw new ArgsException();
    }
  }

  public Object get() {
    return doubleValue;
  }
}
```

Điều này buộc chúng ta phải thêm các `ErrorCode` mới.

```java
private enum ErrorCode {
  OK, MISSING_STRING, MISSING_INTEGER, INVALID_INTEGER, UNEXPECTED_ARGUMENT,
  MISSING_DOUBLE, INVALID_DOUBLE}
```

Và chúng ta cần một hàm `getDouble`.

```java
public double getDouble(char arg) {
  Args.ArgumentMarshaler am = marshalers.get(arg);
  try {
    return am == null ? 0 : (Double) am.get();
  } catch (Exception e) {
    return 0.0;
  }
}
```

Và tất cả các bài kiểm thử đều vượt qua! Quá trình đó khá nhẹ nhàng. Giờ hãy đảm bảo toàn bộ phần xử lý lỗi hoạt động đúng. Test case tiếp theo kiểm tra rằng một lỗi được báo ra nếu một chuỗi không thể chuyển thành số được truyền cho tham số `##`.

```java
public void testInvalidDouble() throws Exception {
  Args args = new Args("x##", new String[] {"-x", "Forty two"});
  assertFalse(args.isValid());
  assertEquals(0, args.cardinality());
  assertFalse(args.has('x'));
  assertEquals(0, args.getInt('x'));
  assertEquals("Argument -x expects a double but was 'Forty two'.",
               args.errorMessage());
}
...
public String errorMessage() throws Exception {
  switch (errorCode) {
    case OK:
      throw new Exception("TILT: Should not get here.");
    case UNEXPECTED_ARGUMENT:
      return unexpectedArgumentMessage();
    case MISSING_STRING:
      return String.format("Could not find string parameter for -%c.",
                           errorArgumentId);
    case INVALID_INTEGER:
      return String.format("Argument -%c expects an integer but was '%s'.",
                           errorArgumentId, errorParameter);
    case MISSING_INTEGER:
      return String.format("Could not find integer parameter for -%c.",
                           errorArgumentId);
    case INVALID_DOUBLE:
      return String.format("Argument -%c expects a double but was '%s'.",
                           errorArgumentId, errorParameter);
    case MISSING_DOUBLE:
      return String.format("Could not find double parameter for -%c.",
                           errorArgumentId);
  }
  return "";
}
```

Và các bài kiểm thử vượt qua. Bài kiểm thử tiếp theo đảm bảo rằng chúng ta phát hiện đúng trường hợp thiếu tham số kiểu `double`.

```java
public void testMissingDouble() throws Exception {
  Args args = new Args("x##", new String[]{"-x"});
  assertFalse(args.isValid());
  assertEquals(0, args.cardinality());
  assertFalse(args.has('x'));
  assertEquals(0.0, args.getDouble('x'), 0.01);
  assertEquals("Could not find double parameter for -x.",
               args.errorMessage());
}
```

Bài kiểm thử này vượt qua đúng như mong đợi. Chúng ta viết nó đơn giản là để cho đầy đủ.

Đoạn code xử lý ngoại lệ trông khá xấu xí và thực sự không thuộc về lớp `Args`. Chúng ta cũng đang ném ra `ParseException`, một ngoại lệ không thực sự thuộc về chúng ta. Vì vậy, hãy gộp tất cả các ngoại lệ vào một lớp `ArgsException` duy nhất và chuyển nó ra thành module riêng.

```java
public class ArgsException extends Exception {
  private char errorArgumentId = '\0';
  private String errorParameter = "TILT";
  private ErrorCode errorCode = ErrorCode.OK;

  public ArgsException() {}

  public ArgsException(String message) {super(message);}

  public enum ErrorCode {
    OK, MISSING_STRING, MISSING_INTEGER, INVALID_INTEGER, UNEXPECTED_ARGUMENT,
    MISSING_DOUBLE, INVALID_DOUBLE}
}
...
public class Args {
  ...
  private char errorArgumentId = '\0';
  private String errorParameter = "TILT";
  private ArgsException.ErrorCode errorCode = ArgsException.ErrorCode.OK;
  private List<String> argsList;

  public Args(String schema, String[] args) throws ArgsException {
    this.schema = schema;
    argsList = Arrays.asList(args);
    valid = parse();
  }

  private boolean parse() throws ArgsException {
    if (schema.length() == 0 && argsList.size() == 0)
      return true;
    parseSchema();
    try {
      parseArguments();
    } catch (ArgsException e) {
    }
    return valid;
  }

  private boolean parseSchema() throws ArgsException {
    ...
  }

  private void parseSchemaElement(String element) throws ArgsException {
    ...
    else
      throw new ArgsException(
        String.format("Argument: %c has invalid format: %s.",
                      elementId, elementTail));
  }

  private void validateSchemaElementId(char elementId) throws ArgsException {
    if (!Character.isLetter(elementId)) {
      throw new ArgsException(
        "Bad character:" + elementId + "in Args format: " + schema);
    }
  }
  ...
  private void parseElement(char argChar) throws ArgsException {
    if (setArgument(argChar))
      argsFound.add(argChar);
    else {
      unexpectedArguments.add(argChar);
      errorCode = ArgsException.ErrorCode.UNEXPECTED_ARGUMENT;
      valid = false;
    }
  }
  ...
  private class StringArgumentMarshaler implements ArgumentMarshaler {
    private String stringValue = "";

    public void set(Iterator<String> currentArgument) throws ArgsException {
      try {
        stringValue = currentArgument.next();
      } catch (NoSuchElementException e) {
        errorCode = ArgsException.ErrorCode.MISSING_STRING;
        throw new ArgsException();
      }
    }

    public Object get() {
      return stringValue;
    }
  }

  private class IntegerArgumentMarshaler implements ArgumentMarshaler {
    private int intValue = 0;

    public void set(Iterator<String> currentArgument) throws ArgsException {
      String parameter = null;
      try {
        parameter = currentArgument.next();
        intValue = Integer.parseInt(parameter);
      } catch (NoSuchElementException e) {
        errorCode = ArgsException.ErrorCode.MISSING_INTEGER;
        throw new ArgsException();
      } catch (NumberFormatException e) {
        errorParameter = parameter;
        errorCode = ArgsException.ErrorCode.INVALID_INTEGER;
        throw new ArgsException();
      }
    }

    public Object get() {
      return intValue;
    }
  }

  private class DoubleArgumentMarshaler implements ArgumentMarshaler {
    private double doubleValue = 0;

    public void set(Iterator<String> currentArgument) throws ArgsException {
      String parameter = null;
      try {
        parameter = currentArgument.next();
        doubleValue = Double.parseDouble(parameter);
      } catch (NoSuchElementException e) {
        errorCode = ArgsException.ErrorCode.MISSING_DOUBLE;
        throw new ArgsException();
      } catch (NumberFormatException e) {
        errorParameter = parameter;
        errorCode = ArgsException.ErrorCode.INVALID_DOUBLE;
        throw new ArgsException();
      }
    }

    public Object get() {
      return doubleValue;
    }
  }
}
```

Thật tuyệt. Giờ đây ngoại lệ duy nhất mà `Args` ném ra là `ArgsException`. Việc đưa `ArgsException` ra một module riêng đồng nghĩa với việc chúng ta có thể dời rất nhiều đoạn code hỗ trợ xử lý lỗi lặt vặt sang module đó và loại bỏ chúng khỏi module `Args`. Nó tạo ra một vị trí tự nhiên và hiển nhiên để đặt toàn bộ đoạn code đó, đồng thời sẽ giúp chúng ta dọn sạch module `Args` về sau.

Vậy là bây giờ chúng ta đã tách biệt hoàn toàn mã nguồn xử lý ngoại lệ và lỗi ra khỏi module `Args`. (Xem từ Listing 14-13 đến Listing 14-16.) Điều này đạt được thông qua một chuỗi khoảng 30 bước nhỏ, luôn giữ cho các bài kiểm thử vượt qua giữa mỗi bước.

**Listing 14-13** *`ArgsTest.java`*

```java
package com.objectmentor.utilities.args;

import junit.framework.TestCase;

public class ArgsTest extends TestCase {
  public void testCreateWithNoSchemaOrArguments() throws Exception {
    Args args = new Args("", new String[0]);
    assertEquals(0, args.cardinality());
  }

  public void testWithNoSchemaButWithOneArgument() throws Exception {
    try {
      new Args("", new String[]{"-x"});
      fail();
    } catch (ArgsException e) {
      assertEquals(ArgsException.ErrorCode.UNEXPECTED_ARGUMENT,
                   e.getErrorCode());
      assertEquals('x', e.getErrorArgumentId());
    }
  }

  public void testWithNoSchemaButWithMultipleArguments() throws Exception {
    try {
      new Args("", new String[]{"-x", "-y"});
      fail();
    } catch (ArgsException e) {
      assertEquals(ArgsException.ErrorCode.UNEXPECTED_ARGUMENT,
                   e.getErrorCode());
      assertEquals('x', e.getErrorArgumentId());
    }
  }

  public void testNonLetterSchema() throws Exception {
    try {
      new Args("*", new String[]{});
      fail("Args constructor should have thrown exception");
    } catch (ArgsException e) {
      assertEquals(ArgsException.ErrorCode.INVALID_ARGUMENT_NAME,
                   e.getErrorCode());
      assertEquals('*', e.getErrorArgumentId());
    }
  }

  public void testInvalidArgumentFormat() throws Exception {
    try {
      new Args("f~", new String[]{});
      fail("Args constructor should have throws exception");
    } catch (ArgsException e) {
      assertEquals(ArgsException.ErrorCode.INVALID_FORMAT, e.getErrorCode());
      assertEquals('f', e.getErrorArgumentId());
    }
  }

  public void testSimpleBooleanPresent() throws Exception {
    Args args = new Args("x", new String[]{"-x"});
    assertEquals(1, args.cardinality());
    assertEquals(true, args.getBoolean('x'));
  }

  public void testSimpleStringPresent() throws Exception {
    Args args = new Args("x*", new String[]{"-x", "param"});
    assertEquals(1, args.cardinality());
    assertTrue(args.has('x'));
    assertEquals("param", args.getString('x'));
  }

  public void testMissingStringArgument() throws Exception {
    try {
      new Args("x*", new String[]{"-x"});
      fail();
    } catch (ArgsException e) {
      assertEquals(ArgsException.ErrorCode.MISSING_STRING, e.getErrorCode());
      assertEquals('x', e.getErrorArgumentId());
    }
  }

  public void testSpacesInFormat() throws Exception {
    Args args = new Args("x, y", new String[]{"-xy"});
    assertEquals(2, args.cardinality());
    assertTrue(args.has('x'));
    assertTrue(args.has('y'));
  }

  public void testSimpleIntPresent() throws Exception {
    Args args = new Args("x#", new String[]{"-x", "42"});
    assertEquals(1, args.cardinality());
    assertTrue(args.has('x'));
    assertEquals(42, args.getInt('x'));
  }

  public void testInvalidInteger() throws Exception {
    try {
      new Args("x#", new String[]{"-x", "Forty two"});
      fail();
    } catch (ArgsException e) {
      assertEquals(ArgsException.ErrorCode.INVALID_INTEGER, e.getErrorCode());
      assertEquals('x', e.getErrorArgumentId());
      assertEquals("Forty two", e.getErrorParameter());
    }
  }

  public void testMissingInteger() throws Exception {
    try {
      new Args("x#", new String[]{"-x"});
      fail();
    } catch (ArgsException e) {
      assertEquals(ArgsException.ErrorCode.MISSING_INTEGER, e.getErrorCode());
      assertEquals('x', e.getErrorArgumentId());
    }
  }

  public void testSimpleDoublePresent() throws Exception {
    Args args = new Args("x##", new String[]{"-x", "42.3"});
    assertEquals(1, args.cardinality());
    assertTrue(args.has('x'));
    assertEquals(42.3, args.getDouble('x'), .001);
  }

  public void testInvalidDouble() throws Exception {
    try {
      new Args("x##", new String[]{"-x", "Forty two"});
      fail();
    } catch (ArgsException e) {
      assertEquals(ArgsException.ErrorCode.INVALID_DOUBLE, e.getErrorCode());
      assertEquals('x', e.getErrorArgumentId());
      assertEquals("Forty two", e.getErrorParameter());
    }
  }

  public void testMissingDouble() throws Exception {
    try {
      new Args("x##", new String[]{"-x"});
      fail();
    } catch (ArgsException e) {
      assertEquals(ArgsException.ErrorCode.MISSING_DOUBLE, e.getErrorCode());
      assertEquals('x', e.getErrorArgumentId());
    }
  }
}
```

**Listing 14-14** *`ArgsExceptionTest.java`*

```java
public class ArgsExceptionTest extends TestCase {
  public void testUnexpectedMessage() throws Exception {
    ArgsException e =
      new ArgsException(ArgsException.ErrorCode.UNEXPECTED_ARGUMENT,
                        'x', null);
    assertEquals("Argument -x unexpected.", e.errorMessage());
  }

  public void testMissingStringMessage() throws Exception {
    ArgsException e = new ArgsException(ArgsException.ErrorCode.MISSING_STRING,
                                        'x', null);
    assertEquals("Could not find string parameter for -x.", e.errorMessage());
  }

  public void testInvalidIntegerMessage() throws Exception {
    ArgsException e =
      new ArgsException(ArgsException.ErrorCode.INVALID_INTEGER,
                        'x', "Forty two");
    assertEquals("Argument -x expects an integer but was 'Forty two'.",
                 e.errorMessage());
  }

  public void testMissingIntegerMessage() throws Exception {
    ArgsException e =
      new ArgsException(ArgsException.ErrorCode.MISSING_INTEGER, 'x', null);
    assertEquals("Could not find integer parameter for -x.", e.errorMessage());
  }

  public void testInvalidDoubleMessage() throws Exception {
    ArgsException e = new ArgsException(ArgsException.ErrorCode.INVALID_DOUBLE,
                                        'x', "Forty two");
    assertEquals("Argument -x expects a double but was 'Forty two'.",
                 e.errorMessage());
  }

  public void testMissingDoubleMessage() throws Exception {
    ArgsException e = new ArgsException(ArgsException.ErrorCode.MISSING_DOUBLE,
                                        'x', null);
    assertEquals("Could not find double parameter for -x.", e.errorMessage());
  }
}
```

**Listing 14-15** *`ArgsException.java`*

```java
public class ArgsException extends Exception {
  private char errorArgumentId = '\0';
  private String errorParameter = "TILT";
  private ErrorCode errorCode = ErrorCode.OK;

  public ArgsException() {}

  public ArgsException(String message) {super(message);}

  public ArgsException(ErrorCode errorCode) {
    this.errorCode = errorCode;
  }

  public ArgsException(ErrorCode errorCode, String errorParameter) {
    this.errorCode = errorCode;
    this.errorParameter = errorParameter;
  }

  public ArgsException(ErrorCode errorCode, char errorArgumentId,
                       String errorParameter) {
    this.errorCode = errorCode;
    this.errorParameter = errorParameter;
    this.errorArgumentId = errorArgumentId;
  }

  public char getErrorArgumentId() {
    return errorArgumentId;
  }

  public void setErrorArgumentId(char errorArgumentId) {
    this.errorArgumentId = errorArgumentId;
  }

  public String getErrorParameter() {
    return errorParameter;
  }

  public void setErrorParameter(String errorParameter) {
    this.errorParameter = errorParameter;
  }

  public ErrorCode getErrorCode() {
    return errorCode;
  }

  public void setErrorCode(ErrorCode errorCode) {
    this.errorCode = errorCode;
  }

  public String errorMessage() throws Exception {
    switch (errorCode) {
      case OK:
        throw new Exception("TILT: Should not get here.");
      case UNEXPECTED_ARGUMENT:
        return String.format("Argument -%c unexpected.", errorArgumentId);
      case MISSING_STRING:
        return String.format("Could not find string parameter for -%c.",
                             errorArgumentId);
      case INVALID_INTEGER:
        return String.format("Argument -%c expects an integer but was '%s'.",
                             errorArgumentId, errorParameter);
      case MISSING_INTEGER:
        return String.format("Could not find integer parameter for -%c.",
                             errorArgumentId);
      case INVALID_DOUBLE:
        return String.format("Argument -%c expects a double but was '%s'.",
                             errorArgumentId, errorParameter);
      case MISSING_DOUBLE:
        return String.format("Could not find double parameter for -%c.",
                             errorArgumentId);
    }
    return "";
  }

  public enum ErrorCode {
    OK, INVALID_FORMAT, UNEXPECTED_ARGUMENT, INVALID_ARGUMENT_NAME,
    MISSING_STRING,
    MISSING_INTEGER, INVALID_INTEGER,
    MISSING_DOUBLE, INVALID_DOUBLE
  }
}
```

**Listing 14-16** *`Args.java`*

```java
public class Args {
  private String schema;
  private Map<Character, ArgumentMarshaler> marshalers =
    new HashMap<Character, ArgumentMarshaler>();
  private Set<Character> argsFound = new HashSet<Character>();
  private Iterator<String> currentArgument;
  private List<String> argsList;

  public Args(String schema, String[] args) throws ArgsException {
    this.schema = schema;
    argsList = Arrays.asList(args);
    parse();
  }

  private void parse() throws ArgsException {
    parseSchema();
    parseArguments();
  }

  private boolean parseSchema() throws ArgsException {
    for (String element : schema.split(",")) {
      if (element.length() > 0) {
        parseSchemaElement(element.trim());
      }
    }
    return true;
  }

  private void parseSchemaElement(String element) throws ArgsException {
    char elementId = element.charAt(0);
    String elementTail = element.substring(1);
    validateSchemaElementId(elementId);
    if (elementTail.length() == 0)
      marshalers.put(elementId, new BooleanArgumentMarshaler());
    else if (elementTail.equals("*"))
      marshalers.put(elementId, new StringArgumentMarshaler());
    else if (elementTail.equals("#"))
      marshalers.put(elementId, new IntegerArgumentMarshaler());
    else if (elementTail.equals("##"))
      marshalers.put(elementId, new DoubleArgumentMarshaler());
    else
      throw new ArgsException(ArgsException.ErrorCode.INVALID_FORMAT,
                              elementId, elementTail);
  }

  private void validateSchemaElementId(char elementId) throws ArgsException {
    if (!Character.isLetter(elementId)) {
      throw new ArgsException(ArgsException.ErrorCode.INVALID_ARGUMENT_NAME,
                              elementId, null);
    }
  }

  private void parseArguments() throws ArgsException {
    for (currentArgument = argsList.iterator(); currentArgument.hasNext();) {
      String arg = currentArgument.next();
      parseArgument(arg);
    }
  }

  private void parseArgument(String arg) throws ArgsException {
    if (arg.startsWith("-"))
      parseElements(arg);
  }

  private void parseElements(String arg) throws ArgsException {
    for (int i = 1; i < arg.length(); i++)
      parseElement(arg.charAt(i));
  }

  private void parseElement(char argChar) throws ArgsException {
    if (setArgument(argChar))
      argsFound.add(argChar);
    else {
      throw new ArgsException(ArgsException.ErrorCode.UNEXPECTED_ARGUMENT,
                              argChar, null);
    }
  }

  private boolean setArgument(char argChar) throws ArgsException {
    ArgumentMarshaler m = marshalers.get(argChar);
    if (m == null)
      return false;
    try {
      m.set(currentArgument);
      return true;
    } catch (ArgsException e) {
      e.setErrorArgumentId(argChar);
      throw e;
    }
  }

  public int cardinality() {
    return argsFound.size();
  }

  public String usage() {
    if (schema.length() > 0)
      return "-[" + schema + "]";
    else
      return "";
  }

  public boolean getBoolean(char arg) {
    ArgumentMarshaler am = marshalers.get(arg);
    boolean b = false;
    try {
      b = am != null && (Boolean) am.get();
    } catch (ClassCastException e) {
      b = false;
    }
    return b;
  }

  public String getString(char arg) {
    ArgumentMarshaler am = marshalers.get(arg);
    try {
      return am == null ? "" : (String) am.get();
    } catch (ClassCastException e) {
      return "";
    }
  }

  public int getInt(char arg) {
    ArgumentMarshaler am = marshalers.get(arg);
    try {
      return am == null ? 0 : (Integer) am.get();
    } catch (Exception e) {
      return 0;
    }
  }

  public double getDouble(char arg) {
    ArgumentMarshaler am = marshalers.get(arg);
    try {
      return am == null ? 0 : (Double) am.get();
    } catch (Exception e) {
      return 0.0;
    }
  }

  public boolean has(char arg) {
    return argsFound.contains(arg);
  }
}
```

Phần lớn các thay đổi đối với lớp `Args` là việc xóa bỏ bớt code. Rất nhiều code đã được dời khỏi `Args` và đưa vào `ArgsException`. Thật tuyệt. Chúng ta cũng đã tách tất cả các `ArgumentMarshaler` ra các tệp riêng của chúng. Tuyệt vời hơn nữa!

Phần lớn nghệ thuật thiết kế phần mềm tốt thực chất chỉ đơn giản là việc phân vùng (*partitioning*) — tạo ra những vị trí thích hợp để đặt từng loại code khác nhau. Sự tách biệt mối quan tâm (*separation of concerns*) này giúp cho code dễ hiểu và dễ bảo trì hơn rất nhiều.

Một điểm đặc biệt đáng chú ý là phương thức `errorMessage` của `ArgsException`. Rõ ràng việc đặt logic định dạng thông báo lỗi trong `Args` là vi phạm Nguyên lý Đơn trách nhiệm (*SRP* - Single Responsibility Principle). `Args` chỉ nên lo việc xử lý tham số, chứ không phải định dạng thông báo lỗi. Tuy nhiên, liệu đặt đoạn code định dạng thông báo lỗi vào `ArgsException` có thực sự hợp lý không?

Thẳng thắn mà nói, đó là một sự thỏa hiệp (*compromise*). Những người dùng không thích các thông báo lỗi do `ArgsException` cung cấp sẵn sẽ phải tự viết thông báo của riêng họ. Nhưng sự tiện lợi khi có sẵn các thông báo lỗi được chuẩn bị trước là điều không hề nhỏ.

Đến lúc này hẳn bạn đã thấy rõ rằng chúng ta đã ở rất gần giải pháp cuối cùng xuất hiện ở đầu chương này. Tôi sẽ để lại những bước chuyển đổi cuối cùng cho bạn như một bài tập.

## Kết luận (Conclusion)

Code chỉ chạy được thôi là chưa đủ. Những đoạn code “chạy được” thường lại bị hỏng nặng về mặt cấu trúc. Những lập trình viên tự thỏa mãn với thứ code chỉ dừng ở mức chạy được đang hành xử thiếu chuyên nghiệp. Họ có thể lo sợ rằng mình không có đủ thời gian để cải thiện cấu trúc và thiết kế cho code của mình, nhưng tôi không đồng ý. Không có gì gây ra tác động suy thoái sâu sắc và lâu dài lên một dự án phát triển phần mềm bằng code tồi. Lịch trình tồi có thể được lập lại, yêu cầu tồi có thể được định nghĩa lại. Sự phối hợp nhóm tồi có thể được hàn gắn. Nhưng code tồi sẽ mục rữa và lên men, trở thành một gánh nặng không thể lay chuyển kéo cả đội ngũ đi xuống. Hết lần này đến lần khác tôi đã chứng kiến nhiều đội ngũ bị chậm lại như rùa bò bởi vì, trong sự vội vã, họ đã tạo ra một vũng lầy code độc hại chi phối toàn bộ số phận của họ về sau.

Tất nhiên code tồi vẫn có thể được dọn dẹp. Nhưng cái giá phải trả là rất đắt. Khi code mục rữa, các module luồn lách và bám rễ vào nhau, tạo ra vô số phụ thuộc ẩn và chằng chịt. Tìm kiếm và gỡ bỏ những phụ thuộc cũ kỹ là một công việc dài hơi và gian nan. Mặt khác, giữ cho code sạch ngay từ đầu lại tương đối dễ dàng. Nếu sáng nay bạn lỡ làm rối tung một module, buổi chiều bạn có thể dọn sạch nó một cách dễ dàng. Tốt hơn nữa, nếu bạn vừa tạo ra một mớ hỗn độn năm phút trước, việc dọn sạch nó ngay lúc này còn dễ hơn nhiều.

Vì vậy, giải pháp là hãy liên tục giữ cho code của bạn sạch sẽ và đơn giản nhất có thể. Đừng bao giờ để sự mục rữa có cơ hội bắt đầu.

---

[^1]: Gần đây tôi đã viết lại module này bằng Ruby. Kích thước của nó chỉ bằng 1/7 và có cấu trúc tinh tế hơn một chút.
[^2]: Để ngăn ngừa thêm những bất ngờ kiểu này, tôi đã bổ sung một unit test mới để gọi chạy toàn bộ các bài kiểm thử FitNesse.
