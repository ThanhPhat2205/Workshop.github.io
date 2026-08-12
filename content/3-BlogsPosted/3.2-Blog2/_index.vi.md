---
title: "Blog 2 - Lambda scale nhanh, nhưng Database không scale theo cùng cách"
date: 2026-08-09
weight: 2
chapter: false
pre: " <b> 3.2. </b> "
---

## LAMBDA SCALE NHANH, NHƯNG DATABASE KHÔNG SCALE THEO CÙNG CÁCH

Trong project Auction của nhóm, backend đang được chuyển dần từ FastAPI sang AWS Lambda nhưng database vẫn là MySQL trên Amazon RDS.
Một trong những bài toán tụi mình phải xem lại là database connection.
Với backend chạy lâu dài trên EC2 hoặc container, mô hình thường khá dễ kiểm soát:
Application -> Connection Pool -> MySQL
Application giữ một connection pool với giới hạn tương đối ổn định và tái sử dụng connection giữa các request.
Khi chuyển sang Lambda, giả định này thay đổi.
Lambda có thể tăng số execution environment khi số request đồng thời tăng. Trong khi đó, RDS vẫn có giới hạn về số connection và tài nguyên CPU/RAM.
AWS cũng lưu ý rằng Lambda có thể scale theo workload nhưng downstream dependency không nhất thiết có cùng khả năng throughput. Reserved concurrency có thể được dùng để giới hạn Lambda nhằm tránh làm quá tải những resource phía sau như database.
Serverless scaling không nên chỉ nhìn vào Lambda. Phải nhìn cả dependency phía sau Lambda.
Giả sử function của hệ thống nhận một lượng request tăng nhanh khi phiên đấu giá gần kết thúc.

Ví dụ:
500 concurrent requests thì sẽ 500 Lambda executions 500 Lambda executions
Nếu mỗi execution tạo một database connection mới thì RDS có thể phải xử lý một lượng connection tăng đột ngột.
Vấn đề lúc này có thể không nằm ở Lambda.
Lambda vẫn scale được.
Nhưng database có thể bắt đầu gặp:
connection exhaustion;
tăng thời gian tạo connection;
latency tăng;
transaction chậm;
request timeout;
workload khác sử dụng cùng database cũng bị ảnh hưởng.
Đặc biệt với hệ thống Auction, thời điểm cuối phiên lại chính là lúc traffic bidding có khả năng tăng cao nhất.
RDS Proxy giải quyết phần nào bài toán này
Một hướng AWS khuyến nghị cho Lambda kết nối RDS là sử dụng Amazon RDS Proxy, đặc biệt với workload tạo nhiều connection ngắn hoặc có concurrency cao. Proxy duy trì một pool connection tới database và cho application chia sẻ, tái sử dụng các connection đó.
Kiến trúc thay đổi từ:
Lambda đến RDS thành:
Lambda đến RDS Proxy rồi mới đến RDS
Nó giải quyết được bài toán connection management.
Nếu 300 Lambda executions cùng xuất hiện, mục tiêu không phải để database bắt buộc có 300 connection mới tương ứng.
Proxy có thể multiplex/pool các database connection phù hợp với workload, nhờ đó giảm áp lực tạo connection trực tiếp lên RDS.
AWS cũng đề cập RDS Proxy có thể giúp application chịu được các đợt tăng database traffic khó dự đoán và cải thiện resiliency khi database failover.

[Link blog 2](https://www.facebook.com/groups/awsstudygroupfcj/posts/2238842566880703/?notif_id=1786251317208373&notif_t=tagged_with_story&ref=notif)

## Kết quả đạt được:

Hiểu vấn đề giới hạn database connection khi Lambda scale.
Nhận biết rủi ro quá tải Amazon RDS khi có nhiều Lambda execution đồng thời.
Hiểu vai trò của Amazon RDS Proxy trong việc quản lý và tái sử dụng database connections.
Biết cách thiết kế hệ thống Serverless phù hợp với khả năng của các dependency phía sau.