# tool anh của hiếu

Ứng dụng Windows tạo ảnh hàng loạt bằng tài khoản Google Flow của bạn. Giao diện chương trình: **Flow Image Studio 0.7.5**.

## Tải về

- [Tải bản mới nhất](https://github.com/hieu2705/tool-anh-cua-hieu/releases/latest)
- [Tải EXE 0.7.5](https://github.com/hieu2705/tool-anh-cua-hieu/releases/download/v0.7.5/FlowImageTool-0.7.5.exe)
- [Tải ZIP kèm hướng dẫn](https://github.com/hieu2705/tool-anh-cua-hieu/releases/download/v0.7.5/tool-anh-cua-hieu-0.7.5-Windows.zip)

## Chức năng

- Nhập nhiều prompt; chọn mỗi dòng/mục là một prompt hoặc toàn bộ nội dung là một prompt.
- Hiển thị số prompt, hàng đợi, lỗi, ảnh đã tạo và lịch sử.
- Lưu ảnh theo số prompt; sửa và chạy lại riêng prompt bị lỗi.
- Chọn model, tỉ lệ ảnh và thư mục lưu.
- Hồ sơ Chrome riêng cho từng tài khoản trên mỗi máy; hỗ trợ chọn nhiều tài khoản để chạy song song.
- Tạo ảnh bằng Chrome chạy nền; ảnh kết quả hiện trong tool.
- Tự quét nhãn AI/Flow sau khi tải, phục hồi nền với những mẫu nhãn bán trong suốt đã hỗ trợ và giữ bản gốc để khôi phục.

## Cách dùng

1. Cài Google Chrome và chuẩn bị tài khoản truy cập được Google Flow.
2. Tải ZIP, giải nén rồi mở `FlowImageTool-0.7.5.exe`, hoặc tải EXE để chạy trực tiếp.
3. Vào mục **Tài khoản**, mở Chrome của tài khoản đó, tự đăng nhập Google Flow và mở project. Lần sau tool dùng lại phiên đăng nhập còn hiệu lực.
4. Nhập prompt, chọn chế độ nhập, model, tỉ lệ và thư mục lưu ảnh.
5. Bắt đầu hàng đợi; xem kết quả và lỗi theo từng prompt ngay trong tool.

Mỗi máy giữ phiên đăng nhập riêng. Bản tải về không kèm tài khoản, mật khẩu, cookie hay ảnh của người phát hành.

## Bản 0.7.5

- Cải thiện xử lý nhãn bằng đảo lớp phủ bán trong suốt để giữ chi tiết nền.
- Đã kiểm thử trực tiếp EXE trên 15 ảnh có sẵn và vượt qua 198 kiểm thử tự động.
- Những mẫu nhãn không khớp hoặc kết quả chưa chắc chắn sẽ báo cần kiểm tra. Không cam kết khôi phục chính xác mọi pixel bị che kín.
- Khả năng và tốc độ tạo ảnh phụ thuộc Google Flow, tài khoản, mạng và máy đang dùng.

Đây là ứng dụng độc lập, không phải sản phẩm chính thức của Google. Kho này cung cấp bản Windows và tài liệu sử dụng qua **Releases**.

SHA256 của EXE 0.7.5:

```text
CF3684B566273CB316DFA752781E43565341C459D141A503F54EF414DA321FFD
```
