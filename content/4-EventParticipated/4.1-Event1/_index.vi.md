---
title: "Event 1"
date: 2026-12-07
weight: 1
chapter: false
pre: " <b> 4.1. </b> "
---

# Bài thu hoạch “AWS STUDENT COMMUNITY DAY VIETNAM 2026”

### Thông Tin Chung Về Sự Kiện

- **Tên sự kiện:** AWS STUDENT COMMUNITY DAY VIETNAM 2026

### Mục Đích Của Sự Kiện

- Chia sẻ góc nhìn thực tế về thị trường nhân lực IT hiện nay và định hướng phát triển cho sinh viên thông qua chương trình **First Cloud AI Journey**.
- Cung cấp kiến thức nền tảng và tư duy **bảo vệ hệ thống theo nhiều lớp (Defense-in-Depth)**, đặc biệt là bảo mật mạng và VPC trên AWS.
- Chia sẻ kinh nghiệm xử lý sự cố thực tế, tư duy phân tích nguyên nhân gốc rễ (**Prove IT** – chuỗi nhân quả).
- Kết nối các **AWS Cloud Club** tại các trường đại học (UTE, ĐH Sài Gòn, HUFLIT, ...) để cùng học hỏi, chia sẻ hành trình xây dựng và phát triển cộng đồng sinh viên.

### Danh Sách Diễn Giả

- **Anh Nguyễn Gia Hưng** – Đại diện AWS / Người dẫn dắt cộng đồng First Cloud AI Journey
- **Anh Kha** – Chuyên gia Security (chia sẻ về Cloud & Network Security trên AWS)
- **Hồ Đặng Thái Duy** – Đại diện AWS Cloud Club Trường ĐH Sư phạm Kỹ thuật TP.HCM (UTE)
- **Trương Gia Học & Lương Cẩm Đoàn** – Đại diện AWS Cloud Club Trường ĐH Sài Gòn (SGU)
- **Trung Kiên & Nghị** – Đại diện AWS Cloud Club Trường ĐH Ngoại ngữ - Tin học TP.HCM (HUFLIT)
- **Trần Đoàn Công Lý & Lê Ngọc Thi** – Đại diện cộng đồng sinh viên

### Nội Dung Chính Tiếp Thu

#### Thực tế thị trường IT & Vai trò của First Cloud AI Journey (Anh Gia Hưng)

- **Bối cảnh cạnh tranh khốc liệt:** Công nghệ thay đổi nhanh, yêu cầu tuyển dụng đối với sinh viên thực tập và fresher ngày càng cao. Một công ty quy mô ~120 nhân sự có thể chỉ có ~4 vị trí junior/fresher trong khi có tới ~1.000 sinh viên ứng tuyển.
- **Bằng cấp chỉ là điều kiện cần:** Việc qua môn hay có bằng đại học không còn là lợi thế cạnh tranh mà chỉ là mức tối thiểu. Doanh nghiệp quan tâm bạn **làm được gì**, **giải quyết được bài toán gì** và **ai biết đến năng lực đó của bạn**.
- **Sứ mệnh của First Cloud AI Journey:** Không chỉ truyền đạt lý thuyết mà trao cơ hội cho sinh viên tự xây dựng sản phẩm thực tế và giới thiệu sản phẩm đến doanh nghiệp, hướng tới nhóm top 0,5% trong khoảng 70.000 sinh viên IT ra trường mỗi năm.

#### Bảo mật hệ thống & Bảo mật mạng trên AWS (Anh Kha)

