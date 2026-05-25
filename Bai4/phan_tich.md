1.Môi trường Development (Dev)
*Mục đích:
-Hỗ trợ lập trình viên debug nhanh.
-Theo dõi lỗi trực tiếp khi chạy ứng dụng.
-Không cần lưu log lâu dài.
*Cấu hình phù hợp:
-In log ra Console.
-Mức log DEBUG để nhìn thấy đầy đủ thông tin:
+debug 
+info 
+warn
+error
*Lý do:
-Dev cần quan sát realtime.
-Dễ phát hiện bug ngay khi coding.
-Không cần tối ưu dung lượng ổ cứng.
2.Môi trường Production (Prod)
*Mục đích:
-Theo dõi hệ thống thực tế. 
-Điều tra lỗi sau khi xảy ra.
-Không làm đầy ổ cứng server.
*Cấu hình phù hợp:
-Ghi log ra file `app.log`.
-Chỉ lưu mức INFO trở lên:
+info
+warn
+error
*Chính sách quản lý log:
-Tự động cắt file khi vượt quá 10MB.
+Lưu log theo ngày.
+Giữ tối đa 30 ngày.
+Nén file cũ (`.gz`) để tiết kiệm dung lượng.