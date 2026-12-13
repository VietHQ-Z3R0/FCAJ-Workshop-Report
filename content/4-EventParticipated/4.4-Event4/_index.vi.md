---
title: "Sự kiện 4"
date: 2026-11-07
weight: 4
chapter: false
pre: " <b> 4.4. </b> "
---

# **Sự kiện 4: First Cloud AI Journey – Weekly Meet Up (24/10)**

**Ngày:** Thứ Bảy, ngày 24 tháng 10 năm 2026  
**Thời gian:** 10:30 AM – 12:00 PM (GMT+7)  
**Địa điểm:** Văn phòng AWS Việt Nam, Tầng 26, Bitexco Financial Tower, số 02 Hải Triều, TP. Hồ Chí Minh, Việt Nam.  
**Vai trò:** Người tham dự  
**Video sự kiện:** [Xem trên YouTube](https://www.youtube.com/watch?v=dJiP5890kTg)

### **Bối cảnh khi tôi tham dự**

Đến Tuần 6, nhóm **AWSS3nt1n4L** đã bắt tay triển khai dự án **ReLoop** trên AWS, còn tôi cũng vừa đăng bài blog kỹ thuật đầu tiên về Amazon S3 Lifecycle trước đó 2 ngày (22/10). Vì vậy khi quay lại tầng 26 Bitexco cho buổi Weekly Meet Up sáng thứ Bảy này, tâm thế của tôi khác hẳn Tuần 2 — tôi mang theo nhiều câu hỏi thực tế hơn về phân quyền đa tài khoản, bảo mật Terraform và cách giữ cho AI Agent vừa an toàn vừa tiết kiệm chi phí.

### **Diễn giả**

* **Kiet Tran** – Revve AI  
* **Long Huynh** – Styl Solution  
* **Thinh Nguyen** – Styl Solution  
* **Xuan An** – Leader, AWS Student Builder Group HCMUTE  
* **Khoa Kieu** – Tech Lead, ACB  
* **Nghi Danh** – AWS Community Builder  

### **Những điểm khiến tôi chú ý nhất qua 5 phiên chia sẻ**

#### **1. Revve AI – Tổng đài Voice-AI tiếng Việt (độ trễ ~1,8 giây)**
Trực tiếp xem hệ thống Voice AI tiếng Việt phỏng vấn sơ bộ vị trí Cloud Engineer với độ trễ phản hồi chỉ khoảng **1,8 giây** là màn demo ấn tượng nhất mà tôi từng thấy từ đầu kỳ thực tập. Nó cho tôi thấy để AI giao tiếp tự nhiên cần rất nhiều kỹ thuật tối ưu pipeline và ngân sách độ trễ chứ không đơn thuần là gọi API LLM.

#### **2. AWS Resource Access Manager (RAM) & Phân quyền nhiều lớp**
Là sinh viên An toàn thông tin, tôi đặc biệt chú ý phần này. Nhìn cách doanh nghiệp chia sẻ tài nguyên mạng qua **AWS RAM** giữa các tài khoản trong AWS Organizations, đồng thời kết hợp **IAM policies** với **Service Control Policies (SCPs)** để dựng ranh giới quyền cứng chống leo thang đặc quyền giúp tôi hình dung rất rõ nguyên tắc quyền tối thiểu ở quy mô tổ chức.

#### **3. AWS Pentest cùng AWS Continuum / Security Agent (Shift-Left Security)**
Đây là phiên bảo mật tôi thích nhất trong cả buổi sáng. Diễn giả chia sẻ cách đưa bước quét bảo mật Terraform IaC vào thẳng Pull Request trên GitHub/GitLab để bắt lỗi cấu hình trước khi merge, kết hợp Security Agent mô phỏng người dùng thật để pentest tự động trên môi trường SIT/UAT. Tư duy này ăn khớp trực tiếp với cách tôi rà soát luật AWS WAF, giới hạn truy cập S3 và IAM role cho ReLoop ở các tuần tiếp theo.

#### **4. Amazon Bedrock AgentCore (MicroVM trên EC2 Spot & Bộ nhớ phân tầng)**
Tôi rất thích tính thực tế về chi phí của phiên này: chạy Agent Runtime cô lập trên MicroVM với **EC2 Spot** để giảm phí tính toán, đồng thời tách riêng **bộ nhớ ngắn hạn đồng bộ trong phiên** với **bộ nhớ dài hạn xử lý bất đồng bộ** để phản hồi nhanh mà không làm phình kích thước mỗi request.

#### **5. Kiro Crew – AI Agent 24/7 Review Code & Giám sát hệ thống**
Hai chi tiết kỹ thuật từ Kiro Crew khiến tôi ghi chép kỹ nhất:
* **Quản lý ngữ cảnh & token:** cơ chế **Auto Compact** tự nén lịch sử khi đạt 70–90% context window và **Break Down Context** để soi mức tiêu thụ token từng phần.
* **Guardrails bảo mật cứng:** chặn tuyệt đối AI Agent chạy lệnh phá hủy hạ tầng hoặc làm lộ secrets/credentials — điều liên hệ trực tiếp với lý do ReLoop kết hợp Amazon Rekognition đọc chữ cùng **Bedrock Guardrails** để phòng thủ tấn công prompt injection ẩn trong ảnh.

### **Liên hệ trực tiếp với công việc & định hướng của tôi**

* **Gắn liền với ReLoop & chuyên ngành:** Các mô hình Shift-Left Terraform, ranh giới IAM + SCP và AI Guardrails giúp tôi có góc nhìn sắc bén hơn hẳn khi tham gia kiểm kê hạ tầng, kiểm tra bảo mật WAF và rà soát kiến trúc ReLoop ở Tuần 8–10.
* **Ý thức sâu hơn về chi phí AI:** Những bài học về EC2 Spot, nén token và dọn bộ nhớ cũ giúp tôi nhìn bài toán vận hành AI thực tế hơn nhiều.
* **Danh sách chủ đề tự đào sâu:** Sau buổi này, tôi ghi lại 3 mảng cần tự thực hành thêm gồm AWS Organizations/RAM/SCP, tích hợp quét bảo mật Terraform vào GitHub Actions và thiết kế Guardrails cho ứng dụng GenAI.

### **Cảm nhận cá nhân**

Trong cả 5 sự kiện đã tham gia, buổi Meet Up ngày 24/10 mang lại cho tôi hàm lượng kỹ thuật thực chiến cao nhất — đặc biệt phù hợp với định hướng kết hợp AWS Cloud và An toàn thông tin của mình. Ngồi cùng các bạn trong hội trường tầng 26 Bitexco, theo dõi demo sống động và nghe chia sẻ thẳng thắn từ các kỹ sư của Revve AI, Styl Solution, HCMUTE và ACB giúp tôi nhìn rõ khoảng cách giữa lý thuyết trên lớp với yêu cầu doanh nghiệp, đồng thời có thêm động lực rất lớn để thu hẹp khoảng cách đó.

### **Hình ảnh sự kiện**

![FCAJ Weekly Meet Up 24/10 - Ảnh 1](/images/4-EventParticipated/event4-1.jpg) ![FCAJ Weekly Meet Up 24/10 - Ảnh 2](/images/4-EventParticipated/event4-2.jpg)
