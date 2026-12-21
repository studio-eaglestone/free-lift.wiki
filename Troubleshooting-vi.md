# Khắc phục sự cố

**Ngôn ngữ:** [English](https://github.com/studio-eaglestone/free-lift/wiki/Troubleshooting) · [한국어](https://github.com/studio-eaglestone/free-lift/wiki/Troubleshooting-ko) · Tiếng Việt · [日本語](https://github.com/studio-eaglestone/free-lift/wiki/Troubleshooting-ja) · [हिन्दी](https://github.com/studio-eaglestone/free-lift/wiki/Troubleshooting-hi) · [தமிழ்](https://github.com/studio-eaglestone/free-lift/wiki/Troubleshooting-ta) · [ไทย](https://github.com/studio-eaglestone/free-lift/wiki/Troubleshooting-th)

## "Ứng dụng không được cài đặt vì gói xung đột với một gói hiện có"

Lỗi này có nghĩa là ứng dụng FreeLift đã cài và tệp APK vừa tải dùng khóa ký khác nhau. Lỗi thường xảy ra khi điện thoại đang cài một bản debug cũ. Các bản APK phát hành dùng cùng khóa ký cho mọi phiên bản, nên bản phát hành cập nhật lên nhau bình thường.

1. Mở ứng dụng FreeLift đã cài và xuất bản sao lưu JSON (**Cài đặt > Sao lưu > Xuất JSON**).
2. Gỡ ứng dụng FreeLift cũ. Gỡ ứng dụng sẽ xóa dữ liệu trên máy, nên hãy xuất bản sao lưu trước.
3. Tải `FreeLift-v<version>.apk` mới nhất từ [GitHub Releases](https://github.com/studio-eaglestone/free-lift/releases/latest) và cài đặt.
4. Mở FreeLift. Trên màn hình chào mừng, nhấn **Bỏ qua và bắt đầu ngay**. Mở **Cài đặt > Sao lưu > Nhập lịch sử** và chọn tệp sao lưu. Lịch sử tập, chương trình tự tạo, ngôn ngữ, đơn vị tạ, thời gian nghỉ mặc định, hiển thị khởi động, công tắc phản hồi buổi tập, quy tắc chu kỳ hồi phục và thất bại, mức tăng mỗi buổi, mức tăng từng bài tập và nhắc tập được khôi phục. Gói ngôn ngữ đã tải không có trong bản sao lưu; nếu gói ngôn ngữ đã lưu chưa được cài, ứng dụng sẽ theo ngôn ngữ hệ thống. Bản sao lưu từ phiên bản cũ không có cài đặt, nên khi nhập sẽ giữ cài đặt hiện tại.

Bản debug dùng ID ứng dụng `com.studioeaglestone.freelift.debug`, tên ứng dụng `FreeLift Debug` và hậu tố phiên bản `-debug`. Bản debug cài như ứng dụng riêng và không chặn cập nhật bản phát hành.

## Sự cố cài đặt khác

Nếu Android chặn cài đặt hoặc bạn gặp sự cố cài đặt khác, hãy xem [Cài đặt](https://github.com/studio-eaglestone/free-lift/wiki/Install-vi) hoặc [Câu hỏi thường gặp](https://github.com/studio-eaglestone/free-lift/wiki/FAQ-vi).

---

[Quay lại Trang chính](https://github.com/studio-eaglestone/free-lift/wiki/Home-vi)
