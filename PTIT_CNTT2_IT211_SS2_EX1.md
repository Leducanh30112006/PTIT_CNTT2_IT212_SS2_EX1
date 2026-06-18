1. Đáp án lựa chọn
   Đáp án: Phương án C

2. Phân tích chi tiết lý do lựa chọn Phương án C là tối ưu nhất
   Phương án C là sự kết hợp hoàn hảo giữa quy trình làm việc hiện đại và việc sử dụng đúng công cụ cho đúng mục đích (Right tool for the right job), giúp quản lý ngữ cảnh dự án và nâng cao năng suất lập trình một cách tối đa:

Tối ưu hóa khả năng xử lý ngôn ngữ (Tác vụ 1): Việc viết tài liệu hướng dẫn API đòi hỏi khả năng lập luận ngôn ngữ tự nhiên dài và cấu trúc văn bản tốt. Web Chat (như ChatGPT/Claude) có cửa sổ ngữ cảnh lớn và giao diện tối ưu cho việc đọc-viết tài liệu dài, giúp phác thảo văn bản mạch lạc hơn giao diện chật hẹp trong IDE.

Xử lý ngữ cảnh toàn cục/Đa tệp tin (Tác vụ 2): Việc tái cấu trúc lớp Book ảnh hưởng đồng thời đến 4 file (Book.java, BookService.java, BookController.java, BookRepository.java). Trợ lý lập trình cấp cao (Agentic/Repository-wide Assistant) có khả năng quét và hiểu toàn bộ mã nguồn dự án (Project Context), tự động theo dõi các mối quan hệ phụ thuộc để cập nhật đồng bộ, tránh việc lập trình viên sửa sót file.

Hạn chế tối đa việc "Chuyển đổi ngữ cảnh" (Tác vụ 3): Với lỗi cú pháp nhỏ tại dòng code đang mở, việc dùng Inline Completion (như Copilot inline) giúp xử lý ngay lập tức tại chỗ trong vài mili giây. Lập trình viên không bị ngắt quãng tư duy, giữ được sự tập trung cao độ (Flow state).

3. Nhược điểm và Giới hạn của các phương án còn lại
   Nhược điểm của Phương án A (Dùng Web Chat cho cả 3 tác vụ):
   Lãng phí thời gian và tăng lỗi (Context Switching nặng): Việc liên tục chuyển đổi qua lại giữa cửa sổ IDE và Trình duyệt Web để copy-paste mã nguồn làm tiêu tốn rất nhiều thời gian và làm gián đoạn luồng suy nghĩ của lập trình viên.

Hạn chế về cửa sổ ngữ cảnh đơn lẻ: Web Chat không tự hiểu được cấu trúc thư mục của dự án thư viện. Nếu dán thủ công cả 4 file liên quan đến Book, AI dễ bị quá tải ngữ cảnh dẫn đến phản hồi thiếu chính xác, hoặc lập trình viên copy ngược lại vào IDE dễ bị nhầm lẫn vị trí.

Nhược điểm của Phương án B (Dùng Inline Assistant cho cả 3 tác vụ):
Quá tải giao diện viết tài liệu: Trợ lý Inline trong IDE được thiết kế để gợi ý code ngắn, không phù hợp để hiển thị hoặc soạn thảo một tài liệu Markdown dài và có cấu trúc phức tạp như API Guide.

Thiếu tầm nhìn toàn cục (Bị giới hạn ngữ cảnh): Các công cụ Inline tiêu chuẩn thường chỉ đọc được tệp tin hiện tại đang mở hoặc một vài dòng code xung quanh (ngữ cảnh hẹp). Khi áp dụng vào việc Refactor liên quan đến 4 tệp tin độc lập, Inline Assistant sẽ không thể tự động đồng bộ hóa logic trên toàn hệ thống, bắt buộc lập trình viên phải mở từng file để kích hoạt gợi ý thủ công, rất dễ gây ra lỗi bất đồng bộ mã nguồn.