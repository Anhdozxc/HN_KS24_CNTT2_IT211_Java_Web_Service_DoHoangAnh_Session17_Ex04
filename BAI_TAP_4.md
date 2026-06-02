ĐỀ BÀI: BÀI TẬP 4

Phân tích - Đánh giá chiến lược: Xác thực trong hệ thống Blockchain Explorer

Phần 1 - Phân tích logic

Tổng quan ngắn: Hệ thống Blockchain Explorer phục vụ người dùng xem giao dịch, theo dõi ví công khai; người dùng đã đăng
ký có tính năng nâng cao như theo dõi ví và tạo cảnh báo. Yêu cầu: khả năng mở rộng cao, hoạt động hiệu quả qua API,
tương thích đa nền tảng và môi trường microservices.

So sánh chung (Session-based vs JWT):

- Session-based (stateful): Server giữ trạng thái phiên (session id) thường lưu trong bộ nhớ hoặc store (Redis, DB).
  Thích hợp cho ứng dụng truyền thống, dễ thu hồi quyền khi logout.
- JWT (stateless): Token chứa thông tin (claims) được ký, gửi kèm mỗi yêu cầu. Server không cần lưu trạng thái cho mỗi
  phiên, dễ scale ngang và tích hợp microservices.

Phân tích theo yêu cầu nghiệp vụ:

- Scalability: JWT có lợi thế vì không cần lookup session trên server trung tâm; session-based cần store phân phối (
  Redis) để scale, gây thêm độ trễ và chi phí vận hành.
- Cross-device & API: JWT phù hợp cho mobile/web và gọi API giữa microservices vì token mang chứng thực; session-based
  phụ thuộc cookie (vấn đề CORS trên mobile/HTTP clients), cần cơ chế share session store.
- Microservices: JWT giúp xác thực giữa dịch vụ vì token tự mang thông tin; session-based cần quay về authentication
  service để kiểm tra session hoặc share store.
- Bảo mật & Thu hồi quyền: Session-based dễ thu hồi (invalidate session trên server). JWT khó thu hồi trước khi hết hạn
  trừ khi dùng danh sách đen (blacklist) hoặc token ngắn hạn + refresh token.

Phần 2 - Báo cáo (300–500 từ)

Xin chào,

Tóm tắt phân tích và đề xuất:

Trong bối cảnh Blockchain Explorer yêu cầu khả năng mở rộng lớn, tương tác nhiều API và kiến trúc microservices, tôi đề
xuất sử dụng JWT làm phương pháp xác thực chính, kèm theo một số biện pháp bổ trợ để khắc phục nhược điểm của JWT.

Ưu điểm chính của JWT trong ngữ cảnh này:

1) Khả năng mở rộng: JWT là stateless, không cần tra cứu session trên server cho mỗi yêu cầu, giúp giảm tắc nghẽn và dễ
   scale ngang khi có hàng triệu người dùng.
2) Tương thích microservices và đa nền tảng: Token mang claims cho phép các microservice xác thực nhanh mà không phụ
   thuộc vào một session store chung; phù hợp cho mobile và API.

Nhược điểm và cách xử lý:

1) Thu hồi quyền khó khăn: JWT không thể bị invalidate trung tâm trước khi hết hạn. Giải pháp thực tế: dùng access token
   ngắn hạn (ví dụ 5–15 phút) và refresh token có trạng thái (lưu ở server/DB) để thu hồi khi cần.
2) Rủi ro nếu token bị lộ: cần dùng HTTPS bắt buộc, lưu token an toàn (mobile: secure storage), và áp dụng
   refresh/rotate token.

Ưu/nhược điểm của Session-based trong ngữ cảnh này:
Ưu: dễ thu hồi (invalidate session), an toàn khi cookie HttpOnly + SameSite; triển khai đơn giản cho ứng dụng web truyền
thống.
Nhược: khó scale không có session store phân phối (cần Redis/DB), gây thêm độ trễ; gặp khó khăn khi tích hợp
microservices và mobile API (cookie-based limitations).

Kết luận: Chọn JWT kết hợp chiến lược token ngắn hạn + refresh token có trạng thái (hoặc blacklist token khi cần) và
dùng HTTPS + cơ chế bảo vệ token. Nếu hệ thống cần kiểm soát thu hồi ngay lập tức cho một số người dùng, bổ sung
Redis/DB cho refresh token hoặc danh sách đen sẽ giải quyết được hạn chế của JWT. Ngoài ra, JWT giúp giảm sự phụ thuộc
vào trạng thái phía server, từ đó cải thiện khả năng triển khai trên môi trường cloud và container hóa. Điều này đặc
biệt phù hợp với hệ thống Blockchain Explorer khi số lượng truy cập có thể tăng nhanh theo thời gian và cần mở rộng linh
hoạt.

Tài khoản DB (nếu cần thực nghiệm): MySQL user=root password=123456

-- Hết --

