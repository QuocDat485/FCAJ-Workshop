---
title: "Week 2 Worklog"
date: 2026-10-12
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

### Week 2 Objectives:

* Gain foundational knowledge of networking, IPv4, CIDR, and subnetting.
* Understand network architecture and the functions of Amazon VPC components.
* Practice building a network environment consisting of public and private subnets.
* Learn about and practice deploying Amazon EC2 instances.
* Understand network security mechanisms and AWS service access management for EC2.
* Practice managing Amazon EBS and learn about data backup and recovery using snapshots.
* Explore remote instance management using AWS Systems Manager Session Manager.
* Understand the fundamentals of load balancing, auto scaling, and highly available system design.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Develop a learning and hands-on practice plan for Week 3. <br> - Learn networking fundamentals: <br>&emsp; + IPv4, Public IP, and Private IP. <br>&emsp; + Subnet Mask, CIDR, and Subnetting. <br> - Explore Amazon VPC and its networking components. <br> - **Practice:** <br>&emsp; + Create a VPC and define its CIDR block. <br>&emsp; + Create public and private subnets. <br>&emsp; + Create and attach an Internet Gateway to the VPC. <br>&emsp; + Create route tables and configure subnet routing. <br>&emsp; + Create Security Groups and configure inbound and outbound rules. <br>&emsp; + Review the network architecture using VPC Resource Map. | 10/12/2026 | 10/12/2026 | [Amazon VPC](https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html) <br> [VPC Subnets](https://docs.aws.amazon.com/vpc/latest/userguide/configure-subnets.html) <br> [Route Tables](https://docs.aws.amazon.com/vpc/latest/userguide/VPC_Route_Tables.html) |
| 3 | - Learn about Amazon EC2 and its related components: <br>&emsp; + Instance Type. <br>&emsp; + Amazon Machine Image (AMI). <br>&emsp; + Key Pair. <br>&emsp; + Amazon EBS. <br> - Explore the EC2 instance lifecycle and SSH connection methods. <br> - **Practice:** <br>&emsp; + Deploy an EC2 instance in a public subnet with a public IP address. <br>&emsp; + Deploy an EC2 instance in a private subnet without a public IP address. <br>&emsp; + Configure Security Groups, Key Pairs, and EBS Volumes. <br>&emsp; + Connect to the public EC2 instance via SSH. <br>&emsp; + Inspect operating system information, IP addresses, and instance status. <br> - Compare the network configurations and accessibility of the two EC2 instances. | 10/13/2026 | 10/13/2026 | [Amazon EC2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/EC2_GetStarted.html) <br> [SSH Connection](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/connect-linux-inst-ssh.html) |
| 4 | - Explore NAT Gateway, Internet Gateway, and Elastic IP. <br> - Understand how resources in private subnets access the Internet. <br> - Compare Security Groups and Network ACLs: <br>&emsp; + Stateful and Stateless mechanisms. <br>&emsp; + Scope and access rules. <br> - **Network connectivity practice:** <br>&emsp; + Inspect Route Tables and Security Groups. <br>&emsp; + Configure internal access permissions. <br>&emsp; + Test connectivity between two EC2 instances using private IP addresses. <br> - Learn about Instance Profiles and temporary credentials. <br> - **Practice using IAM Roles for EC2:** <br>&emsp; + Create an IAM Role and attach an IAM Policy. <br>&emsp; + Review Trust Policies and Permissions Policies. <br>&emsp; + Associate the IAM Role with an EC2 instance. <br>&emsp; + Verify caller identity using AWS STS and test AWS service access permissions. | 10/14/2026 | 10/14/2026 | [NAT Gateway](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-nat-gateway.html) <br> [Network ACL](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-network-acls.html) <br> [IAM Roles for EC2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/iam-roles-for-amazon-ec2.html) |
| 5 | - Learn about Amazon EBS and block storage mechanisms. <br> - Explore EBS volume types and performance characteristics, including capacity, IOPS, and throughput. <br> - Differentiate between root volumes and data volumes. <br> - **Practice:** <br>&emsp; + Create an EBS Volume in the same Availability Zone as the EC2 instance. <br>&emsp; + Attach the EBS Volume to the EC2 instance. <br>&emsp; + Inspect storage devices using the lsblk command. <br>&emsp; + Become familiar with formatting and mounting volumes. <br>&emsp; + Check storage capacity using the df -h command. <br> - Explore EBS Snapshots, incremental backups, and volume recovery procedures. <br> - Learn about AWS Systems Manager Session Manager, SSM Agent, and connectivity requirements. <br> - Compare Session Manager with traditional SSH and explore private EC2 management without directly exposing SSH ports to the Internet. | 10/15/2026 | 10/15/2026 | [Amazon EBS](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-attaching-volume.html) <br> [EBS Snapshots](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-snapshots.html) <br> [Session Manager](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager.html) |
| 6 | - Explore Elastic Load Balancing and different load balancer types: ALB, NLB, GWLB, and CLB. <br> - Learn about Listeners, Target Groups, and Health Checks. <br> - Explore Amazon EC2 Auto Scaling: <br>&emsp; + Launch Template. <br>&emsp; + Auto Scaling Group. <br>&emsp; + Minimum, Maximum, and Desired Capacity. <br>&emsp; + Scaling Policy. <br> - Differentiate between Vertical Scaling and Horizontal Scaling. <br> - Learn about High Availability and Fault Tolerance. <br> - Design a highly available application architecture using multiple Availability Zones, Application Load Balancer, and Auto Scaling Group. <br> - **Resource verification and cleanup:** <br>&emsp; + Review VPC, Subnet, Route Table, and Security Group configurations. <br>&emsp; + Terminate experimental EC2 instances. <br>&emsp; + Check remaining EBS Volumes, Snapshots, Elastic IPs, NAT Gateways, and Load Balancers. <br>&emsp; + Clean up unused networking resources. <br>&emsp; + Review incurred costs through AWS Billing. <br> - Summarize acquired knowledge and complete the Week 3 Worklog. | 10/16/2026 | 10/16/2026 | [Elastic Load Balancing](https://docs.aws.amazon.com/elasticloadbalancing/latest/userguide/what-is-load-balancing.html) <br> [EC2 Auto Scaling](https://docs.aws.amazon.com/autoscaling/ec2/userguide/what-is-amazon-ec2-auto-scaling.html) <br> [AWS Billing](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/) |

### Week 2 Achievements:

* Gained foundational knowledge of computer networking:
    * IPv4 addresses.
    * Public IP and Private IP.
    * Subnet Mask.
    * CIDR and Subnetting.

* Understood the architecture and functions of Amazon VPC components:
    * Public Subnet.
    * Private Subnet.
    * Internet Gateway.
    * NAT Gateway.
    * Route Table.
    * Security Group.
    * Network ACL.

* Practiced creating and configuring VPCs, dividing network address ranges into subnets, establishing routing, and controlling network traffic.

* Gained an understanding of Amazon EC2 and its related components:
    * Instance Type.
    * Amazon Machine Image.
    * Key Pair.
    * EBS Volume.
    * Public IP and Private IP.

* Practiced deploying EC2 instances in both public and private subnets.

* Learned how to connect to Linux instances via SSH and use basic Linux commands to inspect system information.

* Understood how resources within the same VPC communicate using private IP addresses.

* Differentiated between Security Groups and Network ACLs and learned how to control inbound and outbound network traffic.

* Understood the role of NAT Gateway in enabling Internet access for resources located in private subnets.

* Learned how to use IAM Roles to grant AWS service access to EC2 instances without storing access keys directly on the servers.

* Acquired foundational knowledge and hands-on skills with Amazon EBS:
    * Differentiate between EBS volume types.
    * Create and attach volumes to EC2 instances.
    * Inspect storage devices and available capacity.
    * Understand data backup and recovery using EBS Snapshots.

* Understood the functions of AWS Systems Manager Session Manager and the requirements for secure remote instance management.

* Gained an understanding of Elastic Load Balancing and Amazon EC2 Auto Scaling.

* Differentiated between Vertical Scaling and Horizontal Scaling.

* Learned how to design a highly available application architecture using multiple Availability Zones, Load Balancers, and Auto Scaling Groups.

* Developed practical skills in network configuration verification, resource management, cleanup, and cost monitoring.

* Established foundational knowledge of Networking, Compute, and Storage for upcoming hands-on activities.