# CHƯƠNG 1: CODE SẠCH

*Bạn đang đọc cuốn sách này vì hai lý do. Thứ nhất, bạn là một lập trình viên. Thứ hai, bạn muốn trở thành một lập trình viên giỏi hơn. Tuyệt vời! Chúng ta cần những lập trình viên giỏi hơn.*

*Đây là một cuốn sách về cách lập trình tốt, và nó chứa đầy code. Chúng ta sẽ xem xét code từ mọi góc độ: từ trên xuống dưới, từ dưới lên trên và từ trong ra ngoài. Khi đọc xong, chúng ta sẽ hiểu rất nhiều về code. Hơn thế nữa, chúng ta sẽ phân biệt được đâu là code tốt và đâu là code tồi, biết cách viết code tốt và biết cách biến đổi code tồi thành code tốt.*

## Sẽ luôn có code

Có người cho rằng một cuốn sách về code dường như đã lỗi thời — rằng code không còn là vấn đề nữa, mà chúng ta nên quan tâm đến các mô hình và yêu cầu phần mềm. Thậm chí một số người còn cho rằng kỷ nguyên của code sắp kết thúc; rằng chẳng bao lâu nữa mọi đoạn code sẽ được sinh tự động thay vì do con người viết ra, và các lập trình viên sẽ không còn cần thiết nữa vì giới nghiệp vụ có thể tự tạo ra chương trình từ các bản đặc tả.

Vô lý! Chúng ta sẽ không bao giờ loại bỏ được code, bởi vì code đại diện cho phần chi tiết của các yêu cầu. Ở một mức độ nào đó, những chi tiết này không thể bị bỏ qua hay trừu tượng hóa; chúng bắt buộc phải được đặc tả cụ thể. Việc đặc tả các yêu cầu chi tiết đến mức một cỗ máy có thể thực thi được gọi là *lập trình*, và bản đặc tả đó chính là *code*.

Tôi kỳ vọng mức độ trừu tượng của các ngôn ngữ lập trình sẽ tiếp tục tăng lên. Tôi cũng kỳ vọng số lượng các ngôn ngữ chuyên biệt theo miền (Domain-Specific Language – DSL) sẽ tiếp tục phát triển. Đó là một điều tốt. Nhưng điều đó sẽ không loại bỏ được code. Thật vậy, tất cả các bản đặc tả được viết bằng những ngôn ngữ bậc cao và DSL đó vẫn *là* code! Chúng vẫn cần sự chặt chẽ, chính xác, hình thức và chi tiết đến mức máy tính có thể hiểu và thực thi.

Những người nghĩ rằng một ngày nào đó code sẽ biến mất cũng giống như các nhà toán học hy vọng một ngày nào đó sẽ khám phá ra một thứ toán học không cần tính hình thức. Họ hy vọng một ngày nào đó chúng ta sẽ tạo ra những cỗ máy có thể làm *điều chúng ta muốn* thay vì *điều chúng ta nói*. Những cỗ máy này phải hiểu chúng ta sâu sắc đến mức có thể dịch những nhu cầu mơ hồ thành những chương trình chạy hoàn hảo, đáp ứng chính xác những nhu cầu đó.

Điều này sẽ không bao giờ xảy ra. Ngay cả con người, với toàn bộ trực giác và sự sáng tạo của mình, cũng chưa từng tạo ra được những hệ thống thành công từ những cảm nhận mơ hồ của khách hàng. Thật vậy, nếu ngành đặc tả yêu cầu dạy cho chúng ta bất cứ điều gì, thì đó là những yêu cầu được đặc tả rõ ràng cũng có tính hình thức y như code và có thể đóng vai trò như các bài kiểm thử thực thi được cho chính đoạn code đó!

Hãy nhớ rằng code thực chất là ngôn ngữ mà cuối cùng chúng ta dùng để diễn đạt các yêu cầu. Chúng ta có thể tạo ra các ngôn ngữ gần hơn với ngôn ngữ yêu cầu. Chúng ta có thể tạo ra các công cụ giúp phân tích cú pháp và lắp ráp các yêu cầu đó thành cấu trúc hình thức. Nhưng chúng ta sẽ không bao giờ loại bỏ được sự chính xác cần thiết — vì vậy, sẽ luôn có code.

## Code tồi

Gần đây, tôi có đọc lời nói đầu của cuốn *Implementation Patterns* [Beck07] của Kent Beck. Ông viết: *"...cuốn sách này dựa trên một tiền đề khá mong manh: rằng code tốt là điều quan trọng..."* Một tiền đề *mong manh* ư? Tôi không đồng ý! Tôi nghĩ tiền đề đó là một trong những tiền đề vững chắc, được ủng hộ rộng rãi và mang nhiều sức nặng nhất trong nghề của chúng ta (và tôi nghĩ Kent cũng biết điều đó). Chúng ta biết code tốt quan trọng bởi chúng ta đã phải chịu đựng quá lâu hậu quả của việc thiếu nó.

Tôi biết một công ty vào cuối những năm 1980 đã tạo ra một ứng dụng đột phá (*killer app*). Nó rất nổi tiếng, rất nhiều chuyên gia đã mua và sử dụng. Nhưng rồi các chu kỳ phát hành bắt đầu kéo dài ra. Lỗi không được sửa từ phiên bản này sang phiên bản khác. Thời gian khởi chạy tăng lên và sự cố xảy ra ngày càng nhiều. Tôi vẫn nhớ ngày tôi đóng ứng dụng đó lại trong sự thất vọng và không bao giờ dùng lại nữa. Công ty đó cũng đóng cửa không lâu sau đó.

Hai thập kỷ sau, tôi gặp một trong những nhân viên đời đầu của công ty đó và hỏi anh chuyện gì đã xảy ra. Câu trả lời xác nhận đúng nỗi lo của tôi: họ đã vội vã tung sản phẩm ra thị trường và tạo ra một đống code hỗn độn. Khi họ thêm ngày càng nhiều tính năng, code ngày càng tệ đi đến mức họ hoàn toàn không thể quản lý nổi nữa. Chính code tồi đã đánh sập công ty đó.

