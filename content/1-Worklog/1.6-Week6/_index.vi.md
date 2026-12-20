---
title: "Worklog Tuần 6"
date: 2026-11-09
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

### Mục tiêu tuần 6:

* Củng cố kiến thức về Git, GitHub và quy trình quản lý mã nguồn trong phát triển phần mềm.
* Tìm hiểu DevOps và các phương pháp tự động hóa quá trình tích hợp, kiểm thử và triển khai ứng dụng thông qua CI/CD.
* Nắm được chức năng của AWS CodeCommit, AWS CodeBuild, AWS CodePipeline và GitHub Actions.
* Tìm hiểu phương thức xác thực giữa GitHub Actions và AWS thông qua OpenID Connect (OIDC).
* Thực hành cấu hình IAM Role phục vụ CI/CD mà không cần sử dụng Access Key dài hạn.
* Tìm hiểu cách giám sát ứng dụng và theo dõi hoạt động của tài nguyên thông qua Amazon CloudWatch và AWS CloudTrail.
* Nắm được kiến thức nền tảng về Infrastructure as Code (IaC).
* Thực hành triển khai tài nguyên Serverless bằng AWS CloudFormation và AWS Serverless Application Model (SAM).
* Tổng hợp quy trình phát triển, triển khai, bảo mật và giám sát ứng dụng trên AWS.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Lên kế hoạch học tập và thực hành trong tuần 7. <br> - Tìm hiểu DevOps và vai trò trong quy trình phát triển, triển khai và vận hành phần mềm. <br> - Củng cố kiến thức Git: <br>&emsp; + Local Repository và Remote Repository. <br>&emsp; + Working Directory và Staging Area. <br>&emsp; + Commit, Branch và Merge. <br> - Ôn tập các lệnh Git cơ bản: init, clone, add, commit, push, pull, branch và merge. <br> - Tìm hiểu quy trình quản lý mã nguồn trên GitHub, Pull Request, Code Review và gitignore. <br> - Tìm hiểu Continuous Integration, Continuous Delivery và Continuous Deployment. <br> - Tìm hiểu AWS CodeCommit và so sánh với GitHub. <br> - Tìm hiểu GitHub Actions: Workflow, Event, Job, Step, Runner và Action. <br> - **Thực hành:** <br>&emsp; + Tạo Repository và đưa mã nguồn ứng dụng mẫu lên GitHub. <br>&emsp; + Tạo Branch để quản lý thay đổi. <br>&emsp; + Tạo thư mục .github/workflows và xây dựng Workflow YAML. <br>&emsp; + Cấu hình Workflow kích hoạt khi Push hoặc Pull Request. <br>&emsp; + Theo dõi kết quả thực thi trên GitHub Actions. | 09/11/2026 | 09/11/2026 | [Git Documentation](https://git-scm.com/book/en/v2) <br> [AWS CodeCommit](https://docs.aws.amazon.com/codecommit/latest/userguide/welcome.html) <br> [GitHub Actions](https://docs.github.com/en/actions/get-started/understand-github-actions) |
| 3 | - Tìm hiểu AWS CodeBuild và các thành phần cấu hình: <br>&emsp; + Build Project và Source Provider. <br>&emsp; + Build Environment và Build Image. <br>&emsp; + Service Role và Environment Variables. <br>&emsp; + Build Artifacts. <br> - Tìm hiểu cấu trúc tệp buildspec.yml: Install, Pre-build, Build, Post-build và Artifacts. <br> - Tìm hiểu AWS CodePipeline và các thành phần Pipeline, Stage, Action, Artifact và Execution. <br> - Nghiên cứu cách kết hợp CodeCommit hoặc GitHub với CodeBuild và CodePipeline. <br> - **Thực hành AWS CodeBuild:** <br>&emsp; + Chuẩn bị Repository chứa mã nguồn ứng dụng mẫu. <br>&emsp; + Xây dựng tệp buildspec.yml. <br>&emsp; + Tạo Build Project và cấu hình môi trường thực thi. <br>&emsp; + Kiểm tra IAM Service Role. <br>&emsp; + Thực hiện Build và kiểm tra Build Logs, Artifacts. <br> - **Thực hành GitHub Actions:** <br>&emsp; + Cấu hình Workflow lấy mã nguồn từ Repository. <br>&emsp; + Cài đặt Node.js và các thư viện cần thiết. <br>&emsp; + Kiểm tra và Build ứng dụng tự động. <br> - Phác thảo quy trình CodePipeline gồm Source, Build và Deploy. <br> - Phân tích các lỗi thường gặp và tìm hiểu cơ chế phê duyệt trước khi triển khai Production. | 10/11/2026 | 10/11/2026 | [AWS CodeBuild](https://docs.aws.amazon.com/codebuild/latest/userguide/welcome.html) <br> [CodeBuild Buildspec](https://docs.aws.amazon.com/codebuild/latest/userguide/build-spec-ref.html) <br> [AWS CodePipeline](https://docs.aws.amazon.com/codepipeline/latest/userguide/welcome.html) |
| 4 | - Ôn tập AWS IAM, IAM Role và thông tin xác thực tạm thời. <br> - So sánh Access Key dài hạn với cơ chế xác thực bằng IAM Role. <br> - Tìm hiểu OpenID Connect (OIDC) và các thành phần: <br>&emsp; + Identity Provider và OIDC Token. <br>&emsp; + IAM Role, Trust Policy và Permissions Policy. <br>&emsp; + AWS STS và AssumeRoleWithWebIdentity. <br> - **Thực hành cấu hình OIDC Identity Provider:** <br>&emsp; + Tạo OpenID Connect Provider trên AWS IAM. <br>&emsp; + Cấu hình Provider URL và Audience tương ứng với GitHub Actions. <br> - **Thực hành tạo IAM Role cho GitHub Actions:** <br>&emsp; + Tạo IAM Role sử dụng Web Identity. <br>&emsp; + Cấu hình Trust Policy giới hạn Repository và Branch được phép Assume Role. <br>&emsp; + Gắn Permissions Policy theo nguyên tắc Least Privilege. <br> - **Thực hành cấu hình GitHub Actions Workflow:** <br>&emsp; + Thiết lập quyền id-token: write và contents: read. <br>&emsp; + Cấu hình AWS Credentials Action, IAM Role ARN và AWS Region. <br>&emsp; + Xác thực AWS thông qua OIDC. <br>&emsp; + Kiểm tra danh tính bằng lệnh aws sts get-caller-identity. <br> - Tìm hiểu các nguyên tắc bảo mật CI/CD và phương thức giới hạn quyền triển khai theo môi trường. | 11/11/2026 | 11/11/2026 | [GitHub Actions OIDC with AWS](https://docs.github.com/en/actions/how-tos/secure-your-work/security-harden-deployments/oidc-in-aws) <br> [IAM OIDC Identity Provider](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_providers_create_oidc.html) <br> [AWS Credentials Action](https://github.com/aws-actions/configure-aws-credentials) |
| 5 | - Tìm hiểu Monitoring và Logging trong quá trình vận hành ứng dụng. <br> - Tìm hiểu các thành phần Amazon CloudWatch: <br>&emsp; + Metrics và Logs. <br>&emsp; + Log Group và Log Stream. <br>&emsp; + Alarms, Dashboards và Logs Insights. <br> - Tìm hiểu AWS CloudTrail và so sánh với Amazon CloudWatch. <br> - **Thực hành kiểm tra Lambda Logs:** <br>&emsp; + Kích hoạt Lambda thông qua Test Event hoặc Postman. <br>&emsp; + Kiểm tra Log Group và Log Stream. <br>&emsp; + Kiểm tra Request ID, Duration và Memory Usage. <br>&emsp; + Phân tích lỗi và đối chiếu phản hồi API với Log. <br> - Tìm hiểu Log Retention và thực hành khảo sát Lambda Metrics: <br>&emsp; + Invocations. <br>&emsp; + Errors. <br>&emsp; + Duration. <br>&emsp; + Throttles và Concurrent Executions. <br> - Tìm hiểu CloudWatch Alarm, các trạng thái cảnh báo và phương thức gửi thông báo qua Amazon SNS. <br> - Làm quen với CloudWatch Logs Insights. <br> - **Thực hành AWS CloudTrail:** <br>&emsp; + Kiểm tra Event History và Management Events. <br>&emsp; + Lọc sự kiện theo Event Name và Event Source. <br>&emsp; + Xác định danh tính, thời gian và tài nguyên liên quan đến sự kiện. <br>&emsp; + Kiểm tra lịch sử thay đổi cấu hình IAM và Lambda. | 12/11/2026 | 12/11/2026 | [Amazon CloudWatch](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/WhatIsCloudWatch.html) <br> [AWS CloudTrail](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-user-guide.html) <br> [Lambda Metrics](https://docs.aws.amazon.com/lambda/latest/dg/monitoring-metrics-types.html) <br> [CloudWatch Alarms](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch_Alarms.html) |
| 6 | - Tìm hiểu Infrastructure as Code (IaC) và lợi ích của việc quản lý hạ tầng bằng mã nguồn. <br> - So sánh triển khai tài nguyên bằng AWS Management Console và Infrastructure as Code. <br> - Tìm hiểu AWS CloudFormation: <br>&emsp; + Template, Stack và Stack Events. <br>&emsp; + Change Set, Rollback và Drift Detection. <br>&emsp; + Parameters, Resources, Outputs, Conditions và Mappings. <br>&emsp; + Các hàm Ref, Fn::GetAtt và Fn::Sub. <br> - Tìm hiểu AWS Serverless Application Model (SAM) và các loại tài nguyên Serverless. <br> - **Thực hành triển khai bằng AWS SAM:** <br>&emsp; + Chuẩn bị AWS CLI và AWS SAM CLI. <br>&emsp; + Khởi tạo dự án Serverless mẫu. <br>&emsp; + Xây dựng template.yaml khai báo Lambda, API Gateway và DynamoDB. <br>&emsp; + Cấu hình IAM Permissions, Environment Variables và Stack Outputs. <br>&emsp; + Kiểm tra Template bằng sam validate. <br>&emsp; + Build ứng dụng bằng sam build. <br>&emsp; + Triển khai Stack bằng sam deploy. <br> - **Kiểm tra sau khi triển khai:** <br>&emsp; + Kiểm tra CloudFormation Stack, Stack Events và danh sách tài nguyên. <br>&emsp; + Kiểm tra API Endpoint, Lambda Function và DynamoDB Table. <br>&emsp; + Gửi yêu cầu kiểm thử và kiểm tra CloudWatch Logs. <br> - Tìm hiểu tích hợp AWS SAM với GitHub Actions hoặc CodePipeline. <br> - Tổng hợp quy trình CI/CD, OIDC, IaC và Monitoring. <br> - Dọn dẹp tài nguyên thử nghiệm, kiểm tra AWS Billing và hoàn thiện Worklog tuần 7. | 13/11/2026 | 13/11/2026 | [AWS CloudFormation](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/Welcome.html) <br> [AWS SAM](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/what-is-sam.html) <br> [Deploying with AWS SAM](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/using-sam-cli-deploy.html) |

### Kết quả đạt được tuần 6:

* Củng cố kiến thức về Git, GitHub và quy trình quản lý phiên bản mã nguồn trong phát triển phần mềm.

* Biết cách quản lý Repository, Branch, Commit, Pull Request và Code Review để hỗ trợ quá trình phát triển ứng dụng.

* Hiểu được vai trò của DevOps trong việc kết nối hoạt động phát triển phần mềm và vận hành hệ thống.

* Phân biệt được các khái niệm:
    * Continuous Integration.
    * Continuous Delivery.
    * Continuous Deployment.

* Nắm được quy trình CI/CD cơ bản từ cập nhật mã nguồn, Build, Test đến Deployment.

* Hiểu được chức năng và trường hợp sử dụng của các dịch vụ:
    * AWS CodeCommit.
    * AWS CodeBuild.
    * AWS CodePipeline.
    * GitHub Actions.

* Làm quen với cấu trúc GitHub Actions Workflow và các thành phần Event, Job, Step, Runner.

* Biết cách xây dựng Workflow YAML để tự động kiểm tra và Build mã nguồn.

* Hiểu được cấu trúc của tệp buildspec.yml và chức năng của từng giai đoạn Build trong AWS CodeBuild.

* Thực hành cấu hình Build Project, kiểm tra Build Logs, Artifacts và phân tích nguyên nhân gây lỗi trong quá trình Build.

* Hiểu được cách AWS CodePipeline điều phối các giai đoạn Source, Build và Deploy.

* Nắm được cơ chế xác thực OpenID Connect và phương thức tích hợp GitHub Actions với AWS mà không cần lưu trữ Access Key dài hạn.

* Thực hành cấu hình OIDC Identity Provider và IAM Role dành cho GitHub Actions.

* Hiểu được vai trò của Trust Policy, Permissions Policy và thông tin xác thực tạm thời do AWS STS cung cấp.

* Biết cách xác minh danh tính AWS trong quá trình thực thi GitHub Actions Workflow.

* Nắm được các nguyên tắc bảo mật trong CI/CD, đặc biệt là giới hạn quyền truy cập theo Repository, Branch và nhiệm vụ triển khai.

* Hiểu được chức năng và sự khác biệt giữa Amazon CloudWatch và AWS CloudTrail.

* Nắm được các thành phần cơ bản của Amazon CloudWatch:
    * Metrics.
    * Log Group.
    * Log Stream.
    * Alarms.
    * Dashboards.
    * Logs Insights.

* Thực hành kiểm tra Lambda Logs, theo dõi số lần thực thi, thời gian xử lý, mức sử dụng bộ nhớ và các lỗi phát sinh.

* Hiểu được cơ chế thiết lập ngưỡng cảnh báo thông qua CloudWatch Alarm và phương thức gửi thông báo bằng Amazon SNS.

* Làm quen với CloudTrail Event History để kiểm tra lịch sử hoạt động và thay đổi tài nguyên AWS.

* Nắm được khái niệm Infrastructure as Code và lợi ích của việc quản lý hạ tầng bằng Template.

* Hiểu được các thành phần của AWS CloudFormation:
    * Template.
    * Stack.
    * Resources.
    * Parameters.
    * Outputs.
    * Change Set.
    * Rollback.

* Làm quen với AWS SAM và cách khai báo tài nguyên Serverless bằng YAML.

* Thực hành sử dụng AWS SAM CLI:
    * sam init.
    * sam validate.
    * sam build.
    * sam deploy.
    * sam delete.

* Nắm được quy trình triển khai Lambda, API Gateway và DynamoDB thông qua CloudFormation Stack.

* Bước đầu biết cách thiết kế quy trình phát triển, tự động hóa triển khai và giám sát ứng dụng Serverless trên AWS.

* Tiếp tục rèn luyện kỹ năng quản lý tài nguyên, phân tích lỗi, bảo mật thông tin xác thực và kiểm soát chi phí trong môi trường Cloud.

* Xây dựng nền tảng DevOps và quản lý hạ tầng phục vụ quá trình triển khai Workshop và dự án nhóm trong những tuần tiếp theo.