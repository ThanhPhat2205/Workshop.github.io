---
title: "Blog 1 - Live Auction trên AWS Serverless"
date: 2026-08-09
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

## LIVE-AUCTION: XÂY DỰNG NỀN TẢNG ĐẤU GIÁ THỜI GIAN THỰC TRÊN AWS SERVERLESS
Làm thế nào để một nền tảng đấu giá giữ được giá mới nhất khi có nhiều người cùng đặt giá trong gần như cùng một thời điểm? Đó là bài toán thực tế đứng sau dự án Live-Auction của nhóm mình.
Ban đầu, dự án là một web application quen thuộc với frontend React/Vite, backend FastAPI và database MySQL. Khi phân tích sâu hơn các yêu cầu của một hệ thống đấu giá, nhóm nhận ra rằng kiến trúc còn phải xử lý cập nhật thời gian thực, bid đồng thời, authentication, lưu hình ảnh, thay đổi trạng thái theo lịch và khả năng khôi phục khi có lỗi. Thử thách không chỉ là đưa code lên AWS, mà là quyết định phần nào cần xử lý đồng bộ và phần nào nên được tách thành các dịch vụ nhỏ theo hướng event-driven.
Demo hiện tại chưa đặt mục tiêu xử lý lưu lượng của một sàn đấu giá thương mại quy mô lớn. Trong giai đoạn đầu, việc ước lượng chính xác quy mô và chi phí vận hành vẫn còn nhiều khó khăn, đồng thời phần FastAPI/MySQL được giữ lại để phục vụ phát triển local. Tuy vậy, kiến trúc serverless đã được triển khai và kiểm thử xoay quanh các use case đấu giá cụ thể. Đây là nền tảng đủ chắc để nhóm tiếp tục mở rộng và cải thiện hệ thống.
Các ý tưởng chính trong kiến trúc gồm:
Hoàn thiện luồng phân phối frontend: Ứng dụng React/Vite được build thành static asset và phân phối qua Amazon CloudFront từ các Amazon S3 bucket private. Bidder application và admin dashboard có artifact triển khai riêng. Hình ảnh sản phẩm được phân phối qua một media distribution riêng để lưu lượng hình ảnh không cạnh tranh với request API.
Tập trung authentication bằng Amazon Cognito: Cognito User Pool xử lý đăng ký, xác nhận tài khoản, đăng nhập, khôi phục mật khẩu và refresh token. Các group tách quyền của user thông thường và administrator. Lambda post-confirmation hoàn tất bước khởi tạo user sau sign-up; REST và WebSocket đều kiểm tra Cognito JWT trước khi cho phép thực hiện operation được bảo vệ.
Tách Lambda theo trách nhiệm rõ ràng: REST API được kết nối với các handler chuyên biệt thay vì dồn toàn bộ nghiệp vụ vào một backend process lớn. `session-service` quản lý auction session và rule, `item-service` quản lý item và presigned image upload, `query-service` phục vụ catalog và bid history, còn `admin-command` xử lý moderation, scheduled transition và audit query.
Auction room thời gian thực bằng API Gateway WebSocket: Bidder kết nối tới WebSocket API, tham gia room của item và nhận trạng thái đấu giá mới mà không cần polling. `ws-authorizer` kiểm tra token khi tạo connection. `ws-handler` lưu connection và room membership trong DynamoDB, kiểm tra context của bidder và chỉ tiếp nhận command hợp lệ.
Xử lý bid theo thứ tự và an toàn: Bid không được ghi trực tiếp từ trình duyệt vào current-price record. WebSocket handler gửi bid vào Amazon SQS FIFO với message group theo từng item. Lambda `bid-processor` kiểm tra minimum increment và trạng thái session, sau đó dùng conditional DynamoDB update để ngăn hai bid đồng thời ghi đè lên nhau. Idempotency record giúp request gửi lặp lại không làm thay đổi kết quả, còn bid event lưu lại cả accepted và rejected outcome.
Broadcast kết quả đến mọi người tham gia: Sau khi xử lý, Lambda `broadcast` đọc các connection còn hoạt động trong room và gửi kết quả thông qua API Gateway management API. Connection đã stale được xóa trong quá trình này để một trình duyệt đã disconnect không ảnh hưởng đến những người còn lại.
Tự động hóa vòng đời phiên đấu giá: Các mốc start, close và transition theo thời gian có thể được EventBridge Scheduler gọi đến `admin-command`. Scheduler dead-letter queue giúp giữ lại các invocation thất bại để operator có thể kiểm tra, thay vì để mất event một cách im lặng.
Hạ tầng có thể triển khai lặp lại: Các Terraform module provision identity, data, messaging, compute, API, edge, security, observability, backup và CI/CD theo đúng thứ tự phụ thuộc. CodeBuild đóng gói Lambda artifact deterministic cùng frontend asset; CodePipeline và CodeDeploy hỗ trợ promote một version có kiểm soát.
Có khả năng quan sát ngay từ đầu: CloudWatch thu thập Lambda log và custom bid metric, đồng thời cảnh báo khi latency tăng, function lỗi, bid bị reject hoặc DLQ có message. CloudTrail, AWS Config, IAM Access Analyzer, audit storage có versioning và AWS Backup cung cấp bằng chứng vận hành cũng như cơ chế khôi phục khi chạy hệ thống trên AWS account thực tế.
Bài học lớn nhất của nhóm là serverless không có nghĩa là bỏ qua các quyết định thiết kế. Hệ thống vẫn cần boundary rõ ràng, access pattern phù hợp, retry behavior có giới hạn, permission policy đúng phạm vi và phương án cụ thể khi connection hoặc message thất bại. AWS cung cấp các building block, nhưng tính đúng đắn đến từ cách các building block đó được kết nối với nhau.
Nền tảng vẫn còn nhiều hướng để mở rộng: load test ở quy mô lớn hơn, diễn tập khôi phục đa vùng, bổ sung notification và phát triển analytics chuyên sâu. Trong phạm vi hiện tại, Live-Auction đã cho thấy một workflow đấu giá thời gian thực có thể được tách thành các service độc lập, dễ kiểm thử và có thể triển khai lặp lại bằng Terraform.
Nhóm rất mong nhận được góp ý về bidding flow, ranh giới giữa các serverless service và những cách cải thiện độ tin cậy của nền tảng trong tương lai.

[Link blog 1](https://www.facebook.com/groups/awsstudygroupfcj/posts/2239889186776041/?notif_id=1786288772325285&notif_t=tagged_with_story&ref=notif)

 ## Kết quả đạt được:

Hiểu cách xây dựng kiến trúc Live Auction theo mô hình Serverless.
Nắm được cách xử lý bid đồng thời bằng SQS FIFO và DynamoDB.
Hiểu vai trò của WebSocket trong cập nhật đấu giá thời gian thực.
Biết cách sử dụng Terraform để triển khai hạ tầng AWS.