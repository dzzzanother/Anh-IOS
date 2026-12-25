ỨNG DỤNG ẢNH — PROJECT iOS DÙNG VỚI CODEMAGIC

Đây là project Xcode hoàn chỉnh ở mức khởi đầu, không phải IPA đã ký sẵn.

CHỨC NĂNG
- Khi người dùng mở ứng dụng, ứng dụng xin quyền camera và quyền thêm ảnh.
- Khi được cấp quyền, camera trước khởi động.
- Ứng dụng tự chụp một ảnh trong mỗi lần mở ứng dụng và lưu vào Photos.
- Ứng dụng hiển thị camera preview và thông báo camera đang hoạt động.
- iOS vẫn hiển thị chỉ báo quyền riêng tư của hệ thống. Không có chức năng chụp nền,
  giữ nguyên Home Screen hoặc che giấu hoạt động camera.

CÁCH BUILD TRÊN IPHONE BẰNG CLOUD
1. Tải và giải nén ZIP.
2. Tạo repository mới trên GitHub.
3. Đưa toàn bộ nội dung thư mục Anh_iOS_CloudBuild lên repository (để codemagic.yaml
   nằm ở thư mục gốc, cùng cấp với thư mục Anh).
4. Tạo tài khoản Codemagic và kết nối repository GitHub.
5. Trong Codemagic, mở Team settings > Integrations > App Store Connect và cấu hình
   Apple Developer API key theo hướng dẫn chính thức của Codemagic.
6. Mở codemagic.yaml và thay com.example.anhapp bằng Bundle ID riêng chưa được dùng.
   Cập nhật cùng giá trị ở cả hai vị trí.
7. Với kiểu ký Development trong file YAML, cấu hình provisioning profile/certificate
   Development và đăng ký UDID iPhone trên Apple Developer account. Tài khoản Apple
   Developer trả phí có thể cần cho ký và cài IPA theo cách này.
8. Chạy workflow “Anh - iOS IPA”. Tải IPA từ mục Artifacts nếu build thành công.

LƯU Ý QUAN TRỌNG
- YAML đang dùng ký Development để cài thử trên thiết bị đã đăng ký. Nếu muốn phân phối
  rộng hơn, cần chọn phương thức ký phù hợp như Ad Hoc hoặc App Store/TestFlight và
  cấu hình hồ sơ tương ứng.
- Không chia sẻ file .p12, private key, API key hoặc mật khẩu trong chat/GitHub.
- Chưa có Apple signing certificate/profile nên không thể tạo IPA cài được ngay ở đây.
- Cần kiểm thử trên iPhone thật. Nếu Codemagic báo lỗi Swift/Xcode hoặc signing, gửi
  nguyên văn log lỗi (che thông tin bí mật) để được hỗ trợ sửa.
