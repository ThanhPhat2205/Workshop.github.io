---

title: "Worklog Tuần 6"
date: 2026-07-27
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
----------------------

### Thời gian:

**Từ ngày 27/07/2026 đến ngày 31/07/2026**

### Mục tiêu tuần 6:

* Thiết lập đầy đủ môi trường phục vụ quá trình triển khai hệ thống lên AWS.
* Làm quen với quy trình sử dụng Terraform để định nghĩa và quản lý cơ sở hạ tầng.
* Tổ chức thư mục Infrastructure theo hướng dễ quản lý và thuận tiện cho việc phát triển.
* Đưa các thành phần chính của kiến trúc serverless vào môi trường AWS.
* Kết nối ứng dụng với các tài nguyên AWS sau khi triển khai.
* Tổng hợp lại quy trình triển khai để phục vụ việc xây dựng nội dung Workshop.

### Các công việc đã thực hiện:

| Thứ     | Ngày       | Nội dung thực hiện                                                                                                                                                | Tài liệu tham khảo                                                                                             |
| ------- | ---------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- |
| Thứ Hai | 27/07/2026 | Kiểm tra môi trường phát triển và triển khai, cài đặt AWS CLI và Terraform, đồng thời thiết lập thông tin xác thực và Region sử dụng cho dự án.                   | [Terraform AWS - Install CLI](https://developer.hashicorp.com/terraform/tutorials/aws-get-started/install-cli) |
| Thứ Ba  | 28/07/2026 | Tổ chức thư mục Infrastructure và bắt đầu viết các cấu hình Terraform, bao gồm AWS Provider, variables, resources và outputs.                                     | [Terraform Language](https://developer.hashicorp.com/terraform/language)                                       |
| Thứ Tư  | 29/07/2026 | Khởi tạo Terraform bằng `terraform init`, tạo execution plan với `terraform plan`, kiểm tra cấu hình và xử lý các lỗi trước khi triển khai tài nguyên.            | [Terraform Init](https://developer.hashicorp.com/terraform/cli/commands/init)                                  |
| Thứ Năm | 30/07/2026 | Triển khai Infrastructure bằng `terraform apply`, sau đó kiểm tra các thành phần AWS như IAM, Cognito, S3, CloudFront, Lambda, API Gateway, DynamoDB và SQS FIFO. | [Terraform Apply](https://developer.hashicorp.com/terraform/cli/commands/apply)                                |
| Thứ Sáu | 31/07/2026 | Kết nối frontend và các thành phần xử lý backend với hạ tầng AWS, đồng thời ghi chú lại các bước, câu lệnh và kết quả triển khai để chuẩn bị tài liệu Workshop.   | Mã nguồn và tài liệu triển khai của nhóm                                                                       |

### Kết quả đạt được tuần 6:

* Hoàn tất việc cài đặt và xác nhận hoạt động của các công cụ phục vụ quá trình phát triển và triển khai:

  * **AWS CLI**
  * **Terraform**
* Thiết lập được môi trường làm việc và cấu hình AWS Region, thông tin xác thực cần thiết cho dự án.
* Xây dựng được cấu trúc thư mục **Infrastructure** và bắt đầu quản lý tài nguyên AWS bằng Terraform.
* Hiểu được quy trình cơ bản của Terraform:

  * `terraform init`: khởi tạo project và tải các provider cần thiết.
  * `terraform plan`: kiểm tra và xem trước những thay đổi dự kiến trên Infrastructure.
  * `terraform apply`: áp dụng cấu hình và tạo hoặc cập nhật tài nguyên trên AWS.
* Triển khai được các thành phần chính trong kiến trúc của dự án:

  * **AWS IAM**
  * **Amazon Cognito**
  * **Amazon S3**
  * **Amazon CloudFront**
  * **AWS Lambda**
  * **Amazon API Gateway**
  * **Amazon DynamoDB**
  * **Amazon SQS FIFO**
* Kiểm tra khả năng kết nối giữa mã nguồn ứng dụng và các tài nguyên AWS sau khi Infrastructure được tạo.
* Có thêm kinh nghiệm xử lý lỗi trong quá trình cấu hình và triển khai Infrastructure bằng Terraform.
* Ghi nhận các bước triển khai, câu lệnh sử dụng và kết quả thực tế làm cơ sở xây dựng nội dung cho **Workshop**.
