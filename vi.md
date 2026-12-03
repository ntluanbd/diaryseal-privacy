[English](./)

# DiarySeal: Nhật ký riêng tư — Chính sách quyền riêng tư

Ngày hiệu lực: 2026-12-03
Nhà phát triển: nhà phát triển DiarySeal, như hiển thị trên trang Google Play của ứng dụng
Liên hệ: 88luan@gmail.com

DiarySeal lưu nhật ký trên thiết bị của bạn. Nhà phát triển không nhận bài viết hay tệp đính kèm. DiarySeal không có tài khoản riêng, quảng cáo hay SDK phân tích hoặc báo cáo sự cố riêng. Các phiên bản có DiarySeal Pro sử dụng dịch vụ thuê bao được mô tả bên dưới.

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

Tệp nhật ký chỉ rời thiết bị khi bạn tạo bản sao lưu hoặc bản xuất và tự chọn nơi lưu. Trình chọn tệp của Android chuyển tệp tới nơi bạn chọn, ví dụ một thư mục trên điện thoại hoặc ứng dụng lưu trữ đám mây như Google Drive.

| Dữ liệu | Gửi tới | Mục đích | Mã hóa khi truyền |
|---|---|---|---|
| Siêu dữ liệu định dạng backup và nội dung đã mã hóa (backup format metadata and encrypted payload) | Nơi lưu bạn chọn | Cho phép khôi phục nhật ký sau này hoặc trên thiết bị khác | Nội dung backup được mã hóa bằng mật khẩu của bạn trước khi rời DiarySeal. Việc truyền do nhà cung cấp lưu trữ đảm nhận. |
| Mã, nội dung và thời gian bài viết (entry ID, text and timestamps) | Trong bản backup mã hóa hoặc bản xuất dạng đọc được, tại nơi bạn chọn | Giữ một bản sao do bạn kiểm soát | Được mã hóa trong backup. Bản xuất dạng đọc được không được DiarySeal mã hóa. |
| Ảnh gốc bạn chọn, siêu dữ liệu kèm ảnh và liên kết với bài viết (selected original image bytes, embedded metadata and attachment association) | Trong bản backup hoặc bản xuất tại nơi bạn chọn | Giữ ảnh cùng bài viết | Như trên. Ảnh gốc có thể chứa siêu dữ liệu như ngày chụp hoặc vị trí. |
| Cấu trúc định dạng, mã và tên thẻ, quan hệ giữa bài viết và thẻ (formatting structure, tag IDs and names, and entry-to-tag associations) | Nơi bạn chọn cho bản sao lưu hoặc bản xuất | Giữ định dạng và cách sắp xếp | Bản sao lưu được mã hóa. DiarySeal không mã hóa bản xuất dạng đọc được. |
| Mã ảnh theo thứ tự, vị trí, liên kết, siêu dữ liệu và ảnh gốc (ordered photo IDs, positions, association, metadata and original bytes) | Nơi bạn chọn cho bản sao lưu hoặc bản xuất | Giữ ảnh gốc và thứ tự trong bộ sưu tập | Bản sao lưu được mã hóa. DiarySeal không mã hóa bản xuất dạng đọc được. |
| Tệp xuất dạng đọc được (readable export archive) | Nơi bạn chọn, hoặc nơi bạn chuyển tệp tới sau đó | Trao cho bạn nhật ký ở định dạng mở | Không được DiarySeal mã hóa. Ai mở được tệp đều đọc được nội dung. |

Nếu bạn lưu vào ứng dụng lưu trữ đám mây, chính sách quyền riêng tư của nhà cung cấp đó áp dụng cho tệp đã lưu. DiarySeal không bao giờ nhận tài khoản hay mật khẩu của nhà cung cấp.

## Dịch vụ bên thứ ba

Các phiên bản có Pro dùng Google Play Billing để hiển thị ưu đãi, thanh toán, gia hạn, hủy và khôi phục giao dịch. Google Play xử lý thông tin thanh toán. DiarySeal không nhận thông tin thẻ.

Mã sản phẩm, gói cơ bản và ưu đãi trên Play, token giao dịch, trạng thái và lịch sử giao dịch (Play product, base plan and offer identifiers, purchase token, status and purchase history) được dùng để hiển thị ưu đãi, xác minh hoặc khôi phục quyền truy cập và xác nhận giao dịch. DiarySeal gửi token giao dịch, thông tin sản phẩm liên quan, mã bản cài đặt, khóa công khai và yêu cầu có chữ ký cho dịch vụ xác minh qua HTTPS. Khóa riêng vẫn nằm trong Android Keystore. Dịch vụ đối chiếu giao dịch với Google Play, vận hành thuê bao và ngăn lạm dụng. Dịch vụ không nhận nhật ký, bản sao lưu, PIN hay dữ liệu sinh trắc học.

