---

title: "Worklog Tuần 5"
date: 2026-07-20
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
----------------------

### Thời gian:

**Từ ngày 20/07/2026 đến ngày 24/07/2026**

### Mục tiêu tuần 5:

* Khởi động giai đoạn xây dựng các thành phần chính của nền tảng Live Auction.
* Thiết lập nền tảng frontend và backend cho dự án.
* Triển khai các API và xử lý nghiệp vụ cơ bản của hệ thống.
* Xây dựng mô hình dữ liệu cho người dùng, sản phẩm, phiên đấu giá và các giao dịch đặt giá.
* Đánh giá khả năng kết nối ứng dụng với các dịch vụ AWS đã lựa chọn.
* Duy trì việc đồng bộ mã nguồn và phối hợp phát triển giữa các thành viên trong nhóm.

### Các công việc đã thực hiện:

| Thứ     | Ngày       | Nội dung thực hiện                                                                                                                                            | Tài liệu tham khảo                                                                                                  |
| ------- | ---------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------- |
| Thứ Hai | 20/07/2026 | Thiết lập cấu trúc project, thống nhất coding convention, phân chia module cho từng thành viên và chuẩn bị môi trường phát triển cho frontend và backend.     | Tài liệu kỹ thuật của nhóm                                                                                          |
| Thứ Ba  | 21/07/2026 | Xây dựng các thành phần giao diện bằng React/Vite, tập trung vào màn hình xác thực, danh sách sản phẩm, trang chi tiết và khu vực hiển thị các phiên đấu giá. | [React Documentation](https://react.dev/learn)                                                                      |
| Thứ Tư  | 22/07/2026 | Xây dựng các endpoint và nghiệp vụ backend liên quan đến tài khoản, sản phẩm và phiên đấu giá; đồng thời kiểm tra request, dữ liệu đầu vào và kết quả trả về. | [FastAPI Documentation](https://fastapi.tiangolo.com/tutorial/)                                                     |
| Thứ Năm | 23/07/2026 | Phân tích và xây dựng mô hình dữ liệu cho các đối tượng chính của hệ thống, đồng thời tìm hiểu cách tổ chức dữ liệu phù hợp với Amazon DynamoDB.              | [Amazon DynamoDB Documentation](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Introduction.html) |
| Thứ Sáu | 24/07/2026 | Kết nối những phần đã phát triển, kiểm tra toàn bộ luồng xử lý giữa frontend và backend, ghi nhận lỗi và lập danh sách các hạng mục cần tiếp tục phát triển.  | Mã nguồn và tài liệu kiểm thử của nhóm                                                                              |

### Kết quả đạt được tuần 5:

* Hoàn thiện bộ khung mã nguồn ban đầu cho dự án **Live Auction**.
* Thiết lập được cách thức làm việc chung và quy trình phối hợp, tích hợp code giữa các thành viên.
* Phát triển được phiên bản ban đầu của các giao diện chức năng:

  * Đăng ký và xác thực tài khoản.
  * Xem danh sách sản phẩm.
  * Xem thông tin chi tiết của sản phẩm.
  * Theo dõi các phiên đấu giá đang có.
  * Thêm và quản lý sản phẩm phục vụ đấu giá.
  * Theo dõi trạng thái của từng phiên đấu giá.
* Xây dựng các API nền tảng cho:

  * Quản lý tài khoản người dùng.
  * Quản lý sản phẩm.
  * Quản lý phiên đấu giá.
  * Tiếp nhận dữ liệu từ các yêu cầu đặt giá.
  * Lấy thông tin lịch sử giao dịch đặt giá.
* Xác định các nhóm dữ liệu quan trọng cần quản lý:

  * Thông tin tài khoản.
  * Dữ liệu sản phẩm.
  * Thông tin phiên đấu giá.
  * Trạng thái và thời gian hoạt động của phiên.
  * Lịch sử cùng giá trị các lần đặt giá.
* Thiết lập kết nối ban đầu giữa frontend và backend thông qua hệ thống API.
* Kiểm tra được các luồng xử lý cơ bản và xác định những điểm cần điều chỉnh trong quá trình tích hợp.
* Tìm hiểu phương án triển khai các nghiệp vụ backend trên **AWS Lambda**.
* Nghiên cứu mô hình lưu trữ và truy xuất dữ liệu có yêu cầu cập nhật nhanh bằng **Amazon DynamoDB**.
* Xác định **API Gateway WebSocket** là thành phần cần thiết cho việc truyền tải các thay đổi của phiên đấu giá theo thời gian thực.
* Tổng hợp các lỗi phát hiện được và xây dựng danh sách công việc cần tiếp tục xử lý trong tuần kế tiếp.
