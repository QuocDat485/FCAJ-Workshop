---
title: "Worklog Tuần 8"
date: 2026-11-23
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

### Mục tiêu tuần 8:

* Vận dụng kiến thức về AWS, Serverless Architecture và AI/ML đã tích lũy trong bảy tuần đầu để đề xuất các đề tài Workshop có tính ứng dụng thực tế.
* Nghiên cứu, đánh giá tính khả thi và thống nhất lựa chọn đề tài triển khai dự án nhóm.
* Phân tích bài toán, xác định đối tượng người dùng, yêu cầu chức năng và các Use Case của hệ thống LostLink.
* Thiết kế kiến trúc tổng thể và xác định vai trò của các dịch vụ AWS trong hệ thống.
* Ước tính chi phí triển khai và vận hành hệ thống trong phạm vi ngân sách của nhóm.
* Phân chia công việc, xác định trách nhiệm và phạm vi thực hiện của từng thành viên.
* Xác định nhiệm vụ cá nhân thuộc Frontend & Integration, đồng thời phối hợp với thành viên phụ trách AI & Data Processing.
* Chuẩn bị môi trường phát triển, công cụ và kế hoạch triển khai dự án trong những tuần tiếp theo.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Lên kế hoạch thực hiện dự án nhóm từ tuần 8 đến tuần 12. <br> - Tổng hợp kiến thức về AWS, Serverless Architecture, DevOps và AI/ML đã nghiên cứu trong những tuần trước. <br> - Thảo luận và đề xuất các đề tài Workshop tiềm năng: <br>&emsp; + Hệ thống tìm kiếm và đối sánh đồ vật thất lạc bằng AI đa phương thức. <br>&emsp; + Hệ thống tìm kiếm hình ảnh theo ngữ nghĩa. <br>&emsp; + Hệ thống quản lý và tìm kiếm tài liệu thông minh. <br>&emsp; + Ứng dụng tự động phân loại và trích xuất thông tin từ hình ảnh. <br> - Phác thảo chức năng, hướng giải quyết và các dịch vụ AWS có thể sử dụng cho từng đề tài. <br> - Đánh giá từng đề tài dựa trên nhu cầu thực tế, độ khó về kỹ thuật và khả năng hoàn thành bản thử nghiệm trong thời gian và ngân sách cho phép. <br> - Tổng hợp các ý tưởng tiềm năng để lựa chọn đề tài chính thức. | 23/11/2026 | 23/11/2026 | [AWS Architecture Center](https://aws.amazon.com/architecture/) <br> [Amazon Bedrock](https://aws.amazon.com/bedrock/) |
| 3 | - Thảo luận và thống nhất lựa chọn đề tài **LostLink – Intelligent Lost & Found System**. <br> - Phân tích những hạn chế của phương thức tìm kiếm đồ vật thất lạc truyền thống. <br> - Xác định phạm vi triển khai ban đầu trong môi trường trường học. <br> - Xác định đối tượng người dùng và hai loại bài đăng LOST, FOUND. <br> - **Phân tích yêu cầu chức năng:** <br>&emsp; + Đăng ký, đăng nhập và quản lý tài khoản. <br>&emsp; + Tạo và quản lý bài đăng LOST, FOUND. <br>&emsp; + Tải lên hình ảnh và thông tin vật phẩm. <br>&emsp; + Tìm kiếm bằng văn bản và hình ảnh. <br>&emsp; + Đề xuất các bài đăng có khả năng trùng khớp. <br>&emsp; + Gửi và xét duyệt yêu cầu xác minh quyền sở hữu. <br>&emsp; + Xác nhận bàn giao vật phẩm. <br>&emsp; + Quản lý bài đăng cá nhân và nhận thông báo. <br> - Phân tích yêu cầu phi chức năng về bảo mật, hiệu năng, khả năng mở rộng và chi phí. <br> - Nghiên cứu hướng giải quyết bằng Multimodal AI, Embedding và Vector Search, kết hợp thông tin vị trí và thời gian để hỗ trợ đối sánh vật phẩm. <br> - Xác định các chức năng ưu tiên cho phiên bản thử nghiệm. | 24/11/2026 | 24/11/2026 | [AWS Serverless](https://aws.amazon.com/serverless/) <br> [Amazon Nova Embeddings](https://docs.aws.amazon.com/nova/latest/userguide/nova-embeddings.html) |
| 4 | - Tham gia thiết kế và xây dựng sơ đồ kiến trúc tổng thể của hệ thống LostLink theo mô hình Serverless Architecture. <br> - **Xác định vai trò của các dịch vụ AWS:** <br>&emsp; + AWS Amplify Hosting: triển khai Frontend. <br>&emsp; + Amazon Cognito: quản lý danh tính và xác thực người dùng. <br>&emsp; + Amazon API Gateway: tiếp nhận và định tuyến yêu cầu API. <br>&emsp; + AWS Lambda: xử lý nghiệp vụ và tích hợp các dịch vụ AWS. <br>&emsp; + Amazon DynamoDB: lưu trữ thông tin bài đăng và dữ liệu nghiệp vụ. <br>&emsp; + DynamoDB Streams: hỗ trợ xử lý sự kiện bất đồng bộ. <br>&emsp; + Amazon S3: lưu trữ hình ảnh vật phẩm. <br>&emsp; + Amazon Bedrock và Amazon Nova: phân tích, mô tả hình ảnh và tạo Embedding. <br>&emsp; + Amazon S3 Vectors: lưu trữ và truy vấn vector phục vụ đối sánh. <br> - Phân tích luồng xác thực người dùng, đăng bài, tải lên hình ảnh, xử lý AI và tìm kiếm vật phẩm. <br> - Nghiên cứu phương thức bảo mật, phân quyền và tích hợp giữa các thành phần. <br> - **Ước tính chi phí triển khai:** <br>&emsp; + Số lượng yêu cầu API và lượt thực thi Lambda. <br>&emsp; + Dung lượng lưu trữ hình ảnh và dữ liệu nghiệp vụ. <br>&emsp; + Số lần gọi mô hình AI và truy vấn vector. <br>&emsp; + Chi phí triển khai và phân phối Frontend. <br> - Đánh giá khả năng triển khai trong phạm vi ngân sách dự kiến 100 USD và nghiên cứu các phương án kiểm soát chi phí. | 25/11/2026 | 25/11/2026 | [AWS Well-Architected Framework](https://aws.amazon.com/architecture/well-architected/) <br> [AWS Architecture Icons](https://aws.amazon.com/architecture/icons/) <br> [AWS Pricing Calculator](https://calculator.aws/) |
| 5 | - Thảo luận kế hoạch triển khai và phân chia công việc giữa các thành viên: <br>&emsp; + Infrastructure & DevOps. <br>&emsp; + Backend & Database. <br>&emsp; + AI & Data Processing. <br>&emsp; + Frontend & Integration. <br> - Xác định các nhiệm vụ có thể thực hiện song song và sự phụ thuộc giữa các thành viên. <br> - **Tiếp nhận nhiệm vụ phụ trách Frontend & Integration:** <br>&emsp; + Khởi tạo dự án React, TypeScript và xây dựng Design System. <br>&emsp; + Xây dựng giao diện xác thực người dùng và trang chủ. <br>&emsp; + Xây dựng giao diện danh sách, đăng bài và chi tiết vật phẩm LOST, FOUND. <br>&emsp; + Xây dựng giao diện tìm kiếm bằng văn bản và hình ảnh. <br>&emsp; + Xây dựng chức năng gửi và xét duyệt yêu cầu xác minh quyền sở hữu. <br>&emsp; + Xây dựng giao diện bàn giao và xác nhận hai chiều. <br>&emsp; + Xây dựng trang thông báo, đề xuất Matching và quản lý bài đăng cá nhân. <br>&emsp; + Tích hợp API, kiểm thử End-to-End và hoàn thiện giao diện. <br>&emsp; + Xây dựng tài liệu Workshop phần Frontend và chuẩn bị bản thử nghiệm. <br> - Thống nhất phương án sử dụng Mock Data trong giai đoạn Backend chưa hoàn thiện. <br> - **Phối hợp với thành viên phụ trách AI & Data Processing:** <br>&emsp; + Xác định dữ liệu đầu vào và đầu ra của chức năng tìm kiếm đa phương thức. <br>&emsp; + Xác định cấu trúc dữ liệu hiển thị kết quả phân tích hình ảnh và Vector Search. <br>&emsp; + Chuẩn bị phối hợp thực nghiệm, xây dựng dữ liệu mẫu và đánh giá kết quả tìm kiếm. <br> - Xây dựng kế hoạch thực hiện nhiệm vụ cá nhân phù hợp với tiến độ chung của nhóm. | 26/11/2026 | 26/11/2026 | Tài liệu phân công công việc và Proposal nội bộ của nhóm. |
| 6 | - Chuẩn bị môi trường phát triển ứng dụng LostLink. <br> - Kiểm tra các công cụ: Visual Studio Code, Node.js, npm, Git, AWS CLI và Postman. <br> - Xác định bộ công nghệ Frontend: React, TypeScript, Vite, React Router và AWS Amplify. <br> - Nghiên cứu cấu trúc mã nguồn Frontend, phương thức quản lý Repository, Branch và Commit. <br> - **Chuẩn bị thiết kế giao diện:** <br>&emsp; + Xác định phong cách thiết kế, bảng màu và kiểu chữ. <br>&emsp; + Phác thảo Navigation Bar, Footer và Main Layout. <br>&emsp; + Xác định các thành phần giao diện có thể tái sử dụng. <br>&emsp; + Phác thảo bố cục hiển thị thông tin, tìm kiếm và đăng bài vật phẩm. <br> - Xác định danh sách các trang giao diện cần triển khai và luồng điều hướng dành cho người dùng. <br> - Nghiên cứu phương thức tổ chức API Service để tích hợp Backend. <br> - Chuẩn bị thông số cấu hình AWS và thống nhất quy tắc đặt tên tài nguyên với các thành viên. <br> - Tổng hợp nhiệm vụ cần thực hiện trong tuần 9 và hoàn thiện Worklog tuần 8. | 27/11/2026 | 27/11/2026 | [React Documentation](https://react.dev/learn) <br> [TypeScript Documentation](https://www.typescriptlang.org/docs/) <br> [Vite Documentation](https://vite.dev/guide/) <br> [Git Documentation](https://git-scm.com/book/en/v2) |

### Kết quả đạt được tuần 8:

* Vận dụng được kiến thức về AWS, Serverless Architecture và AI/ML để phân tích, đề xuất các ý tưởng Workshop có tính ứng dụng thực tế.

* Hiểu được quy trình lựa chọn đề tài dựa trên tính khả thi, phạm vi triển khai, thời gian và ngân sách.

* Cùng các thành viên thống nhất lựa chọn đề tài **LostLink – Intelligent Lost & Found System**, ứng dụng AI đa phương thức để hỗ trợ tìm kiếm và đối sánh đồ vật thất lạc.

* Xác định được bối cảnh, mục tiêu, phạm vi triển khai và đối tượng người dùng của hệ thống.

* Phân tích được những hạn chế của phương thức tìm kiếm đồ vật thất lạc truyền thống và đề xuất hướng giải quyết bằng Multimodal AI và Vector Search.

* Xác định được hai loại bài đăng chính:
    * LOST – Bài đăng thông báo mất đồ.
    * FOUND – Bài đăng thông báo nhặt được đồ.

* Xây dựng được danh sách yêu cầu chức năng, yêu cầu phi chức năng và các Use Case chính của ứng dụng.

* Tham gia thiết kế kiến trúc Serverless tổng thể cho hệ thống LostLink, kết hợp các dịch vụ AWS:
    * AWS Amplify Hosting.
    * Amazon Cognito.
    * Amazon API Gateway.
    * AWS Lambda.
    * Amazon DynamoDB và DynamoDB Streams.
    * Amazon S3.
    * Amazon Bedrock và Amazon Nova.
    * Amazon S3 Vectors.

* Hiểu được luồng xác thực người dùng, đăng bài, lưu trữ hình ảnh, xử lý AI và tìm kiếm vật phẩm trong kiến trúc dự kiến.

* Làm quen với phương pháp ước tính chi phí triển khai và vận hành hệ thống bằng AWS Pricing Calculator.

* Xác định được nhiệm vụ, trách nhiệm và phạm vi phối hợp giữa các thành viên trong nhóm.

* Tiếp nhận các nhiệm vụ thuộc Frontend & Integration, bao gồm:
    * Thiết kế và phát triển giao diện người dùng.
    * Xây dựng các chức năng xác thực, đăng bài và tìm kiếm vật phẩm.
    * Xây dựng giao diện xác minh quyền sở hữu, bàn giao và thông báo.
    * Tích hợp Frontend với Backend và các dịch vụ AWS.
    * Kiểm thử ứng dụng, xây dựng tài liệu Workshop và chuẩn bị bản thử nghiệm.

* Xác định được phạm vi phối hợp với thành viên phụ trách AI & Data Processing, tập trung vào tìm kiếm đa phương thức và hiển thị kết quả đối sánh.

* Xác định được bộ công nghệ phát triển Frontend:
    * React.
    * TypeScript.
    * Vite.
    * React Router.
    * AWS Amplify.

* Phác thảo được các trang giao diện, luồng điều hướng và những thành phần cần xây dựng.

* Chuẩn bị môi trường phát triển, công cụ và kế hoạch thực hiện nhiệm vụ cá nhân trong những tuần tiếp theo.

* Củng cố kỹ năng phân tích yêu cầu, thiết kế kiến trúc, lập kế hoạch và phối hợp làm việc nhóm trong quá trình phát triển ứng dụng trên AWS.