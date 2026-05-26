# Xác định lại cấp độ log đúng cho 3 trường hợp trên.

## Trường hợp 1: Áp dụng mã giảm giá thành công
- Log Level phù hợp: INFO
- Lý do:
  Luồng hoạt động bình thường của hệ thống, dùng để theo dõi các thao tác thành công.
## Trường hợp 2: Người dùng nhập mã hết hạn / sai mã
- Log Level phù hợp: WARN
- Lý do:
  Lỗi nghiệp vụ do người dùng gây ra, hệ thống vẫn hoạt động bình thường và không bị crash.

## Trường hợp 3: Mất kết nối Database hoặc lỗi logic hệ thống
- Log Level phù hợp: ERROR
- Lý do:
  Lỗi nghiêm trọng thuộc phía hệ thống, cần được Dev kiểm tra và xử lý gấp.