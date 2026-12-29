# Mimi Agent

Trợ lý điều khiển máy Windows của bạn: mở ứng dụng, lướt web, bấm chuột và gõ phím theo yêu cầu. Nhắn hoặc nói một câu, máy tự làm.

**[Tải bản mới nhất](https://github.com/vuminhduc07062003/mimi-agent/releases/latest)** (file có đuôi `cai-dat.zip`, khoảng 73 MB)

## Cần có

- Windows 10 hoặc 11, 64-bit. Không cần cài Python, không cần quyền quản trị.
- Một mô hình AI của riêng bạn. Cách miễn phí là Gemini, xem bước 5.

## Cài đặt

1. Mở [trang tải](https://github.com/vuminhduc07062003/mimi-agent/releases/latest), ở phần **Assets** bấm vào file có đuôi `cai-dat.zip`. File `mimi-ban-moi.txt` là để Mimi tự kiểm tra bản mới, không cần tải.
2. Bấm chuột phải vào file zip, chọn **Extract All** để giải nén. Đừng mở thẳng trong file zip.
3. Mở thư mục vừa giải nén, bấm đúp **`cai-dat.cmd`** và đợi khoảng một phút.
4. Mimi hiện ra ở giữa mép trên màn hình. Bấm vào nó, rồi bấm bánh răng.
5. Chọn **Gemini**, vào [aistudio.google.com/apikey](https://aistudio.google.com/apikey) tạo key miễn phí rồi dán vào. Bộ cài không kèm key hay tài khoản nào.
6. Nhắn thử: *"mở Notepad rồi gõ lời chào"*.

## Windows hiện cảnh báo khi mở?

Mimi chưa có chứng chỉ ký của Windows, nên Windows chưa nhận ra người phát hành và có thể hiện cảnh báo. Chỉ cài khi bạn tải đúng từ trang này.

Nếu Windows chặn hẳn, không cho chạy, thì hiện chưa cài được trên máy đó. Đừng tắt lớp bảo vệ của Windows chỉ để cài Mimi.

## Cập nhật

Mimi tự kiểm tra và tự cập nhật lúc bạn không dùng máy. Key và cài đặt được giữ nguyên. Không thích thì tắt **Tự cập nhật** trong Cài đặt, ở đó cũng ghi số bản đang dùng.

Bản trước 1.1.0 chưa có phần này, cần tải về cài đè một lần.

## Nên biết trước khi dùng

- **Mimi gửi ảnh màn hình cho mô hình AI bạn chọn** khi làm việc. Hãy đóng những thứ riêng tư trước. Với gói miễn phí của Gemini, Google có thể dùng nội dung bạn gửi để cải thiện sản phẩm.
- **Mimi có thể làm sai.** Hãy để ý khi nhờ việc quan trọng như gửi tin, đăng bài hay mua hàng.
- **Muốn đổi ý:** bấm vào viên thuốc rồi nhắn thêm.
- **Muốn dừng ngay:** <kbd>Ctrl</kbd> <kbd>Alt</kbd> <kbd>Q</kbd>.
- Lệnh hệ thống đụng tới file, thông tin riêng hoặc làm thay đổi máy thì Mimi luôn hỏi trước.

## Gỡ cài đặt

Vào **Settings > Apps > Installed apps > Mimi Agent > Uninstall**. Bộ gỡ sẽ hỏi bạn có muốn xoá luôn key và cài đặt đã lưu không.
