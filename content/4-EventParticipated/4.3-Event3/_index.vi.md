---
title: "Event 3"
date: 2026-12-12
weight: 3
chapter: false
pre: " <b> 4.3. </b> "
---

# Bài thu hoạch “CLOUD MASTERY x FCAJ: Bùng Nổ Tư Duy CloudOps Thực Chiến”

### Thông Tin Chung Về Sự Kiện

- **Tên sự kiện:** CLOUD MASTERY x FCAJ – Tư Duy CloudOps Thực Chiến (khép lại chuỗi sự kiện Cloud Mastery với hai chủ đề *AI in Enterprise* và *CloudOps*)
- **Thời gian:** Ngày 12/12/2026
- **Địa điểm:** Tầng 26, Tòa nhà Bitexco Financial Tower, TP.HCM
- **Đơn vị đồng tổ chức:** Đại học FPT (FPT University) phối hợp cùng cộng đồng **First Cloud AI Journey (FCAJ – AWS Study Group)**

### Mục Đích Của Sự Kiện

- Trang bị cho sinh viên tư duy **CloudOps thực chiến** theo tiêu chuẩn vận hành hệ thống tại các doanh nghiệp lớn, từ bảo mật mã nguồn, tự động hóa vận hành, thiết kế mạng đa tài khoản đến đảm bảo tính sẵn sàng cao khi xảy ra sự cố hạ tầng.
- Thu hẹp khoảng cách giữa kiến thức lý thuyết trên giảng đường với những bài toán vận hành thực tế (như tắc nghẽn quy trình CloudOps, kết nối mạng chuẩn Ngân hàng hay sự cố "lỗi xám" làm sập kiến trúc Multi-AZ).
- Kết nối sinh viên **Đại học FPT**, các thực tập sinh/thành viên **First Cloud AI Journey (FCAJ)** cùng đội ngũ kỹ sư, chuyên gia Cloud đến từ doanh nghiệp thông qua các phiên chia sẻ chuyên môn và hoạt động tương tác đồng đội.

### Danh Sách Diễn Giả & Điều Phối Chương Trình

- **MC Xuân An** – Dẫn dắt và kết nối xuyên suốt chương trình
- **Anh Duy Khánh** (*NAB – National Australia Bank*) – Diễn giả Session 1
- **Phúc Khang** (*FCAJ Member*) – Diễn giả Session 2
- **Anh Lê Lực** (*LPC Co., Ltd*) & **Anh Duy Khiêm** (*Styl Solutions*) – Đồng diễn giả Session 3
- **Anh Đỗ Hoàng Hiếu** (*LPC Co., Ltd*) – Diễn giả Session 4

### Nội Dung Chính Tiếp Thu

#### Session 1: From Secure Code to Safe Release (Anh Duy Khánh – NAB)

- **Bức tranh toàn cảnh về CloudOps ở doanh nghiệp quy mô lớn:** Trong các hệ thống tài chính – ngân hàng phục vụ lượng lớn người dùng, tốc độ phát hành tính năng mới luôn phải song hành với tính bảo mật và độ ổn định tuyệt đối, không cho phép gián đoạn dịch vụ (zero downtime).
- **Tư duy Shift-Left Security (DevSecOps):**
  - Thay vì để đến giai đoạn kiểm thử cuối hoặc sau khi lên production mới rà soát bảo mật, việc kiểm tra lỗ hổng cần được "dịch sang trái" — thực hiện ngay từ lúc lập trình viên viết code và tạo commit.
  - Tích hợp công cụ quét bảo mật tự động như **Snyk** vào môi trường lập trình và pipeline CI/CD để phát hiện sớm lỗ hổng trong mã nguồn (SAST), thư viện phụ thuộc mã nguồn mở (SCA) và cấu hình hạ tầng (IaC), giúp giảm đáng kể chi phí cũng như rủi ro khắc phục sự cố.
