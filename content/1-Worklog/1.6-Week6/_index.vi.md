---
title: "Worklog Tuần 6"
date: 2026-11-02
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

### Mục tiêu tuần 6:

* Hiểu IAM User, IAM Role, Policy và sự khác nhau giữa Access Key (dài hạn) với thông tin xác thực tạm thời do STS cấp.
* Hiểu vì sao không nên đặt Access Key trong code và vì sao nên dùng IAM Role gắn vào EC2.
* Hiểu cách host web tĩnh (Single Page Application) trên Amazon S3.
* Hiểu Amazon API Gateway, Lambda proxy integration và CORS.
* Nắm luồng hoạt động của ứng dụng Serverless: S3, API Gateway, Lambda, DynamoDB.
* Thực hành các lab của workshop 048 và 135 để kiểm chứng kiến thức.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --------- | ------------ | --------------- | -------------- |
| 2 | - Tìm hiểu AWS IAM <br>&emsp; + IAM User, IAM Policy (ví dụ `AmazonS3FullAccess`), IAM Role (trust policy và permission policy) <br>&emsp; + Nguyên tắc Least Privilege <br> - Tìm hiểu Access Key <br>&emsp; + Thông tin xác thực dài hạn, Secret chỉ hiển thị một lần khi tạo <br> - **Thực hành:** chuẩn bị và tạo Access Key <br>&emsp; + Tạo EC2 Instance và S3 Bucket `s3-instancerole-001` <br>&emsp; + Tạo IAM User `iamaccesskey` (Programmatic access) gắn `AmazonS3FullAccess`, lưu Access key ID và Secret access key | 02/11/2026 | 02/11/2026 | <https://000048.awsfcaj.com/> |
| 3 | - Tìm hiểu rủi ro của Access Key <br>&emsp; + Dễ lộ khi đưa code lên GitHub, ứng dụng chạy với toàn quyền của user <br> - Tìm hiểu IAM Role cho EC2 <br>&emsp; + Instance Profile, EC2 metadata, STS cấp thông tin tạm thời có thời hạn và tự làm mới <br>&emsp; + Cách AWS SDK tự tìm thông tin xác thực, nên không cần `aws configure` <br> - **Thực hành:** so sánh Access Key và IAM Role <br>&emsp; + Upload file lên S3 bằng script boto3 dùng Access Key <br>&emsp; + Tạo IAM Role `ec2roles3upload` (use case EC2, `AmazonS3FullAccess`) và gán cho EC2 <br>&emsp; + Upload lại bằng script không có key, kiểm tra thông tin tạm thời qua EC2 metadata, chạy `aws s3 ls` <br>&emsp; + Dọn dẹp: EC2, S3 bucket, IAM User và IAM Role | 03/11/2026 | 03/11/2026 | <https://000048.awsfcaj.com/> |
| 4 | - Tìm hiểu kiến trúc workshop 135 <br>&emsp; + Front-end trên S3 gọi Lambda qua API Gateway, tái sử dụng tài nguyên của workshop 133 và 134 <br> - Tìm hiểu S3 Static website hosting <br>&emsp; + Cần tắt Block Public Access và có bucket policy `s3:GetObject` <br>&emsp; + Error document là `index.html` để Single Page Application không báo 404 khi reload <br>&emsp; + Account Regional namespace so với Global namespace <br> - Tìm hiểu Lambda proxy integration <br>&emsp; + Dữ liệu người dùng nằm trong `event["body"]` dưới dạng chuỗi JSON, cần `json.loads` <br> - **Thực hành:** Front-end Deployment <br>&emsp; + Tạo bucket `fcajdmswebstore`, bật Static website hosting, thêm bucket policy <br>&emsp; + `npm run build`, upload `dist` lên S3 bằng `aws s3 cp`, truy cập website endpoint và đăng nhập <br>&emsp; + Cập nhật Lambda `upload_document` dùng `json.loads(event["body"])` | 04/11/2026 | 04/11/2026 | <https://000135.awsfcaj.com/> |
| 5 | - Tìm hiểu Amazon API Gateway <br>&emsp; + Resource, method, integration, stage, Invoke URL <br>&emsp; + API Gateway tự cấp quyền gọi Lambda khi tạo method <br> - Tìm hiểu CORS <br>&emsp; + Trình duyệt chặn request khác nguồn gốc, preflight dùng method OPTIONS <br>&emsp; + Enable CORS tạo OPTIONS, CORS header của request thật do Lambda trả về <br> - **Thực hành:** Config API Gateway <br>&emsp; + Tạo REST API `fcaj-dms-api` (Regional) với `/docs` (POST) và `/docs/{id}` (GET, DELETE) tích hợp 3 Lambda, bật Lambda proxy integration <br>&emsp; + Thêm query string `file` cho DELETE, bật CORS cho cả hai resource <br>&emsp; + Deploy stage `dev`, ghi lại Invoke URL | 05/11/2026 | 05/11/2026 | <https://000135.awsfcaj.com/> |
| 6 | - Tìm hiểu cách kiểm thử và gỡ lỗi <br>&emsp; + Lỗi 502 khi Lambda không xử lý được request (ví dụ thiếu tham số `file`) <br>&emsp; + Lỗi 404 khi reload đường dẫn SPA và lỗi CORS ở ô Search (API tìm kiếm có ở workshop 138) đều là dự kiến <br> - **Thực hành:** Test và dọn dẹp <br>&emsp; + Test API đọc, ghi, xóa bằng Postman, đối chiếu bảng DynamoDB **Documents** <br>&emsp; + Cập nhật `APP_API_URL` và `Upload.jsx`, build lại, test upload, xem danh sách, xóa, tải file trên front-end, kiểm tra DynamoDB và S3 <br>&emsp; + Dọn dẹp: API Gateway, 3 Lambda, bảng DynamoDB, S3 bucket, Amplify sandbox (`npx ampx sandbox delete`) | 06/11/2026 | 06/11/2026 | <https://000135.awsfcaj.com/> |


### Kết quả đạt được tuần 6:

* Hiểu IAM và hai cách cấp quyền cho ứng dụng:
  * Access Key là thông tin dài hạn, dễ lộ nên không nên đặt trong code
  * IAM Role trên EC2 dùng thông tin tạm thời do STS cấp, tự làm mới, an toàn hơn
* Hiểu cách host web tĩnh trên S3 và xử lý định tuyến của Single Page Application.
* Hiểu API Gateway và Lambda proxy integration: cấu trúc resource, method, stage và cách dữ liệu request đến Lambda.
* Hiểu CORS và cách xử lý các lỗi thường gặp (502, 404, CORS).
* Nắm luồng hoạt động của ứng dụng Serverless và biết API hiện chưa có xác thực, sẽ được bảo vệ ở các workshop sau.
* Hoàn thành các lab workshop 048 (Access Key, IAM Role) và workshop 135 (S3, API Gateway, Postman, front-end) và dọn dẹp tài nguyên để chuẩn bị cho workshop 136.