Bạn đã bao giờ bị code tồi cản trở nghiêm trọng chưa? Nếu bạn là một lập trình viên có chút kinh nghiệm, chắc hẳn bạn đã trải qua sự cản trở đó rất nhiều lần. Thực tế, chúng ta có hẳn một từ để gọi nó: *lội* (*wading*). Chúng ta *lội* qua những đoạn code tồi. Chúng ta bì bõm vượt qua một đầm lầy đầy bụi gai rối rắm và những cái bẫy ẩn giấu. Chúng ta chật vật dò đường, hy vọng tìm được một gợi ý hay manh mối nào đó về chuyện đang diễn ra; nhưng tất cả những gì thấy được chỉ là ngày càng nhiều những dòng code vô nghĩa.

Chắc chắn bạn từng bị code tồi cản trở. Vậy thì — tại sao bạn vẫn viết ra nó?

Có phải bạn đang cố làm cho nhanh? Bạn đang vội? Có lẽ vậy. Có thể bạn cảm thấy mình không đủ thời gian để làm cho tốt; rằng sếp sẽ nổi giận nếu bạn dành thời gian dọn dẹp code. Có thể bạn chỉ thấy chán ngán chương trình này và muốn làm cho xong. Hoặc có thể bạn nhìn vào danh sách tồn đọng những việc khác đã hứa hoàn thành và nhận ra mình cần ghép vội module này lại để chuyển sang việc tiếp theo. Tất cả chúng ta đều đã từng làm vậy.

Tất cả chúng ta đều đã nhìn vào mớ hỗn độn mình vừa tạo ra rồi chọn để nó sang một ngày khác. Tất cả chúng ta đều từng thở phào nhẹ nhõm khi thấy chương trình lộn xộn của mình chạy được và tự nhủ rằng một đống hỗn độn chạy được vẫn hơn là không có gì. Tất cả chúng ta đều từng hứa sẽ quay lại dọn dẹp nó *sau này*. Tất nhiên, hồi đó chúng ta chưa biết đến quy luật của LeBlanc: *Sau này đồng nghĩa với không bao giờ.*

## Cái giá của sự lộn xộn

Nếu bạn đã làm lập trình viên hơn hai hoặc ba năm, rất có thể bạn từng bị kéo chậm đáng kể bởi đống code lộn xộn của người khác — hoặc của chính mình. Mức độ chậm lại có thể rất nghiêm trọng. Trong vòng một hai năm, những nhóm vốn di chuyển rất nhanh ở đầu dự án có thể thấy mình đang bò với tốc độ ốc sên. Mọi thay đổi họ thực hiện lên code đều làm hỏng hai hoặc ba phần khác. Không còn thay đổi nào là nhỏ nhặt nữa. Mọi lần bổ sung hay chỉnh sửa hệ thống đều đòi hỏi phải "hiểu" những mớ rối, nút thắt và chằng chịt cũ để rồi lại thêm vào nhiều nút thắt mới. Theo thời gian, đống hỗn độn trở nên quá lớn, quá sâu và quá cao đến mức họ không thể dọn dẹp được nữa. Hoàn toàn hết cách.

Khi sự hỗn độn tích tụ, năng suất của nhóm tiếp tục sụt giảm, tiệm cận dần về 0. Khi năng suất giảm, ban quản lý làm điều duy nhất họ có thể nghĩ ra: bổ sung thêm nhân sự vào dự án với hy vọng tăng năng suất. Nhưng nhân sự mới không nắm vững thiết kế của hệ thống. Họ không phân biệt được đâu là thay đổi phù hợp với ý đồ thiết kế và đâu là thay đổi phá vỡ ý đồ thiết kế. Hơn nữa, cả họ lẫn những thành viên cũ đều phải chịu áp lực khủng khiếp về việc phải tăng năng suất. Thế là tất cả cùng tạo ra ngày càng nhiều sự hỗn độn hơn nữa, đẩy năng suất tụt sâu hơn về phía 0. *(Xem Hình 1-1.)*

![Hình 1-1: Năng suất theo thời gian](../image/chap01_fig01.png)

*Hình 1-1: Năng suất theo thời gian (Productivity vs. time).*

### Cuộc thiết kế lại vĩ đại trong mơ

Cuối cùng, cả nhóm nổi dậy. Họ thông báo với ban quản lý rằng họ không thể tiếp tục phát triển trên nền mã nguồn đáng sợ này nữa và yêu cầu thiết kế lại. Ban quản lý không muốn đổ tài nguyên vào việc viết lại toàn bộ dự án, nhưng họ cũng không thể phủ nhận năng suất hiện tại quá thảm hại. Cuối cùng họ nhượng bộ yêu cầu của đội ngũ phát triển và phê duyệt "cuộc thiết kế lại vĩ đại trong mơ" (*the grand redesign in the sky*).

Một nhóm tinh nhuệ (*tiger team*) mới được thành lập. Ai cũng muốn vào nhóm này vì đó là một dự án làm mới hoàn toàn (*green-field project*). Họ được bắt đầu lại từ đầu và tạo nên một thứ thực sự đẹp đẽ. Nhưng chỉ những người giỏi nhất và sáng giá nhất mới được chọn vào nhóm này. Những người còn lại phải tiếp tục bảo trì hệ thống hiện tại.

Giờ đây, hai nhóm bước vào một cuộc đua. Nhóm mới phải xây dựng một hệ thống mới làm được mọi thứ mà hệ thống cũ làm được. Không chỉ vậy, họ còn phải chạy theo những thay đổi liên tục được bổ sung vào hệ thống cũ. Ban quản lý sẽ không thay thế hệ thống cũ cho đến khi hệ thống mới đáp ứng được toàn bộ chức năng của hệ thống cũ.

Cuộc đua này có thể kéo dài rất lâu. Tôi từng chứng kiến một cuộc đua mất đến 10 năm. Và vào thời điểm nó hoàn tất, những thành viên ban đầu của nhóm tinh nhuệ đã nghỉ việc từ lâu, còn các thành viên hiện tại lại đang đòi thiết kế lại chính hệ thống mới đó vì nó đã trở thành một đống hỗn độn.

