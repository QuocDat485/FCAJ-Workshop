
---
title: "Event 2"
date: 2026-09-29
weight: 2
chapter: false
pre: " <b> 4.2. </b> "
---

# AWS CLOUD AND AI DAY HANOI 2026 – HO CHI MINH CITY WATCH PARTY

## Event Information

- **Event Name:** AWS Cloud and AI Day Hanoi 2026 – Ho Chi Minh City Watch Party.
- **Date:** September 29, 2026.
- **Location:** AWS Office, Bitexco Financial Tower, Ho Chi Minh City, Vietnam.
- **Organizer:** Amazon Web Services (AWS).
- **Role:** Attendee.

## Event Objectives

The event offered a closer look at how AWS foundation technologies are developed and refined to meet increasingly complex customer requirements. Through presentations streamed from Hanoi to the Ho Chi Minh City Watch Party, I was able to explore engineering challenges that are not always apparent when learning how to use cloud services.

My learning objectives included:

- Investigate the underlying mechanisms of cloud and serverless computing.
- Explore performance limitations, workload isolation, and event processing in distributed systems.
- Understand how enterprises validate software quality as AI accelerates development.
- Relate the engineering challenges presented at the event to the development and operation of data systems.

## Featured Speakers

| Speaker | Position |
| --- | --- |
| Dr. Werner Vogels | Chief Technology Officer, Amazon.com |
| Eric Yeo | Country General Manager, Malaysia, Vietnam and Indochina, AWS |
| Mai Le | Director of Product Management, Katalon |
| Dr. Jens Lottner | Chief Executive Officer, Techcombank |

Among the keynote presentations, I was particularly interested in Dr. Werner Vogels' discussion of infrastructure innovation and Mai Le's perspective on software quality in the age of AI.

## Key Topics and Activities

### Invisible Engineering – Innovation Beneath the Customer Experience

Dr. Werner Vogels introduced Invisible Engineering as a way of describing improvements that take place beneath the surface of cloud services. Customers can provision resources through APIs or management interfaces, but delivering that experience requires AWS to continuously address challenges in performance, security, and resource utilization.

An important aspect of this approach is the development of independent building blocks. Rather than providing a fixed platform, AWS enables customers to combine components according to their specific requirements. Flexibility at the service level depends substantially on engineering improvements at the infrastructure level.

### AWS Nitro and the Cost of Virtualization

In traditional virtualization environments, the hypervisor manages virtual machines while also participating in network and storage operations. When several workloads compete for resources, this intermediate layer can become a performance bottleneck and consume computing capacity.

AWS Nitro addresses this challenge by shifting many I/O and infrastructure management functions to purpose-built hardware while using a lightweight hypervisor. This reduces overhead, improves performance predictability, and strengthens workload isolation. The example demonstrated that upgrading CPUs or memory may not solve a problem when the actual constraint lies in the underlying architecture.

### Firecracker and Lambda Function Initialization

AWS Lambda allows developers to focus on application logic without directly operating servers. However, offering this flexibility requires infrastructure capable of executing many isolated functions efficiently. Firecracker uses lightweight microVMs to support both workload isolation and effective resource utilization.

The presentation also addressed cold starts, which occur when a new execution environment needs to be initialized before processing a request. Capturing initialized state and restoring it when needed, as implemented in Lambda SnapStart for compatible functions, helps reduce initialization latency.

This discussion gave me a better understanding of the factors involved in selecting Lambda for event-driven data processing tasks, particularly the distinction between startup latency and the execution time of application logic.

### Event Ordering in Distributed Systems

A topic directly related to my specialization was determining the order of events occurring across different computers. Clock differences and communication delays mean that timestamps from separate machines do not always accurately represent the relationships between events.

The discussion of Leslie Lamport's logical clocks explained how systems can represent ordering relationships based on interactions between processes. Dr. Vogels also addressed CAP and the challenges of maintaining consistency and availability during network partitions.

For streaming data processing, these concepts highlight the importance of distinguishing when an event occurs from when the processing system receives it. This distinction supports the handling of late-arriving events and helps prevent inaccurate aggregation results.

### Katalon and the Software Validation Gap

Mai Le's presentation explored a challenge introduced by AI-generated code: development can accelerate faster than a team's ability to verify software quality. This difference creates a validation gap. If left unresolved, faster development can increase defects and shift risks toward customers.

Katalon approaches this problem by connecting information about code changes, requirements, test results, and operational data. AI assists with identifying what needs to be tested, performing tasks, and collecting evidence, while people retain responsibility for release decisions.

In the architecture presented, services such as Amazon S3, Amazon RDS, and Amazon ECS support the application platform, while Amazon Bedrock provides access to AI models. Amazon Bedrock AgentCore supports agent execution with controlled tools and permissions. An AI-generated conclusion should be assessed against evidence from actual test execution, such as logs, assertions, and telemetry.

### Technical Sessions at the Watch Party

Alongside the keynote, the Watch Party program included sessions from the Builders x AI track. The published AWS agenda featured agentic AI in software development for the Ho Chi Minh City audience. These topics offered further perspectives on integrating AI tools into engineering workflows, including the need for adequate context, verification, and traceability of tool-generated changes.

## Knowledge and Experience Gained

The event helped me distinguish between using a cloud service and understanding the engineering problems that the service addresses. Lambda, for instance, is not simply an environment for running code: it also involves resource allocation, execution isolation, and startup optimization.

The knowledge I can apply to Data Engineering includes:

- Analyzing I/O bottlenecks and workload characteristics before selecting computing resources.
- Considering initialization overhead and event frequency when designing serverless processing tasks.
- Distinguishing event time from processing time in streaming architectures.
- Designing data validation and collecting execution evidence to evaluate pipeline quality.
- Assessing results using evidence from the system rather than relying exclusively on AI-generated conclusions.

In the context of Lakehouse projects, Invisible Engineering can be applied to schema validation, data lineage, out-of-order event processing, and pipeline monitoring. Although these components are not directly visible to dashboard users, they influence the accuracy and reliability of the data being delivered.

## Learning from Speakers and Industry Experts

What stood out in Dr. Werner Vogels' keynote was how seemingly unavoidable technical limitations became opportunities for architectural innovation. The Nitro and Firecracker examples demonstrated why engineers should understand the root cause of a bottleneck before attempting to improve performance through additional resources or tools.

Katalon's presentation encouraged me to view AI through the lens of quality management. The speed of code generation does not establish software quality on its own. Information about what was implemented, tested, and actually executed provides the foundation for evaluating engineering outcomes responsibly.

## Lessons Learned

The event provided several important lessons:

- Invest in infrastructure components and data quality mechanisms even when they are not directly visible to end users.
- Begin system optimization by identifying the underlying technical bottleneck.
- Account for asynchronous communication and event ordering when designing data processing architectures.
- Strengthen verification and traceability as more engineering tasks become automated.
- Measure engineering value through system reliability as well as delivered functionality.

The event motivated me to explore the internal mechanisms of AWS services and pay closer attention to quality, observability, and correctness when developing data systems within the First Cloud Journey program.

## Event Photos

![Event 2](/images/4-EventParticipated/event_2_1.jpg)

*Figure 1. Following the keynote at the Watch Party.*

![Event 2](/images/4-EventParticipated/event_2_2.jpg)

*Figure 2. Memorable moments at the event.*

![Event 2](/images/4-EventParticipated/event_2_3.jpg)

*Figure 3. Following a speaker's presentation on technology and digital transformation at AWS Cloud and AI Day Hanoi 2026.*