---
title: "Blog 1"
date: 2026-11-09
weight: 3
chapter: true
pre: " <b> 3. </b> "
---

# Hướng Dẫn Giải Quyết Bài Toán Thực Tế Bằng Dịch Vụ AWS: Chatbot FAQ Cho Cửa Hàng Trực Tuyến
 
Một cửa hàng trực tuyến nhỏ thường nhận đi nhận lại những câu hỏi giống nhau: phí vận chuyển bao nhiêu, bao lâu thì nhận hàng, đổi trả thế nào. Trả lời thủ công thì tốn thời gian, khách nhắn ngoài giờ làm việc lại phải chờ. Thuê máy chủ chạy suốt ngày chỉ để trả lời vài câu hỏi thì lãng phí.
 
Chatbot FAQ xây bằng các dịch vụ serverless của AWS có thể giải quyết vấn đề này mà không cần tự quản lý máy chủ.
 
Vậy nên bắt đầu từ đâu và ghép các dịch vụ lại như thế nào?
 
## 1. XÁC ĐỊNH BÀI TOÁN TRƯỚC KHI CHỌN DỊCH VỤ
 
Sai lầm dễ gặp là chọn dịch vụ trước rồi mới tìm việc cho nó làm. Nên bắt đầu bằng việc mô tả rõ bài toán:
 
- **Đầu vào:** câu hỏi bằng tiếng Việt của khách.
- **Đầu ra:** câu trả lời đã được cửa hàng soạn và kiểm duyệt.
- **Người vận hành:** một đội rất nhỏ, không có người chuyên quản trị hệ thống.
- **Ràng buộc:** lượng truy cập thất thường, chi phí phải thấp.
- **Khi không trả lời được:** nói rõ là chưa biết và chuyển khách sang nhân viên.
 
Với yêu cầu như vậy, phiên bản đầu tiên chỉ cần so khớp từ khóa với bộ câu hỏi soạn sẵn. Cách này đơn giản, dễ kiểm soát nội dung và không phải huấn luyện mô hình.
 
## 2. CÁC DỊCH VỤ AWS ĐƯỢC SỬ DỤNG
 
- **Amazon S3:** lưu các tệp của trang chat tĩnh.
- **Amazon CloudFront:** phân phối trang chat qua HTTPS.
- **Amazon API Gateway:** nhận câu hỏi từ trang chat và giới hạn tần suất gọi.
- **AWS Lambda:** chạy phần xử lý, tìm câu trả lời phù hợp nhất.
- **Amazon DynamoDB:** lưu bộ câu hỏi, từ khóa và câu trả lời.
- **Amazon CloudWatch:** ghi log để theo dõi lỗi và hoạt động của hệ thống.
 
## 3. HỆ THỐNG HOẠT ĐỘNG NHƯ THẾ NÀO?
 
Quy trình cơ bản:
 
- **Truy cập:** khách mở trang chat được phân phối từ Amazon S3 qua CloudFront.
- **Gửi câu hỏi:** trang chat gửi nội dung đến API Gateway.
- **Xử lý:** Lambda chuẩn hóa câu hỏi, ví dụ chuyển về chữ thường và bỏ dấu câu.
- **Tra cứu:** Lambda đọc bộ FAQ trong DynamoDB và chọn câu có nhiều từ khóa trùng nhất.
- **Phản hồi:** câu trả lời quay về trang chat. Nếu không câu nào đủ khớp, bot mời khách liên hệ nhân viên.
 
Luồng xử lý:
 
**Khách hàng → Trang chat (S3 + CloudFront) → API Gateway → AWS Lambda → DynamoDB → Câu trả lời**

## 4. NHỮNG LỢI ÍCH CỦA GIẢI PHÁP
 
- **Không phải quản lý máy chủ:** AWS lo phần hạ tầng bên dưới.
- **Trả lời mọi lúc:** khách nhận được thông tin cả khi ngoài giờ làm việc.
- **Chi phí theo mức dùng:** phù hợp với cửa hàng có lượng truy cập không đều.
- **Dễ cập nhật nội dung:** sửa câu trả lời trong DynamoDB mà không cần triển khai lại mã.
- **Dễ mở rộng:** có thể bổ sung tính năng mà không phải thay toàn bộ kiến trúc.
 
## 5. MỘT SỐ LƯU Ý KHI SỬ DỤNG
 
- So khớp từ khóa không thật sự hiểu câu hỏi. Khách viết tắt, gõ không dấu hoặc diễn đạt lạ có thể khiến bot trả lời trượt.
- Nên thử bằng câu hỏi thật của khách, rồi bổ sung từ khóa dựa trên những câu bot chưa trả lời được.
- API mở công khai có thể bị gọi quá mức, cần bật giới hạn tần suất và cấu hình CORS.
- Cấp cho Lambda quyền tối thiểu: chỉ đọc bảng FAQ và ghi log.
- Câu hỏi của khách có thể chứa thông tin cá nhân, không nên ghi nguyên văn vào log.
- Đặt cảnh báo chi phí bằng AWS Budgets và xóa tài nguyên thử nghiệm khi không dùng nữa.
 
Khi từ khóa không còn đáp ứng được, có thể cân nhắc Amazon Bedrock để bot hiểu câu hỏi linh hoạt hơn, đổi lại cần kiểm soát kỹ nội dung trả lời và chi phí.
 
## 6. KẾT LUẬN
 
Giải một bài toán thực tế trên AWS bắt đầu từ việc hiểu rõ nhu cầu, sau đó mới chọn dịch vụ vừa đủ cho nhu cầu đó. Với chatbot FAQ, sự kết hợp giữa S3, CloudFront, API Gateway, Lambda và DynamoDB tạo ra một hệ thống gọn, dễ vận hành và dễ nâng cấp.
 
Cách làm này cũng áp dụng được cho nhiều bài toán khác: xác định đầu vào và đầu ra, làm phiên bản nhỏ nhất, thử với dữ liệu thật rồi mới cải tiến.
 
## TÀI LIỆU THAM KHẢO
 
https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-dynamo-db.html
 
https://docs.aws.amazon.com/lambda/latest/dg/services-apigateway-tutorial.html
 
https://docs.aws.amazon.com/AmazonS3/latest/dev/website-hosting-cloudfront-walkthrough.html