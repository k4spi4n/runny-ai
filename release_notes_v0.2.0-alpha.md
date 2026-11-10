## Có gì mới

- **Ghi buổi chạy ngoài trời bằng GPS** trên Android và iOS. Xem lộ trình trực tiếp, tạm dừng hoặc tiếp tục, xem trước và lưu vào lịch sử. Trên web, bạn có thể xem bản đồ của các buổi đã lưu.
- **Hỗ trợ Android** với nhập liệu bằng giọng nói, nén ảnh trước khi tải lên và mở lại ứng dụng sau khi kết nối Strava.
- **Lịch tập và HLV AI** có thêm lịch tập cá nhân, điều chỉnh buổi bỏ lỡ, theo dõi phục hồi và đính kèm dữ liệu tập luyện khi trò chuyện. Quá trình tạo giáo án có thể tiếp tục khi bạn rời màn hình.
- **Nhập hoạt động và dinh dưỡng** từ ảnh. Có thể chỉnh sửa thông tin buổi chạy nhận diện từ ảnh trước khi lưu.
- **Sửa luồng đặt lại mật khẩu** và cải thiện thao tác nhập liệu trong HLV AI.

## Dùng thử

- Tải `runny-ai-web-v0.2.0-alpha.zip`, giải nén và phục vụ thư mục chứa `index.html` qua HTTPS hoặc localhost. Nếu triển khai trên tên miền riêng, thêm URL chuyển hướng tương ứng trong **Supabase Dashboard → Authentication → URL Configuration**.
- Để ghi và lưu buổi chạy với backend tự quản lý, áp dụng các migration còn thiếu theo thứ tự. Hướng dẫn ghi GPS có các bước kiểm tra migration trên Supabase Dashboard. [Hướng dẫn ghi buổi chạy GPS](https://github.com/k4spi4n/runny-ai/blob/v0.2.0-alpha/docs/outdoor-run-recording.md)
- Bản thử nghiệm này cung cấp mã nguồn và bản dựng web. Bản cài Android hoặc iOS cần được build và ký riêng.

[Toàn bộ thay đổi từ v0.1.0](https://github.com/k4spi4n/runny-ai/compare/v0.1.0...v0.2.0-alpha)