Nếu bạn đã từng trải qua dù chỉ một phần nhỏ của câu chuyện vừa kể, bạn hiểu rằng việc dành thời gian giữ cho code sạch không chỉ hiệu quả về mặt chi phí — mà đó còn là vấn đề sống còn trong sự nghiệp chuyên nghiệp của bạn.

### Thái độ

Bạn đã bao giờ phải lội qua một đống hỗn độn nghiêm trọng đến mức mất hàng tuần cho việc lẽ ra chỉ tốn vài giờ? Bạn đã bao giờ thấy một thay đổi lẽ ra chỉ là một dòng code nhưng lại phải sửa ở hàng trăm module khác nhau? Những triệu chứng này quá đỗi phổ biến.

Tại sao điều này lại xảy ra với code? Tại sao code tốt lại nhanh chóng mục ruỗng thành code tồi? Chúng ta có đủ mọi lời biện minh. Chúng ta phàn nàn rằng yêu cầu thay đổi làm phá vỡ thiết kế ban đầu. Chúng ta than vãn về lịch trình quá gấp gáp để làm cho tử tế. Chúng ta đổ lỗi cho những quản lý kém cỏi, những khách hàng khó tính, những người làm tiếp thị vô dụng và đủ thứ nhân vật khác. Nhưng Dilbert thân mến ạ, lỗi không nằm ở các vì sao, mà nằm ở chính chúng ta. Chúng ta đã thiếu chuyên nghiệp.

Đây có thể là một sự thật khó nuốt trôi. Làm sao đống hỗn độn này lại là lỗi của chúng ta? Còn các yêu cầu thì sao? Còn lịch trình? Còn những quản lý kém cỏi và bộ phận tiếp thị vô dụng — họ không phải chịu một phần trách nhiệm nào sao?

Không. Các nhà quản lý và bộ phận tiếp thị tìm đến *chúng ta* để lấy thông tin cần thiết nhằm đưa ra các lời hứa và cam kết; và ngay cả khi họ không hỏi, chúng ta cũng không nên ngại nói thẳng suy nghĩ của mình. Khách hàng tìm đến chúng ta để xác thực xem các yêu cầu sẽ khớp với hệ thống như thế nào. Quản lý dự án tìm đến chúng ta để cùng xây dựng lịch trình. Chúng ta tham gia sâu sắc vào việc lập kế hoạch dự án và gánh phần lớn trách nhiệm cho mọi thất bại — đặc biệt là những thất bại liên quan đến code tồi!

"Nhưng khoan đã!" bạn nói. "Nếu tôi không làm theo lời sếp, tôi sẽ bị sa thải." Có lẽ là không đâu. Hầu hết các nhà quản lý đều muốn nghe sự thật, ngay cả khi hành động của họ không thể hiện như vậy. Hầu hết các nhà quản lý đều muốn có code tốt, ngay cả khi họ đang bị ám ảnh bởi tiến độ. Họ có thể bảo vệ tiến độ và yêu cầu một cách quyết liệt; đó là công việc của họ. Còn công việc của *bạn* là bảo vệ chất lượng code với sự quyết liệt tương đương.

Để nhấn mạnh điểm này, hãy tưởng tượng bạn là một bác sĩ và bệnh nhân yêu cầu bạn bỏ qua chuyện rửa tay phiền phức trước khi phẫu thuật vì mất quá nhiều thời gian.[^1] Rõ ràng bệnh nhân là người trả tiền, nhưng bác sĩ chắc chắn phải từ chối tuân theo. Tại sao? Vì bác sĩ hiểu rõ hơn bệnh nhân về nguy cơ bệnh tật và nhiễm trùng. Sẽ là thiếu chuyên nghiệp (chưa kể là phạm pháp) nếu bác sĩ làm theo yêu cầu đó.

Tương tự như vậy, thật thiếu chuyên nghiệp khi lập trình viên khuất phục trước ý muốn của những nhà quản lý không hiểu rõ rủi ro của việc tạo ra code hỗn độn.

[^1]: Khi Ignaz Semmelweis lần đầu khuyến nghị các bác sĩ rửa tay vào năm 1847, đề xuất này đã bị bác bỏ với lý do các bác sĩ quá bận rộn và không có thời gian rửa tay giữa các lượt khám bệnh.

### Vấn đề nan giải cốt lõi

Các lập trình viên phải đối mặt với một bài toán nan giải về giá trị cơ bản. Mọi lập trình viên có vài năm kinh nghiệm đều biết rằng mớ code lộn xộn trước đây đang làm họ chậm lại. Thế nhưng tất cả vẫn cảm thấy áp lực phải làm bừa để kịp hạn chót. Nói ngắn gọn, họ không dành thời gian để có thể đi nhanh!

Những người chuyên nghiệp thực thụ hiểu rằng vế thứ hai của bài toán nan giải đó là sai lầm. Bạn sẽ không thể kịp hạn chót bằng cách tạo ra một đống hỗn độn. Thật vậy, sự hỗn độn sẽ làm bạn chậm lại ngay lập tức và chắc chắn khiến bạn trễ hạn. Cách *duy nhất* để kịp hạn chót — cách duy nhất để đi nhanh — là luôn giữ cho code sạch nhất có thể vào mọi thời điểm.

### Nghệ thuật của Code sạch?

Giả sử bạn tin rằng code lộn xộn là một trở ngại lớn. Giả sử bạn chấp nhận rằng cách duy nhất để đi nhanh là giữ cho code sạch. Khi đó bạn phải tự hỏi: "Làm thế nào để viết code sạch?" Cố gắng viết code sạch sẽ chẳng có ích gì nếu bạn không biết thế nào là code sạch!

Tin xấu là viết code sạch rất giống với việc vẽ một bức tranh. Hầu hết chúng ta đều nhận ra một bức tranh được vẽ đẹp hay xấu. Nhưng có khả năng phân biệt tranh đẹp với tranh xấu không có nghĩa là chúng ta biết vẽ. Tương tự, việc phân biệt được code sạch với code bẩn không có nghĩa là chúng ta biết cách viết code sạch!

