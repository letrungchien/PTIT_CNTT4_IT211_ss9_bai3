# Phân tích: Vì sao Parameterized Logging ({}) tối ưu hơn dấu +

- Khi dùng phép nối chuỗi (+), Java sẽ tạo chuỗi hoàn chỉnh trước khi gọi phương thức log, kể cả khi mức log hiện tại không được bật (ví dụ INFO bị tắt). Điều này làm tốn CPU và bộ nhớ không cần thiết.

- Với Parameterized Logging ({}), SLF4J chỉ thực hiện việc format chuỗi khi mức log tương ứng được bật. Nếu log không được ghi thì không phát sinh chi phí ghép chuỗi.

- Cú pháp {} giúp mã nguồn ngắn gọn, dễ đọc, dễ bảo trì và giảm lỗi khi log nhiều biến cùng lúc.

- Đây là cách ghi log được khuyến nghị bởi SLF4J và các framework logging hiện đại để tối ưu hiệu năng ứng dụng.