- **Nguồn gốc rủi ro bảo mật:** Phần lớn lỗ hổng và rủi ro đều xuất phát từ **yếu tố con người** (cấu hình sai dẫn đến bị tấn công) và hiện nay có thêm rủi ro từ **AI** khi cấp quyền cấu hình thiếu kiểm soát.
- **4 trụ cột công nghệ hiện đại:** Dữ liệu (Data), Cloud (các doanh nghiệp lớn hiện vận hành khoảng 70–80% hệ thống trên Cloud), AI và Tự động hóa.
- **Tại sao phải bảo mật mạng đầu tiên:** Khi dựng hệ thống trên Cloud, hạ tầng mạng (VPC, kết nối internet, định tuyến) luôn là lớp được thiết lập đầu tiên trước mọi dịch vụ khác.
- **Mô hình bảo vệ hệ thống theo nhiều lớp:**
  - **Lớp biên** → **Lớp mạng** → **Ứng dụng** → **Kiểm tra** → **Giám sát**.
  - Nguyên tắc cốt lõi: **Tách biệt hệ thống**, **Kiểm soát rủi ro** và **Kiểm tra liên tục**.
- **Các dịch vụ bảo mật trên AWS:**
  - **Amazon VPC:** Nền tảng mạng ảo cô lập hệ thống.
  - **Security Group & Network ACLs:** Kiểm soát lưu lượng ở mức instance (stateful) và subnet (stateless).
  - **Route Table / Transit Gateway (TGW):** Định tuyến và phân tách lưu lượng giữa các VPC.
  - **AWS Network Firewall:** Tường lửa lớp mạng kiểm tra và lọc gói tin chuyên sâu.
  - **AWS WAF / AWS Shield:** Bảo vệ ứng dụng web và chống tấn công DDoS ở lớp biên/ứng dụng.
  - **Route 53 Resolver DNS Firewall:** Lọc và chặn các truy vấn DNS độc hại.

#### Chia sẻ từ các trường đại học: Tổng quan Community Cloud (Hồ Đặng Thái Duy – UTE)

- **Tổng quan về Community Cloud & Đơn vị đồng hành:**
  - Giới thiệu hệ sinh thái cộng đồng Cloud sinh viên và vai trò kết nối kiến thức giữa nhà trường – cộng đồng – doanh nghiệp.
  - Các đơn vị đồng hành tiêu biểu: **First AWS** và **Liên minh cộng đồng Khoa CNTT**.
- **8 sự kiện nổi bật:** Điểm lại 8 sự kiện tiêu biểu đã được tổ chức, giúp sinh viên tiếp cận các chủ đề từ nền tảng Cloud đến thực hành chuyên sâu.
- **Từ cơ hội đến trưởng thành:**
  - Chia sẻ câu chuyện cá nhân qua hình ảnh *"Hành trình sang sông"* và *"Một bước đi của mình"* — nhấn mạnh rằng mỗi bước chủ động tham gia cộng đồng đều là một bước chuyển mình giúp sinh viên trưởng thành hơn về kỹ năng lẫn tư duy.
- **Cùng tham gia, cùng học hỏi:**
  - Khuyến khích sinh viên mạnh dạn **tham gia sự kiện**, **gia nhập cộng đồng** và tận dụng tối đa **giá trị khi tham gia** (kiến thức thực tiễn, mentor dẫn dắt, môi trường đồng đội cùng tiến).

#### Chia sẻ từ các trường đại học: Prove IT & Truy tìm nguyên nhân sự cố (Trương Gia Học & Lương Cẩm Đoàn – ĐH Sài Gòn)

- **Round 1 – Let's see our journey:**
  - Mở đầu bằng tình huống thực tế về **sự cố Outlook** để minh họa cách một lỗi tưởng chừng đơn giản có thể ảnh hưởng đến cả quy trình vận hành.
  - Giới thiệu **What is Prove IT**: Cách tiếp cận có hệ thống nhằm chứng minh và truy vết nguyên nhân vấn đề dựa trên dữ liệu và bằng chứng thực tế.
  - **Khái niệm lõi – Chuỗi nhân quả (Causal Chain):** Phân tích mối liên hệ nguyên nhân – kết quả theo từng mắt xích để không bị nhầm lẫn giữa *triệu chứng* và *nguyên nhân gốc rễ*.
  - Chia sẻ kinh nghiệm thực tế qua **Our first report, before Arena Day**: quá trình chuẩn bị báo cáo đầu tiên, những khó khăn gặp phải và bài học rút ra trước ngày thi đấu/trình bày.
