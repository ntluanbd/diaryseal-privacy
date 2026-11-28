[English](./)

# DiarySeal: Nhật ký riêng tư — Chính sách quyền riêng tư

Ngày hiệu lực: 2026-11-28
Nhà phát triển: nhà phát triển DiarySeal, như hiển thị trên trang Google Play của ứng dụng
Liên hệ: địa chỉ email nhà phát triển ghi trên trang Google Play của DiarySeal

DiarySeal là nhật ký ngoại tuyến. Ứng dụng không có quyền truy cập internet, không có tài khoản, quảng cáo, phân tích hay báo cáo sự cố. Nhà phát triển không nhận bất kỳ dữ liệu nhật ký nào của bạn.

## Dữ liệu ứng dụng lưu trên thiết bị

| Dữ liệu | Mục đích |
|---|---|
| Mã, nội dung và thời gian bài viết (entry ID, text and timestamps) | Hiển thị, chỉnh sửa và sắp xếp bài viết. Lưu trong cơ sở dữ liệu mã hóa trên thiết bị. |
| Ảnh gốc bạn chọn, siêu dữ liệu kèm ảnh và liên kết với bài viết (selected original image bytes, embedded metadata and attachment association) | Giữ ảnh cùng bài viết. Lưu mã hóa trên thiết bị. |
| Dữ liệu xác minh PIN, khóa gắn với thiết bị, cài đặt khóa và kết quả sinh trắc học | Bảo vệ quyền truy cập nhật ký. Khóa nằm trong Android Keystore. DiarySeal không bao giờ nhận dữ liệu vân tay hay khuôn mặt. |
| Mật khẩu backup | Mã hóa hoặc mở bản backup. Chỉ giữ trong bộ nhớ khi thao tác đang chạy, không bao giờ được lưu. |
| Lịch sử thao tác trên thiết bị, tên và thời điểm backup thành công gần nhất | Cho bạn biết lần backup gần nhất trên thiết bị này. |
| Tệp tạm, dữ liệu nhập đang xử lý và tùy chọn cục bộ | Hoàn tất backup, khôi phục hoặc xuất và ghi nhớ cài đặt hiển thị. Tệp tạm bị xóa sau đó. |

## Dữ liệu rời khỏi thiết bị

Dữ liệu chỉ rời khỏi thiết bị khi bạn tạo bản backup hoặc bản xuất và tự chọn nơi lưu. Trình chọn tệp của Android chuyển tệp tới nơi bạn chọn, ví dụ một thư mục trên điện thoại hoặc ứng dụng lưu trữ đám mây như Google Drive. Bản thân DiarySeal không gửi gì qua mạng.

| Dữ liệu | Gửi tới | Mục đích | Mã hóa khi truyền |
|---|---|---|---|
| Siêu dữ liệu định dạng backup và nội dung đã mã hóa (backup format metadata and encrypted payload) | Nơi lưu bạn chọn | Cho phép khôi phục nhật ký sau này hoặc trên thiết bị khác | Nội dung backup được mã hóa bằng mật khẩu của bạn trước khi rời DiarySeal. Việc truyền do nhà cung cấp lưu trữ đảm nhận. |
| Mã, nội dung và thời gian bài viết (entry ID, text and timestamps) | Trong bản backup mã hóa hoặc bản xuất dạng đọc được, tại nơi bạn chọn | Giữ một bản sao do bạn kiểm soát | Được mã hóa trong backup. Bản xuất dạng đọc được không được DiarySeal mã hóa. |
| Ảnh gốc bạn chọn, siêu dữ liệu kèm ảnh và liên kết với bài viết (selected original image bytes, embedded metadata and attachment association) | Trong bản backup hoặc bản xuất tại nơi bạn chọn | Giữ ảnh cùng bài viết | Như trên. Ảnh gốc có thể chứa siêu dữ liệu như ngày chụp hoặc vị trí. |
| Tệp xuất dạng đọc được (readable export archive) | Nơi bạn chọn, hoặc nơi bạn chuyển tệp tới sau đó | Trao cho bạn nhật ký ở định dạng mở | Không được DiarySeal mã hóa. Ai mở được tệp đều đọc được nội dung. |

Nếu bạn lưu vào ứng dụng lưu trữ đám mây, chính sách quyền riêng tư của nhà cung cấp đó áp dụng cho tệp đã lưu. DiarySeal không bao giờ nhận tài khoản hay mật khẩu của nhà cung cấp.

## Dịch vụ bên thứ ba

Không có. DiarySeal không chứa SDK phân tích, quảng cáo, báo cáo sự cố hay đăng nhập của bên thứ ba.

## Lưu giữ và xóa dữ liệu

Nhật ký ở trên thiết bị cho tới khi bạn xóa bài viết, xóa dữ liệu ứng dụng trong cài đặt Android hoặc gỡ ứng dụng. Gỡ ứng dụng sẽ xóa nhật ký mã hóa và các khóa của nó. Bản backup và bản xuất bạn đã lưu ở nơi khác vẫn còn đó cho tới khi bạn tự xóa. Nhà phát triển không giữ bản sao nào của dữ liệu, nên không có gì để nhà phát triển xóa. Mọi thắc mắc xin gửi tới email trên trang Google Play.

## Trẻ em

DiarySeal không hướng tới trẻ em dưới 13 tuổi.

## Thay đổi

Chúng tôi sẽ cập nhật trang này khi cách ứng dụng dùng dữ liệu thay đổi; ngày hiệu lực ở trên cho biết phiên bản mới nhất.
