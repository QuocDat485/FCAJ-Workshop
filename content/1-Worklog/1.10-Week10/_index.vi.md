---
title: "Worklog Tuần 10"
date: 2026-12-07
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### Mục tiêu tuần 10:

* Tiếp nhận đánh giá và góp ý từ Mentor về kiến trúc và hướng giải quyết bài toán LostLink.
* Rà soát các vấn đề còn tồn tại và điều chỉnh phương án triển khai hệ thống.
* Hoàn thiện giao diện Frontend theo những thay đổi từ Backend.
* Hỗ trợ xây dựng tập dữ liệu và thực nghiệm các chức năng Multimodal AI.
* Nghiên cứu Vector Search, Automatic Matching và các tiêu chí đánh giá chất lượng tìm kiếm.
* Từng bước tích hợp Frontend với Backend và chuẩn bị hoàn thiện Workshop.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Báo cáo tiến độ và trình bày kiến trúc LostLink với Mentor. <br> - Tiếp nhận góp ý và xác định các vấn đề cần cải thiện. <br> - Điều chỉnh nhiệm vụ giữa các thành viên: <br>&emsp; + Trinh: Chuyển đổi CI/CD từ AWS CodeCommit và CodeBuild sang GitHub Actions, nghiên cứu IAM Role OIDC. <br>&emsp; + Mẫn: Bổ sung trạng thái xử lý bài đăng và hoàn thiện API. <br>&emsp; + HGiang: Nghiên cứu và làm rõ bài toán Vector Search. <br>&emsp; + QDat: Bổ sung chức năng Notification. <br> - Điều chỉnh kế hoạch phát triển Frontend và tích hợp hệ thống. | 07/12/2026 | 07/12/2026 | [GitHub Actions](https://docs.github.com/en/actions) <br> [OIDC in AWS](https://docs.github.com/en/actions/how-tos/secure-your-work/security-harden-deployments/oidc-in-aws) |
| 3 | - Rà soát và cải thiện các giao diện đã xây dựng. <br> - Tìm hiểu vòng đời xử lý AI của bài đăng: PENDING, PROCESSING, READY và FAILED. <br> - Cập nhật kiểu dữ liệu TypeScript và chuẩn bị giao diện hiển thị trạng thái. <br> - Kiểm tra Amazon Cognito, Access Token và Authorization Header. <br> - **Hỗ trợ chuẩn bị tập dữ liệu AI:** <br>&emsp; + Thu thập hình ảnh các vật phẩm từ nhiều góc chụp. <br>&emsp; + Xây dựng Gallery Images, Query Images và Text Queries. <br>&emsp; + Xác định mã định danh và Ground Truth phục vụ đánh giá. | 08/12/2026 | 08/12/2026 | [React Documentation](https://react.dev/learn) <br> [DynamoDB Streams & Lambda](https://docs.aws.amazon.com/lambda/latest/dg/with-ddb.html) |
| 4 | - Hỗ trợ thực nghiệm Amazon Nova thông qua Amazon Bedrock Runtime. <br> - Chuẩn bị môi trường AWS CloudShell và Python Boto3. <br> - **Thực hành Multimodal AI:** <br>&emsp; + Image Captioning và Image Classification. <br>&emsp; + Xây dựng Prompt để trích xuất đặc điểm vật phẩm dưới định dạng JSON. <br>&emsp; + Kiểm tra thời gian phản hồi và số lượng Token sử dụng. <br>&emsp; + Tạo Text Embedding và Image Embedding. <br> - Hỗ trợ thiết lập và kiểm tra Amazon S3 Vectors: <br>&emsp; + Vector Bucket và Vector Index. <br>&emsp; + Float32, 1024 dimensions và Cosine Distance. <br>&emsp; + Vector Key và Metadata. | 09/12/2026 | 09/12/2026 | [Bedrock Converse API](https://docs.aws.amazon.com/bedrock/latest/userguide/conversation-inference.html) <br> [Nova Embeddings](https://docs.aws.amazon.com/nova/latest/userguide/nova-embeddings.html) <br> [S3 Vector Indexes](https://docs.aws.amazon.com/AmazonS3/latest/userguide/s3-vectors-indexes.html) |
| 5 | - **Thực nghiệm Vector Search:** <br>&emsp; + Text-to-Image Search. <br>&emsp; + Image-to-Image Search. <br>&emsp; + Truy vấn Top-K và phân tích khoảng cách tương đồng. <br> - Nghiên cứu Automatic Matching hai chiều giữa bài đăng LOST và FOUND. <br> - Tìm hiểu Metadata Filtering, Similarity Threshold và Contextual Ranking. <br> - Nghiên cứu các tiêu chí đánh giá: Hit@K, MRR, Latency và Cost. <br> - Phân tích hạn chế của kết quả thực nghiệm. <br> - Chuẩn bị phương án hiển thị kết quả tìm kiếm và đề xuất Matching trên Frontend. | 10/12/2026 | 10/12/2026 | [Nova Multimodal Embeddings](https://docs.aws.amazon.com/nova/latest/userguide/nova-embeddings.html) <br> [Amazon S3 QueryVectors API](https://docs.aws.amazon.com/AmazonS3/latest/API/API_S3VectorBuckets_QueryVectors.html) |
| 6 | - Phối hợp với thành viên Backend để tích hợp các API đã sẵn sàng. <br> - Cấu hình API Base URL và Authorization Header. <br> - Từng bước thay thế Mock Data bằng dữ liệu thực tế. <br> - Kiểm tra các luồng xác thực, quản lý bài đăng và tìm kiếm vật phẩm. <br> - Rà soát cấu hình Amazon Cognito, JWT Authorizer, CORS và AWS Amplify Hosting. <br> - Sử dụng Postman, Browser Developer Tools và CloudWatch Logs để hỗ trợ kiểm tra lỗi. <br> - Rà soát tiến độ và lên kế hoạch xây dựng bản thử nghiệm, biên soạn tài liệu Workshop cho tuần 11. | 11/12/2026 | 11/12/2026 | [API Gateway JWT Authorizer](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-jwt-authorizer.html) <br> [API Gateway CORS](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-cors.html) <br> [AWS Amplify](https://docs.amplify.aws/react/) |

### Kết quả đạt được tuần 10:

* Tiếp nhận và phân tích được các góp ý từ Mentor, xác định những vấn đề cần cải thiện trong hệ thống LostLink.

* Thống nhất phương án điều chỉnh các thành phần của hệ thống:
  * Chuyển đổi CI/CD sang GitHub Actions kết hợp IAM Role OIDC.
  * Bổ sung vòng đời xử lý AI của bài đăng.
  * Làm rõ phương thức Vector Search và Automatic Matching.
  * Bổ sung chức năng Notification.
  * Tích hợp Frontend với Backend.

* Rà soát và cải thiện giao diện Frontend phù hợp với những thay đổi về cấu trúc dữ liệu và trạng thái xử lý bài đăng.

* Phối hợp xây dựng tập dữ liệu phục vụ thực nghiệm tìm kiếm vật phẩm đa phương thức:
  * Gallery Images.
  * Query Images.
  * Text Queries.
  * Ground Truth.

* Tham gia thực nghiệm các chức năng AI thông qua Amazon Nova và Amazon Bedrock:
  * Image Captioning.
  * Image Classification.
  * Text Embedding.
  * Image Embedding.

* Nắm được cách tổ chức, lưu trữ và truy vấn dữ liệu vector trên Amazon S3 Vectors, đồng thời hiểu phương thức liên kết Metadata với dữ liệu bài đăng trên Amazon DynamoDB.

* Tham gia nghiên cứu và thực nghiệm Text-to-Image Search và Image-to-Image Search.

* Hiểu được hướng triển khai Automatic Matching hai chiều giữa bài đăng LOST và FOUND dựa trên:
  * Vector Similarity.
  * Metadata Filtering.
  * Similarity Threshold.
  * Contextual Ranking.

* Xác định được các tiêu chí đánh giá chất lượng hệ thống tìm kiếm:
  * Hit@K.
  * Mean Reciprocal Rank (MRR).
  * Latency.
  * Cost.

* Bước đầu tích hợp Frontend với các API thực tế, kiểm tra khả năng xác thực yêu cầu bằng Access Token và xử lý dữ liệu phản hồi.

* Có thêm kinh nghiệm kiểm tra CORS, quản lý biến môi trường, phân tích lỗi API và sử dụng CloudWatch Logs.

* Xác định được các nhiệm vụ cần tiếp tục hoàn thiện để tích hợp toàn bộ hệ thống LostLink và xây dựng Workshop trong tuần 11.