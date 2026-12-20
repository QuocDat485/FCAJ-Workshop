---
title: "Worklog Tuần 4"
date: 2026-10-26
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

### Mục tiêu tuần 4:

* Nắm được các khái niệm cơ bản về Serverless Computing và Function as a Service (FaaS).
* Tìm hiểu và thực hành xây dựng các chức năng xử lý nghiệp vụ bằng AWS Lambda.
* Tìm hiểu Amazon API Gateway và phương thức xây dựng API cho ứng dụng Serverless.
* Thực hành tích hợp AWS Lambda với Amazon DynamoDB để xây dựng các chức năng quản lý dữ liệu.
* Nắm được cơ chế phân quyền thông qua IAM Execution Role.
* Tìm hiểu kiến trúc hướng sự kiện và thực hành xử lý sự kiện phát sinh từ Amazon S3.
* Tìm hiểu DynamoDB Streams và các phương thức xử lý dữ liệu bất đồng bộ.
* Làm quen với Amazon SQS, Amazon SNS và AWS Step Functions trong việc truyền thông điệp và điều phối quy trình xử lý.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Lên kế hoạch học tập và thực hành trong tuần 5. <br> - Tìm hiểu Serverless Computing và Function as a Service (FaaS). <br> - So sánh mô hình triển khai ứng dụng trên Amazon EC2 và AWS Lambda. <br> - Tìm hiểu các thành phần và thông số cấu hình Lambda Function: <br>&emsp; + Runtime và Handler. <br>&emsp; + Event và Context. <br>&emsp; + Memory và Timeout. <br>&emsp; + Environment Variables. <br>&emsp; + Execution Role. <br> - Tìm hiểu Cold Start, Warm Start và các nguồn kích hoạt Lambda Function. <br> - **Thực hành:** <br>&emsp; + Tạo Lambda Function sử dụng Python Runtime. <br>&emsp; + Cấu hình Execution Role, Memory và Timeout. <br>&emsp; + Viết hàm xử lý dữ liệu và trả về phản hồi JSON. <br>&emsp; + Triển khai mã nguồn và kiểm thử bằng Test Event. <br>&emsp; + Kiểm tra thời gian thực thi, mức sử dụng bộ nhớ và CloudWatch Logs. <br>&emsp; + Kiểm tra và xử lý các trường hợp dữ liệu đầu vào không hợp lệ. | 26/10/2026 | 26/10/2026 | [AWS Lambda](https://docs.aws.amazon.com/lambda/latest/dg/welcome.html) <br> [Getting Started with Lambda](https://docs.aws.amazon.com/lambda/latest/dg/getting-started.html) <br> [Testing Lambda Functions](https://docs.aws.amazon.com/lambda/latest/dg/testing-functions.html) |
| 3 | - Tìm hiểu API và vai trò của API trong kiến trúc ứng dụng. <br> - Ôn tập các phương thức HTTP: GET, POST, PUT và DELETE. <br> - Tìm hiểu cấu trúc HTTP Request, HTTP Response và HTTP Status Code. <br> - Tìm hiểu Amazon API Gateway: <br>&emsp; + REST API, HTTP API và WebSocket API. <br>&emsp; + Route, Integration, Stage và Deployment. <br>&emsp; + Lambda Proxy Integration và CORS. <br> - So sánh REST API và HTTP API. <br> - **Thực hành:** <br>&emsp; + Tạo HTTP API trên Amazon API Gateway. <br>&emsp; + Tạo Route và tích hợp với Lambda Function. <br>&emsp; + Kiểm tra quyền gọi Lambda Function. <br>&emsp; + Cấu hình Stage, triển khai API và lấy Invoke URL. <br>&emsp; + Kiểm thử các yêu cầu GET và POST bằng Postman. <br>&emsp; + Kiểm tra Request Body, Status Code và Response Body. <br>&emsp; + Kiểm thử dữ liệu đầu vào không hợp lệ và đối chiếu CloudWatch Logs. | 27/10/2026 | 27/10/2026 | [Amazon API Gateway](https://docs.aws.amazon.com/apigateway/latest/developerguide/) <br> [REST API vs HTTP API](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-vs-rest.html) <br> [Postman Learning Center](https://learning.postman.com/) |
| 4 | - Ôn tập kiến thức về Amazon DynamoDB. <br> - Tìm hiểu AWS SDK for Python (Boto3) và kiến trúc Backend Serverless. <br> - Xác định cấu trúc dữ liệu cho ứng dụng quản lý thông tin mẫu. <br> - **Thực hành cấu hình IAM Execution Role:** <br>&emsp; + Cấu hình Trust Policy dành cho AWS Lambda. <br>&emsp; + Cấp quyền ghi CloudWatch Logs. <br>&emsp; + Xây dựng IAM Policy giới hạn quyền truy cập DynamoDB Table. <br> - **Thực hành tích hợp Lambda và DynamoDB:** <br>&emsp; + Tạo DynamoDB Table và xác định Partition Key. <br>&emsp; + Khởi tạo DynamoDB Resource bằng Boto3. <br>&emsp; + Cấu hình tên Table thông qua Environment Variable. <br> - **Xây dựng các API CRUD:** <br>&emsp; + POST /items: Tạo dữ liệu mới. <br>&emsp; + GET /items: Truy xuất danh sách dữ liệu. <br>&emsp; + GET /items/{id}: Truy xuất dữ liệu theo mã định danh. <br>&emsp; + PUT /items/{id}: Cập nhật dữ liệu. <br>&emsp; + DELETE /items/{id}: Xóa dữ liệu. <br> - Kiểm thử API bằng Postman, kiểm tra dữ liệu trên DynamoDB và xử lý các trường hợp ngoại lệ. | 28/10/2026 | 28/10/2026 | [Lambda Execution Role](https://docs.aws.amazon.com/lambda/latest/dg/lambda-intro-execution-role.html) <br> [CRUD API with Lambda and DynamoDB](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-dynamo-db.html) <br> [Boto3 Documentation](https://boto3.amazonaws.com/v1/documentation/api/latest/index.html) |
| 5 | - Tìm hiểu Event-Driven Architecture và các thành phần: <br>&emsp; + Event Producer. <br>&emsp; + Event Consumer. <br>&emsp; + Event Source và Event Trigger. <br> - Phân biệt xử lý đồng bộ và bất đồng bộ. <br> - Tìm hiểu Amazon S3 Event Notification và các sự kiện Object Created, Object Removed. <br> - **Thực hành:** <br>&emsp; + Tạo S3 Bucket và Lambda Function. <br>&emsp; + Cấu hình IAM Execution Role và S3 Trigger. <br>&emsp; + Cấu hình sự kiện Object Created và tìm hiểu bộ lọc Prefix, Suffix. <br>&emsp; + Upload tệp lên S3 để kích hoạt Lambda. <br>&emsp; + Trích xuất Bucket Name và Object Key từ Event Payload. <br>&emsp; + Kiểm tra kết quả xử lý bằng CloudWatch Logs. <br> - Tìm hiểu phương pháp tránh vòng lặp kích hoạt Lambda. <br> - Tìm hiểu DynamoDB Streams: <br>&emsp; + Các sự kiện INSERT, MODIFY và REMOVE. <br>&emsp; + Keys Only, New Image, Old Image, New and Old Images. <br>&emsp; + Event Source Mapping với AWS Lambda. <br> - Tìm hiểu nguyên tắc Idempotency trong xử lý sự kiện trùng lặp. | 29/10/2026 | 29/10/2026 | [Event-Driven Architecture](https://aws.amazon.com/event-driven-architecture/) <br> [Lambda with Amazon S3](https://docs.aws.amazon.com/lambda/latest/dg/with-s3.html) <br> [Lambda with DynamoDB Streams](https://docs.aws.amazon.com/lambda/latest/dg/with-ddb.html) |
| 6 | - Tìm hiểu Amazon SQS và mô hình Producer – Queue – Consumer: <br>&emsp; + Standard Queue và FIFO Queue. <br>&emsp; + Visibility Timeout, Message Retention Period và Long Polling. <br> - Tìm hiểu Amazon SNS: <br>&emsp; + Publisher, Topic, Subscriber và Subscription. <br>&emsp; + Publish/Subscribe và Fan-out. <br> - So sánh Amazon SQS và Amazon SNS. <br> - Tìm hiểu các cơ chế xử lý lỗi bất đồng bộ: <br>&emsp; + Retry và Exponential Backoff. <br>&emsp; + Dead-letter Queue và Redrive Policy. <br>&emsp; + Idempotency. <br> - Tìm hiểu AWS Step Functions: <br>&emsp; + State Machine, Workflow và các loại State. <br>&emsp; + Standard Workflow và Express Workflow. <br>&emsp; + Retry và Catch. <br> - **Thiết kế quy trình xử lý bất đồng bộ:** <br>&emsp; + API Gateway và Lambda tiếp nhận yêu cầu. <br>&emsp; + DynamoDB lưu thông tin và trạng thái xử lý. <br>&emsp; + SQS lưu trữ thông điệp để Lambda Consumer xử lý. <br>&emsp; + SNS phân phối thông báo sau khi xử lý hoàn thành. <br>&emsp; + DLQ tiếp nhận thông điệp xử lý thất bại. <br>&emsp; + Xem xét sử dụng Step Functions để điều phối quy trình nhiều bước. <br> - Kiểm tra và dọn dẹp API Gateway, Lambda, DynamoDB, S3, CloudWatch Log Group và IAM Role thử nghiệm. <br> - Kiểm tra AWS Billing và hoàn thiện Worklog tuần 5. | 30/10/2026 | 30/10/2026 | [Amazon SQS](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/welcome.html) <br> [Amazon SNS](https://docs.aws.amazon.com/sns/latest/dg/welcome.html) <br> [Dead-letter Queue](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-dead-letter-queues.html) <br> [AWS Step Functions](https://docs.aws.amazon.com/step-functions/latest/dg/welcome.html) |

### Kết quả đạt được tuần 4:

* Nắm được kiến thức cơ bản về Serverless Computing và Function as a Service (FaaS).

* Hiểu được sự khác biệt giữa phương thức triển khai ứng dụng trên máy chủ truyền thống, Amazon EC2 và AWS Lambda.

* Nắm được chức năng và các thành phần cấu hình của AWS Lambda:
    * Runtime và Handler.
    * Event và Context.
    * Memory và Timeout.
    * Environment Variables.
    * Execution Role.

* Thực hành tạo, triển khai và kiểm thử Lambda Function bằng Test Event dưới định dạng JSON.

* Biết cách kiểm tra thông tin thực thi, theo dõi mức sử dụng tài nguyên và phát hiện lỗi bằng Amazon CloudWatch Logs.

* Hiểu được chức năng của Amazon API Gateway và vai trò trong việc kết nối Client với Backend Serverless.

* Phân biệt được REST API, HTTP API và WebSocket API ở mức cơ bản.

* Biết cách cấu hình Route, Integration, Stage và triển khai API trên Amazon API Gateway.

* Thực hành tích hợp Amazon API Gateway với AWS Lambda và kiểm thử các yêu cầu HTTP thông qua Postman.

* Nắm được phương thức sử dụng IAM Execution Role để cấp quyền truy cập dịch vụ AWS cho Lambda Function theo nguyên tắc Least Privilege.

* Biết cách sử dụng AWS SDK for Python (Boto3) để tương tác với Amazon DynamoDB.

* Làm quen với quy trình xây dựng Backend Serverless sử dụng Amazon API Gateway, AWS Lambda và Amazon DynamoDB.

* Thực hành xây dựng và kiểm thử các chức năng CRUD:
    * Create – Thêm dữ liệu.
    * Read – Truy xuất dữ liệu.
    * Update – Cập nhật dữ liệu.
    * Delete – Xóa dữ liệu.

* Hiểu được cách sử dụng HTTP Status Code, kiểm tra dữ liệu đầu vào và xử lý các trường hợp ngoại lệ.

* Nắm được khái niệm Event-Driven Architecture và sự khác biệt giữa xử lý đồng bộ và bất đồng bộ.

* Thực hành sử dụng S3 Event Notification để kích hoạt Lambda Function khi có dữ liệu được tải lên S3 Bucket.

* Hiểu được cấu trúc Event Payload do Amazon S3 gửi đến Lambda và phương thức trích xuất thông tin Object.

* Nắm được nguyên lý hoạt động của DynamoDB Streams và khả năng tự động xử lý sự kiện khi dữ liệu thay đổi.

* Hiểu được vai trò của Amazon SQS trong việc lưu trữ thông điệp và giảm sự phụ thuộc giữa các thành phần hệ thống.

* Nắm được cơ chế Publish/Subscribe và Fan-out của Amazon SNS.

* Phân biệt được Amazon SQS và Amazon SNS, đồng thời hiểu các trường hợp kết hợp hai dịch vụ trong kiến trúc hướng sự kiện.

* Hiểu được các cơ chế nâng cao độ tin cậy của hệ thống xử lý bất đồng bộ:
    * Retry.
    * Exponential Backoff.
    * Dead-letter Queue.
    * Visibility Timeout.
    * Idempotency.

* Nắm được kiến thức cơ bản về AWS Step Functions và phương thức điều phối quy trình xử lý gồm nhiều bước.

* Bước đầu biết cách thiết kế kiến trúc ứng dụng Serverless kết hợp xử lý yêu cầu trực tiếp và xử lý sự kiện bất đồng bộ.

* Tiếp tục rèn luyện kỹ năng phân quyền, kiểm thử API, kiểm tra Log và quản lý tài nguyên AWS.

* Xây dựng nền tảng kiến thức phục vụ việc phát triển ứng dụng Serverless hoàn chỉnh, tích hợp xác thực người dùng và triển khai Frontend trong những tuần tiếp theo.