## Tình huống kiểm thử 2: Kiểm thử đồng bộ dữ liệu offline/online

### Mô tả
Người dùng nhập giao dịch khi hệ thống ở chế độ offline và sau đó chuyển sang online.

### Bước thực hiện
1. Chuyển hệ thống sang chế độ offline  
2. Nhập một hoặc nhiều giao dịch thu–chi  
3. Chuyển hệ thống sang online  

### Kết quả mong đợi
- Dữ liệu được đồng bộ đầy đủ  
- Không xảy ra trùng lặp hoặc mất dữ liệu  

### Liên quan rủi ro
- [RISK][R5] Lỗi đồng bộ dữ liệu offline/online