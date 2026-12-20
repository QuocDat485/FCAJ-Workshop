---
title: "Worklog Tuần 11"
date: 2026-12-14
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

### Mục tiêu tuần 11:

* Cùng nhóm kết nối các thành phần của LostLink để có thể chạy thử hệ thống trong buổi báo cáo.
* Hoàn thiện giao diện và kiểm tra kết nối giữa giao diện và các dịch vụ backend trên AWS.
* Kiểm thử các chức năng xác thực, quản lý bài đăng, tìm kiếm và đối sánh vật phẩm.
* Cập nhật sơ đồ kiến trúc và hoàn thiện bản đề xuất dự án của nhóm.
* Biên soạn phần hướng dẫn xây dựng giao diện và tích hợp hệ thống trong tài liệu Workshop.
* Hỗ trợ nhóm tổng hợp tài liệu nghiên cứu và kết quả thử nghiệm về AI và xử lý dữ liệu.
* Chuẩn bị bài giới thiệu dự án LostLink và tổng kết kết quả sau 12 tuần thực tập.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Phối hợp tích hợp các thành phần của hệ thống LostLink: <br>&emsp; + Infrastructure & DevOps. <br>&emsp; + Backend & Database. <br>&emsp; + AI & Data Processing. <br>&emsp; + Frontend & Integration. <br> - Rà soát mã nguồn Frontend, cấu hình môi trường và AWS Amplify Hosting. <br> - Kiểm tra Amazon Cognito, Access Token, JWT Authorizer và CORS. <br> - Kiểm tra các chức năng quản lý bài đăng, tải hình ảnh và tìm kiếm vật phẩm. <br> - Chuẩn bị dữ liệu thử nghiệm và ghi nhận các lỗi tích hợp. | 14/12/2026 | 14/12/2026 | [AWS Amplify Hosting](https://docs.aws.amazon.com/amplify/latest/userguide/getting-started.html) <br> [Amazon API Gateway](https://docs.aws.amazon.com/apigateway/latest/developerguide/) |
| 3 | - Rà soát và cập nhật sơ đồ kiến trúc LostLink theo môi trường triển khai thực tế. <br> - Bổ sung thông tin AWS Region: Asia Pacific (Sydney) - ap-southeast-2. <br> - Cập nhật các thành phần và luồng xử lý: <br>&emsp; + Authentication và Frontend Hosting. <br>&emsp; + HTTP API và WebSocket API. <br>&emsp; + Event-driven Processing. <br>&emsp; + Multimodal AI và Vector Search. <br>&emsp; + Automatic Matching và Notification. <br>&emsp; + CI/CD và Monitoring. <br> - Phối hợp hoàn thiện Proposal, Use Case, kiến trúc, bảo mật và chi phí triển khai. <br> - Thống nhất cấu trúc tài liệu Workshop với các thành viên. | 15/12/2026 | 15/12/2026 | [AWS Architecture Center](https://aws.amazon.com/architecture/) <br> [AWS Architecture Icons](https://aws.amazon.com/architecture/icons/) <br> Proposal nội bộ |
| 4 | - **Xây dựng tài liệu Workshop phần Frontend:** <br>&emsp; + Chuẩn bị môi trường Node.js, npm, Git, AWS CLI và Visual Studio Code. <br>&emsp; + Khởi tạo ứng dụng React, TypeScript và Vite. <br>&emsp; + Tổ chức cấu trúc mã nguồn, Component, Layout và Routing. <br>&emsp; + Xây dựng giao diện và quản lý Mock Data. <br> - **Xây dựng tài liệu tích hợp Amazon Cognito:** <br>&emsp; + Cấu hình User Pool và App Client. <br>&emsp; + Tích hợp đăng ký, đăng nhập, đăng xuất và khôi phục mật khẩu. <br>&emsp; + Quản lý phiên xác thực, Access Token và Protected Route. <br> - Chuẩn bị hình ảnh minh chứng và rà soát nội dung hướng dẫn. | 16/12/2026 | 16/12/2026 | [React Documentation](https://react.dev/learn) <br> [AWS Amplify Authentication](https://docs.amplify.aws/react/frontend/auth/) <br> [Amazon Cognito](https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-user-pools.html) |
| 5 | - **Xây dựng tài liệu Workshop phần Integration:** <br>&emsp; + Tích hợp React với Amazon API Gateway. <br>&emsp; + Cấu hình API Service, Authorization Header và CORS. <br>&emsp; + Xử lý dữ liệu phản hồi, Loading và Error. <br>&emsp; + Triển khai Frontend trên AWS Amplify Hosting. <br>&emsp; + Cấu hình Environment Variables và kiểm tra Deployment. <br> - **Hỗ trợ xây dựng tài liệu AI & Data Processing:** <br>&emsp; + Chuẩn bị tập dữ liệu và Ground Truth. <br>&emsp; + Amazon Nova Image Captioning và Image Classification. <br>&emsp; + Multimodal Embeddings và Amazon S3 Vectors. <br>&emsp; + Text-to-Image Search và Image-to-Image Search. <br>&emsp; + Đánh giá Hit@K, MRR, Latency và Cost. <br> - Tổng hợp kết quả thực nghiệm và hình ảnh minh chứng. | 17/12/2026 | 17/12/2026 | [AWS Amplify Hosting](https://docs.aws.amazon.com/amplify/latest/userguide/getting-started.html) <br> [Nova Embeddings](https://docs.aws.amazon.com/nova/latest/userguide/nova-embeddings.html) <br> [S3 QueryVectors](https://docs.aws.amazon.com/AmazonS3/latest/API/API_S3VectorBuckets_QueryVectors.html) |
| 6 | - Phối hợp kiểm thử tích hợp hệ thống LostLink. <br> - Kiểm tra các luồng chức năng: <br>&emsp; + Authentication. <br>&emsp; + LOST và FOUND Report Management. <br>&emsp; + Image Upload và AI Processing. <br>&emsp; + Vector Search và Automatic Matching. <br>&emsp; + WebSocket Notification. <br> - Sử dụng Postman và CloudWatch Logs để hỗ trợ phân tích lỗi. <br> - Rà soát và hoàn thiện nội dung Workshop, hình ảnh minh chứng và hướng dẫn kiểm soát chi phí. <br> - Lên kế hoạch giới thiệu các chức năng của LostLink và xác định những phần cần phát triển thêm. <br> - Tổng kết kiến thức, kỹ năng và kết quả đạt được trong 12 tuần thực tập. | 18/12/2026 | 18/12/2026 | [API Gateway WebSocket](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-websocket-api-overview.html) <br> [Lambda Monitoring](https://docs.aws.amazon.com/lambda/latest/dg/monitoring-cloudwatchlogs.html) <br> [Postman](https://learning.postman.com/) |

### Kết quả đạt được tuần 11:

* Tham gia tích hợp các thành phần chính của hệ thống LostLink:
  * Infrastructure & DevOps.
  * Backend & Database.
  * Authentication.
  * AI & Data Processing.
  * Frontend & Integration.

* Bước đầu hoàn thiện giao diện LostLink bằng React, TypeScript và Vite.

* Củng cố kỹ năng triển khai ứng dụng trên AWS Amplify Hosting, tích hợp Amazon Cognito và giao tiếp với Backend thông qua Amazon API Gateway.

* Tham gia kiểm thử và rà soát các chức năng nghiệp vụ:
  * Đăng ký và đăng nhập.
  * Quản lý bài đăng LOST và FOUND.
  * Tải lên hình ảnh vật phẩm.
  * Quản lý bài đăng cá nhân.
  * Hiển thị trạng thái xử lý AI.
  * Tìm kiếm vật phẩm bằng văn bản và hình ảnh.
  * Hiển thị kết quả đối sánh.

* Cùng nhóm cập nhật sơ đồ kiến trúc và bản đề xuất dự án để phản ánh cách triển khai LostLink trên AWS.

* Biên soạn phần hướng dẫn xây dựng giao diện và tích hợp hệ thống trong tài liệu Workshop, bao gồm:
  * Chuẩn bị môi trường phát triển.
  * Khởi tạo ứng dụng React và TypeScript.
  * Tích hợp Amazon Cognito.
  * Tích hợp Amazon API Gateway.
  * Triển khai AWS Amplify Hosting.
  * Quản lý biến môi trường, kiểm thử và xử lý lỗi.

* Hỗ trợ tổng hợp tài liệu Workshop liên quan đến AI & Data Processing:
  * Chuẩn bị tập dữ liệu thử nghiệm.
  * Image Captioning và Image Classification.
  * Multimodal Embeddings.
  * Amazon S3 Vectors.
  * Text-to-Image Search và Image-to-Image Search.
  * Các phương pháp đánh giá chất lượng tìm kiếm.

* Hiểu cách gửi thông báo qua Amazon API Gateway WebSocket và hiển thị thông báo trên giao diện.

* Có thêm kinh nghiệm kiểm thử hệ thống, phân tích lỗi API và giám sát dịch vụ thông qua Amazon CloudWatch.

* Đã chuẩn bị dữ liệu chạy thử và hình ảnh minh họa cho buổi báo cáo, đồng thời thống nhất trình tự giới thiệu các chức năng của LostLink.

* Rèn luyện kỹ năng xây dựng tài liệu kỹ thuật, làm việc nhóm, phân chia nhiệm vụ và phối hợp triển khai dự án.

* Tổng kết những kiến thức và kỹ năng đã học được trong 12 tuần thực tập:
  * AWS Fundamentals.
  * Networking và Compute.
  * Storage và Database.
  * Security và Identity Management.
  * Serverless Architecture.
  * DevOps và Monitoring.
  * AI/ML và Generative AI.
  * System Design và Application Integration.

* Vận dụng kiến thức đã học vào quá trình xây dựng dự án LostLink trên AWS, đồng thời xác định những hướng cải thiện và phát triển hệ thống trong tương lai.