---
title: "Worklog Tuần 9"
date: 2026-11-30
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

### Mục tiêu tuần 9:

* Nghiên cứu và triển khai các dịch vụ AWS theo nhiệm vụ được phân công trong dự án LostLink.
* Xây dựng cấu trúc mã nguồn Frontend sử dụng React, TypeScript và Vite.
* Xây dựng Design System và các thành phần giao diện có khả năng tái sử dụng.
* Phát triển giao diện xác thực người dùng, quản lý bài đăng và tìm kiếm vật phẩm thất lạc.
* Tìm hiểu và tích hợp Amazon Cognito vào ứng dụng Frontend.
* Chuẩn bị phương thức kết nối Frontend với Backend thông qua Amazon API Gateway.
* Phối hợp với thành viên phụ trách AI & Data Processing để nghiên cứu phân tích hình ảnh, Multimodal Embeddings và Vector Search.
* Chuẩn bị môi trường triển khai Frontend trên AWS Amplify Hosting.
* Phối hợp với các thành viên để đảm bảo tiến độ và khả năng tích hợp giữa các thành phần của hệ thống.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Rà soát kế hoạch triển khai và nhiệm vụ cá nhân đã được phân công. <br> - Trao đổi với các thành viên về tiến độ nghiên cứu và thiết lập các dịch vụ AWS. <br> - **Khởi tạo dự án Frontend LostLink:** <br>&emsp; + Chuẩn bị môi trường Node.js, npm và Git. <br>&emsp; + Khởi tạo dự án React, TypeScript bằng Vite. <br>&emsp; + Cài đặt các thư viện cần thiết và kiểm tra trên Localhost. <br> - Xây dựng cấu trúc mã nguồn gồm Components, Pages, Layouts, Routes, Services, Types và Assets. <br> - **Xây dựng Design System:** <br>&emsp; + Xác định màu sắc chủ đạo, kiểu chữ và phong cách thiết kế. <br>&emsp; + Xây dựng các Component Button, Input, Card và Form. <br>&emsp; + Xây dựng Navigation Bar, Main Layout và Footer. <br> - Cấu hình hệ thống định tuyến bằng React Router, phân chia Guest Route và Protected Route. <br> - Xây dựng giao diện đăng nhập, đăng ký và khôi phục mật khẩu. <br> - Kiểm tra khả năng hiển thị và điều hướng giữa các trang. | 30/11/2026 | 30/11/2026 | [React](https://react.dev/learn) <br> [TypeScript](https://www.typescriptlang.org/docs/) <br> [Vite](https://vite.dev/guide/) <br> [React Router](https://reactrouter.com/start/declarative/routing) |
| 3 | - Phân tích các chức năng nghiệp vụ và xác định thông tin cần hiển thị đối với từng bài đăng vật phẩm. <br> - **Xây dựng giao diện các chức năng chính:** <br>&emsp; + Trang chủ LostLink và các chức năng điều hướng. <br>&emsp; + Trang danh sách vật phẩm thất lạc (LOST). <br>&emsp; + Trang danh sách vật phẩm được tìm thấy (FOUND). <br>&emsp; + Component hiển thị thông tin vật phẩm. <br>&emsp; + Chức năng tìm kiếm và lọc danh sách bài đăng. <br> - **Xây dựng biểu mẫu đăng bài LOST và FOUND:** <br>&emsp; + Lựa chọn loại bài đăng và danh mục vật phẩm. <br>&emsp; + Nhập tên, mô tả, địa điểm và thời gian. <br>&emsp; + Lựa chọn và xem trước hình ảnh tải lên. <br>&emsp; + Kiểm tra các trường thông tin bắt buộc. <br>&emsp; + Chuẩn bị cấu trúc dữ liệu gửi đến Backend. <br> - Thiết kế giao diện chi tiết vật phẩm và các thao tác tương tác với bài đăng. <br> - Xây dựng Mock Data để phát triển và kiểm tra giao diện trong giai đoạn Backend chưa hoàn thiện. <br> - Điều chỉnh bố cục, tính nhất quán và khả năng hiển thị trên các kích thước màn hình khác nhau. | 01/12/2026 | 01/12/2026 | [React Documentation](https://react.dev/learn) <br> [React Router](https://reactrouter.com/start/declarative/routing) |
| 4 | - Phân tích yêu cầu chức năng tìm kiếm vật phẩm bằng văn bản và hình ảnh. <br> - **Xây dựng giao diện tìm kiếm đa phương thức:** <br>&emsp; + Thiết kế trường nhập mô tả vật phẩm. <br>&emsp; + Xây dựng chức năng lựa chọn và xem trước hình ảnh truy vấn. <br>&emsp; + Thiết kế khu vực hiển thị danh sách kết quả tìm kiếm. <br>&emsp; + Chuẩn bị các trạng thái Loading, Empty Data và Error. <br>&emsp; + Xác định cách hiển thị hình ảnh, mô tả, danh mục, vị trí, thời gian và mức độ tương đồng. <br> - Trao đổi với các thành viên phụ trách Backend và AI về cấu trúc Request, Response của chức năng tìm kiếm. <br> - **Phối hợp nghiên cứu AI & Data Processing:** <br>&emsp; + Nghiên cứu Amazon Bedrock và các mô hình Amazon Nova. <br>&emsp; + Tìm hiểu Image Captioning, Image Classification và Visual Feature Extraction. <br>&emsp; + Xác định các đặc điểm nhận diện vật phẩm như danh mục, màu sắc, hình dạng và đặc điểm nổi bật. <br>&emsp; + Nghiên cứu Prompt trả về dữ liệu có cấu trúc JSON. <br>&emsp; + Tìm hiểu Text Embedding và Image Embedding bằng Amazon Nova Multimodal Embeddings. <br>&emsp; + Nghiên cứu khả năng tìm kiếm hình ảnh bằng mô tả văn bản. <br>&emsp; + Tìm hiểu kiến trúc kết hợp Amazon S3, Amazon Bedrock và Amazon S3 Vectors. <br> - Xác định các nội dung cần tiếp tục thực nghiệm và đánh giá trong giai đoạn tiếp theo. | 02/12/2026 | 02/12/2026 | [Amazon Nova Models](https://docs.aws.amazon.com/bedrock/latest/userguide/model-parameters-nova.html) <br> [Nova Multimodal Embeddings](https://docs.aws.amazon.com/nova/latest/userguide/nova-embeddings.html) <br> [Amazon S3 Vectors](https://docs.aws.amazon.com/AmazonS3/latest/userguide/s3-vectors-indexes.html) |
| 5 | - **Xây dựng giao diện quản lý bài đăng cá nhân:** <br>&emsp; + Hiển thị danh sách bài đăng do người dùng tạo. <br>&emsp; + Phân loại bài đăng LOST và FOUND. <br>&emsp; + Hiển thị thông tin và trạng thái bài đăng. <br>&emsp; + Chuẩn bị chức năng xem chi tiết, cập nhật và quản lý bài đăng. <br> - Xây dựng giao diện thông tin tài khoản người dùng. <br> - Nghiên cứu và thiết kế biểu mẫu xác minh quyền sở hữu vật phẩm (Claim Form). <br> - Phác thảo giao diện xét duyệt yêu cầu, chấp nhận hoặc từ chối yêu cầu nhận lại vật phẩm. <br> - Nghiên cứu luồng bàn giao và xác nhận hai chiều giữa người dùng. <br> - Tìm hiểu phương thức hiển thị thông báo và đề xuất kết quả Matching. <br> - **Phối hợp với thành viên phụ trách Backend & Database:** <br>&emsp; + Xác định các API tạo, truy xuất và quản lý bài đăng. <br>&emsp; + Xác định API tìm kiếm, xác minh quyền sở hữu, bàn giao và thông báo. <br>&emsp; + Nghiên cứu cấu trúc Request và Response. <br>&emsp; + Xây dựng định hướng tổ chức API Service và quản lý API Base URL. <br> - Chuẩn bị phương án thay thế Mock Data bằng dữ liệu thực tế sau khi Backend hoàn thiện. <br> - Rà soát các giao diện đã xây dựng và điều chỉnh theo yêu cầu nghiệp vụ. | 03/12/2026 | 03/12/2026 | [React Documentation](https://react.dev/learn) <br> [Amazon Cognito](https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-user-pools.html) <br> [Amazon API Gateway](https://docs.aws.amazon.com/apigateway/latest/developerguide/) |
| 6 | - Ôn tập kiến thức về Amazon Cognito, User Pool, App Client và JWT. <br> - **Tích hợp Amazon Cognito với Frontend:** <br>&emsp; + Cài đặt và cấu hình thư viện AWS Amplify. <br>&emsp; + Chuẩn bị AWS Region, User Pool ID và App Client ID. <br>&emsp; + Tìm hiểu Callback URL và Sign-out URL. <br>&emsp; + Tích hợp chức năng đăng nhập và kiểm tra phiên xác thực. <br>&emsp; + Chuẩn bị chức năng đăng ký, xác nhận tài khoản và khôi phục mật khẩu. <br>&emsp; + Cấu hình Guest Route và Protected Route theo trạng thái đăng nhập. <br>&emsp; + Kiểm tra khả năng lấy Access Token và chuẩn bị gửi Bearer Token đến API Gateway. <br> - **Chuẩn bị triển khai Frontend trên AWS Amplify Hosting:** <br>&emsp; + Kiểm tra mã nguồn và Build ứng dụng React. <br>&emsp; + Xử lý các lỗi TypeScript và lỗi Import. <br>&emsp; + Xác định thư mục đầu ra sau khi Build. <br>&emsp; + Nghiên cứu kết nối GitHub Repository với AWS Amplify Hosting. <br>&emsp; + Kiểm tra quyền truy cập Repository của GitHub App. <br>&emsp; + Chuẩn bị cấu hình Build, Deployment và Environment Variables. <br> - **Trao đổi tiến độ triển khai giữa các thành viên:** <br>&emsp; + Infrastructure & DevOps: nghiên cứu AWS CodeCommit và AWS CodeBuild. <br>&emsp; + Backend & Database: triển khai các dịch vụ lưu trữ và xử lý API. <br>&emsp; + AI & Data Processing: nghiên cứu mô hình AI, xử lý dữ liệu và Vector Search. <br>&emsp; + Frontend & Integration: phát triển giao diện, tích hợp xác thực và chuẩn bị kết nối hệ thống. <br> - Tổng hợp kết quả thực hiện, các vấn đề cần xử lý và kế hoạch hoàn thiện trong tuần 10. | 04/12/2026 | 04/12/2026 | [AWS Amplify Authentication](https://docs.amplify.aws/react/frontend/auth/) <br> [Amplify Hosting](https://docs.aws.amazon.com/amplify/latest/userguide/getting-started.html) <br> [AWS CodeCommit](https://docs.aws.amazon.com/codecommit/latest/userguide/welcome.html) <br> [AWS CodeBuild](https://docs.aws.amazon.com/codebuild/latest/userguide/welcome.html) |

### Kết quả đạt được tuần 9:

* Vận dụng được kiến thức về AWS và Serverless Architecture vào quá trình phát triển dự án LostLink.

* Khởi tạo được môi trường phát triển Frontend sử dụng:
    * React.
    * TypeScript.
    * Vite.
    * React Router.

* Xây dựng được cấu trúc mã nguồn Frontend theo hướng phân chia chức năng, hỗ trợ khả năng bảo trì và mở rộng ứng dụng.

* Bước đầu xây dựng Design System và các Component có khả năng tái sử dụng.

* Xây dựng được bố cục chung và hệ thống điều hướng của ứng dụng LostLink.

* Hoàn thiện bước đầu các giao diện chức năng chính:
    * Trang đăng nhập.
    * Trang đăng ký.
    * Trang khôi phục mật khẩu.
    * Trang chủ.
    * Trang danh sách vật phẩm LOST.
    * Trang danh sách vật phẩm FOUND.
    * Trang tạo bài đăng.
    * Trang quản lý bài đăng cá nhân.

* Sử dụng Mock Data để hỗ trợ phát triển và kiểm tra giao diện trong thời gian chờ tích hợp Backend.

* Xác định được cấu trúc dữ liệu cần thiết để hiển thị thông tin vật phẩm, bài đăng và kết quả tìm kiếm.

* Bước đầu xây dựng giao diện tìm kiếm đa phương thức, hỗ trợ đầu vào bằng văn bản và hình ảnh.

* Phác thảo được các giao diện và luồng nghiệp vụ liên quan đến xác minh quyền sở hữu, xét duyệt yêu cầu và bàn giao vật phẩm.

* Làm quen với phương thức tích hợp Amazon Cognito vào ứng dụng React thông qua thư viện AWS Amplify.

* Nắm được phương thức quản lý phiên đăng nhập, lấy Access Token và chuẩn bị thông tin xác thực khi gửi yêu cầu API.

* Biết cách tổ chức Guest Route và Protected Route để kiểm soát điều hướng dựa trên trạng thái xác thực.

* Làm quen với quy trình Build ứng dụng React và chuẩn bị môi trường triển khai trên AWS Amplify Hosting.

* Xác định được các yêu cầu tích hợp API và phương thức trao đổi dữ liệu giữa Frontend và Backend.

* Tham gia hỗ trợ nghiên cứu các chức năng AI của hệ thống:
    * Phân tích và mô tả hình ảnh bằng Amazon Nova.
    * Phân loại vật phẩm dựa trên đặc điểm hình ảnh.
    * Biểu diễn văn bản và hình ảnh bằng Multimodal Embeddings.
    * Tìm kiếm vật phẩm bằng Vector Search.

* Hiểu rõ hơn về mối liên hệ giữa dữ liệu đầu vào, quá trình xử lý AI và kết quả hiển thị trên Frontend.

* Có thêm kinh nghiệm phối hợp giữa các thành viên phụ trách Infrastructure, Backend, AI và Frontend.

* Xác định được các nội dung cần tiếp tục hoàn thiện trong tuần 10, đặc biệt là tìm kiếm đa phương thức, trạng thái bài đăng, thông báo và tích hợp API thực tế.