Viết code sạch đòi hỏi việc áp dụng một cách kỷ luật vô số kỹ thuật nhỏ thông qua một cảm quan về sự "sạch sẽ" được rèn giũa công phu. *Cảm quan code* (*code-sense*) này chính là chìa khóa. Một số người sinh ra đã có nó. Một số người khác phải nỗ lực tranh đấu mới đạt được. Nó không chỉ giúp ta nhận ra code tốt hay xấu, mà còn chỉ ra chiến lược áp dụng kỷ luật để biến đổi code xấu thành code sạch.

Một lập trình viên không có *cảm quan code* có thể nhìn vào một module lộn xộn và nhận ra sự lộn xộn, nhưng không biết phải làm gì với nó. Một lập trình viên có *cảm quan code* sẽ nhìn vào module lộn xộn đó và thấy các phương án, các biến thể. *Cảm quan code* sẽ giúp lập trình viên chọn ra biến thể tốt nhất và dẫn dắt họ vạch ra một chuỗi các phép biến đổi bảo toàn hành vi để đi từ hiện trạng đến đích.

Tóm lại, một lập trình viên viết code sạch là một nghệ sĩ có thể biến một màn hình trống thành một hệ thống được lập trình tinh tế thông qua một chuỗi các phép biến đổi.

### Code sạch là gì?

Có lẽ có bao nhiêu lập trình viên thì có bấy nhiêu định nghĩa. Vì vậy, tôi đã hỏi một số lập trình viên rất nổi tiếng và dày dạn kinh nghiệm xem họ nghĩ thế nào.

#### Bjarne Stroustrup, cha đẻ của C++ và tác giả cuốn *The C++ Programming Language*

> *"Tôi thích code của mình phải thanh lịch và hiệu quả. Logic cần rõ ràng để lỗi khó lòng ẩn náu, các phụ thuộc phải tối thiểu để dễ bảo trì, việc xử lý lỗi phải đầy đủ theo một chiến lược mạch lạc, và hiệu năng gần đạt mức tối ưu để không lôi kéo người khác làm rối code bằng những tối ưu hóa thiếu nguyên tắc. Code sạch làm tốt một việc duy nhất."*

Bjarne dùng từ *thanh lịch* (*elegant*). Thật là một từ đắt giá! Từ điển trên chiếc MacBook của tôi định nghĩa nó là: *duyên dáng và phong cách một cách dễ chịu trong diện mạo hoặc cách thức; tinh tế và đơn giản một cách hài lòng*. Hãy chú ý đến từ "dễ chịu / hài lòng" (*pleasing*). Rõ ràng Bjarne cho rằng code sạch phải đem lại cảm giác *dễ chịu* khi đọc. Đọc nó sẽ khiến bạn mỉm cười như khi ngắm một chiếc hộp nhạc chế tác tinh xảo hay một chiếc xe hơi được thiết kế xuất sắc.

Bjarne cũng nhắc đến sự hiệu quả — hai lần. Có lẽ điều này không bất ngờ khi đến từ cha đẻ của C++, nhưng tôi nghĩ còn nhiều hơn là mong muốn thuần túy về tốc độ. Lãng phí chu kỳ CPU là điều thiếu thanh lịch, không hề dễ chịu. Và hãy chú ý đến từ Bjarne dùng để mô tả hậu quả của sự thiếu thanh lịch đó: ông dùng từ *lôi kéo* (*tempt*). Có một chân lý sâu sắc ở đây: code tồi lôi kéo sự hỗn độn lan rộng! Khi người khác chỉnh sửa code tồi, họ có xu hướng làm nó tệ hơn nữa.

Pragmatic Dave Thomas và Andy Hunt diễn đạt điều này theo cách khác. Họ sử dụng ẩn dụ về *những ô cửa sổ vỡ* (*broken windows*).[^2] Một tòa nhà có vài ô cửa sổ vỡ trông như chẳng ai quan tâm đến nó. Thế là những người khác cũng ngừng quan tâm. Họ để mặc thêm nhiều cửa sổ bị vỡ. Cuối cùng họ còn chủ động đập vỡ chúng, vẽ bậy lên mặt tiền và để rác rưởi chất đống. Chỉ một ô cửa sổ vỡ là đủ để khởi đầu cho quá trình suy tàn.

