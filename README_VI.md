# StudyNote — ứng dụng học tập offline

Đây là mã nguồn Flutter khởi đầu cho Android và iOS. Ứng dụng không yêu cầu tài khoản.
Dữ liệu môn học, ghi chú và công việc được lưu cục bộ bằng `shared_preferences`.

## Có gì trong bản đầu tiên?
- Trang tổng quan tiến độ
- Thêm/xóa môn học
- Tạo, sửa, xóa ghi chú theo môn
- Thêm công việc, chọn ngày/giờ và bật nhắc nhở
- Đánh dấu công việc đã hoàn thành
- Thống kê số công việc, số đã hoàn thành và ghi chú

## Cần chuẩn bị
- Flutter SDK (stable)
- Android Studio để build Android
- macOS + Xcode để build/cài lên iPhone (Apple yêu cầu Xcode cho bản iOS)

## Chạy thử
Mở Terminal trong thư mục dự án rồi chạy:

```bash
flutter create .
flutter pub get
flutter run
```

Nếu lệnh `flutter create .` hỏi ghi đè file, giữ nguyên `lib/main.dart`, `pubspec.yaml` và `android/app/src/main/AndroidManifest.xml`.

## Build
Android APK:
```bash
flutter build apk --release
```

iOS (chạy trên macOS có Xcode):
```bash
flutter build ios --release
```

## Lưu ý về thông báo
- Android 13 trở lên cần người dùng cấp quyền thông báo.
- iPhone cần cấp quyền thông báo khi hệ điều hành hỏi.
- Bản mẫu đặt múi giờ mặc định `Asia/Ho_Chi_Minh`. Nếu phát hành ở quốc gia khác, chỉnh trong `lib/main.dart`.
- Một số thiết bị Android có thể trì hoãn thông báo do chế độ tiết kiệm pin.
- Bản đầu dùng lưu trữ cục bộ, vì vậy dữ liệu không tự đồng bộ giữa điện thoại Android và iPhone. Nên bổ sung chức năng sao lưu/xuất dữ liệu trước khi dùng làm kho lưu trữ duy nhất lâu dài.

## Ghi chú phát triển
Đây là bộ mã nguồn MVP, chưa phải file APK/IPA đã ký và cài đặt sẵn. Muốn tạo bản iOS cần máy Mac/Xcode; để phát hành lên App Store cần tài khoản Apple Developer.
