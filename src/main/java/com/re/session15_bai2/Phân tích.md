Phần 1 : phân tích


- dựa vào đoạn code có thể thấy trong hàm hủy có tạo @Query bên trong đó lại là một câu lệnh update
- nhưng do bản chất của jpa thì @Query chỉ dùng để truy vấn nếu muốn dùng để cập nhật , xóa thì phải có Thêm Annotation @Modifying




Phần 2. Xử lý "bẫy dữ liệu" (Edge cases)
Trường hợp orderId âm:
   → Hệ thống nên từ chối ngay trước khi gọi repository. Có thể ném ra một exception kiểu IllegalArgumentException hoặc trả về thông báo lỗi cho Admin: "orderId không hợp lệ, vui lòng nhập số dương."

Trường hợp đơn hàng đã ở trạng thái DELIVERED:
→ Trước khi thực hiện UPDATE, bạn nên kiểm tra trạng thái hiện tại của đơn hàng. Nếu đã DELIVERED, không cho phép hủy và trả về thông báo: "Đơn hàng đã giao thành công, không thể hủy."




