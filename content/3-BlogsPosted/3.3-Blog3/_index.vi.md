---
title: "Blog 3 - Tối ưu chi phí lưu trữ trên Amazon S3"
date: 2026-08-09
weight: 3
chapter: false
pre: " <b> 3.3. </b> "
---

## TỐI ƯU CHI PHÍ LƯU TRỮ TRÊN AMAZON S3: TÌM HIỂU VỀ STORAGE CLASSES VÀ LIFECYCLE POLICY

Hồi mới học AWS, mình chỉ nghĩ S3 đơn giản là: upload file lên, cần thì tải xuống rồi thôi.
Hôm nay mình chia sẻ một thứ ít ai để ý khi mới bắt đầu: S3 Storage Classes và Lifecycle Policy — bộ đôi giúp giảm chi phí lưu trữ đến 70-90% mà gần như không cần động tay vào code.
VẤN ĐỀ: KHÔNG PHẢI FILE NÀO CŨNG "QUAN TRỌNG NHƯ NHAU"
Tưởng tượng bạn có một bucket S3 lưu log ứng dụng, ảnh người dùng upload, và file backup database.
Log tuần này: cần truy cập thường xuyên để debug.
Log tháng trước: thỉnh thoảng mới cần xem lại.
Log 6 tháng trước: gần như không ai đụng tới, nhưng luật bắt buộc phải lưu 1 năm để audit.
Nếu bạn để tất cả trong S3 Standard suốt vòng đời, bạn đang trả mức giá cao nhất cho dữ liệu mà 90% thời gian không ai chạm vào. Đó chính là một trong những lỗi dễ tăng chi phí phổ biến nhất của người mới dùng AWS.
CÁC STORAGE CLASS CHÍNH — PHÂN BIỆT NHANH
S3 Standard Dữ liệu truy cập thường xuyên. Độ trễ thấp, giá cao nhất trong nhóm "hot storage". Phù hợp cho website assets, dữ liệu app đang chạy.
S3 Standard-IA (Infrequent Access) Vẫn truy cập nhanh khi cần, nhưng giá lưu trữ rẻ hơn Standard đáng kể. Đổi lại: có phí mỗi lần lấy dữ liệu ra (retrieval fee). Hợp cho dữ liệu backup, disaster recovery.
S3 One Zone-IA Giống Standard-IA nhưng chỉ lưu ở 1 Availability Zone thay vì nhiều AZ. Rẻ hơn nữa, nhưng rủi ro hơn nếu AZ đó gặp sự cố. Chỉ nên dùng cho dữ liệu có thể tái tạo lại được (ví dụ: bản sao thứ 2 của dữ liệu đã có ở nơi khác).
S3 Glacier Instant Retrieval Lưu trữ giá rẻ, nhưng vẫn lấy dữ liệu về gần như tức thì. Hợp cho ảnh y tế, dữ liệu media ít dùng nhưng thỉnh thoảng cần xem ngay.
S3 Glacier Flexible Retrieval Rẻ hơn nữa, nhưng thời gian lấy dữ liệu về mất từ vài phút đến vài giờ. Phù hợp cho backup định kỳ.
S3 Glacier Deep Archive Rẻ nhất trong tất cả — chỉ bằng một phần nhỏ so với Standard. Đổi lại, lấy dữ liệu về có thể mất đến 12 giờ. Đây là lựa chọn cho dữ liệu lưu trữ dài hạn theo yêu cầu pháp lý, gần như không bao giờ động tới.
VẬY "TỰ ĐỘNG HOÁ" Ở ĐÂU? — LIFECYCLE POLICY
Điều hay ho là bạn không cần tự tay chuyển từng file giữa các storage class. S3 Lifecycle Policy cho phép bạn đặt ra "luật" để S3 tự động làm việc đó theo thời gian.
Ví dụ một luật thực tế:
Ngày 0–30: file nằm ở S3 Standard (truy cập thường xuyên)
Ngày 30–90: tự động chuyển sang Standard-IA
Ngày 90–180: tự động chuyển sang Glacier Flexible Retrieval
Sau 365 ngày: chuyển sang Glacier Deep Archive
Sau 7 năm: tự động xoá (Expiration)
Toàn bộ quá trình này diễn ra tự động, không cần cron job, không cần Lambda function nào cả — chỉ cần cấu hình một lần trong S3 Console (hoặc qua Infrastructure as Code như Terraform/CloudFormation).
MỘT SỐ LƯU Ý
Chuyển storage class cũng tốn phí (request cost), nên đừng đặt luật quá dày (ví dụ chuyển mỗi 1 ngày) — dữ liệu nhỏ mà chuyển liên tục có khi tốn hơn cả tiền lưu trữ tiết kiệm được.
File dưới 128KB không nên chuyển sang IA/Glacier — vì phí tối thiểu tính theo dung lượng có thể khiến tổng chi phí không giảm mà còn tăng.
Standard-IA và Glacier đều tính phí tối thiểu lưu trữ 30 ngày (hoặc hơn với Glacier) — nếu bạn xoá file sớm hơn, vẫn bị tính đủ.
Có thể áp dụng Lifecycle Policy theo prefix hoặc tag, nghĩa là bạn tách được logs/ và backups/ trong cùng một bucket để áp luật khác nhau.
S3 không chỉ là "chỗ chứa file". Nó là một hệ thống lưu trữ có tầng (tiered storage) mà nếu hiểu đúng vòng đời dữ liệu của mình, bạn có thể tiết kiệm rất nhiều chi phí vận hành — điều mà nhiều dự án thực tế coi là "chi phí ẩn" cho đến khi nhận hoá đơn.
Bài học rút ra: trước khi tối ưu code, đôi khi tối ưu... cách bạn lưu trữ dữ liệu mới là thứ tiết kiệm tiền nhanh nhất.

[Link blog 3](https://www.facebook.com/groups/awsstudygroupfcj/posts/2239357320162561/)

## Kết quả đạt được:

Hiểu sự khác nhau giữa các Amazon S3 Storage Classes.
Biết cách lựa chọn Storage Class dựa trên tần suất truy cập dữ liệu.
Hiểu cách sử dụng S3 Lifecycle Policy để tự động chuyển đổi và xóa dữ liệu.
Nắm được một số lưu ý giúp giảm chi phí lưu trữ trên S3.