Phần 1: Phân tích logic
1. Sự khác biệt giữa HTTP POST và HTTP PUT
   Mục đích (Purpose):

POST: Thường được dùng để tạo mới một tài nguyên. Server sẽ quyết định URI cho tài nguyên đó (ví dụ: tạo sinh viên mới và server tự sinh ID)

PUT: Thường được dùng để cập nhật một tài nguyên đã biết rõ URI (ví dụ: cập nhật thông tin khách hàng có ID = 1 tại /api/customers/1). Nếu tài nguyên chưa tồn tại, PUT có thể tạo mới (tùy logic), nhưng mục đích chính vẫn là thay thế dữ liệu hiện có

Tính Idempotent (Tính lặp lại):

POST KHÔNG có tính idempotent: Nếu bạn gửi cùng một yêu cầu POST 10 lần, server có thể tạo ra 10 bản ghi khách hàng khác nhau

PUT CÓ tính idempotent: Nếu bạn gửi cùng một yêu cầu PUT 10 lần với cùng một dữ liệu, kết quả cuối cùng trên server vẫn chỉ là một bản ghi duy nhất được cập nhật. Trạng thái hệ thống không thay đổi sau lần gọi đầu tiên

2. Tại sao dùng POST cho cả hai lại gây trùng lặp dữ liệu?
   Trong mã nguồn cũ, lỗi logic nằm ở chỗ:

Khi bạn dùng POST chung, nếu người dùng bấm nút "Cập nhật" quá nhanh hoặc đường truyền mạng chập chập chờn khiến request bị gửi đi 2 lần

Vì POST không idempotent, hệ thống sẽ xử lý cả 2 request. Nếu request thứ hai đến mà logic kiểm tra không tìm thấy ID (do lỗi xử lý song song hoặc ID chưa kịp lưu), hệ thống sẽ nhảy vào nhánh customers.add(customer) và tạo thêm một bản ghi mới với ID mới