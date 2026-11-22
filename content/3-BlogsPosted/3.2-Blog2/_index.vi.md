---
title: "Blog 2"
date: 2026-11-19
weight: 2
chapter: false
pre: " <b> 3.2. </b> "
---

# Tối Ưu Chi Phí Cho Hệ Thống Dịch Tài Liệu Trên AWS

Một hệ thống dịch tự động trông rất rẻ khi thử nghiệm, nhưng khi tài liệu tăng dần thì hóa đơn cuối tháng không còn là con số để bỏ qua. Bài viết này tóm tắt những quyết định giúp pipeline dịch gồm Amazon S3, SQS, Lambda và Amazon Translate giữ chi phí trong tầm kiểm soát, kèm phần thực hành trên AWS Console.

## Chi phí nằm ở số ký tự

Amazon Translate tính tiền theo số ký tự được dịch mỗi tháng, và khoảng trắng cũng được tính. Mức giá chuẩn hiện là 15 USD cho mỗi triệu ký tự. Vì vậy cách tiết kiệm đầu tiên là không gửi đi những ký tự không cần dịch: bỏ chữ ký email, đoạn lặp, phần đã ở ngôn ngữ đích, và lưu lại những câu hay gặp (tên sản phẩm, câu chào chuẩn) trong một bảng DynamoDB để lần sau lấy ra thay vì dịch lại.

## Cách gọi dịch quyết định hóa đơn

Cùng một số ký tự nhưng giá có thể khác nhau tùy cách gọi. Dịch văn bản chuẩn và dịch tài liệu theo lô đều 15 USD mỗi triệu ký tự, kèm hạn mức miễn phí 2 triệu ký tự mỗi tháng trong 12 tháng. Còn dịch tài liệu thời gian thực dạng văn bản và HTML không có hạn mức miễn phí, và tệp Word (docx) tính 30 USD mỗi triệu ký tự. Tùy biến bằng dữ liệu song ngữ riêng (Active Custom Translation) còn đắt hơn, 60 USD mỗi triệu ký tự.

Giả sử mỗi tháng dịch 500 tài liệu, mỗi tài liệu 5.000 ký tự, tức 2,5 triệu ký tự:

- Dịch theo lô, với hạn mức miễn phí áp dụng được thì chỉ trả phần vượt: khoảng 7,5 USD.
- Dịch tài liệu văn bản thời gian thực: khoảng 37,5 USD.
- Tệp Word thời gian thực: khoảng 75 USD.

Đây là phép tính theo bảng giá, không phải số đo thực tế.

Hạn mức miễn phí cũng nên được hiểu thận trọng. Từ ngày 15/7/2025, tài khoản mới dùng mô hình tín dụng thay cho cách tính cũ, và gói miễn phí kết thúc sau sáu tháng hoặc khi hết tín dụng, tùy điều kiện nào đến trước. Hãy kiểm tra tài khoản của bạn thay vì mặc định có 2 triệu ký tự miễn phí.

Nếu chỉ cần giữ nhất quán vài chục thuật ngữ như "serverless" hay "bucket", bảng thuật ngữ riêng (Custom Terminology) nhẹ hơn nhiều so với tùy biến đắt tiền. Bạn nên xem bảng giá hiện hành để biết nó có phụ phí hay không.

## Canh chừng ba điểm lãng phí trong kiến trúc serverless

Lambda, SQS, DynamoDB và S3 chỉ tốn tiền khi có việc, nhưng vẫn có ba chỗ dễ phát sinh chi phí ngoài ý muốn:

1. **Vòng lặp vô tình:** nếu cùng một bucket dùng cho đầu vào và đầu ra mà thông báo sự kiện không lọc theo thư mục đầu vào, tệp vừa dịch xong sẽ kích hoạt lại hàm dịch. Hãy giới hạn thông báo theo tiền tố của thư mục đầu vào.
2. **Thử lại có tính phí:** nếu hàm dịch xong rồi lỗi ở bước sau, SQS sẽ đưa thông điệp trở lại và dịch thêm lần nữa. Hãy giới hạn số lần thử lại, chuyển sang hàng đợi lỗi (dead-letter queue), và kiểm tra bản dịch đã tồn tại chưa trước khi gọi dịch. Đây là suy luận từ cách các dịch vụ vận hành, bạn nên kiểm chứng bằng cách cố tình gây lỗi và đếm số lần dịch thực tế.
3. **Tài nguyên bị bỏ quên:** theo AWS Builder Center, một NAT gateway bị quên vẫn tiếp tục tính tiền dù Free Tier hào phóng đến đâu. Các dịch vụ tìm kiếm vector cũng có thể có chi phí nền, nên hãy ước tính trước và xóa sau khi thử nghiệm.

## Dữ liệu cần có hạn sử dụng

Tệp đầu vào cũ nên được xóa tự động bằng quy tắc vòng đời S3 (Lifecycle). Nhật ký CloudWatch của Lambda mặc định không bao giờ hết hạn, nên hãy đặt thời gian lưu giữ hợp lý. Với Lambda, cấp bộ nhớ vừa đủ và đặt thời gian chạy tối đa hợp lý để một hàm lỗi không chạy mãi.

## Đo trước khi tối ưu

Hãy tạo ngân sách cảnh báo ngay từ đầu (AWS cũng khuyến nghị việc này cho tài khoản mới), theo dõi Cost Explorer hằng tuần và lập dự toán bằng AWS Pricing Calculator theo kịch bản cụ thể. Với gói miễn phí, cần lưu ý thêm rằng khi gói kết thúc AWS đóng tài khoản và bạn có 90 ngày để nâng cấp, khôi phục tài nguyên trước khi bị xóa hẳn.