- **Round 2 – Find the cause:**
  - Đi sâu vào quy trình điều tra, khoanh vùng và loại trừ để tìm ra nguyên nhân gốc rễ (root cause) của sự cố.
- **Summary:**
  - Tổng kết lại tư duy phân tích chuỗi nhân quả, tầm quan trọng của việc ghi nhận bằng chứng và viết báo cáo kỹ thuật rõ ràng.

#### Chia sẻ từ các trường đại học: Hành trình 3 năm Club HUFLIT & Giao lưu cộng đồng

- **Hành trình 3 năm của Club HUFLIT (Trung Kiên & Nghị):**
  - Nhìn lại chặng đường 3 năm hình thành và phát triển của câu lạc bộ tại HUFLIT, từ những ngày đầu xây dựng nhân sự, tổ chức các buổi chia sẻ nội bộ đến việc duy trì ngọn lửa cộng đồng qua nhiều thế hệ sinh viên.
- **Chia sẻ từ Trần Đoàn Công Lý & Lê Ngọc Thi:**
  - Đóng góp thêm góc nhìn về tinh thần gắn kết giữa các thành viên, sự phối hợp giữa các Cloud Club liên trường và động lực học hỏi liên tục trong cộng đồng AWS.

### Những Gì Học Được

#### Tư Duy Bảo Mật & Vận Hành

- **Defense-in-Depth mindset:** Không dựa vào một lớp bảo vệ duy nhất mà phải thiết kế bảo mật nhiều lớp từ lớp biên, lớp mạng, ứng dụng đến kiểm tra và giám sát.
- **Con người là yếu tố then chốt:** Đa số rủi ro đến từ cấu hình sai của con người (hoặc AI thiếu kiểm soát), nên việc **kiểm soát rủi ro** và **kiểm tra liên tục** là bắt buộc.
- **Causal Chain (Chuỗi nhân quả):** Tư duy truy vết từ triệu chứng ngược về nguyên nhân gốc rễ khi xử lý sự cố (như bài học từ Prove IT và sự cố Outlook).

#### Kiến Trúc Kỹ Thuật Trên AWS

- **VPC & Tách biệt hệ thống:** Hiểu rõ vai trò nền tảng của VPC, Route Table và Transit Gateway (TGW) trong việc cô lập và định tuyến an toàn.
- **Phân biệt các lớp kiểm soát mạng:** Security Group, Network ACLs, Network Firewall, WAF/Shield và DNS Firewall — mỗi dịch vụ đảm nhận một lớp bảo vệ riêng biệt.

#### Định Hướng Nghề Nghiệp & Cộng Đồng

- **Build real products:** Không chỉ học để qua môn mà cần làm sản phẩm thật, giải quyết vấn đề thật để tạo lợi thế cạnh tranh.
- **Giá trị của cộng đồng:** Tham gia các Cloud Club (UTE, SGU, HUFLIT) và First Cloud AI Journey giúp mở rộng góc nhìn, học hỏi từ các anh/chị đi trước và rèn kỹ năng làm việc thực tế.

### Ứng Dụng Vào Công Việc

- **Rà soát kiến trúc mạng AWS:** Áp dụng tư duy tách biệt hệ thống khi thiết kế VPC, cấu hình chặt chẽ Security Group, Network ACLs và Route Table cho các bài lab/project thực tập.
- **Tăng cường giám sát & kiểm tra:** Bổ sung thói quen kiểm tra cấu hình bảo mật liên tục để tránh lỗi chủ quan từ con người.
- **Áp dụng chuỗi nhân quả khi debug:** Khi gặp lỗi hệ thống hoặc sự cố dịch vụ, thực hiện phân tích theo chuỗi nhân quả (Prove IT) và ghi chép lại thành báo cáo rõ ràng thay vì chỉ sửa lỗi tạm thời.
- **Chủ động tham gia cộng đồng:** Tiếp tục theo dõi và tham gia các sự kiện của First Cloud AI Journey và AWS Cloud Club để cập nhật kiến thức mới.

### Trải nghiệm trong event

