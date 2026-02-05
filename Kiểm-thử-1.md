## Tình huống kiểm thử 1: Kiểm thử nhập liệu thu–chi không hợp lệ

### Mô tả
Người dùng nhập dữ liệu thu–chi với giá trị không hợp lệ (số tiền âm hoặc ký tự).

### Bước thực hiện
1. Người dùng mở chức năng ghi chép thu–chi  
2. Nhập số tiền âm hoặc ký tự không phải số  
3. Nhấn nút lưu giao dịch  

### Kết quả mong đợi
- Hệ thống hiển thị thông báo lỗi  
- Không cho phép lưu giao dịch không hợp lệ  

### Liên quan rủi ro
- [RISK][R1] Sai sót dữ liệu khi nhập và lưu giao dịch