- **Chiến lược phát hành an toàn không gián đoạn (Safe Release & Progressive Delivery):**
  - **Rolling Deployment:** Cập nhật dần từng nhóm instance/container theo đợt thay vì thay thế toàn bộ cùng lúc; tiết kiệm tài nguyên nhưng thời gian rollback lâu hơn nếu phát hiện lỗi muộn.
  - **Blue/Green Deployment:** Duy trì hai môi trường đồng nhất (Blue đang phục vụ người dùng, Green chạy phiên bản mới); sau khi kiểm thử trên Green hoàn tất mới chuyển lưu lượng sang, cho phép quay lui (rollback) gần như tức thời khi có bất thường.
  - **Canary Release:** Mở thử nghiệm phiên bản mới cho một tỷ lệ nhỏ lưu lượng thực tế (ví dụ 5% → 20% → 100%), theo dõi sát các chỉ số lỗi và độ trễ trước khi mở rộng toàn hệ thống.
  - **Feature Flags (Feature Toggles):** Tách rời bước **triển khai code (Deployment)** khỏi bước **mở tính năng cho người dùng (Release)**, giúp đội vận hành bật/tắt tức thời một tính năng gặp sự cố trên production mà không cần build hay deploy lại.

#### Session 2: Build, Heal, Break – The Journey Toward Autonomous Cloud Operations on AWS (Phúc Khang – FCAJ Member)

- **Bài toán "nút thắt cổ chai" trong vận hành truyền thống:** Khi số lượng dịch vụ và nhóm phát triển mở rộng, đội ngũ CloudOps dễ bị quá tải bởi hàng loạt yêu cầu cấp phát hạ tầng, dựng môi trường test và xử lý sự cố thủ công qua ticket.
- **Hành trình tự động hóa trọn vòng đời vận hành qua 3 giai đoạn:**
  - **Build (Nền tảng tự phục vụ & Môi trường tạm):** Xây dựng Internal Developer Platform (IDP) bằng **Backstage** để lập trình viên tự khởi tạo tài nguyên theo khuôn mẫu chuẩn (Golden Paths) đã tích hợp sẵn chính sách bảo mật. Kết hợp cơ chế tự động tạo **môi trường tạm (Ephemeral Environments)** gắn với từng **Pull Request** và tự động thu hồi khi PR đóng/merge, vừa tăng tốc kiểm thử vừa tối ưu chi phí AWS.
  - **Break (Chủ động thử thách hệ thống với Chaos Engineering):** Thay vì bị động chờ sự cố xảy ra, sử dụng **AWS Fault Injection Service (AWS FIS)** để chủ động tiêm lỗi có kiểm soát (ngắt kết nối, tăng độ trễ, gây tải CPU/RAM, dừng instance/task) với giới hạn phạm vi ảnh hưởng (blast radius) và điều kiện dừng an toàn (stop conditions), qua đó kiểm chứng khả năng chịu lỗi thực sự của kiến trúc.
  - **Heal (Vòng lặp tự chữa lành tiến tới Agentic Ops):** Kết nối hệ thống giám sát và cảnh báo (CloudWatch Alarms, EventBridge) với các kịch bản tự động khôi phục (runbook tự động qua AWS Systems Manager Automation / Lambda) nhằm khép kín vòng lặp phát hiện – chẩn đoán – khắc phục, từng bước tiến tới mô hình **Autonomous / Agentic Cloud Operations** (vận hành tự chủ có AI Agent hỗ trợ).

#### Session 3: VPC Peering & Transit Gateway – Connecting the Sky (Anh Lê Lực – LPC Co., Ltd & Anh Duy Khiêm – Styl Solutions)

- **Bài toán phân tách đa tài khoản (Multi-Account) trong Ngân hàng:** Các tổ chức tài chính áp dụng mô hình chia tách nghiêm ngặt nhiều tài khoản AWS theo môi trường (Prod, Non-Prod) và chức năng (Security, Shared Services, Network, Core Banking...) để cô lập phạm vi rủi ro và đáp ứng yêu cầu tuân thủ.
- **Khi nào dùng VPC Peering, khi nào dùng AWS Transit Gateway:**
  - **VPC Peering:** Kết nối trực tiếp điểm-nối-điểm (1-1) giữa hai VPC, không hỗ trợ định tuyến bắc cầu (non-transitive), độ trễ thấp và không tốn phí duy trì cổng kết nối theo giờ (chỉ tính phí truyền dữ liệu). Rất hiệu quả khi số lượng VPC nhỏ và luồng giao tiếp đơn giản, nhưng khi số VPC tăng lớn sẽ dẫn đến mô hình lưới phức tạp (full-mesh) khó quản lý bảng định tuyến.
  - **AWS Transit Gateway (TGW):** Hoạt động như một trạm trung chuyển trung tâm theo mô hình **Hub-and-Spoke**, kết nối hàng chục đến hàng trăm VPC và mạng nội bộ về một điểm quản trị duy nhất, hỗ trợ nhiều bảng định tuyến độc lập để phân vùng lưu lượng rõ ràng.
