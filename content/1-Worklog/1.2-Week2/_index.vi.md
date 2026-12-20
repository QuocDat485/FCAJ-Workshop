---
title: "Worklog Tuần 2"
date: 2026-10-12
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

### Mục tiêu tuần 2:

* Nắm được kiến thức nền tảng về Networking, IPv4, CIDR và Subnetting.
* Hiểu được kiến trúc mạng và chức năng của các thành phần trong Amazon VPC.
* Thực hành xây dựng môi trường mạng gồm Public Subnet và Private Subnet.
* Tìm hiểu và thực hành triển khai máy chủ ảo Amazon EC2.
* Tìm hiểu các cơ chế bảo mật mạng và phân quyền truy cập dịch vụ AWS cho EC2.
* Thực hành quản lý Amazon EBS và tìm hiểu cơ chế sao lưu, khôi phục dữ liệu bằng Snapshot.
* Tìm hiểu phương thức quản lý máy chủ thông qua AWS Systems Manager Session Manager.
* Nắm được kiến thức cơ bản về Load Balancing, Auto Scaling và thiết kế hệ thống có tính sẵn sàng cao.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Lên kế hoạch học tập và thực hành trong tuần 2. <br> - Tìm hiểu kiến thức cơ bản về mạng máy tính: <br>&emsp; + IPv4, Public IP và Private IP. <br>&emsp; + Subnet Mask, CIDR và Subnetting. <br> - Tìm hiểu Amazon VPC và các thành phần mạng. <br> - **Thực hành:** <br>&emsp; + Tạo VPC và xác định CIDR Block. <br>&emsp; + Tạo Public Subnet và Private Subnet. <br>&emsp; + Tạo và gắn Internet Gateway vào VPC. <br>&emsp; + Tạo Route Table và cấu hình định tuyến cho các Subnet. <br>&emsp; + Tạo Security Group, cấu hình Inbound Rules và Outbound Rules. <br>&emsp; + Kiểm tra kiến trúc mạng thông qua VPC Resource Map. | 12/10/2026 | 12/10/2026 | [Amazon VPC](https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html) <br> [VPC Subnets](https://docs.aws.amazon.com/vpc/latest/userguide/configure-subnets.html) <br> [Route Tables](https://docs.aws.amazon.com/vpc/latest/userguide/VPC_Route_Tables.html) |
| 3 | - Tìm hiểu Amazon EC2 và các thành phần liên quan: <br>&emsp; + Instance Type. <br>&emsp; + Amazon Machine Image (AMI). <br>&emsp; + Key Pair. <br>&emsp; + Amazon EBS. <br> - Tìm hiểu vòng đời của EC2 Instance và phương thức kết nối SSH. <br> - **Thực hành:** <br>&emsp; + Triển khai EC2 Instance trong Public Subnet có Public IP. <br>&emsp; + Triển khai EC2 Instance trong Private Subnet không cấp Public IP. <br>&emsp; + Cấu hình Security Group, Key Pair và EBS Volume. <br>&emsp; + Kết nối SSH đến Public EC2. <br>&emsp; + Kiểm tra thông tin hệ điều hành, địa chỉ IP và trạng thái máy chủ. <br> - So sánh cấu hình mạng và khả năng truy cập của hai EC2 Instance. | 13/10/2026 | 13/10/2026 | [Amazon EC2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/EC2_GetStarted.html) <br> [SSH Connection](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/connect-linux-inst-ssh.html) |
| 4 | - Tìm hiểu NAT Gateway, Internet Gateway và Elastic IP. <br> - Tìm hiểu cơ chế truy cập Internet của tài nguyên trong Private Subnet. <br> - So sánh Security Group và Network ACL: <br>&emsp; + Stateful và Stateless. <br>&emsp; + Phạm vi áp dụng và quy tắc truy cập. <br> - **Thực hành kiểm tra kết nối mạng:** <br>&emsp; + Kiểm tra Route Table và Security Group. <br>&emsp; + Cấu hình quyền truy cập nội bộ. <br>&emsp; + Kiểm tra kết nối giữa hai EC2 Instance thông qua Private IP. <br> - Tìm hiểu Instance Profile và cơ chế xác thực tạm thời. <br> - **Thực hành IAM Role cho EC2:** <br>&emsp; + Tạo IAM Role và gắn IAM Policy. <br>&emsp; + Kiểm tra Trust Policy và Permissions Policy. <br>&emsp; + Gắn IAM Role vào EC2 Instance. <br>&emsp; + Xác minh danh tính bằng AWS STS và kiểm tra quyền truy cập dịch vụ AWS. | 14/10/2026 | 14/10/2026 | [NAT Gateway](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-nat-gateway.html) <br> [Network ACL](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-network-acls.html) <br> [IAM Roles for EC2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/iam-roles-for-amazon-ec2.html) |
| 5 | - Tìm hiểu Amazon EBS và cơ chế Block Storage. <br> - Tìm hiểu các loại EBS Volume và các thông số Dung lượng, IOPS, Throughput. <br> - Phân biệt Root Volume và Data Volume. <br> - **Thực hành:** <br>&emsp; + Tạo EBS Volume trong Availability Zone tương ứng với EC2. <br>&emsp; + Gắn EBS Volume vào EC2 Instance. <br>&emsp; + Kiểm tra thiết bị lưu trữ bằng lệnh lsblk. <br>&emsp; + Làm quen với thao tác định dạng và Mount Volume. <br>&emsp; + Kiểm tra dung lượng lưu trữ bằng lệnh df -h. <br> - Tìm hiểu EBS Snapshot, Incremental Backup và quy trình khôi phục Volume. <br> - Tìm hiểu AWS Systems Manager Session Manager, SSM Agent và các điều kiện kết nối. <br> - So sánh Session Manager với SSH và tìm hiểu phương thức quản lý Private EC2 mà không cần mở cổng SSH trực tiếp ra Internet. | 15/10/2026 | 15/10/2026 | [Amazon EBS](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-attaching-volume.html) <br> [EBS Snapshots](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-snapshots.html) <br> [Session Manager](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager.html) |
| 6 | - Tìm hiểu Elastic Load Balancing và các loại Load Balancer: ALB, NLB, GWLB và CLB. <br> - Tìm hiểu Listener, Target Group và Health Check. <br> - Tìm hiểu Amazon EC2 Auto Scaling: <br>&emsp; + Launch Template. <br>&emsp; + Auto Scaling Group. <br>&emsp; + Minimum, Maximum và Desired Capacity. <br>&emsp; + Scaling Policy. <br> - Phân biệt Vertical Scaling và Horizontal Scaling. <br> - Tìm hiểu High Availability và Fault Tolerance. <br> - Thiết kế kiến trúc ứng dụng có tính sẵn sàng cao sử dụng nhiều Availability Zone, Application Load Balancer và Auto Scaling Group. <br> - **Kiểm tra và dọn dẹp tài nguyên:** <br>&emsp; + Kiểm tra cấu hình VPC, Subnet, Route Table và Security Group. <br>&emsp; + Terminate EC2 Instance thử nghiệm. <br>&emsp; + Kiểm tra EBS Volume, Snapshot, Elastic IP, NAT Gateway và Load Balancer còn tồn tại. <br>&emsp; + Dọn dẹp các tài nguyên mạng không còn sử dụng. <br>&emsp; + Kiểm tra chi phí thông qua AWS Billing. <br> - Tổng hợp kiến thức và hoàn thiện Worklog tuần 2. | 16/10/2026 | 16/10/2026 | [Elastic Load Balancing](https://docs.aws.amazon.com/elasticloadbalancing/latest/userguide/what-is-load-balancing.html) <br> [EC2 Auto Scaling](https://docs.aws.amazon.com/autoscaling/ec2/userguide/what-is-amazon-ec2-auto-scaling.html) <br> [AWS Billing](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/) |

### Kết quả đạt được tuần 2:

* Nắm được kiến thức nền tảng về mạng máy tính:
    * Địa chỉ IPv4.
    * Public IP và Private IP.
    * Subnet Mask.
    * CIDR và Subnetting.

* Hiểu được kiến trúc và chức năng của các thành phần trong Amazon VPC:
    * Public Subnet.
    * Private Subnet.
    * Internet Gateway.
    * NAT Gateway.
    * Route Table.
    * Security Group.
    * Network ACL.

* Thực hành tạo và cấu hình VPC, phân chia Subnet, thiết lập định tuyến và kiểm soát lưu lượng mạng.

* Nắm được chức năng của Amazon EC2 và các thành phần liên quan:
    * Instance Type.
    * Amazon Machine Image.
    * Key Pair.
    * EBS Volume.
    * Public IP và Private IP.

* Thực hành triển khai EC2 Instance trong Public Subnet và Private Subnet.

* Biết cách kết nối SSH đến máy chủ Linux và sử dụng các lệnh cơ bản để kiểm tra thông tin hệ thống.

* Hiểu được cơ chế kết nối giữa các tài nguyên trong cùng một VPC thông qua Private IP.

* Phân biệt được Security Group và Network ACL, biết cách kiểm soát lưu lượng truy cập vào và ra khỏi tài nguyên AWS.

* Hiểu được vai trò của NAT Gateway trong việc hỗ trợ tài nguyên thuộc Private Subnet truy cập Internet.

* Biết cách sử dụng IAM Role để cấp quyền truy cập dịch vụ AWS cho EC2 thay vì lưu trữ Access Key trực tiếp trên máy chủ.

* Nắm được kiến thức và thao tác cơ bản với Amazon EBS:
    * Phân biệt các loại EBS Volume.
    * Tạo và gắn Volume vào EC2 Instance.
    * Kiểm tra thiết bị và dung lượng lưu trữ.
    * Hiểu cơ chế sao lưu và khôi phục dữ liệu bằng Snapshot.

* Hiểu được chức năng của AWS Systems Manager Session Manager và các điều kiện cần thiết để quản lý máy chủ từ xa.

* Nắm được nguyên lý hoạt động của Elastic Load Balancing và Amazon EC2 Auto Scaling.

* Phân biệt được Vertical Scaling và Horizontal Scaling.

* Biết cách phác thảo kiến trúc ứng dụng sử dụng nhiều Availability Zone, kết hợp Load Balancer và Auto Scaling để nâng cao tính sẵn sàng.

* Hình thành kỹ năng kiểm tra cấu hình mạng, quản lý tài nguyên và kiểm soát chi phí sau khi thực hành.

* Xây dựng được nền tảng kiến thức về Networking, Compute và Storage phục vụ các bài thực hành trong những tuần tiếp theo.