---
title: "Các bài blog đã đăng"
date: 2026-08-03
weight: 3
chapter: false
pre: " <b> 3. </b> "
---

Trong thời gian thực tập tại AWS, em cùng các thành viên trong nhóm đã tìm hiểu, thực hành và tổng hợp những kiến thức liên quan đến AWS. Một phần nội dung được chia sẻ dưới dạng các bài blog trên cộng đồng [AWS Study Group](https://www.facebook.com/groups/awsstudygroupfcj).

Nhóm đã hoàn thành và đăng tải 3 bài viết với các chủ đề chính như sau:

### [Blog 1 - Live Auction: Xây dựng nền tảng đấu giá thời gian thực với AWS Serverless](3.1-Blog1/)

Bài viết trình bày quá trình thiết kế hệ thống **Live Auction** theo kiến trúc Serverless trên AWS. Nội dung tập trung vào những vấn đề đặc thù của hệ thống đấu giá như xử lý nhiều lượt bid đồng thời, cập nhật dữ liệu theo thời gian thực, xác thực người dùng và quản lý vòng đời phiên đấu giá.

Các dịch vụ được sử dụng gồm **Amazon S3**, **Amazon CloudFront**, **Amazon Cognito**, **Amazon API Gateway**, **AWS Lambda**, **Amazon DynamoDB** và **Amazon SQS FIFO**. Bên cạnh đó, **Terraform** được sử dụng để định nghĩa và triển khai Infrastructure, kết hợp với các công cụ giám sát, backup và CI/CD nhằm hỗ trợ quá trình vận hành.

### [Blog 2 - Lambda scale nhanh, nhưng Database không scale theo cùng cách](3.2-Blog2/)

Bài viết tập trung vào sự khác biệt về khả năng mở rộng giữa **AWS Lambda** và hệ thống cơ sở dữ liệu phía sau. Khi Lambda tạo ra nhiều execution environment để đáp ứng lượng request tăng cao, số lượng database connection cũng có thể tăng nhanh và gây áp lực lên **Amazon RDS for MySQL**.

Từ vấn đề này, bài viết phân tích vai trò của **Reserved Concurrency** trong việc kiểm soát mức độ scale của Lambda và **Amazon RDS Proxy** trong việc quản lý, chia sẻ và tái sử dụng database connection. Qua đó, nội dung nhấn mạnh rằng khi thiết kế Serverless, cần xem xét khả năng chịu tải của toàn bộ hệ thống thay vì chỉ tập trung vào Lambda.

### [Blog 3 - Tối ưu chi phí lưu trữ trên Amazon S3: Storage Classes và Lifecycle Policy](3.3-Blog3/)

Bài viết tìm hiểu cách quản lý dữ liệu trên **Amazon S3** dựa trên nhu cầu truy cập và thời gian lưu trữ. Nội dung giới thiệu các Storage Classes như **S3 Standard**, **S3 Standard-IA**, **S3 One Zone-IA** và các lớp **S3 Glacier**, đồng thời phân tích trường hợp sử dụng phù hợp của từng loại.

Ngoài việc lựa chọn Storage Class, bài viết còn trình bày cách sử dụng **S3 Lifecycle Policy** để tự động chuyển dữ liệu sang các lớp lưu trữ có chi phí thấp hơn hoặc xóa object sau một khoảng thời gian nhất định. Đây là một phương án giúp giảm chi phí vận hành và hạn chế việc phải quản lý dữ liệu thủ công.