- **Kiến trúc Inspection VPC & Kết nối Hybrid Cloud tối ưu:**
  - **Inspection VPC tập trung:** Định tuyến các luồng lưu lượng quan trọng giữa các VPC hoặc ra/vào Internet đi qua một VPC kiểm tra bảo mật chuyên biệt (đặt AWS Network Firewall / thiết bị tường lửa) gắn với Transit Gateway để kiểm soát gói tin thống nhất.
  - **Hybrid Cloud (VPN & Direct Connect):** Kết hợp **AWS Site-to-Site VPN** (triển khai nhanh, mã hóa qua Internet, đóng vai trò kết nối linh hoạt hoặc đường dự phòng) và **AWS Direct Connect** (đường truyền riêng ổn định, băng thông cao, độ trễ thấp kết nối trực tiếp từ Data Center lên AWS). Hai diễn giả cũng phân tích bài toán cân đối giữa yêu cầu bảo mật và chi phí (phí TGW attachment, phí xử lý dữ liệu trên mỗi GB).

#### Session 4: Collapse or Survive – Khi Một Availability Zone (AZ) Sập (Anh Đỗ Hoàng Hiếu – LPC Co., Ltd)

- **Nghịch lý Multi-AZ ngoài thực tế:** Nhiều hệ thống được vẽ sơ đồ Multi-AZ đúng lý thuyết nhưng vẫn sập dây chuyền khi một AZ gặp sự cố do còn tồn tại phụ thuộc chéo giữa các AZ (cross-AZ calls), cấu hình health check quá đơn giản hoặc các AZ còn lại không đủ tài nguyên gánh toàn bộ tải chuyển sang.
- **Nhận diện "Lỗi xám" (Gray Failure):**
  - Khác với lỗi sập hoàn toàn (hard failure — máy chủ tắt hẳn, dễ dàng bị loại khỏi bộ cân bằng tải), **Gray Failure** là trạng thái hệ thống suy giảm ngầm hoặc lỗi cục bộ: mạng chập chờn, độ trễ tăng vọt ở một số phân đoạn, một dịch vụ phụ thuộc trong AZ bị treo nhưng endpoint `/health` cơ bản vẫn trả về `200 OK`.
  - Sự sai lệch góc nhìn giám sát (*differential observability*) khiến Load Balancer vẫn tiếp tục đổ lưu lượng vào AZ đang gặp lỗi xám, làm cạn kiệt kết nối và kéo sập cả ứng dụng.
- **Các chỉ số sống còn trong thiết kế độ tin cậy (SLO, RTO, RPO):**
  - **SLO (Service Level Objective):** Mục tiêu chất lượng dịch vụ đo lường được (tỉ lệ request thành công, độ trễ p95/p99, tỷ lệ uptime cam kết).
  - **RTO (Recovery Time Objective):** Thời gian tối đa cho phép để khôi phục dịch vụ trở lại trạng thái hoạt động chấp nhận được sau sự cố.
  - **RPO (Recovery Point Objective):** Lượng dữ liệu tối đa chấp nhận tổn thất tính theo khoảng thời gian đồng bộ/sao lưu.
- **Nguyên tắc Dự phòng tĩnh (Static Stability) & Ứng cứu bằng ARC Zonal Shift:**
  - **Static Stability:** Hệ thống cần được cấp phát dư năng lực tính toán ở các AZ lành mạnh và hoạt động độc lập theo từng vùng (zonal isolation), không trông chờ vào việc gọi Control Plane để autoscale hay tạo tài nguyên mới ngay giữa lúc sự cố vùng đang diễn ra.
  - **Amazon Application Recovery Controller (ARC) – Zonal Shift:** Cho phép kỹ sư vận hành lập tức "cắt" và chuyển toàn bộ lưu lượng ra khỏi AZ đang bị nghi ngờ gặp lỗi xám sang các AZ khỏe mạnh còn lại chỉ trong vài phút (ưu tiên cứu dịch vụ để đảm bảo RTO trước, điều tra nguyên nhân gốc rễ sau).