## Thực hành trên AWS console

Bước 1: Kiểm tra loại tài khoản và tín dụng

1. Đăng nhập AWS Console, tìm Billing and Cost Management.
2. Ở menu bên trái, mở mục Credits.
3. Xem số dư tín dụng và ngày hết hạn của từng khoản.

![Credit balance and expiration dates in the Billing console](/images/3-BlogPosted/View_Credits.png)

Bước 2: Tạo ngân sách cảnh báo

1. Trong Billing and Cost Management, chọn Budgets, rồi Create budget.
2. Chọn Use a template (simplified), sau đó chọn Monthly cost budget.
3. Đặt tên ngân sách (tên phải duy nhất trong tài khoản), nhập số tiền tối đa mỗi tháng và địa chỉ email nhận cảnh báo.
4. Bấm Create budget và kiểm tra ngân sách xuất hiện trong danh sách.

![Creating a monthly cost budget in AWS Budgets](/images/3-BlogPosted/Create_Budget.png)

Bước 3: Xem chi phí theo dịch vụ bằng Cost Explorer

1. Trong Billing and Cost Management, mở Cost Explorer. Lần đầu sử dụng có thể cần bật tính năng và chờ một thời gian để dữ liệu hiển thị.
2. Chọn khoảng thời gian là tháng hiện tại.
3. Ở phần nhóm dữ liệu (Group by), chọn Service.
4. Quan sát dịch vụ nào chiếm nhiều chi phí nhất.

![Cost by service in Cost Explorer](/images/3-BlogPosted/Cost_Explorer.png)
![Monthly cost estimate in AWS Pricing Calculator](/images/3-BlogPosted/Pricing_Calculator.png)

Bước 4: Lập dự toán bằng AWS Pricing Calculator

1. Mở trang AWS Pricing Calculator (calculator.aws) và chọn Create estimate.
2. Tìm Amazon Translate, chọn Configure, chọn Region đang dùng.
3. Nhập số ký tự dịch mỗi tháng theo kịch bản của bạn, ví dụ số tài liệu nhân với số ký tự trung bình. Tên các trường nhập có thể khác tùy phiên bản giao diện.
4. Bấm Add to my estimate, rồi thêm lần lượt các dịch vụ còn lại: Lambda, S3, SQS, DynamoDB, CloudWatch.
5. Xem bảng tổng hợp theo tháng, lưu và sao chép đường dẫn chia sẻ để đưa vào tài liệu.

![Monthly cost estimate in AWS Pricing Calculator](/images/3-BlogPosted/Pricing_Calculator2.png)

Bước 5: Giới hạn thông báo S3 theo thư mục đầu vào
1. Mở S3, chọn bucket của dự án, vào tab Properties.
2. Kéo xuống mục Event notifications.
3. Kiểm tra thông báo hiện có đang lọc theo tiền tố input/ và đích là hàng đợi SQS.

![S3 lifecycle rule for the input/ prefix](/images/3-BlogPosted/S3_Lifecycle_Rule.png)

Bước 6: Đặt quy tắc vòng đời cho tệp đầu vào
1. Trong bucket, mở tab Management, chọn Create lifecycle rule.
2. Đặt tên quy tắc, ở phần phạm vi chọn giới hạn bằng bộ lọc và nhập tiền tố input/.
3. Ở phần hành động, chọn xóa phiên bản hiện tại của đối tượng sau một số ngày bạn quyết định (ví dụ 30 ngày), đồng thời nên chọn dọn các lần tải lên dở dang.
4. Đọc kỹ cảnh báo, xác nhận và bấm Create rule.

![Lambda log retention setting in CloudWatch](/images/3-BlogPosted/Log_Retention.png)

## TÀI LIỆU THAM KHẢO
Trang giá chính thức, nguồn chính cho mức 15 USD mỗi triệu ký tự, cách tính theo ký tự (kể cả khoảng trắng) và hạn mức miễn phí: https://aws.amazon.com/translate/pricing
TrustRadius, có mức Standard 15 USD và Active Custom Translation 60 USD mỗi triệu ký tự: https://www.trustradius.com/compare-products/amazon-translate
Gói miễn phí hết hạn sau 6 tháng hoặc khi hết tín dụng: https://aws.amazon.com/about-aws/whats-new/2025/07/aws-free-tier-credits-month-free-plan
AWS News Blog,chương trình tín dụng tới 200 USD: https://aws.amazon.com/blogs/aws/aws-free-tier-update-new-customers-can-get-started-and-explore-aws-with-up-to-200-in-credits
Tài liệu AWS Billing, mô tả gói Free account plan: https://docs.aws.amazon.com/en_us/awsaccountbilling/latest/aboutv2/free-tier.html
Rackspace, tài khoản bị đóng khi gói kết thúc và các mốc cảnh báo: https://spot.rackspace.com/blog/aws-free-tier
Thời hạn 90 ngày để nâng cấp trước khi dữ liệu bị xóa: https://dev.to/aws-builders/whats-new-in-aws-free-tier-2025-2ba5
Việc tài khoản mới chuyển sang mô hình tín dụng: https://builder.aws.com/content/2zmBcwokU8Y0C1zacGmXsRDpXP6/aws-free-tier-unlock-dollar200-in-free-credits-for-new-users