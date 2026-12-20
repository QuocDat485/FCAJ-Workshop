---
title: "Week 3 Worklog"
date: 2026-10-19
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

### Week 3 Objectives:

* Strengthen and expand knowledge of Amazon S3 object storage.
* Learn and practice data versioning, lifecycle management, and storage class configuration in Amazon S3.
* Understand data security and access control mechanisms using Bucket Policies and Presigned URLs.
* Practice deploying a static website on Amazon S3 and explore content delivery using Amazon CloudFront.
* Learn relational database fundamentals and explore Amazon RDS.
* Understand NoSQL database concepts and practice data management using Amazon DynamoDB.
* Explore access to Amazon S3 from a VPC using a Gateway Endpoint.
* Learn how to select appropriate storage and database services based on application requirements.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Develop a learning and hands-on practice plan for Week 4. <br> - Explore and compare S3 storage classes: <br>&emsp; + S3 Standard. <br>&emsp; + S3 Intelligent-Tiering. <br>&emsp; + S3 Standard-IA and One Zone-IA. <br>&emsp; + S3 Glacier storage classes. <br> - Learn about S3 Versioning, Version IDs, and Delete Markers. <br> - **Practice:** <br>&emsp; + Create an S3 Bucket and enable Versioning. <br>&emsp; + Upload, update, and inspect object versions. <br>&emsp; + Delete objects and inspect Delete Markers. <br>&emsp; + Become familiar with restoring previous object versions. <br>&emsp; + Configure Lifecycle Rules for storage class transitions and object expiration. <br> - Explore Bucket Policies, IAM Policies, Block Public Access, and data encryption. <br> - Learn how Presigned URLs provide time-limited access to objects without making the bucket public. | 10/19/2026 | 10/19/2026 | [S3 Versioning](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Versioning.html) <br> [S3 Lifecycle](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lifecycle-mgmt.html) <br> [S3 Storage Classes](https://docs.aws.amazon.com/AmazonS3/latest/userguide/storage-class-intro.html) <br> [Presigned URL](https://docs.aws.amazon.com/AmazonS3/latest/userguide/using-presigned-url.html) |
| 3 | - Differentiate between static and dynamic websites. <br> - Explore Amazon S3 Static Website Hosting. <br> - **Practice:** <br>&emsp; + Prepare HTML, CSS, and image files. <br>&emsp; + Create an S3 Bucket and upload website content. <br>&emsp; + Enable Static Website Hosting and configure the Index Document. <br>&emsp; + Configure limited public read access for experimental website content. <br>&emsp; + Access the Website Endpoint and verify website rendering. <br>&emsp; + Update website content. <br> - Learn about Amazon CloudFront and Content Delivery Networks (CDNs): <br>&emsp; + Distribution, Origin, and Edge Location. <br>&emsp; + Cache Behavior and Cache Policy. <br>&emsp; + Cache Hit, Cache Miss, TTL, and Cache Invalidation. <br> - Explore Origin Access Control (OAC) for private S3 Buckets. <br> - Analyze the benefits of CDNs for website performance and security. | 10/20/2026 | 10/20/2026 | [S3 Static Website Hosting](https://docs.aws.amazon.com/AmazonS3/latest/userguide/WebsiteHosting.html) <br> [Amazon CloudFront](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Introduction.html) <br> [Origin Access Control](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html) |
| 4 | - Review relational database fundamentals. <br> - Explore Amazon RDS and compare it with self-managed databases on EC2. <br> - Explore database engines: MySQL, PostgreSQL, MariaDB, SQL Server, and Oracle. <br> - Learn about Amazon RDS components: <br>&emsp; + DB Instance and DB Instance Class. <br>&emsp; + Database Engine and Allocated Storage. <br>&emsp; + DB Subnet Group and Security Group. <br>&emsp; + Database Endpoint and Database Port. <br> - Review the RDS instance creation process in the AWS Management Console. <br> - Learn database connectivity and security mechanisms. <br> - Explore Single-AZ, Multi-AZ, Read Replicas, and Storage Auto Scaling. <br> - Learn data backup and recovery mechanisms: <br>&emsp; + Automated Backup. <br>&emsp; + Manual Snapshot. <br>&emsp; + Backup Retention Period. <br>&emsp; + Point-in-Time Recovery. <br> - Identify factors that influence Amazon RDS costs. | 10/21/2026 | 10/21/2026 | [Amazon RDS](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Welcome.html) <br> [RDS Multi-AZ](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Concepts.MultiAZ.html) <br> [RDS Backup and Restore](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/CHAP_CommonTasks.BackupRestore.html) |
| 5 | - Learn about NoSQL databases and Amazon DynamoDB. <br> - Explore fundamental components: <br>&emsp; + Table, Item, and Attribute. <br>&emsp; + Primary Key, Partition Key, and Sort Key. <br> - Differentiate between Simple Primary Keys and Composite Primary Keys. <br> - Explore On-Demand Capacity and Provisioned Capacity. <br> - **Practice:** <br>&emsp; + Create a DynamoDB Table and define its primary key structure. <br>&emsp; + Select an appropriate Capacity Mode. <br>&emsp; + Create items using PutItem. <br>&emsp; + Retrieve items using GetItem. <br>&emsp; + Update items using UpdateItem. <br>&emsp; + Delete items using DeleteItem. <br>&emsp; + Retrieve data using Query and Scan. <br>&emsp; + Become familiar with Filter Expressions. <br> - Practice data management using AWS Management Console and AWS CLI. <br> - Explore Global Secondary Indexes (GSI), Local Secondary Indexes (LSI), and access pattern-based data modeling. | 10/22/2026 | 10/22/2026 | [DynamoDB Core Components](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/HowItWorks.CoreComponents.html) <br> [DynamoDB Query](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Query.html) <br> [DynamoDB Scan](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Scan.html) <br> [DynamoDB GSI](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/GSI.html) |
| 6 | - Learn about VPC Endpoints and differentiate between Gateway Endpoints and Interface Endpoints. <br> - Explore Amazon S3 access through Gateway Endpoints: <br>&emsp; + Route Table. <br>&emsp; + Prefix List. <br>&emsp; + Endpoint Policy. <br> - Study how resources in private subnets can access Amazon S3 without using an Internet Gateway or NAT Gateway. <br> - Compare Amazon RDS and Amazon DynamoDB in terms of data structure, query methods, scalability, and costs. <br> - **Design a storage architecture for a sample application:** <br>&emsp; + Use Amazon S3 to store images and documents. <br>&emsp; + Consider Amazon RDS or DynamoDB for application data storage. <br>&emsp; + Store image Object Keys in the database. <br>&emsp; + Consider using Presigned URLs to access private images. <br>&emsp; + Consider using CloudFront to distribute static content. <br> - **Resource verification and cleanup:** <br>&emsp; + Delete experimental DynamoDB Tables and Items. <br>&emsp; + Delete S3 Objects, Object Versions, Delete Markers, and Buckets. <br>&emsp; + Check for CloudFront Distributions, RDS Instances, Snapshots, and VPC Endpoints if created. <br>&emsp; + Review AWS Billing and service usage. <br> - Summarize acquired knowledge and complete the Week 4 Worklog. | 10/23/2026 | 10/23/2026 | [S3 Gateway Endpoint](https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints-s3.html) <br> [Amazon RDS](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Welcome.html) <br> [Amazon DynamoDB](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/HowItWorks.CoreComponents.html) |

### Week 3 Achievements:

* Strengthened knowledge of Amazon S3 and understood how object storage is used in real-world applications.

* Gained an understanding of the characteristics and use cases of different S3 storage classes.

* Understood versioning and data lifecycle management mechanisms in Amazon S3:
    * S3 Versioning.
    * Version ID.
    * Delete Marker.
    * Lifecycle Rule.
    * Transition Actions.
    * Expiration Actions.

* Practiced configuring Bucket Versioning, inspecting object versions, and establishing data lifecycle rules.

* Understood the roles of Bucket Policies, IAM Policies, Block Public Access, and Presigned URLs in data security and access control.

* Gained hands-on experience deploying a static website on Amazon S3:
    * Prepare and upload website files.
    * Configure Static Website Hosting.
    * Configure access permissions.
    * Verify and update website content.

* Understood the operating principles of Amazon CloudFront and fundamental CDN components:
    * Origin.
    * Distribution.
    * Edge Location.
    * Cache Behavior.
    * Time to Live (TTL).
    * Cache Invalidation.

* Understood the benefits of integrating Amazon S3 with CloudFront for website content delivery.

* Acquired foundational knowledge of Amazon RDS and its related components:
    * DB Instance.
    * Database Engine.
    * DB Subnet Group.
    * Database Endpoint.
    * Security Group.
    * Multi-AZ Deployment.
    * Read Replica.

* Understood database connectivity, security, backup, and recovery mechanisms in Amazon RDS.

* Differentiated between the purposes of Multi-AZ Deployment and Read Replicas.

* Gained an understanding of Amazon DynamoDB architecture and core components:
    * Table.
    * Item.
    * Attribute.
    * Partition Key.
    * Sort Key.

* Learned how to create DynamoDB Tables and select appropriate primary key structures based on data storage requirements.

* Gained hands-on experience with DynamoDB data management and retrieval operations:
    * PutItem.
    * GetItem.
    * UpdateItem.
    * DeleteItem.
    * Query.
    * Scan.

* Understood the differences between Query and Scan and the role of Global Secondary Indexes in supporting different application access patterns.

* Understood how resources in private subnets access Amazon S3 through S3 Gateway Endpoints.

* Differentiated between Gateway Endpoints and Interface Endpoints.

* Learned how to compare and select Amazon RDS or Amazon DynamoDB based on data characteristics, query requirements, and application scalability.

* Developed initial skills in designing storage architectures that combine Amazon S3 and database services to manage structured data, images, and documents.

* Improved practical skills in security configuration verification, resource management, and AWS cost monitoring.

* Established the foundational knowledge required for developing serverless applications using AWS Lambda, Amazon API Gateway, Amazon S3, and Amazon DynamoDB in the following week.