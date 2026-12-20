---
title: "Worklog Tuần 3"
date: 2026-10-19
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

### Mục tiêu tuần 3:

* Củng cố và mở rộng kiến thức về dịch vụ lưu trữ đối tượng Amazon S3.
* Tìm hiểu và thực hành quản lý phiên bản, vòng đời và các lớp lưu trữ dữ liệu trên Amazon S3.
* Nắm được các phương thức bảo mật và kiểm soát quyền truy cập dữ liệu thông qua Bucket Policy và Presigned URL.
* Thực hành triển khai website tĩnh trên Amazon S3 và tìm hiểu cơ chế phân phối nội dung của Amazon CloudFront.
* Tìm hiểu cơ sở dữ liệu quan hệ và dịch vụ Amazon RDS.
* Nắm được kiến thức về cơ sở dữ liệu NoSQL và thực hành quản lý dữ liệu trên Amazon DynamoDB.
* Tìm hiểu phương thức truy cập Amazon S3 từ môi trường VPC thông qua Gateway Endpoint.
* Biết cách lựa chọn dịch vụ lưu trữ và cơ sở dữ liệu phù hợp với yêu cầu của ứng dụng.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Lên kế hoạch học tập và thực hành trong tuần 3. <br> - Tìm hiểu và so sánh các S3 Storage Class: <br>&emsp; + S3 Standard. <br>&emsp; + S3 Intelligent-Tiering. <br>&emsp; + S3 Standard-IA và One Zone-IA. <br>&emsp; + Các lớp lưu trữ S3 Glacier. <br> - Tìm hiểu S3 Versioning, Version ID và Delete Marker. <br> - **Thực hành:** <br>&emsp; + Tạo S3 Bucket và bật Versioning. <br>&emsp; + Upload, cập nhật và kiểm tra các phiên bản Object. <br>&emsp; + Xóa Object và kiểm tra Delete Marker. <br>&emsp; + Làm quen với thao tác khôi phục phiên bản dữ liệu. <br>&emsp; + Cấu hình Lifecycle Rule để chuyển đổi Storage Class và thiết lập thời gian hết hạn dữ liệu. <br> - Tìm hiểu Bucket Policy, IAM Policy, Block Public Access và mã hóa dữ liệu. <br> - Tìm hiểu Presigned URL để chia sẻ Object có thời hạn mà không cần công khai Bucket. | 19/10/2026 | 19/10/2026 | [S3 Versioning](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Versioning.html) <br> [S3 Lifecycle](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lifecycle-mgmt.html) <br> [S3 Storage Classes](https://docs.aws.amazon.com/AmazonS3/latest/userguide/storage-class-intro.html) <br> [Presigned URL](https://docs.aws.amazon.com/AmazonS3/latest/userguide/using-presigned-url.html) |
| 3 | - Phân biệt Static Website và Dynamic Website. <br> - Tìm hiểu Static Website Hosting trên Amazon S3. <br> - **Thực hành:** <br>&emsp; + Chuẩn bị các tệp HTML, CSS và hình ảnh. <br>&emsp; + Tạo S3 Bucket và upload nội dung website. <br>&emsp; + Bật Static Website Hosting và cấu hình Index Document. <br>&emsp; + Thiết lập quyền đọc công khai giới hạn cho nội dung website thử nghiệm. <br>&emsp; + Truy cập Website Endpoint và kiểm tra khả năng hiển thị. <br>&emsp; + Cập nhật nội dung website. <br> - Tìm hiểu Amazon CloudFront và Content Delivery Network (CDN): <br>&emsp; + Distribution, Origin và Edge Location. <br>&emsp; + Cache Behavior và Cache Policy. <br>&emsp; + Cache Hit, Cache Miss, TTL và Cache Invalidation. <br> - Tìm hiểu Origin Access Control (OAC) với S3 Bucket riêng tư. <br> - Phân tích lợi ích của CDN đối với hiệu năng và bảo mật website. | 20/10/2026 | 20/10/2026 | [S3 Static Website Hosting](https://docs.aws.amazon.com/AmazonS3/latest/userguide/WebsiteHosting.html) <br> [Amazon CloudFront](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Introduction.html) <br> [Origin Access Control](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html) |
| 4 | - Ôn tập kiến thức về cơ sở dữ liệu quan hệ. <br> - Tìm hiểu Amazon RDS và so sánh với cơ sở dữ liệu tự triển khai trên EC2. <br> - Khảo sát các Database Engine: MySQL, PostgreSQL, MariaDB, SQL Server và Oracle. <br> - Tìm hiểu các thành phần của Amazon RDS: <br>&emsp; + DB Instance và DB Instance Class. <br>&emsp; + Database Engine và Allocated Storage. <br>&emsp; + DB Subnet Group và Security Group. <br>&emsp; + Database Endpoint và Database Port. <br> - Khảo sát quy trình tạo DB Instance trên AWS Management Console. <br> - Tìm hiểu phương thức kết nối và bảo mật cơ sở dữ liệu. <br> - Tìm hiểu Single-AZ, Multi-AZ, Read Replica và Storage Auto Scaling. <br> - Tìm hiểu cơ chế sao lưu và phục hồi dữ liệu: <br>&emsp; + Automated Backup. <br>&emsp; + Manual Snapshot. <br>&emsp; + Backup Retention Period. <br>&emsp; + Point-in-Time Recovery. <br> - Tìm hiểu các yếu tố ảnh hưởng đến chi phí Amazon RDS. | 21/10/2026 | 21/10/2026 | [Amazon RDS](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Welcome.html) <br> [RDS Multi-AZ](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Concepts.MultiAZ.html) <br> [RDS Backup and Restore](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/CHAP_CommonTasks.BackupRestore.html) |
| 5 | - Tìm hiểu cơ sở dữ liệu NoSQL và Amazon DynamoDB. <br> - Tìm hiểu các thành phần cơ bản: <br>&emsp; + Table, Item và Attribute. <br>&emsp; + Primary Key, Partition Key và Sort Key. <br> - Phân biệt Simple Primary Key và Composite Primary Key. <br> - Tìm hiểu On-Demand Capacity và Provisioned Capacity. <br> - **Thực hành:** <br>&emsp; + Tạo DynamoDB Table và xác định cấu trúc khóa chính. <br>&emsp; + Lựa chọn Capacity Mode phù hợp. <br>&emsp; + Thêm Item bằng PutItem. <br>&emsp; + Truy xuất Item bằng GetItem. <br>&emsp; + Cập nhật Item bằng UpdateItem. <br>&emsp; + Xóa Item bằng DeleteItem. <br>&emsp; + Truy vấn dữ liệu bằng Query và Scan. <br>&emsp; + Làm quen với Filter Expression. <br> - Thực hành quản lý dữ liệu bằng AWS Management Console và AWS CLI. <br> - Tìm hiểu Global Secondary Index (GSI), Local Secondary Index (LSI) và thiết kế dữ liệu dựa trên nhu cầu truy vấn. | 22/10/2026 | 22/10/2026 | [DynamoDB Core Components](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/HowItWorks.CoreComponents.html) <br> [DynamoDB Query](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Query.html) <br> [DynamoDB Scan](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Scan.html) <br> [DynamoDB GSI](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/GSI.html) |
| 6 | - Tìm hiểu VPC Endpoint và phân biệt Gateway Endpoint với Interface Endpoint. <br> - Tìm hiểu cơ chế truy cập Amazon S3 thông qua Gateway Endpoint: <br>&emsp; + Route Table. <br>&emsp; + Prefix List. <br>&emsp; + Endpoint Policy. <br> - Nghiên cứu phương thức truy cập S3 từ Private Subnet mà không cần Internet Gateway hoặc NAT Gateway. <br> - So sánh Amazon RDS và Amazon DynamoDB về cấu trúc dữ liệu, phương thức truy vấn, khả năng mở rộng và chi phí. <br> - **Thiết kế kiến trúc lưu trữ cho ứng dụng mẫu:** <br>&emsp; + Sử dụng Amazon S3 để lưu trữ hình ảnh và tài liệu. <br>&emsp; + Xem xét sử dụng RDS hoặc DynamoDB để lưu trữ dữ liệu ứng dụng. <br>&emsp; + Lưu Object Key của hình ảnh trong cơ sở dữ liệu. <br>&emsp; + Xem xét sử dụng Presigned URL để truy cập hình ảnh riêng tư. <br>&emsp; + Xem xét sử dụng CloudFront để phân phối nội dung tĩnh. <br> - **Kiểm tra và dọn dẹp tài nguyên:** <br>&emsp; + Xóa DynamoDB Table và Item thử nghiệm. <br>&emsp; + Xóa S3 Object, Object Version, Delete Marker và Bucket. <br>&emsp; + Kiểm tra CloudFront Distribution, RDS Instance, Snapshot và VPC Endpoint nếu đã tạo. <br>&emsp; + Kiểm tra AWS Billing và mức sử dụng dịch vụ. <br> - Tổng hợp kiến thức và hoàn thiện Worklog tuần 3. | 23/10/2026 | 23/10/2026 | [S3 Gateway Endpoint](https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints-s3.html) <br> [Amazon RDS](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Welcome.html) <br> [Amazon DynamoDB](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/HowItWorks.CoreComponents.html) |

### Kết quả đạt được tuần 3:

* Củng cố kiến thức về Amazon S3 và hiểu được cách sử dụng dịch vụ lưu trữ đối tượng trong các ứng dụng thực tế.

* Nắm được đặc điểm và trường hợp sử dụng của các S3 Storage Class.

* Hiểu được cơ chế quản lý phiên bản và vòng đời dữ liệu trên Amazon S3:
    * S3 Versioning.
    * Version ID.
    * Delete Marker.
    * Lifecycle Rule.
    * Transition Actions.
    * Expiration Actions.

* Thực hành cấu hình Bucket Versioning, kiểm tra các phiên bản Object và thiết lập quy tắc quản lý vòng đời dữ liệu.

* Hiểu được vai trò của Bucket Policy, IAM Policy, Block Public Access và Presigned URL trong việc bảo mật và kiểm soát quyền truy cập dữ liệu.

* Thực hành triển khai website tĩnh trên Amazon S3:
    * Chuẩn bị và upload các tệp website.
    * Cấu hình Static Website Hosting.
    * Thiết lập quyền truy cập.
    * Kiểm tra và cập nhật nội dung website.

* Nắm được nguyên lý hoạt động của Amazon CloudFront và các thành phần cơ bản của CDN:
    * Origin.
    * Distribution.
    * Edge Location.
    * Cache Behavior.
    * Time to Live (TTL).
    * Cache Invalidation.

* Hiểu được lợi ích của việc kết hợp Amazon S3 và CloudFront trong phân phối nội dung website.

* Nắm được kiến thức cơ bản về Amazon RDS và các thành phần liên quan:
    * DB Instance.
    * Database Engine.
    * DB Subnet Group.
    * Database Endpoint.
    * Security Group.
    * Multi-AZ Deployment.
    * Read Replica.

* Hiểu được phương thức kết nối, bảo mật, sao lưu và phục hồi cơ sở dữ liệu trên Amazon RDS.

* Phân biệt được mục đích sử dụng của Multi-AZ Deployment và Read Replica.

* Nắm được kiến trúc và các thành phần cơ bản của Amazon DynamoDB:
    * Table.
    * Item.
    * Attribute.
    * Partition Key.
    * Sort Key.

* Biết cách tạo DynamoDB Table và lựa chọn cấu trúc khóa chính phù hợp với nhu cầu lưu trữ dữ liệu.

* Thực hành các thao tác quản lý và truy vấn dữ liệu trên Amazon DynamoDB:
    * PutItem.
    * GetItem.
    * UpdateItem.
    * DeleteItem.
    * Query.
    * Scan.

* Hiểu được sự khác biệt giữa Query và Scan, đồng thời nắm được vai trò của Global Secondary Index trong việc hỗ trợ các nhu cầu truy vấn khác nhau.

* Hiểu được cơ chế truy cập Amazon S3 từ Private Subnet thông qua S3 Gateway Endpoint.

* Phân biệt được Gateway Endpoint và Interface Endpoint.

* Biết cách so sánh và lựa chọn Amazon RDS hoặc Amazon DynamoDB dựa trên đặc điểm dữ liệu, nhu cầu truy vấn và khả năng mở rộng của ứng dụng.

* Bước đầu biết cách thiết kế kiến trúc lưu trữ kết hợp giữa Amazon S3 và cơ sở dữ liệu để quản lý dữ liệu có cấu trúc, hình ảnh và tài liệu.

* Tiếp tục rèn luyện kỹ năng kiểm tra cấu hình bảo mật, quản lý tài nguyên và kiểm soát chi phí trên AWS.

* Xây dựng nền tảng kiến thức phục vụ việc phát triển ứng dụng Serverless sử dụng AWS Lambda, Amazon API Gateway, Amazon S3 và Amazon DynamoDB trong tuần tiếp theo.