Tham gia sự kiện chia sẻ từ cộng đồng AWS Cloud và các trường đại học là một trải nghiệm rất thực tế và nhiều cảm hứng, giúp tôi vừa củng cố kiến thức bảo mật hạ tầng AWS vừa nhìn rõ hơn bức tranh phát triển bản thân trong ngành IT. Một số trải nghiệm nổi bật:

#### Học hỏi từ các diễn giả có chuyên môn cao
- Những chia sẻ thẳng thắn từ anh **Gia Hưng** giúp tôi nhận thức rõ áp lực cạnh tranh của thị trường tuyển dụng hiện tại và lý do phải nghiêm túc đầu tư vào năng lực thực chiến.
- Phần trình bày của anh **Kha** giúp tôi hệ thống hóa lại kiến thức bảo mật mạng trên AWS một cách mạch lạc, từ nguyên lý đến từng dịch vụ cụ thể.

#### Trải nghiệm kỹ thuật thực tế
- Hình dung rõ cách tổ chức bảo vệ hệ thống theo nhiều lớp trên AWS: từ **lớp biên** (WAF/Shield, DNS Firewall) vào **lớp mạng** (VPC, NACL, Route Table/TGW, Network Firewall), **ứng dụng** (Security Group) đến **kiểm tra & giám sát**.
- Tiếp cận phương pháp phân tích sự cố **Prove IT** với khái niệm **chuỗi nhân quả** thông qua ví dụ sự cố Outlook thực tế.

#### Kết nối và trao đổi với các Cloud Club trường đại học
- Được lắng nghe hành trình đa dạng từ các đại diện sinh viên: mô hình **Community Cloud** và 8 sự kiện nổi bật tại **UTE** (Hồ Đặng Thái Duy), tư duy **Prove IT** tại **ĐH Sài Gòn** (Trương Gia Học & Lương Cẩm Đoàn), câu chuyện bền bỉ **3 năm xây dựng Club HUFLIT** (Trung Kiên & Nghị) cùng chia sẻ từ **Trần Đoàn Công Lý & Lê Ngọc Thi**.
- Cảm nhận rõ tinh thần *"Cùng tham gia, cùng học hỏi"* và giá trị kết nối mà liên minh cộng đồng các trường mang lại.

#### Bài học rút ra
- Bảo mật hệ thống phải bắt đầu từ nền tảng mạng (VPC) và tư duy bảo vệ nhiều lớp, tách biệt hệ thống, kiểm tra liên tục.
- Khi xử lý sự cố cần đi tìm nguyên nhân gốc rễ theo chuỗi nhân quả thay vì chỉ xử lý bề mặt.
- Sự chủ động tham gia cộng đồng và làm sản phẩm thực tế là chìa khóa để trưởng thành từ cơ hội.

#### Hình ảnh tham gia sự kiện

![Hình ảnh tham gia AWS Student Community Day Vietnam 2026 - 1](/images/4-Event/4.1-Event1/Event1.jpg)

![Hình ảnh tham gia AWS Student Community Day Vietnam 2026 - 2](/images/4-Event/4.1-Event1/Event2.jpg)


### Bài Học Rút Ra 

- **Về kỹ thuật:** Bảo mật trên AWS phải bắt đầu từ nền tảng mạng (VPC) và tư duy **bảo vệ nhiều lớp** (lớp biên, lớp mạng, ứng dụng, kiểm tra, giám sát), kết hợp tách biệt hệ thống, kiểm soát rủi ro và kiểm tra liên tục.
- **Về xử lý sự cố:** Cần áp dụng tư duy phân tích **chuỗi nhân quả (Prove IT)** để truy tìm nguyên nhân gốc rễ thay vì chỉ xử lý triệu chứng bề mặt.
- **Về nghề nghiệp & cộng đồng:** Bằng cấp chỉ là điều kiện cần; sinh viên cần chủ động làm sản phẩm thực tế, rèn năng lực giải quyết vấn đề và tích cực tham gia cộng đồng (First Cloud AI Journey, AWS Cloud Club) để trưởng thành.