#### Hoạt Động Tương Tác: Đại Chiến “Đồng Lòng Diệt Boss”

- Khép lại 4 phiên học thuật là minigame tương tác thời gian thực **"Đồng Lòng Diệt Boss"** — nền tảng game hóa do chính đội ngũ nội bộ FCAJ tự phát triển.
- Gần **200 sinh viên** tại hội trường cùng hợp lực trả lời các câu hỏi tình huống CloudOps bám sát nội dung 4 session để trừ máu và hạ gục Boss, tạo nên bầu không khí cổ vũ sôi nổi và giúp củng cố kiến thức vừa học một cách trực quan, đáng nhớ.

### Những Gì Học Được

#### Tư Duy DevSecOps & Tự Động Hóa Vận Hành

- **Shift-Left Security & Safe Release:** Bảo mật phải bắt đầu từ dòng code đầu tiên (quét Snyk sớm trong pipeline) và việc đưa tính năng lên production cần đi kèm chiến lược giảm thiểu rủi ro (Blue/Green, Canary, Feature Flags).
- **Từ vận hành thủ công sang Autonomous CloudOps:** Chuẩn hóa nền tảng tự phục vụ (Backstage, môi trường tạm theo PR), chủ động kiểm chứng độ bền bằng Chaos Engineering (AWS FIS) và xây dựng cơ chế tự phục hồi khép kín là hướng đi tất yếu để giải phóng đội ngũ CloudOps khỏi công việc lặp lại.

#### Kiến Trúc Mạng Doanh Nghiệp & Độ Tin Cậy Hệ Thống (Resilience)

- **Đánh đổi thiết kế trong kết nối đa VPC:** Hiểu rõ ranh giới lựa chọn giữa **VPC Peering** (đơn giản, tiết kiệm ở quy mô nhỏ) và **Transit Gateway + Inspection VPC** (quản trị tập trung, kiểm soát bảo mật chuẩn ngân hàng ở quy mô đa tài khoản và Hybrid Cloud).
- **Tư duy thiết kế chống chịu lỗi thực tế:** Multi-AZ không tự động đồng nghĩa với không bao giờ sập; cần tính đến **Gray Failure**, xác định rõ **SLO/RTO/RPO**, áp dụng **Static Stability** và chuẩn bị sẵn công cụ cô lập vùng lỗi nhanh như **ARC Zonal Shift**.

#### Định Hướng Nghề Nghiệp & Tinh Thần Cộng Đồng

- Hiểu rõ hơn tiêu chuẩn khắt khe về vận hành hệ thống tại các doanh nghiệp lớn và tổ chức tài chính trong bối cảnh AI và Cloud đang phát triển nhanh.
- Thấy được năng lực sáng tạo của chính các thành viên FCAJ thông qua bài trình bày chuyên sâu và nền tảng game tương tác nội bộ phục vụ hàng trăm người dùng đồng thời.

### Ứng Dụng Vào Công Việc

- **Áp dụng Shift-Left Security vào dự án thực tập:** Duy trì quét bí mật tự động bằng `gitleaks`, chạy unit test (`pytest`) trong GitHub Actions và xác thực triển khai qua **OIDC IAM Role** (không lưu access key tĩnh) ngay trong pipeline CI/CD của hệ thống phân tích review.
- **Định lượng mục tiêu vận hành (SLO) và hoàn thiện giám sát:** Xác định rõ tiêu chí đo lường được cho hệ thống (như độ trễ API `/analyze` p95 < 2 giây, xử lý lô 1.000 review < 1 phút), kết hợp CloudWatch EMF, Metric Math Alarms, Dead-Letter Queue (DLQ) và SNS để phát hiện bất thường sớm thay vì chỉ kiểm tra trạng thái bề mặt.
- **Rèn thói quen kiểm thử kịch bản lỗi (Break to Heal):** Chủ động thử nghiệm các tình huống lỗi biên (dữ liệu hỏng đẩy vào DLQ, vượt ngưỡng throttling 429, test hỏng chặn deploy) để đảm bảo hệ thống xử lý an toàn khi gặp sự cố thật.
- **Củng cố kiến thức kiến trúc mạng AWS:** Vận dụng bài học so sánh VPC Peering, Transit Gateway và Inspection VPC làm nền tảng cho các bài toán kiến trúc đa tài khoản doanh nghiệp trong tương lai.