Thư viện Google Play Billing gửi thông tin về thao tác API, kết quả và sự kiện chẩn đoán tới Google. Dữ liệu có thể gồm thời gian sự kiện, phiên bản ứng dụng và hệ điều hành, thông tin cấu hình thiết bị, ngôn ngữ, khu vực, mạng và nhà mạng. Khi ứng dụng trở lại màn hình, thư viện có thể kiểm tra giao dịch kể cả khi bạn đang dùng Free. Google xử lý dữ liệu SDK theo chính sách của mình.

Google Cloud Run, Firestore và Cloud Logging lưu trữ và vận hành dịch vụ xác minh. Nhật ký yêu cầu có thể chứa địa chỉ IP, thông tin trình khách, đường dẫn, trạng thái và thời gian xử lý. Dữ liệu giao dịch và bản cài đặt nằm trong nội dung yêu cầu đã mã hóa và không được ghi vào nhật ký ứng dụng. Theo cấu hình hiện tại, nhật ký yêu cầu Cloud Run thông thường được giữ 30 ngày.

## Lưu giữ và xóa dữ liệu

Nhật ký ở trên thiết bị cho tới khi bạn xóa bài viết, xóa dữ liệu ứng dụng trong cài đặt Android hoặc gỡ ứng dụng. Gỡ ứng dụng sẽ xóa nhật ký mã hóa và các khóa của nó. Bản backup và bản xuất bạn đã lưu ở nơi khác vẫn còn đó cho tới khi bạn tự xóa. Nhà phát triển không giữ bản sao nhật ký của bạn.

Với phiên bản có Pro, dịch vụ xác minh giữ đăng ký bản cài đặt trong khi bản cài đặt còn được sử dụng. Token giao dịch được mã hóa trong lúc chờ xác nhận và được xóa khi việc xác nhận hoàn tất hoặc hết hạn. Bản ghi xác nhận dạng băm có khóa có thể được giữ tối đa 30 ngày sau khi hoàn tất. Bản ghi dùng để nhận biết thuê bao bị thu hồi có thể được giữ tối đa 400 ngày.

Để yêu cầu xóa dữ liệu xác minh mà nhà phát triển đang giữ:

1. Gửi email tới 88luan@gmail.com với tiêu đề **DiarySeal data deletion**. Cho biết bạn muốn xóa đăng ký bản cài đặt, bản ghi xác minh giao dịch hay cả hai.
2. Để xóa đăng ký, mở **Cài đặt > DiarySeal Pro > Hỗ trợ dữ liệu giao dịch** rồi cung cấp mã bản cài đặt hiển thị. Để xóa bản ghi xác minh giao dịch, cung cấp mã đơn tương ứng trên biên nhận Google Play.
3. Bộ phận hỗ trợ sẽ gửi mã kiểm chứng dùng một lần. Nhập mã trong **Hỗ trợ dữ liệu giao dịch**, bấm nút xác minh tương ứng rồi gửi lại bằng chứng do ứng dụng tạo. Không gửi token giao dịch, nhật ký, PIN hay mật khẩu.

Xóa đăng ký sẽ xóa đăng ký và các mã xác minh liên quan. Xóa dữ liệu giao dịch sẽ xóa bản ghi tương ứng của dịch vụ xác minh. Nếu giao dịch còn chờ xác nhận, việc lưu giữ sẽ tuân theo thời hạn xác nhận. Dịch vụ giữ một dấu tạm thời để các yêu cầu đang xử lý không tạo lại dữ liệu vừa xóa. Nhật ký hạ tầng hết hạn theo quy định lưu giữ riêng. Google Play quản lý thuê bao và bản ghi giao dịch trên Play. Khi bạn khôi phục một giao dịch đủ điều kiện, DiarySeal có thể tạo bản ghi xác minh mới.

## Trẻ em

DiarySeal không hướng tới trẻ em dưới 13 tuổi.

## Thay đổi

Chúng tôi sẽ cập nhật trang này khi cách ứng dụng dùng dữ liệu thay đổi; ngày hiệu lực ở trên cho biết phiên bản mới nhất.
