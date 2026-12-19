---
title: "Blog 3"
date: 2026-12-16
weight: 3
chapter: false
pre: " <b> 3.3. </b> "
---

# Đưa Trang Web Cá Nhân Lên Internet Chỉ Với Amazon S3

Bạn vừa làm xong trang portfolio bằng HTML và CSS. Nó chạy đẹp trên máy bạn, nhưng làm sao để người khác mở được? Nhiều người sẽ nghĩ ngay đến việc thuê VPS hoặc Amazon EC2, cài Nginx, mở cổng mạng rồi giữ máy chạy suốt ngày đêm.

Với một trang web tĩnh, chừng đó là quá nhiều. Máy chủ không phải xử lý logic hay truy vấn cơ sở dữ liệu, nó chỉ gửi nguyên vẹn vài tệp cố định về trình duyệt. **Amazon S3 (Simple Storage Service)** làm được việc này mà bạn không phải quản lý máy chủ nào.

Bài viết đi qua bốn bước: tạo bucket, bật website hosting, cấp quyền đọc và kiểm tra kết quả. Cuối bài là những giới hạn cần biết trước khi dùng thật.


Toàn bộ hệ thống chỉ có một thành phần: một bucket vừa lưu tệp, vừa trả trang web cho người xem.

## Bước 1: Tạo bucket và tải tệp lên

S3 là dịch vụ lưu trữ đối tượng (object storage). Mỗi tệp là một **object**, đặt trong một thùng chứa gọi là **bucket**. Với S3 Standard, dữ liệu được lưu dư thừa trên nhiều Availability Zone, nên bạn không phải tự lo sao lưu phần cứng.

Tên bucket phải là duy nhất, chỉ nên dùng chữ thường, chữ số và dấu gạch ngang. Trong bài thử nghiệm này, mình tạo bucket `oanh-portfolio-2026` tại Region Singapore (`ap-southeast-1`) để gần người truy cập ở Việt Nam.

Cả trang thử nghiệm chỉ có `index.html` và `error.html`, tổng cộng 411 byte.

![Trạng thái tải tệp index.html và error.html lên bucket oanh-portfolio-2026](/images/3-BlogPosted/S3_Upload_Status.png)

## Bước 2: Bật Static website hosting

Tải tệp lên xong, bucket vẫn mới chỉ là nơi cất giữ. Để nó hoạt động như một website, vào tab **Properties**, bật **Static website hosting**, chọn **Host a static website** và khai báo hai tệp:

- **Index document** (`index.html`): trang được trả về khi người xem mở đường dẫn gốc.
- **Error document** (`error.html`): trang hiển thị khi có lỗi, chẳng hạn gõ sai địa chỉ, thay cho trang báo lỗi mặc định khô khan.

![Cấu hình tính năng Static website hosting với index.html và error.html](/images/3-BlogPosted/S3_Edit_Website_Hosting.png)

Lưu lại, AWS cấp ngay cho bucket một địa chỉ web riêng (**Bucket website endpoint**):

`http://oanh-portfolio-2026.s3-website-ap-southeast-1.amazonaws.com`

![Địa chỉ Bucket website endpoint được khởi tạo tại Region ap-southeast-1](/images/3-BlogPosted/S3_Website_Endpoint.png)

## Bước 3: Cấp quyền đọc công khai

Mở địa chỉ vừa nhận, rất có thể bạn sẽ gặp lỗi `403 Forbidden`. Đừng vội nghĩ là mình cấu hình sai. Bucket mới mặc định bật **Block all public access** để tránh lộ dữ liệu do bất cẩn. Bật website hosting **không** đồng nghĩa với cho phép người ngoài đọc tệp.

Bạn cần làm hai việc:

1. Trong tab **Permissions**, tắt **Block all public access** cho bucket này. Nếu tài khoản cũng đang chặn ở cấp account thì phải điều chỉnh cả ở đó.
2. Gắn **Bucket policy** sau:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PublicReadGetObject",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::oanh-portfolio-2026/*"
    }
  ]
}
```

![Chính sách Bucket policy chỉ cấp quyền đọc công khai s3:GetObject cho website](/images/3-BlogPosted/S3_Bucket_Policy.png)

Policy này tuân theo nguyên tắc **đặc quyền tối thiểu** (least privilege): ai cũng đọc được tệp, nhưng không được liệt kê, ghi đè hay xóa. Vì mọi object trong bucket đều công khai, chỉ nên để ở đây những gì bạn sẵn sàng cho cả thế giới xem.

## Bước 4: Kiểm tra kết quả

Tải lại trang, lỗi 403 biến mất và trang web hiện ra, được phục vụ trực tiếp từ Amazon S3.

![Giao diện trang web tĩnh hiển thị trực tiếp từ Amazon S3 trên trình duyệt](/images/3-BlogPosted/S3_Website_Result.png)

Hãy thử thêm một địa chỉ không tồn tại, ví dụ `/abc`, để chắc chắn `error.html` hoạt động.

## Giới hạn cần biết

- **Chỉ phục vụ nội dung tĩnh.** S3 không chạy mã phía máy chủ. Muốn có biểu mẫu liên hệ hay dữ liệu động, JavaScript trên trang phải gọi sang API bên ngoài, ví dụ Amazon API Gateway kết hợp AWS Lambda.
- **Website endpoint chỉ hỗ trợ HTTP.** Cách làm trong bài hợp để học tập và dựng demo. Khi đưa vào dùng thật, nên đặt **Amazon CloudFront** phía trước để có HTTPS, thêm **Amazon Route 53** nếu dùng tên miền riêng.
- **Muốn giữ bucket riêng tư** thì dùng CloudFront với **Origin Access Control (OAC)**. Lưu ý OAC không dùng được với website endpoint, mà phải trỏ tới REST endpoint của bucket, đồng thời cấu hình lại trang mặc định và trang lỗi trên CloudFront.
- **Muốn tự động deploy từ Git** thì có thể cân nhắc **AWS Amplify Hosting**.

Sơ đồ dưới đây minh họa cách mở rộng từ nền tảng này: CloudFront đứng trước S3 để phục vụ nội dung tĩnh, còn các yêu cầu động đi qua API Gateway tới Lambda, Lambda đọc/ghi dữ liệu vào DynamoDB, và CloudWatch dùng để giám sát.

![Kiến trúc mở rộng: CloudFront và S3 cho nội dung tĩnh, API Gateway, Lambda và DynamoDB cho tính năng động, giám sát bằng CloudWatch](/images/3-BlogPosted/bieu_do.png)

## Chi phí và dọn dẹp

Không có máy chủ chạy nền nên bạn không phải trả tiền tính toán. S3 tính phí chủ yếu theo dung lượng lưu trữ, số yêu cầu (`GET`, `PUT`) và dữ liệu truyền ra internet. Với một portfolio vài megabyte, ít người xem, chi phí thường rất nhỏ. Xem biểu giá hiện hành tại [trang giá của Amazon S3](https://aws.amazon.com/s3/pricing/).

Ba thói quen nên giữ:

- Không để tệp cấu hình nhạy cảm hay khóa bí mật trong bucket công khai.
- Đặt cảnh báo chi phí bằng **AWS Budgets**.
- Thử nghiệm xong thì **Empty** rồi xóa bucket không còn dùng.

## Lời kết

Không phải trang web nào cũng cần bắt đầu bằng một máy chủ ảo. Với trang tĩnh, một bucket S3, hai tệp HTML và một bucket policy là đủ để có mặt trên internet. Khi cần HTTPS, tên miền riêng hay tính năng động, bạn có thể mở rộng dần từ chính nền tảng này.

## Tài liệu tham khảo

- [Hosting a static website using Amazon S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/WebsiteHosting.html)
- [Enabling website hosting](https://docs.aws.amazon.com/AmazonS3/latest/userguide/EnableWebsiteHosting.html)
- [Setting permissions for website access](https://docs.aws.amazon.com/AmazonS3/latest/userguide/WebsiteAccessPermissionsReqd.html)
- [Blocking public access to your Amazon S3 storage](https://docs.aws.amazon.com/AmazonS3/latest/userguide/access-control-block-public-access.html)
- [Amazon S3 bucket naming rules](https://docs.aws.amazon.com/AmazonS3/latest/userguide/bucketnamingrules.html)
- [Restricting access to an Amazon S3 origin](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html)
- [Amazon S3 pricing](https://aws.amazon.com/s3/pricing/)