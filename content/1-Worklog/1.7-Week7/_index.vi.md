---

title: "Worklog Tuần 7"
date: 2026-08-03
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
----------------------

### Thời gian:

**Từ ngày 03/08/2026 đến ngày 07/08/2026**

### Mục tiêu tuần 7:

* Đánh giá tính ổn định của hệ thống Live Auction sau khi được triển khai trên AWS.
* Xác minh hoạt động liên kết giữa giao diện người dùng và các thành phần backend.
* Kiểm tra các quy trình liên quan đến tài khoản, xác thực và quyền truy cập.
* Đánh giá khả năng vận hành của chức năng đấu giá và cơ chế đồng bộ dữ liệu theo thời gian thực.
* Ghi nhận, phân tích và xử lý những vấn đề phát sinh trong quá trình kiểm thử.
* Rà soát lại Infrastructure, IAM Policy và cấu hình các tài nguyên AWS.
* Thực hiện kiểm tra tổng thể trước giai đoạn hoàn thiện dự án.

### Các công việc đã thực hiện:

| Thứ     | Ngày       | Nội dung thực hiện                                                                                                                                             | Tài liệu tham khảo                                                                                                       |
| ------- | ---------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| Thứ Hai | 03/08/2026 | Xây dựng bộ test case cho hệ thống, kiểm tra giao diện, các đường dẫn điều hướng và khả năng phân phối frontend thông qua Amazon CloudFront.                   | Tài liệu kiểm thử của nhóm                                                                                               |
| Thứ Ba  | 04/08/2026 | Đánh giá toàn bộ quy trình tài khoản từ đăng ký, xác nhận, đăng nhập đến phân quyền bằng Amazon Cognito; đồng thời rà soát quyền của các IAM Role.             | [Amazon Cognito User Pools](https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-user-pools.html)           |
| Thứ Tư  | 05/08/2026 | Kiểm tra các REST API và Lambda functions, tập trung vào nghiệp vụ sản phẩm, phiên đấu giá, validation dữ liệu và kết quả ghi nhận trong DynamoDB.             | [AWS Lambda Testing](https://docs.aws.amazon.com/lambda/latest/dg/testing-guide.html)                                    |
| Thứ Năm | 06/08/2026 | Thử nghiệm cơ chế WebSocket và quá trình gửi bid theo thời gian thực, đồng thời kiểm tra việc xếp hàng và xử lý tuần tự các yêu cầu thông qua Amazon SQS FIFO. | [API Gateway WebSocket APIs](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-websocket-api.html) |
| Thứ Sáu | 07/08/2026 | Sửa các vấn đề được phát hiện, rà soát lại cấu hình Terraform, chạy thử toàn bộ quy trình nghiệp vụ và đánh giá tình trạng hoàn thiện của dự án.               | Mã nguồn và tài liệu triển khai của nhóm                                                                                 |

### Kết quả đạt được tuần 7:

* Hoàn thành bộ **test case** phục vụ việc đánh giá các chức năng của hệ thống.
* Xác nhận frontend có thể được truy cập và phân phối ổn định thông qua **Amazon CloudFront**.
* Kiểm tra thành công các quy trình liên quan đến tài khoản:

  * Tạo tài khoản mới.
  * Xác nhận tài khoản.
  * Đăng nhập và đăng xuất.
  * Thực hiện khôi phục mật khẩu.
  * Kiểm tra quyền đối với các chức năng yêu cầu xác thực.
* Đánh giá các nghiệp vụ chính của nền tảng:

  * Truy xuất danh sách sản phẩm.
  * Xem nội dung chi tiết của sản phẩm.
  * Thêm và cập nhật thông tin sản phẩm.
  * Khởi tạo và điều hành phiên đấu giá.
  * Tham gia một phiên đấu giá.
  * Gửi bid và kiểm tra kết quả xử lý.
  * Theo dõi trạng thái và lịch sử các lượt đặt giá.
* Xác minh sự tương tác giữa các thành phần trong kiến trúc:

  * **Frontend ↔ Amazon Cognito**
  * **Frontend ↔ Amazon API Gateway**
  * **API Gateway ↔ AWS Lambda**
  * **AWS Lambda ↔ Amazon DynamoDB**
  * **AWS Lambda ↔ Amazon SQS FIFO**
  * **API Gateway WebSocket ↔ Client connections**
* Xác nhận cơ chế cập nhật thông tin phiên đấu giá theo thời gian thực hoạt động theo thiết kế.
* Kiểm tra quá trình đưa yêu cầu đặt giá vào **SQS FIFO** và xử lý theo thứ tự.
* Phát hiện và xử lý một số vấn đề trong quá trình tích hợp, bao gồm:

  * Cấu hình sai hoặc thiếu environment variables.
  * Vấn đề CORS giữa frontend và API.
  * Thiếu hoặc sai quyền truy cập giữa các dịch vụ AWS.
  * Validation và xử lý dữ liệu chưa chính xác trong Lambda.
  * WebSocket bị ngắt kết nối hoặc không duy trì được phiên kết nối.
  * Trạng thái hiển thị trên frontend chưa được đồng bộ chính xác.
  * Một số cấu hình Infrastructure trong Terraform chưa phù hợp.
* Rà soát các **IAM Policy** và điều chỉnh quyền theo nguyên tắc **least privilege**.
* Kiểm tra trạng thái tài nguyên và theo dõi log để xác định các vấn đề trong quá trình vận hành.
* Hoàn thành quá trình chạy thử toàn bộ luồng chính, từ đăng nhập, truy cập hệ thống đến tham gia phiên và thực hiện đặt giá.
* Xác định các hạng mục cuối cùng cần xử lý và hoàn thiện trong **tuần 8**.