[^2]: Tham khảo *The Pragmatic Programmer* (http://www.pragmaticprogrammer.com/booksellers/2004-12.html).

Bjarne cũng nhấn mạnh rằng việc xử lý lỗi phải đầy đủ. Điều này liên quan đến kỷ luật chú ý tới từng chi tiết. Xử lý lỗi qua loa chỉ là một trong những cách lập trình viên bỏ qua chi tiết. Rò rỉ bộ nhớ (memory leak) là một cách khác, điều kiện tranh chấp (race condition) là một cách khác nữa, đặt tên thiếu nhất quán cũng vậy. Tóm lại, code sạch thể hiện sự chú tâm kỹ lưỡng đến từng chi tiết.

Bjarne kết lại bằng khẳng định rằng *code sạch làm tốt một việc duy nhất*. Không phải ngẫu nhiên mà rất nhiều nguyên lý thiết kế phần mềm đều có thể cô đọng lại thành lời khuyên giản dị này. Hết tác giả này đến tác giả khác đều cố gắng truyền đạt tư tưởng đó. Code tồi cố làm quá nhiều việc, mang ý định rối rắm và mục đích mơ hồ. Code sạch thì *tập trung*. Mỗi hàm, mỗi lớp, mỗi module đều thể hiện một mục tiêu nhất quán duy nhất, hoàn toàn không bị phân tâm hay vấy bẩn bởi các chi tiết xung quanh.

#### Grady Booch, tác giả cuốn *Object Oriented Analysis and Design with Applications*

> *"Code sạch đơn giản và trực tiếp. Code sạch đọc như một bài văn xuôi hay. Code sạch không bao giờ che khuất ý định của người thiết kế, mà chứa đầy những trừu tượng sắc nét và các luồng điều khiển rõ ràng."*

Grady nêu ra một số điểm giống Bjarne, nhưng ông nhìn từ góc độ *khả năng đọc hiểu*. Tôi đặc biệt thích quan điểm của ông rằng code sạch nên đọc như một bài văn xuôi hay. Hãy nhớ lại một cuốn sách thực sự xuất sắc bạn từng đọc. Bạn có nhớ cảm giác những con chữ như tan biến đi để nhường chỗ cho hình ảnh không? Giống như đang xem phim vậy — thậm chí còn tuyệt hơn! Bạn nhìn thấy các nhân vật, nghe thấy âm thanh, cảm nhận được nỗi bi thương và sự hài hước.

Đọc code sạch sẽ không bao giờ giống hệt như đọc *Chúa tể những chiếc nhẫn*, nhưng phép ẩn dụ văn chương này không hề tồi. Giống như một cuốn tiểu thuyết hay, code sạch nên phơi bày rõ ràng các nút thắt trong bài toán cần giải quyết. Nó dẫn dắt những nút thắt ấy tới cao trào rồi mang lại cho người đọc cảm giác "À! Tất nhiên rồi!" khi mọi vấn đề được tháo gỡ bằng một giải pháp hiển nhiên.

Tôi thấy cụm từ "trừu tượng sắc nét" (*crisp abstraction*) của Grady là một phép nghịch hợp thú vị! Xét cho cùng, "sắc nét" (*crisp*) gần như đồng nghĩa với "cụ thể". Từ điển trên MacBook của tôi định nghĩa *crisp* là: *dứt khoát, thực tế, không do dự hay thừa chi tiết*. Bất chấp sự tương phản bề ngoài về mặt ngữ nghĩa, cụm từ này mang một thông điệp mạnh mẽ: code của chúng ta cần thực tế thay vì phỏng đoán mơ hồ; nó chỉ nên chứa những gì cần thiết; và độc giả phải cảm nhận được sự dứt khoát của người viết.

#### "Big" Dave Thomas, nhà sáng lập OTI, cha đẻ chiến lược Eclipse

> *"Code sạch có thể được đọc và cải tiến bởi một lập trình viên khác ngoài tác giả ban đầu. Nó có unit test và acceptance test. Nó có những cái tên giàu ý nghĩa. Nó cung cấp một cách duy nhất thay vì nhiều cách để làm một việc. Nó có các phụ thuộc tối thiểu được định nghĩa rõ ràng, và cung cấp một API rõ ràng, tối giản. Code nên dễ đọc như văn bản (literate), bởi tùy vào ngôn ngữ lập trình, không phải mọi thông tin cần thiết đều có thể diễn đạt rõ ràng chỉ bằng bản thân code."*

Big Dave chia sẻ mong muốn về khả năng đọc hiểu giống Grady, nhưng thêm một điểm nhấn quan trọng: Dave khẳng định code sạch phải giúp người khác dễ *cải tiến, mở rộng*. Điều này nghe có vẻ hiển nhiên nhưng không thể nhấn mạnh quá mức. Rốt cuộc, có sự khác biệt rất lớn giữa code *dễ đọc* và code *dễ thay đổi*.

Dave gắn sự sạch sẽ với *kiểm thử*! Mười năm trước, quan điểm này có thể khiến nhiều người nhướn mày ngạc nhiên. Nhưng kỷ luật Phát triển hướng kiểm thử (Test Driven Development – TDD) đã tạo nên tác động sâu sắc tới ngành công nghiệp phần mềm và trở thành một trong những kỷ luật nền tảng nhất. Dave hoàn toàn đúng. Code không có kiểm thử thì không phải là code sạch. Dù nó thanh lịch đến đâu, dễ đọc và dễ tiếp cận đến mấy, nếu không có kiểm thử thì nó vẫn không sạch.

Dave dùng từ *tối thiểu / tối giản* (*minimal*) hai lần. Rõ ràng ông đề cao code nhỏ gọn hơn là code cồng kềnh. Thực tế, đây đã là điệp khúc quen thuộc trong các tài liệu phần mềm từ thuở sơ khai: nhỏ gọn hơn thì tốt hơn.

Dave cũng nói rằng code nên mang tính *literate* (dễ đọc như văn bản). Đây là một sự gợi nhắc nhẹ tới khái niệm *lập trình văn chương* (*literate programming*) của Donald Knuth [Knuth92]. Ý cốt lõi là code cần được viết theo cách giúp con người đọc hiểu thuận tiện.

#### Michael Feathers, tác giả cuốn *Working Effectively with Legacy Code*

> *"Tôi có thể liệt kê tất cả những phẩm chất tôi nhận thấy ở code sạch, nhưng có một phẩm chất bao trùm dẫn đến tất cả những phẩm chất còn lại. Code sạch luôn trông như được viết bởi một người thực sự quan tâm. Không có điều gì hiển nhiên mà bạn có thể làm để khiến nó tốt hơn nữa. Mọi thứ đều đã được tác giả cân nhắc kỹ lưỡng, và nếu bạn cố nghĩ ra những cải tiến, bạn sẽ lại quay về đúng hiện trạng ban đầu, ngồi xuống và trân trọng đoạn code mà ai đó đã để lại cho mình — đoạn code được viết bởi một người hết lòng tâm huyết với nghề."*

Một từ thôi: *quan tâm* (*care*). Đó thực sự là chủ đề của cuốn sách này. Có lẽ một phụ đề thích hợp cho cuốn sách sẽ là *Cách chăm chút cho Code*.

Michael đã nói trúng trọng tâm. Code sạch là code đã được chăm chút cẩn thận. Ai đó đã dành thời gian giữ cho nó đơn giản và ngăn nắp. Họ đã dành sự chú ý thích đáng cho từng chi tiết. Họ đã thực sự quan tâm.

#### Ron Jeffries, tác giả cuốn *Extreme Programming Installed* và *Extreme Programming Adventures in C#*

Ron bắt đầu sự nghiệp lập trình bằng Fortran tại Bộ Tư lệnh Không quân Chiến lược và đã viết code trên hầu hết mọi ngôn ngữ cũng như mọi loại máy tính. Những lời của ông rất đáng để suy ngẫm kỹ.

> *"Trong những năm gần đây, tôi gần như luôn bắt đầu và kết thúc với các quy tắc về code đơn giản của Kent Beck. Theo thứ tự ưu tiên, code đơn giản sẽ:*
> - *Chạy qua toàn bộ các bài kiểm thử;*
> - *Không chứa sự trùng lặp;*
> - *Diễn đạt trọn vẹn mọi ý tưởng thiết kế trong hệ thống;*
> - *Tối thiểu hóa số lượng các thực thể như lớp, phương thức, hàm và những thứ tương tự.*
>
> *Trong số này, tôi tập trung nhiều nhất vào sự trùng lặp. Khi cùng một việc được lặp đi lặp lại, đó là dấu hiệu cho thấy có một ý tưởng trong đầu chúng ta chưa được thể hiện rõ ràng trong code. Tôi cố tìm xem nó là gì, rồi tìm cách diễn đạt ý tưởng đó rõ ràng hơn.*
>
> *Với tôi, tính diễn đạt bao gồm việc đặt tên giàu ý nghĩa, và tôi thường đổi tên mọi thứ vài lần trước khi chốt lại. Với các công cụ lập trình hiện đại như Eclipse, việc đổi tên rất ít tốn kém nên tôi không ngại thay đổi. Tuy nhiên, tính diễn đạt còn vượt xa việc đặt tên. Tôi cũng xem xét liệu một đối tượng hay phương thức có đang làm nhiều hơn một việc hay không. Nếu là một đối tượng, có lẽ nó cần được tách thành hai hay nhiều đối tượng. Nếu là một phương thức, tôi sẽ luôn áp dụng kỹ thuật tái cấu trúc Extract Method (Tách phương thức), để thu được một phương thức nói rõ hơn nó làm gì và các phương thức con nói cách làm việc đó.*
>
> *Loại bỏ trùng lặp và tăng tính diễn đạt đưa tôi đi một chặng đường rất dài tới thứ tôi coi là code sạch; cải thiện code bẩn chỉ với hai nguyên tắc này cũng đã tạo nên khác biệt to lớn. Tuy nhiên, còn một điều nữa tôi thường làm mà hơi khó giải thích hơn một chút.*
>
> *Sau nhiều năm làm nghề, tôi thấy rằng mọi chương trình đều được cấu thành từ những phần tử rất giống nhau. Một ví dụ là 'tìm thứ gì đó trong một tập hợp'. Dù đó là cơ sở dữ liệu hồ sơ nhân viên, một hash map khóa–giá trị hay một mảng các phần tử, chúng ta vẫn thường cần tìm một phần tử cụ thể từ tập hợp đó. Khi nhận thấy điều này, tôi thường bọc phần cài đặt cụ thể vào một phương thức hoặc lớp trừu tượng hơn. Việc đó mang lại hai lợi thế thú vị.*
>
> *Tôi có thể cài đặt chức năng ngay lúc này bằng một thứ đơn giản, chẳng hạn một hash map, nhưng vì mọi chỗ tham chiếu tới thao tác tìm kiếm đó đều nằm sau lớp trừu tượng nhỏ của tôi, tôi có thể đổi cách cài đặt bất cứ lúc nào. Tôi có thể tiến nhanh mà vẫn giữ được khả năng thay đổi về sau.*
>
> *Ngoài ra, lớp trừu tượng cho tập hợp đó thường hướng sự chú ý của tôi vào điều gì đang 'thực sự' diễn ra, giúp tôi tránh sa đà vào việc cài đặt đủ thứ hành vi tập hợp tùy tiện khi tất cả những gì tôi thực sự cần chỉ là vài cách đơn giản để tìm thứ mình muốn.*
>
> *Giảm trùng lặp, tính diễn đạt cao và sớm xây dựng các lớp trừu tượng đơn giản. Đó là những gì tạo nên code sạch đối với tôi."*

Chỉ trong vài đoạn văn ngắn, Ron đã tóm gọn nội dung của cả cuốn sách này: không trùng lặp, làm một việc, tính diễn đạt cao, những trừu tượng nhỏ gọn. Mọi thứ đều ở đó.

#### Ward Cunningham, cha đẻ của Wiki và Fit, đồng sáng lập eXtreme Programming, động lực phía sau Design Patterns, nhà tư tưởng hàng đầu về Smalltalk và lập trình hướng đối tượng — bậc tiền bối của tất cả những ai trân trọng chất lượng code

> *"Bạn biết mình đang làm việc với code sạch khi mỗi hàm/đoạn mã bạn đọc hóa ra gần như đúng với những gì bạn mong đợi. Bạn có thể gọi đó là code đẹp khi đoạn code còn khiến cho ngôn ngữ lập trình trông như thể được tạo ra dành riêng cho bài toán đó."*

Những phát biểu như thế này rất đặc trưng của Ward. Bạn đọc nó, gật gù đồng ý rồi chuyển sang chủ đề tiếp theo. Nó nghe hợp lý và hiển nhiên đến mức bạn suýt không nhận ra chiều sâu của nó. Có thể bạn nghĩ nó cũng "gần như đúng với những gì bạn mong đợi". Nhưng hãy nhìn kỹ hơn xem.

*"...gần như đúng với những gì bạn mong đợi."* Lần cuối cùng bạn gặp một module gần như đúng với những gì bạn mong đợi là khi nào? Chẳng phải hầu hết các module bạn gặp đều khó hiểu, phức tạp và rối rắm hơn nhiều sao? Chẳng phải sự đánh lạc hướng mới là chuyện thường tình sao? Chẳng phải bạn đã quen với việc chật vật bám theo hàng loạt luồng suy luận chằng chịt từ khắp hệ thống đan xen qua module bạn đang đọc sao? Lần cuối cùng bạn đọc qua một đoạn code rồi gật gù hài lòng như khi đọc câu nói của Ward là khi nào?

Ward kỳ vọng rằng khi đọc code sạch, bạn sẽ chẳng hề bị bất ngờ. Thật vậy, bạn thậm chí không tốn nhiều công sức. Bạn đọc nó và nó gần như đúng với những gì bạn mong đợi: hiển nhiên, đơn giản và thuyết phục. Mỗi module mở đường cho module tiếp theo. Mỗi phần gợi ý cho bạn biết phần kế tiếp sẽ được viết ra sao. Những chương trình sạch *đến mức đó* được viết xuất sắc một cách sâu sắc tới nỗi bạn thậm chí không để ý thấy công sức thiết kế phía sau. Người thiết kế khiến mọi thứ trông đơn giản đến bất ngờ, như mọi thiết kế kiệt xuất khác.

Còn quan niệm của Ward về cái đẹp thì sao? Tất cả chúng ta đều từng phàn nàn rằng ngôn ngữ lập trình mình dùng không được thiết kế cho bài toán của mình. Nhưng câu nói của Ward đặt trách nhiệm trở lại lên vai chúng ta. Ông nói code đẹp khiến ngôn ngữ trông như được sinh ra cho bài toán đó! Vậy trách nhiệm làm cho ngôn ngữ trở nên đơn giản thuộc về *chúng ta*! Những kẻ cuồng tín ngôn ngữ hãy cẩn thận: không phải ngôn ngữ làm cho chương trình trông đơn giản, mà chính lập trình viên mới là người làm cho ngôn ngữ trông đơn giản!

## Những trường phái tư tưởng

Còn tôi (Uncle Bob) thì sao? Tôi nghĩ code sạch là gì? Cuốn sách này sẽ trình bày cho bạn — chi tiết đến mức khó tin — những gì tôi và các đồng nghiệp nghĩ về code sạch. Chúng tôi sẽ nói cho bạn biết theo chúng tôi thế nào là tên biến sạch, hàm sạch, lớp sạch, v.v. Chúng tôi sẽ trình bày những quan điểm này như các quy tắc tuyệt đối và không xin lỗi vì sự quả quyết đó. Đối với chúng tôi, ở thời điểm hiện tại trong sự nghiệp, chúng *là* tuyệt đối. Đó là trường phái tư tưởng của chúng tôi về code sạch.

Các võ sư không đồng nhất về môn võ nào là hay nhất hay kỹ thuật nào là tối thượng trong một môn võ. Thường thì các bậc thầy sẽ sáng lập trường phái riêng và thu nhận môn đồ. Nhờ đó ta thấy *Gracie Jiu-Jitsu* do gia tộc Gracie sáng lập và truyền dạy tại Brazil, *Hakkoryu Jiu-Jitsu* do Okuyama Ryuho sáng lập tại Tokyo, hay *Triệt Quyền Đạo (Jeet Kune Do)* do Lý Tiểu Long sáng lập tại Mỹ.

Môn đồ của các trường phái này đắm mình trong lời dạy của sư phụ. Họ chuyên tâm học những gì vị thầy đó truyền dạy, thường tạm gác lại giáo lý của các thầy khác. Sau này, khi kỹ năng trưởng thành, họ có thể theo học một bậc thầy khác để mở rộng kiến thức và trải nghiệm. Một số người tiếp tục rèn giũa, khám phá kỹ thuật mới và sáng lập trường phái của riêng mình.

Không có trường phái nào là đúng tuyệt đối. Tuy nhiên, trong phạm vi một trường phái, chúng ta hành động như thể những lời dạy và kỹ thuật của nó là chân lý. Rốt cuộc, có một cách tập đúng cho Hakkoryu Jiu-Jitsu hay Triệt Quyền Đạo. Nhưng sự đúng đắn bên trong một trường phái không hề phủ nhận giá trị của những trường phái khác.

Hãy xem cuốn sách này là mô tả về *Trường phái Code sạch Object Mentor*. Các kỹ thuật và nguyên tắc bên trong là cách *chúng tôi* thực hành nghề nghiệp của mình. Chúng tôi tin rằng nếu bạn làm theo những nguyên tắc này, bạn sẽ nhận được những lợi ích như chúng tôi đã nhận được và sẽ học được cách viết code sạch, chuyên nghiệp. Nhưng đừng lầm tưởng rằng chúng tôi "đúng" một cách tuyệt đối. Còn nhiều trường phái khác và nhiều bậc thầy khác cũng chuyên nghiệp không kém. Bạn nên học hỏi cả từ họ nữa.

Thực tế, nhiều khuyến nghị trong cuốn sách này gây tranh cãi. Có thể bạn sẽ không đồng ý với tất cả, thậm chí phản đối kịch liệt một số điểm. Điều đó hoàn toàn ổn — chúng tôi không tự nhận thẩm quyền tối hậu. Mặt khác, các khuyến nghị trong sách là kết quả của quá trình suy ngẫm dài lâu và cẩn trọng, được đúc kết qua hàng chục năm kinh nghiệm và vô số lần thử–sai. Vì vậy, dù bạn đồng ý hay không, sẽ thật đáng tiếc nếu bạn không xem xét và tôn trọng góc nhìn của chúng tôi.

## Chúng ta là tác giả

Trường `@author` trong Javadoc nói cho chúng ta biết mình là ai: chúng ta là tác giả. Và tác giả thì có độc giả. Thật vậy, tác giả có *trách nhiệm* giao tiếp tốt với độc giả của mình. Lần tới khi viết một dòng code, hãy nhớ bạn là một tác giả đang viết cho những độc giả — những người sẽ đánh giá công sức của bạn.

Có thể bạn sẽ hỏi: "Code thực sự được đọc nhiều đến thế sao? Chẳng phải phần lớn công sức nằm ở việc viết nó hay sao?"

Bạn đã bao giờ phát lại một phiên chỉnh sửa code chưa? Vào những năm 80 và 90, chúng tôi có các trình soạn thảo như Emacs ghi lại mọi thao tác bàn phím. Bạn có thể làm việc trong một giờ rồi phát lại toàn bộ phiên chỉnh sửa như một bộ phim tua nhanh. Khi tôi làm thử điều này, kết quả thật đáng kinh ngạc.

Phần lớn thời gian trong đoạn phim chỉ là cuộn trang và chuyển qua lại giữa các module!

*Bob mở module.*

*Anh cuộn xuống hàm cần chỉnh sửa.*

*Anh dừng lại, cân nhắc các phương án.*

*Ồ, anh cuộn lên đầu module để kiểm tra phần khởi tạo của một biến.*

*Giờ anh cuộn trở xuống và bắt đầu gõ.*

*Ôi, anh vừa xóa những gì mình gõ!*

*Anh gõ lại nó.*

*Anh lại xóa!*

*Anh gõ nửa chừng một thứ khác rồi lại xóa đi!*

*Anh cuộn xuống một hàm khác đang gọi tới hàm mình sửa để xem nó được gọi như thế nào.*

*Anh cuộn trở lên và gõ lại đúng đoạn code vừa xóa.*

*Anh dừng lại suy nghĩ.*

*Anh lại xóa đoạn code đó lần nữa!*

*Anh mở một cửa sổ khác để xem một lớp con. Hàm đó có đang bị ghi đè (overridden) không?*

...

Bạn hiểu ý rồi đấy. Thực tế, tỷ lệ thời gian dành cho việc *đọc* so với *viết* code cao hơn mức 10:1 rất nhiều. Chúng ta liên tục đọc lại code cũ như một phần tất yếu của quá trình viết code mới.

Vì tỷ lệ này quá cao, chúng ta muốn việc đọc code trở nên dễ dàng, ngay cả khi điều đó khiến việc viết code khó hơn một chút. Dĩ nhiên không thể viết code mà không đọc code, nên làm cho code dễ đọc thực ra cũng làm cho nó dễ viết hơn.

Không có lối thoát nào khỏi logic này. Bạn không thể viết code nếu không thể đọc được đoạn code xung quanh. Đoạn code bạn định viết hôm nay dễ viết hay khó viết phụ thuộc vào việc code xung quanh dễ đọc hay khó đọc đến mức nào. Vì vậy, nếu bạn muốn đi nhanh, nếu bạn muốn hoàn thành sớm, nếu bạn muốn code dễ viết, hãy làm cho nó dễ đọc.

## Quy tắc Hướng đạo sinh

Viết code tốt ngay từ đầu vẫn chưa đủ. Code phải được *giữ sạch* theo thời gian. Tất cả chúng ta đều từng thấy code mục ruỗng và suy thoái dần theo năm tháng. Do đó, chúng ta phải chủ động ngăn chặn sự suy thoái này.

Hội Hướng đạo sinh Hoa Kỳ có một quy tắc đơn giản mà chúng ta có thể áp dụng cho nghề của mình:[^3]

> *Hãy rời khu cắm trại trong tình trạng sạch sẽ hơn lúc bạn đến.*

Nếu mỗi khi check-in code, chúng ta đều làm cho nó sạch hơn một chút so với lúc check-out, mã nguồn đơn giản là không thể mục ruỗng được. Việc dọn dẹp không cần phải to tát: đổi tên một biến cho rõ hơn, tách nhỏ một hàm hơi dài, loại bỏ một đoạn trùng lặp nhỏ, dọn gọn một câu lệnh `if` phức hợp.

Bạn có tưởng tượng nổi cảm giác làm việc trên một dự án mà code *càng ngày càng tốt lên* theo thời gian không? Bạn có tin rằng còn lựa chọn nào khác xứng đáng gọi là chuyên nghiệp không? Thật vậy, chẳng phải cải tiến liên tục là bản chất cốt lõi của sự chuyên nghiệp sao?

[^3]: Câu này được phỏng theo lời nhắn nhủ chia tay của Robert Stephenson Smyth Baden-Powell gửi tới các Hướng đạo sinh: *"Hãy cố gắng rời khỏi thế giới này trong tình trạng tốt đẹp hơn một chút so với lúc bạn đến..."*

## Tiền truyện và Các Nguyên lý

Theo nhiều nghĩa, cuốn sách này là phần "tiền truyện" (*prequel*) của một cuốn sách khác tôi viết năm 2002 có tên *Agile Software Development: Principles, Patterns, and Practices* (PPP). Cuốn PPP tập trung vào các nguyên lý thiết kế hướng đối tượng và nhiều thực hành mà các lập trình viên chuyên nghiệp sử dụng. Nếu bạn chưa đọc PPP, bạn sẽ thấy nó nối tiếp câu chuyện mà cuốn sách này mở ra. Nếu bạn đã đọc rồi, bạn sẽ thấy nhiều tư tưởng trong cuốn sách đó vang vọng lại ở đây ở cấp độ từng dòng code.

Trong cuốn sách này, bạn sẽ bắt gặp rải rác những tham chiếu tới các nguyên lý thiết kế khác nhau, bao gồm Nguyên lý Đơn nhiệm (*Single Responsibility Principle – SRP*), Nguyên lý Đóng/Mở (*Open Closed Principle – OCP*) và Nguyên lý Đảo ngược Phụ thuộc (*Dependency Inversion Principle – DIP*) cùng nhiều nguyên lý khác. Các nguyên lý này đều được trình bày sâu trong cuốn PPP.

## Kết luận

Sách về nghệ thuật không hứa sẽ biến bạn thành nghệ sĩ. Tất cả những gì chúng có thể làm là cung cấp cho bạn một số công cụ, kỹ thuật và quy trình tư duy mà các nghệ sĩ khác đã sử dụng. Tương tự, cuốn sách này không hứa sẽ biến bạn thành lập trình viên giỏi, cũng không hứa sẽ trao cho bạn *cảm quan code*. Tất cả những gì nó có thể làm là cho bạn thấy quy trình tư duy của các lập trình viên giỏi cùng các kỹ xảo, kỹ thuật và công cụ họ sử dụng.

Giống như một cuốn sách về nghệ thuật, cuốn sách này chứa đầy chi tiết. Sẽ có rất nhiều code. Bạn sẽ thấy code tốt và code tồi. Bạn sẽ thấy code tồi được biến đổi thành code tốt. Bạn sẽ thấy các danh sách kinh nghiệm (*heuristics*), kỷ luật và kỹ thuật. Bạn sẽ thấy hết ví dụ này đến ví dụ khác. Phần còn lại là ở bạn.

Hãy nhớ câu chuyện cười cũ về nghệ sĩ violin bị lạc trên đường tới buổi biểu diễn. Anh dừng lại hỏi một ông lão bên góc phố làm thế nào để đến nhà hát Carnegie Hall. Ông lão nhìn người nghệ sĩ cùng cây đàn kẹp dưới cánh tay anh rồi nói: *"Luyện tập, con trai ạ. Luyện tập!"*

## Tham khảo

**[Beck07]:** *Implementation Patterns*, Kent Beck, Addison-Wesley, 2007.

**[Knuth92]:** *Literate Programming*, Donald E. Knuth, Center for the Study of Language and Information, Leland Stanford Junior University, 1992.
