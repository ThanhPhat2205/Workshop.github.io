---

title: "Worklog Tuần 3"
date: 2026-07-06
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
----------------------

### Thời gian:

**Từ ngày 06/07/2026 đến ngày 10/07/2026**

### Mục tiêu tuần 3:

* Tăng cường khả năng thao tác trực tiếp với các dịch vụ trên **AWS Management Console**.
* Làm quen với **AWS CLI** và phương thức quản trị tài nguyên thông qua terminal.
* Thực hiện các thao tác cơ bản với tài nguyên AWS và tìm hiểu quy trình quản lý vòng đời tài nguyên.
* Nghiên cứu cách theo dõi mức tiêu thụ và chi phí của tài khoản AWS.
* Áp dụng các biện pháp kiểm soát tài nguyên nhằm hạn chế rủi ro phát sinh chi phí không cần thiết.

### Các công việc đã thực hiện:

| Thứ     | Ngày       | Nội dung thực hiện                                                                                                                                     | Tài liệu tham khảo                                                                                         |
| ------- | ---------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------- |
| Thứ Hai | 06/07/2026 | Khảo sát các thành phần chính trên AWS Management Console, thực hành tra cứu dịch vụ và xem thông tin cấu hình của các tài nguyên.                     | [AWS Management Console](https://docs.aws.amazon.com/awsconsolehelpdocs/latest/gsg/getting-started.html)   |
| Thứ Ba  | 07/07/2026 | Nghiên cứu cơ chế quản lý danh tính và quyền truy cập với AWS IAM, đồng thời tìm hiểu người dùng, quyền hạn và một số nguyên tắc bảo mật tài khoản.    | [AWS IAM](https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction.html)                              |
| Thứ Tư  | 08/07/2026 | Thiết lập AWS CLI trên máy tính, cấu hình môi trường làm việc và sử dụng các lệnh cơ bản để xác minh tài khoản cũng như truy vấn thông tin các Region. | [AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html)                   |
| Thứ Năm | 09/07/2026 | Thực hành với Amazon EC2, tìm hiểu quá trình tạo Instance và các thành phần liên quan như AMI, Instance Type, Key Pair và Security Group.              | [Getting Started with Amazon EC2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/EC2_GetStarted.html) |
| Thứ Sáu | 10/07/2026 | Khám phá AWS Billing and Cost Management, theo dõi mức sử dụng, tìm hiểu AWS Budgets và thiết lập cảnh báo để chủ động kiểm soát chi phí.              | [AWS Budgets](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-managing-costs.html)    |

### Kết quả đạt được tuần 3:

* Có thể thực hiện các thao tác cơ bản trên **AWS Management Console** và chủ động tra cứu thông tin của các dịch vụ.
* Hiểu được mục đích của **AWS IAM** trong việc xác thực, quản lý danh tính và kiểm soát quyền truy cập vào tài nguyên.
* Hoàn thành việc cài đặt và thiết lập **AWS CLI** trên máy tính.
* Thực hiện được một số thao tác bằng AWS CLI như:

  * Kiểm tra phiên bản và trạng thái cấu hình.
  * Xác định thông tin của tài khoản AWS hiện tại.
  * Tra cứu danh sách các AWS Region.
  * Truy vấn thông tin liên quan đến tài nguyên.
  * Thực hiện các thao tác quản trị tài nguyên thông qua dòng lệnh.
* Hiểu được những thành phần quan trọng trong quá trình triển khai một Amazon EC2 Instance:

  * **Amazon Machine Image (AMI)**
  * **Instance Type**
  * **Key Pair**
  * **Security Group**
  * **Amazon EBS**
* Biết cách sử dụng **AWS Billing and Cost Management** để kiểm tra và theo dõi chi phí.
* Biết cách tạo ngân sách và thiết lập cảnh báo thông qua **AWS Budgets**.
* Hình thành thói quen rà soát tài nguyên sau khi thực hành, chủ động dừng hoặc xóa những tài nguyên không cần thiết nhằm hạn chế chi phí phát sinh.