### Trải nghiệm trong event

Tham gia buổi workshop **CLOUD MASTERY x FCAJ (12/12)** tại tầng 26 tòa nhà Bitexco là một trải nghiệm bùng nổ cả về hàm lượng kiến thức chuyên môn lẫn năng lượng kết nối cộng đồng. Một số ấn tượng đáng nhớ nhất:

#### Học hỏi trực tiếp từ các bài toán thực chiến của doanh nghiệp
- Các diễn giả đến từ **NAB**, **LPC Co., Ltd**, **Styl Solutions** và cộng đồng **FCAJ** không chỉ dừng lại ở khái niệm dịch vụ AWS mà đi thẳng vào những tình huống "xương máu" ngoài thực tế: từ việc phát hành phần mềm không downtime, giải quyết quá tải đội vận hành, phân tách mạng chuẩn ngân hàng cho đến những pha xử lý khi cả một Availability Zone gặp lỗi xám.
- Cách dẫn dắt nhiệt huyết của MC **Xuân An** cùng lối trình bày nhiều tình huống bất ngờ ("bẻ lái" từ lý thuyết sang sự cố thực tế) giúp buổi sáng 4 session liên tiếp luôn giữ được sự tập trung cao.

#### Bầu không khí sôi động với đại chiến "Đồng Lòng Diệt Boss"
- Phần game tương tác cuối chương trình trên nền tảng do chính đội ngũ FCAJ xây dựng đã gắn kết gần 200 sinh viên trong hội trường thành một tập thể cùng thảo luận, hô vang cổ vũ nhau chọn đáp án đúng để hạ Boss, biến phần ôn tập kiến thức CloudOps thành kỷ niệm rất hào hứng.

#### Giao lưu cùng sinh viên Đại học FPT và cộng đồng FCAJ
- Có cơ hội gặp gỡ, trao đổi góc nhìn học tập và định hướng nghề nghiệp Cloud/DevOps với các bạn sinh viên Đại học FPT, các bạn thực tập sinh FCAJ cũng như đội ngũ Mentor/Admin tận tâm của chương trình.

#### Bài học rút ra
- Xây dựng được ứng dụng chạy đúng tính năng mới chỉ là bước khởi đầu; để hệ thống vận hành bền vững trong doanh nghiệp cần tư duy **bảo mật từ sớm**, **tự động hóa khép kín**, **mạng phân tách chặt chẽ** và **sẵn sàng phương án sống sót trước sự cố hạ tầng**.

#### Hình ảnh tham gia sự kiện

![Hình ảnh tham gia Cloud Mastery x FCAJ - 1](/images/4-Event/4.3-Event3/Event1.jpg)

![Hình ảnh tham gia Cloud Mastery x FCAJ - 2](/images/4-Event/4.3-Event3/Event2.jpg)

### Bài Học Rút Ra

- **Về DevSecOps & Tự động hóa:** Tích hợp bảo mật ngay từ giai đoạn viết code (**Shift-Left Security** với Snyk/quét secret), áp dụng các chiến lược phát hành an toàn (Rolling, Blue/Green, Canary, Feature Flags) và tự động hóa vòng đời **Build – Break – Heal** giúp hệ thống vừa phát triển nhanh vừa ổn định.
- **Về Kiến trúc mạng & Độ sẵn sàng cao:** Lựa chọn đúng giữa **VPC Peering** và **Transit Gateway** (kèm Inspection VPC, VPN/Direct Connect) theo quy mô đa tài khoản; đồng thời thiết kế Multi-AZ phải tính đến **Gray Failure**, bám sát **SLO/RTO/RPO**, đảm bảo **Static Stability** và chủ động cô lập vùng lỗi bằng **ARC Zonal Shift**.
- **Về Hành trang nghề nghiệp:** Sự cọ xát với các bài toán thực tế từ doanh nghiệp và sự gắn kết trong cộng đồng **First Cloud AI Journey** là động lực lớn để tiếp tục rèn luyện tư duy vận hành hệ thống chuyên nghiệp trong kỷ nguyên Cloud & AI.
