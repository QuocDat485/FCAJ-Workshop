---
title: "Week 8 Worklog"
date: 2026-11-23
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

### Week 8 Objectives:

* Apply AWS, Serverless Architecture, and AI/ML knowledge acquired during the first eight weeks to propose practical workshop ideas.
* Research, evaluate feasibility, and select a suitable group project topic.
* Analyze the problem and identify target users, functional requirements, and use cases for LostLink.
* Design the overall system architecture and define the roles of AWS services.
* Estimate system implementation and operational costs within the team's budget.
* Allocate tasks and define the responsibilities of each team member.
* Identify personal responsibilities in Frontend & Integration while collaborating with the member responsible for AI & Data Processing.
* Prepare the development environment, tools, and implementation roadmap for the upcoming weeks.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Develop a group project implementation plan covering Weeks 9 to 12. <br> - Review AWS, Serverless Architecture, DevOps, and AI/ML knowledge acquired during previous weeks. <br> - Discuss and propose potential workshop topics: <br>&emsp; + Multimodal AI-powered lost-and-found matching system. <br>&emsp; + Semantic image search system. <br>&emsp; + Intelligent document management and retrieval system. <br>&emsp; + Automated image classification and information extraction application. <br> - Outline the functionality, proposed solutions, and applicable AWS services for each topic. <br> - Evaluate feasibility based on practical value, technical complexity, implementation time, budget, and demo development potential. <br> - Consolidate potential ideas for final project topic selection. | 11/23/2026 | 11/23/2026 | [AWS Architecture Center](https://aws.amazon.com/architecture/) <br> [Amazon Bedrock](https://aws.amazon.com/bedrock/) |
| 3 | - Discuss and finalize the project topic: **LostLink – Intelligent Lost & Found System**. <br> - Analyze the limitations of traditional lost-and-found methods. <br> - Define the initial implementation scope within a campus environment. <br> - Identify target users and two primary report types: LOST and FOUND. <br> - **Analyze functional requirements:** <br>&emsp; + User registration, authentication, and account management. <br>&emsp; + Creation and management of LOST and FOUND reports. <br>&emsp; + Item image and information uploads. <br>&emsp; + Text-based and image-based search. <br>&emsp; + Potential match recommendations. <br>&emsp; + Ownership verification requests and approval. <br>&emsp; + Item handover confirmation. <br>&emsp; + Personal report management and notifications. <br> - Analyze non-functional requirements related to security, performance, scalability, and costs. <br> - Explore a solution using Multimodal AI, Embeddings, and Vector Search, combined with location and time information to support item matching. <br> - Identify priority features for the initial prototype. | 11/24/2026 | 11/24/2026 | [AWS Serverless](https://aws.amazon.com/serverless/) <br> [Amazon Nova Embeddings](https://docs.aws.amazon.com/nova/latest/userguide/nova-embeddings.html) |
| 4 | - Participate in designing the overall LostLink system architecture using a serverless approach. <br> - **Define the roles of AWS services:** <br>&emsp; + AWS Amplify Hosting: deploy and distribute the Frontend. <br>&emsp; + Amazon Cognito: manage user identities and authentication. <br>&emsp; + Amazon API Gateway: receive and route API requests. <br>&emsp; + AWS Lambda: process business logic and integrate AWS services. <br>&emsp; + Amazon DynamoDB: store reports and operational data. <br>&emsp; + DynamoDB Streams: support asynchronous event processing. <br>&emsp; + Amazon S3: store item images. <br>&emsp; + Amazon Bedrock and Amazon Nova: perform image analysis, captioning, and embedding generation. <br>&emsp; + Amazon S3 Vectors: store and query vectors for item matching. <br> - Analyze user authentication, report creation, image uploads, AI processing, and item search workflows. <br> - Explore security, access management, and integration mechanisms between system components. <br> - **Estimate implementation costs:** <br>&emsp; + API requests and Lambda invocations. <br>&emsp; + Image and operational data storage. <br>&emsp; + AI model invocations and vector queries. <br>&emsp; + Frontend hosting and content delivery costs. <br> - Evaluate implementation feasibility within the team's estimated budget of USD 100 and explore cost control strategies. | 11/25/2026 | 11/25/2026 | [AWS Well-Architected Framework](https://aws.amazon.com/architecture/well-architected/) <br> [AWS Architecture Icons](https://aws.amazon.com/architecture/icons/) <br> [AWS Pricing Calculator](https://calculator.aws/) |
| 5 | - Discuss the implementation plan and allocate responsibilities among team members: <br>&emsp; + Infrastructure & DevOps. <br>&emsp; + Backend & Database. <br>&emsp; + AI & Data Processing. <br>&emsp; + Frontend & Integration. <br> - Identify tasks that can be performed in parallel and dependencies between team members. <br> - **Take responsibility for Frontend & Integration:** <br>&emsp; + Initialize the React and TypeScript project and establish the Design System. <br>&emsp; + Develop user authentication interfaces and the Homepage. <br>&emsp; + Develop LOST and FOUND listing, report creation, and item detail interfaces. <br>&emsp; + Develop text-based and image-based search interfaces. <br>&emsp; + Develop ownership verification request and approval interfaces. <br>&emsp; + Develop item handover and two-way confirmation interfaces. <br>&emsp; + Develop notifications, matching recommendations, and personal report management pages. <br>&emsp; + Integrate APIs, conduct End-to-End testing, and refine the user interface. <br>&emsp; + Prepare frontend workshop documentation and the project Demo. <br> - Agree on using Mock Data while backend development is in progress. <br> - **Collaborate with the member responsible for AI & Data Processing:** <br>&emsp; + Define input and output requirements for multimodal search. <br>&emsp; + Identify data structures for displaying image analysis and Vector Search results. <br>&emsp; + Prepare collaborative experiments, sample datasets, and search result evaluation. <br> - Develop a personal implementation plan aligned with the team's overall schedule. | 11/26/2026 | 11/26/2026 | Internal project proposal and team task allocation documentation. |
| 6 | - Prepare the LostLink application development environment. <br> - Verify required development tools: Visual Studio Code, Node.js, npm, Git, AWS CLI, and Postman. <br> - Define the frontend technology stack: React, TypeScript, Vite, React Router, and AWS Amplify. <br> - Explore frontend source code organization and repository, branch, and commit management. <br> - **Prepare user interface designs:** <br>&emsp; + Define the visual style, color palette, and typography. <br>&emsp; + Outline the Navigation Bar, Footer, and Main Layout. <br>&emsp; + Identify reusable user interface components. <br>&emsp; + Outline item information, search, and report creation layouts. <br> - Identify required application pages and user navigation flows. <br> - Explore API Service organization for future backend integration. <br> - Prepare AWS configuration parameters and agree on resource naming conventions with team members. <br> - Consolidate tasks for Week 10 and complete the Week 9 Worklog. | 11/27/2026 | 11/27/2026 | [React Documentation](https://react.dev/learn) <br> [TypeScript Documentation](https://www.typescriptlang.org/docs/) <br> [Vite Documentation](https://vite.dev/guide/) <br> [Git Documentation](https://git-scm.com/book/en/v2) |

### Week 8 Achievements:

* Applied AWS, Serverless Architecture, and AI/ML knowledge to analyze and propose practical workshop ideas.

* Understood the project topic selection process based on feasibility, implementation scope, development time, and budget.

* Collaborated with team members to finalize **LostLink – Intelligent Lost & Found System**, a multimodal AI-powered application for lost-and-found item search and matching.

* Defined the system context, objectives, implementation scope, and target users.

* Identified limitations of traditional lost-and-found methods and proposed a solution using Multimodal AI and Vector Search.

* Identified two primary report types:
    * LOST – Reports of lost items.
    * FOUND – Reports of found items.

* Established functional requirements, non-functional requirements, and primary application use cases.

* Participated in designing the overall LostLink serverless architecture integrating AWS services:
    * AWS Amplify Hosting.
    * Amazon Cognito.
    * Amazon API Gateway.
    * AWS Lambda.
    * Amazon DynamoDB and DynamoDB Streams.
    * Amazon S3.
    * Amazon Bedrock and Amazon Nova.
    * Amazon S3 Vectors.

* Understood the proposed architecture workflows for user authentication, report creation, image storage, AI processing, and item retrieval.

* Became familiar with estimating system implementation and operational costs using AWS Pricing Calculator.

* Identified team responsibilities, task dependencies, and collaboration requirements.

* Accepted responsibilities in Frontend & Integration, including:
    * User interface design and development.
    * Authentication, report creation, and item search functionality.
    * Ownership verification, item handover, and notification interfaces.
    * Frontend integration with the Backend and AWS services.
    * Application testing, workshop documentation, and demo preparation.

* Defined the collaboration scope with the member responsible for AI & Data Processing, focusing on multimodal search and matching result presentation.

* Identified the frontend technology stack:
    * React.
    * TypeScript.
    * Vite.
    * React Router.
    * AWS Amplify.

* Outlined application pages, navigation flows, and reusable user interface components.

* Prepared the development environment, required tools, and personal implementation plan for the upcoming weeks.

* Strengthened practical skills in requirements analysis, solution architecture, project planning, and team collaboration for AWS application development.