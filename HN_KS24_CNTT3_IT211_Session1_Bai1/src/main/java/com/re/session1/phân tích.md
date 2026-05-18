

Phần 1 phân tích :

Bản chất của phương thức toString()

Định dạng mặc định: Trong Java, phương thức toString() của lớp ArrayList được thiết kế để tạo ra một chuỗi văn bản (String) giúp lập trình viên đọc hiểu nội dung bên trong khi debug.

Cấu trúc chuỗi: Nó thường trả về định dạng [item1.toString(), item2.toString(), ...]. Đây là một chuỗi văn bản thuần túy, không tuân thủ các quy tắc khắt khe về cú pháp của JSON (như việc bao bọc các thuộc tính trong dấu ngoặc kép "").


-> do đó ta chỉ cần xóa toString() đi thì hệ thống sẽ phân tích ra bình thường do RestController đã có cơ chế tự chuyển đổi