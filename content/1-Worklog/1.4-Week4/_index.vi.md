---

title: "Worklog Tuần 4"
date: 2026-07-13
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
----------------------

### Thời gian:

**Từ ngày 13/07/2026 đến ngày 17/07/2026**

### Mục tiêu tuần 4:

* Thống nhất chủ đề và giới hạn phạm vi của dự án nhóm.
* Khảo sát quy trình hoạt động của một hệ thống đấu giá trực tuyến.
* Xác định các nhóm người dùng và những chức năng cần thiết của nền tảng.
* Đánh giá các yêu cầu kỹ thuật liên quan đến việc xử lý dữ liệu đấu giá theo thời gian thực.
* Tìm hiểu và lựa chọn các dịch vụ AWS phù hợp với kiến trúc dự kiến.
* Xây dựng phương án kiến trúc, kế hoạch phát triển và phân công công việc cho nhóm.

### Các công việc đã thực hiện:

| Thứ     | Ngày       | Nội dung thực hiện                                                                                                                                                               | Tài liệu tham khảo                                                                                          |
| ------- | ---------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| Thứ Hai | 13/07/2026 | Trao đổi trong nhóm và thống nhất phát triển đề tài **Live Auction Platform on AWS**, đồng thời xác định định hướng, mục tiêu và phạm vi triển khai của hệ thống.                | Tài liệu yêu cầu đồ án                                                                                      |
| Thứ Ba  | 14/07/2026 | Khảo sát quy trình của một nền tảng đấu giá trực tuyến, phân tích vai trò của người dùng và liệt kê các chức năng cần thiết như tài khoản, sản phẩm, phiên đấu giá và đặt giá.   | Tài liệu phân tích yêu cầu của nhóm                                                                         |
| Thứ Tư  | 15/07/2026 | Xác định các yêu cầu kỹ thuật của hệ thống, tập trung vào việc đồng bộ giá đấu, xử lý nhiều yêu cầu đồng thời, duy trì thứ tự giao dịch và đáp ứng khả năng mở rộng.             | [AWS Architecture](https://aws.amazon.com/architecture/)                                                    |
| Thứ Năm | 16/07/2026 | Tìm hiểu các mô hình kiến trúc trên AWS và đánh giá khả năng sử dụng Amazon S3, CloudFront, Cognito, API Gateway, Lambda, DynamoDB và SQS FIFO cho từng thành phần của hệ thống. | [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html) |
| Thứ Sáu | 17/07/2026 | Hoàn thiện kiến trúc ở mức đề xuất, lựa chọn Terraform làm công cụ quản lý hạ tầng, phân chia nhiệm vụ cho từng thành viên và hoàn thành tài liệu định hướng dự án.              | [Terraform AWS Tutorial](https://developer.hashicorp.com/terraform/tutorials/aws-get-started)               |

### Kết quả đạt được tuần 4:

* Hoàn tất việc lựa chọn đề tài **Live Auction Platform on AWS** và thống nhất phạm vi triển khai ban đầu.
* Xây dựng được định hướng cho một nền tảng đấu giá trực tuyến với các khả năng chính:

  * Đăng ký và quản lý tài khoản người dùng.
  * Quản lý thông tin sản phẩm.
  * Tạo, điều hành và kết thúc các phiên đấu giá.
  * Tiếp nhận và xử lý các lượt trả giá.
  * Đồng bộ thông tin phiên đấu giá đến người dùng theo thời gian thực.
  * Hỗ trợ mở rộng hệ thống khi số lượng người dùng tăng.
* Nhận diện được các yêu cầu kỹ thuật quan trọng của bài toán:

  * Xử lý nhiều lượt đặt giá xảy ra gần như đồng thời.
  * Đảm bảo các yêu cầu được xử lý theo đúng trình tự.
  * Đồng bộ trạng thái phiên đấu giá với độ trễ thấp.
  * Kiểm soát quyền truy cập và bảo vệ dữ liệu của hệ thống.
  * Thiết kế hệ thống theo hướng có khả năng mở rộng và thuận tiện cho việc bảo trì.
* Hoàn thiện phiên bản đầu tiên của sơ đồ kiến trúc hệ thống.
* Xác định định hướng sử dụng các dịch vụ AWS cho từng thành phần:

  * **Amazon Cognito:** quản lý danh tính và xác thực người dùng.
  * **Amazon S3:** lưu trữ frontend và các tài nguyên tĩnh.
  * **Amazon CloudFront:** phân phối nội dung đến người dùng thông qua mạng CDN.
  * **Amazon API Gateway:** cung cấp và tiếp nhận các API của hệ thống.
  * **API Gateway WebSocket:** hỗ trợ kết nối và cập nhật dữ liệu đấu giá theo thời gian thực.
  * **AWS Lambda:** thực thi các nghiệp vụ backend theo mô hình serverless.
  * **Amazon DynamoDB:** lưu trữ dữ liệu có yêu cầu truy xuất nhanh và khả năng mở rộng.
  * **Amazon SQS FIFO:** hỗ trợ xếp hàng và xử lý các yêu cầu đặt giá theo thứ tự.
  * **AWS IAM:** kiểm soát quyền truy cập và phân quyền giữa các thành phần AWS.
* Thống nhất áp dụng **Terraform** để định nghĩa, quản lý và triển khai hạ tầng AWS theo phương pháp Infrastructure as Code.
* Hoàn thành tài liệu đề xuất dự án, tạo nền tảng cho giai đoạn phát triển và triển khai hệ thống trong các tuần tiếp theo.
