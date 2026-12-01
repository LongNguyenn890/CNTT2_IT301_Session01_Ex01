# Phân tích lỗi: tra cứu đơn hàng theo mã

## 1. Các giá trị của i với danh sách 4 đơn; đơn không bao giờ được xét
- Danh sách today có len(orders) = 4 nên điều kiện vòng lặp: i < 3
- Biến i chạy qua các giá trị: 0, 1, 2
- Đơn không bao giờ được xét là: DH1004 

## 2. Bảng chạy tay lần tra DH0903

| Lượt | i | checked | Đơn đang xét | Ghi chú |
|---|---|---|---|---|
| 1 | 1| 1| DH0901(đã giao)| Không trùng DH0903 checked + 1, i + 1|
| 2 | 1| 1| DH0902(đã hủy)| Gặp "Đã hủy" -> continue bỏ qua i += 1|
| 3 | 1| 1| DH0902(đã hủy)| i vẫn bằng 1 (1 < 2) gặp continue -> bỏ qua toàn bộ cậu lệnh bên dưới|

Vì sao vòng lặp không dừng: vì tại i = 1 phần tử order[1]["status] = "Đã hủy" khiến nhánh if gọi continue và bỏ qua i += 1 Do đó i luôn bằng 1, điều kiện i < len(orders) - 1 (1 < 2) luôn đúng và không thể return 

## 3. Dòng lệnh bỏ qua i += 1 và cách viết lại thân vòng lặp
- Dòng lệnh continue trong điều kiện if bỏ qua lệnh i += 1

## 4. Đơn đã hủy có được cộng vào checked không
- Trong mã hiện tại, đơn đã hủy không được cộng vào biến checked vì dòng lệnh continue ở cậu lệnh if đầu tiên

## 5. Tra mã DH0902 phải trả về gì
- Tra mã DH0902 phải trả về (None, 3) 
- Không được trả về vị trí là 1 vì theo nghiệp vụ đơn có trạng thái "Đã hủy" không có trong hệ thống tra cứu nếu trả về 1 sẽ coi như là hợp lệ

## 6. Số đơn đã xét trong trường hợp tốt nhất và xấu nhất
- Trường hợp tốt nhất là 1 (đơn nằm đầu danh sách)
- Trường hợp xấu nhất mã không tồn tại, mã nằm cuối danh sách

## 7. Ba bộ dữ liệu thử

| Bộ | Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|---|
| Mã có | DH1002| (1,2)| (1,2)|
| Mã không có | DH9999| (None, 4)| (None, 4)|
| Danh sách rỗng | | (None, 0)| (None, 0)|
