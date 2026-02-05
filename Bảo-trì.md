## Tình huống bảo trì: Sửa lỗi hiển thị báo cáo thu–chi

### Mô tả
Phát hiện báo cáo tổng thu–chi hiển thị sai số liệu sau khi người dùng chỉnh sửa giao dịch.

### Nguyên nhân
Logic tính toán chưa được cập nhật đúng khi dữ liệu giao dịch thay đổi.

### Biện pháp xử lý
- Rà soát và điều chỉnh lại logic xử lý dữ liệu  
- Kiểm thử lại chức năng báo cáo sau khi sửa lỗi  

### Kết quả
- Báo cáo hiển thị đúng số liệu  
- Hệ thống hoạt động ổn định hơn trong các tình huống cập nhật dữ liệu  

### Liên quan rủi ro
- [RISK][R1] Sai sót dữ liệu khi nhập và lưu giao dịch  
- [RISK][R5] Lỗi đồng bộ dữ liệu offline/online