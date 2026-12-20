---
title: "Worklog Tuần 5"
date: 2026-11-02
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

### Mục tiêu tuần 5:

* Tìm hiểu các phương pháp hiện đại hóa ứng dụng và phân biệt Monolithic Architecture, Microservices Architecture và Serverless Architecture.
* Nắm được cách tổ chức và phân chia các thành phần Frontend, Backend và Database.
* Tìm hiểu Amazon Cognito và thực hành xây dựng chức năng xác thực người dùng.
* Hiểu được cơ chế hoạt động của JSON Web Token (JWT) và các loại Token trong quá trình xác thực.
* Thực hành tích hợp Amazon Cognito với Amazon API Gateway để bảo vệ các API.
* Tìm hiểu AWS Amplify và thực hành triển khai ứng dụng React trên Amplify Hosting.
* Tích hợp các dịch vụ AWS để xây dựng ứng dụng Serverless Full-stack.
* Nắm được phương pháp quản lý cấu hình, xử lý CORS và kiểm thử luồng hoạt động của ứng dụng.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Lên kế hoạch học tập và thực hành trong tuần 5. <br> - Tìm hiểu Application Modernization và mục đích hiện đại hóa ứng dụng. <br> - Tìm hiểu và so sánh các mô hình kiến trúc: <br>&emsp; + Monolithic Architecture. <br>&emsp; + Microservices Architecture. <br>&emsp; + Serverless Architecture. <br> - So sánh khả năng mở rộng, triển khai, bảo trì và vận hành của từng mô hình. <br> - Tìm hiểu kiến trúc ứng dụng theo các tầng: <br>&emsp; + Presentation Layer. <br>&emsp; + Business Logic Layer. <br>&emsp; + Data Layer. <br> - Tìm hiểu vai trò của API và dịch vụ xác thực trong ứng dụng. <br> - **Phân tích và thiết kế kiến trúc ứng dụng mẫu:** <br>&emsp; + React và AWS Amplify Hosting cho Frontend. <br>&emsp; + Amazon Cognito cho xác thực người dùng. <br>&emsp; + Amazon API Gateway và AWS Lambda cho Backend. <br>&emsp; + Amazon DynamoDB cho lưu trữ dữ liệu. <br> - Phác thảo kiến trúc Serverless Full-stack và luồng tương tác giữa các thành phần. | 02/11/2026 | 02/11/2026 | [Microservices Architecture](https://aws.amazon.com/microservices/) <br> [AWS Serverless](https://aws.amazon.com/serverless/) <br> [Event-Driven Architecture](https://aws.amazon.com/event-driven-architecture/) |
| 3 | - Tìm hiểu Amazon Cognito và phân biệt Authentication với Authorization. <br> - Tìm hiểu các thành phần Amazon Cognito: <br>&emsp; + User Pool và Identity Pool. <br>&emsp; + App Client. <br>&emsp; + User Attributes và User Groups. <br> - Tìm hiểu JSON Web Token (JWT): <br>&emsp; + Header, Payload và Signature. <br>&emsp; + ID Token, Access Token và Refresh Token. <br>&emsp; + Các JWT Claims như sub, iss, aud, exp và token_use. <br> - **Thực hành:** <br>&emsp; + Tạo Cognito User Pool. <br>&emsp; + Cấu hình đăng nhập bằng email, chính sách mật khẩu và xác minh email. <br>&emsp; + Tạo Public App Client không sử dụng Client Secret. <br>&emsp; + Tìm hiểu Callback URL và Sign-out URL. <br>&emsp; + Khảo sát giao diện đăng nhập được quản lý của Amazon Cognito. <br>&emsp; + Kiểm thử đăng ký, xác nhận tài khoản, đăng nhập và đăng xuất. <br>&emsp; + Kiểm tra các Token được cấp sau khi đăng nhập. <br>&emsp; + Kiểm thử trường hợp đăng nhập sai mật khẩu. <br> - Tìm hiểu nguyên tắc bảo mật khi lưu trữ và sử dụng Token. | 03/11/2026 | 03/11/2026 | [Amazon Cognito User Pools](https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-user-pools.html) <br> [Cognito App Clients](https://docs.aws.amazon.com/cognito/latest/developerguide/user-pool-settings-client-apps.html) <br> [Cognito JWT](https://docs.aws.amazon.com/cognito/latest/developerguide/amazon-cognito-user-pools-using-tokens-with-identity-providers.html) |
| 4 | - Ôn tập các API CRUD đã xây dựng trong tuần 5. <br> - Tìm hiểu cơ chế bảo vệ API bằng Amazon Cognito và JWT Authorizer. <br> - Tìm hiểu Identity Source, Issuer URL, Audience và Authorization Scopes. <br> - Tìm hiểu Authorization Header và Bearer Token. <br> - **Thực hành tích hợp Cognito với API Gateway:** <br>&emsp; + Xác định User Pool ID và App Client ID. <br>&emsp; + Tạo và cấu hình JWT Authorizer. <br>&emsp; + Thiết lập Identity Source, Issuer URL và Audience. <br>&emsp; + Gắn Authorizer vào các Route cần bảo vệ. <br>&emsp; + Triển khai cấu hình API. <br> - **Kiểm thử bằng Postman:** <br>&emsp; + Gửi yêu cầu API không có Token. <br>&emsp; + Gửi yêu cầu API với Access Token hợp lệ. <br>&emsp; + Kiểm thử Token không hợp lệ và tìm hiểu cách xử lý Token hết hạn. <br>&emsp; + Phân biệt HTTP 401 Unauthorized và HTTP 403 Forbidden. <br> - Tìm hiểu cách trích xuất thông tin người dùng từ JWT Claims. <br> - Tìm hiểu cơ chế phân quyền RBAC, Cognito User Groups, Authorization Scopes và kiểm tra quyền sở hữu dữ liệu. | 04/11/2026 | 04/11/2026 | [API Gateway JWT Authorizer](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-jwt-authorizer.html) <br> [Cognito Authorization Scopes](https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-user-pools-define-resource-servers.html) |
| 5 | - Tìm hiểu AWS Amplify và phân biệt Amplify Hosting với thư viện Amplify. <br> - Tìm hiểu cơ chế Build, Deploy, HTTPS và tích hợp Git Repository. <br> - So sánh Amazon S3 Static Website Hosting và AWS Amplify Hosting. <br> - Ôn tập kiến thức React: <br>&emsp; + Component, Props và State. <br>&emsp; + Hooks, Event Handling và Rendering. <br> - **Thực hành xây dựng Frontend:** <br>&emsp; + Chuẩn bị môi trường Node.js và npm. <br>&emsp; + Khởi tạo dự án React bằng Vite. <br>&emsp; + Tổ chức cấu trúc mã nguồn. <br>&emsp; + Xây dựng giao diện đăng ký, đăng nhập và danh sách dữ liệu. <br>&emsp; + Xây dựng biểu mẫu thêm và cập nhật dữ liệu. <br>&emsp; + Kiểm tra giao diện trên Localhost. <br> - **Thực hành triển khai Amplify Hosting:** <br>&emsp; + Kiểm tra quá trình Build ứng dụng. <br>&emsp; + Tạo ứng dụng Amplify và cấu hình nguồn mã nguồn. <br>&emsp; + Cấu hình Build và thực hiện Deploy. <br>&emsp; + Kiểm tra trạng thái triển khai và truy cập website. <br>&emsp; + Kiểm tra khả năng hiển thị, điều hướng và các lỗi phát sinh. | 05/11/2026 | 05/11/2026 | [React Documentation](https://react.dev/learn) <br> [Vite](https://vite.dev/guide/) <br> [AWS Amplify Hosting](https://docs.aws.amazon.com/amplify/latest/userguide/getting-started.html) <br> [AWS Amplify Authentication](https://docs.amplify.aws/react/frontend/auth/) |
| 6 | - Tổng hợp kiến trúc ứng dụng Serverless Full-stack. <br> - **Thực hành tích hợp Frontend với Cognito:** <br>&emsp; + Cài đặt và cấu hình thư viện AWS Amplify. <br>&emsp; + Tích hợp đăng ký, xác nhận tài khoản, đăng nhập và đăng xuất. <br>&emsp; + Kiểm tra phiên đăng nhập và lấy Access Token. <br>&emsp; + Giới hạn truy cập giao diện đối với người dùng chưa đăng nhập. <br> - **Thực hành tích hợp Frontend với API Gateway:** <br>&emsp; + Cấu hình API Base URL. <br>&emsp; + Gửi HTTP Request kèm Bearer Token. <br>&emsp; + Tích hợp các chức năng CRUD và hiển thị dữ liệu. <br>&emsp; + Xử lý lỗi phản hồi từ Backend. <br> - Tìm hiểu và cấu hình CORS: <br>&emsp; + Allowed Origins. <br>&emsp; + Allowed Methods và Allowed Headers. <br>&emsp; + Preflight Request. <br> - Quản lý biến môi trường Development và Production, đảm bảo không đưa AWS Access Key hoặc Secret Key vào mã nguồn Frontend. <br> - **Kiểm thử ứng dụng:** <br>&emsp; + Kiểm tra đăng ký, đăng nhập và đăng xuất. <br>&emsp; + Kiểm tra quyền truy cập các trang và API được bảo vệ. <br>&emsp; + Kiểm tra thao tác lưu trữ, truy xuất, cập nhật và xóa dữ liệu trên DynamoDB. <br>&emsp; + Phân tích lỗi bằng Browser Developer Tools và CloudWatch Logs. <br> - Kiểm tra, dọn dẹp tài nguyên không còn sử dụng và hoàn thiện Worklog tuần 5. | 06/11/2026 | 06/11/2026 | [API Gateway CORS](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-cors.html) <br> [Amplify Authentication](https://docs.amplify.aws/react/frontend/auth/) <br> [Amplify Environment Variables](https://docs.aws.amazon.com/amplify/latest/userguide/environment-variables.html) <br> [Vite Environment Variables](https://vite.dev/guide/env-and-mode.html) |

### Kết quả đạt được tuần 5:

* Hiểu được khái niệm Application Modernization và mục đích hiện đại hóa ứng dụng trên nền tảng điện toán đám mây.

* Phân biệt được các mô hình kiến trúc ứng dụng:
    * Monolithic Architecture.
    * Microservices Architecture.
    * Serverless Architecture.

* Nắm được ưu điểm, hạn chế và trường hợp sử dụng của từng mô hình kiến trúc.

* Biết cách phân chia trách nhiệm giữa Frontend, Backend, Database và Authentication Service trong ứng dụng.

* Hiểu được chức năng của Amazon Cognito trong việc quản lý danh tính và xác thực người dùng.

* Phân biệt được Authentication và Authorization.

* Nắm được các thành phần cơ bản của Amazon Cognito:
    * User Pool.
    * Identity Pool.
    * App Client.
    * User Attributes.
    * User Groups.

* Thực hành tạo và cấu hình User Pool, App Client và các thông số xác thực phù hợp với ứng dụng Web.

* Làm quen với quy trình đăng ký tài khoản, xác minh email, đăng nhập và đăng xuất thông qua Amazon Cognito.

* Hiểu được cấu trúc JSON Web Token và vai trò của các loại Token:
    * ID Token.
    * Access Token.
    * Refresh Token.

* Nắm được phương thức bảo vệ API thông qua JWT Authorizer trên Amazon API Gateway.

* Biết cách cấu hình Identity Source, Issuer URL, Audience và gắn Authorizer vào các API Route cần bảo vệ.

* Thực hành kiểm thử quyền truy cập API bằng Postman trong các trường hợp có và không có Token xác thực.

* Hiểu được sự khác biệt giữa HTTP 401 Unauthorized và HTTP 403 Forbidden.

* Nắm được nguyên tắc phân quyền người dùng thông qua RBAC, Cognito User Groups, Authorization Scopes và quyền sở hữu dữ liệu.

* Củng cố kiến thức React và cách tổ chức các thành phần giao diện người dùng.

* Thực hành xây dựng giao diện đăng ký, đăng nhập và quản lý dữ liệu trên Frontend.

* Hiểu được chức năng của AWS Amplify Hosting và thực hành triển khai ứng dụng React:
    * Cấu hình nguồn mã nguồn.
    * Thiết lập quá trình Build và Deploy.
    * Kiểm tra trạng thái triển khai.
    * Truy cập và kiểm tra website.

* Nắm được phương thức tích hợp Amazon Cognito với ứng dụng React bằng thư viện AWS Amplify.

* Biết cách kết nối Frontend với API Gateway và gửi yêu cầu có chứa Bearer Token.

* Hiểu được nguyên nhân phát sinh lỗi CORS và phương pháp cấu hình CORS phù hợp với môi trường triển khai ứng dụng.

* Biết cách sử dụng biến môi trường để quản lý cấu hình giữa Development và Production.

* Làm quen với quá trình kiểm thử luồng hoạt động xuyên suốt của ứng dụng, từ xác thực người dùng đến truy cập và quản lý dữ liệu.

* Bước đầu xây dựng được mô hình ứng dụng Serverless Full-stack kết hợp các dịch vụ:
    * React.
    * AWS Amplify Hosting.
    * Amazon Cognito.
    * Amazon API Gateway.
    * AWS Lambda.
    * Amazon DynamoDB.

* Có thêm kinh nghiệm trong việc kiểm tra Log, xử lý lỗi kết nối và quản lý cấu hình giữa các dịch vụ AWS.

* Xây dựng nền tảng kiến thức phục vụ việc tìm hiểu DevOps, CI/CD, Monitoring và Infrastructure as Code trong tuần tiếp theo.