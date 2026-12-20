---
title: "Week 9 Worklog"
date: 2026-11-30
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

### Week 9 Objectives:

* Research and implement AWS services according to assigned responsibilities in the LostLink project.
* Establish the frontend source code structure using React, TypeScript, and Vite.
* Develop a Design System and reusable user interface components.
* Develop user authentication, report management, and lost-and-found search interfaces.
* Explore and integrate Amazon Cognito into the frontend application.
* Prepare frontend and backend integration through Amazon API Gateway.
* Collaborate with the member responsible for AI & Data Processing to explore image analysis, Multimodal Embeddings, and Vector Search.
* Prepare the frontend deployment environment using AWS Amplify Hosting.
* Collaborate with team members to maintain project progress and ensure system integration compatibility.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Review the implementation plan and assigned personal responsibilities. <br> - Discuss AWS service research and setup progress with team members. <br> - **Initialize the LostLink frontend project:** <br>&emsp; + Prepare Node.js, npm, and Git. <br>&emsp; + Initialize a React and TypeScript project using Vite. <br>&emsp; + Install required dependencies and test the application on Localhost. <br> - Establish the source code structure, including Components, Pages, Layouts, Routes, Services, Types, and Assets. <br> - **Develop the Design System:** <br>&emsp; + Define the primary colors, typography, and visual style. <br>&emsp; + Develop reusable Button, Input, Card, and Form components. <br>&emsp; + Develop the Navigation Bar, Main Layout, and Footer. <br> - Configure application routing using React Router, including Guest Routes and Protected Routes. <br> - Develop login, registration, and password recovery interfaces. <br> - Verify interface rendering and navigation between pages. | 11/30/2026 | 11/30/2026 | [React](https://react.dev/learn) <br> [TypeScript](https://www.typescriptlang.org/docs/) <br> [Vite](https://vite.dev/guide/) <br> [React Router](https://reactrouter.com/start/declarative/routing) |
| 3 | - Analyze business requirements and identify information to be displayed for each item report. <br> - **Develop core application interfaces:** <br>&emsp; + LostLink Homepage and navigation features. <br>&emsp; + LOST item listing page. <br>&emsp; + FOUND item listing page. <br>&emsp; + Reusable item information components. <br>&emsp; + Report search and filtering functionality. <br> - **Develop LOST and FOUND report creation forms:** <br>&emsp; + Select report types and item categories. <br>&emsp; + Enter item names, descriptions, locations, and timestamps. <br>&emsp; + Select and preview uploaded images. <br>&emsp; + Validate required input fields. <br>&emsp; + Prepare data structures for backend requests. <br> - Design item detail interfaces and report interaction features. <br> - Develop Mock Data to support frontend development and testing while backend implementation is in progress. <br> - Refine interface consistency, layout, and responsiveness across different screen sizes. | 12/01/2026 | 12/01/2026 | [React Documentation](https://react.dev/learn) <br> [React Router](https://reactrouter.com/start/declarative/routing) |
| 4 | - Analyze requirements for text-based and image-based item search. <br> - **Develop the multimodal search interface:** <br>&emsp; + Design item description input fields. <br>&emsp; + Develop query image selection and preview functionality. <br>&emsp; + Design the search results display area. <br>&emsp; + Prepare Loading, Empty Data, and Error states. <br>&emsp; + Define how images, descriptions, categories, locations, timestamps, and similarity information are displayed. <br> - Discuss search Request and Response structures with Backend and AI team members. <br> - **Collaborate on AI & Data Processing research:** <br>&emsp; + Explore Amazon Bedrock and Amazon Nova models. <br>&emsp; + Study Image Captioning, Image Classification, and Visual Feature Extraction. <br>&emsp; + Identify recognizable item characteristics, including category, color, shape, and distinctive features. <br>&emsp; + Explore prompts for generating structured JSON outputs. <br>&emsp; + Study Text Embeddings and Image Embeddings using Amazon Nova Multimodal Embeddings. <br>&emsp; + Explore image retrieval using textual descriptions. <br>&emsp; + Study architectures integrating Amazon S3, Amazon Bedrock, and Amazon S3 Vectors. <br> - Identify areas requiring further experimentation and evaluation. | 12/02/2026 | 12/02/2026 | [Amazon Nova Models](https://docs.aws.amazon.com/bedrock/latest/userguide/model-parameters-nova.html) <br> [Nova Multimodal Embeddings](https://docs.aws.amazon.com/nova/latest/userguide/nova-embeddings.html) <br> [Amazon S3 Vectors](https://docs.aws.amazon.com/AmazonS3/latest/userguide/s3-vectors-indexes.html) |
| 5 | - **Develop personal report management interfaces:** <br>&emsp; + Display reports created by authenticated users. <br>&emsp; + Categorize LOST and FOUND reports. <br>&emsp; + Display report information and status. <br>&emsp; + Prepare report detail, update, and management functionality. <br> - Develop user account information interfaces. <br> - Research and design ownership verification forms (Claim Forms). <br> - Outline request approval interfaces, including acceptance and rejection of item recovery requests. <br> - Explore item handover workflows and two-way user confirmation. <br> - Study notification and matching recommendation interfaces. <br> - **Collaborate with the member responsible for Backend & Database:** <br>&emsp; + Identify APIs for report creation, retrieval, and management. <br>&emsp; + Identify APIs for search, ownership verification, handover, and notifications. <br>&emsp; + Review Request and Response structures. <br>&emsp; + Plan API Service organization and API Base URL management. <br> - Prepare to replace Mock Data with actual backend data when APIs become available. <br> - Review and refine existing interfaces according to business requirements. | 12/03/2026 | 12/03/2026 | [React Documentation](https://react.dev/learn) <br> [Amazon Cognito](https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-user-pools.html) <br> [Amazon API Gateway](https://docs.aws.amazon.com/apigateway/latest/developerguide/) |
| 6 | - Review Amazon Cognito, User Pools, App Clients, and JWT fundamentals. <br> - **Integrate Amazon Cognito with the Frontend:** <br>&emsp; + Install and configure AWS Amplify libraries. <br>&emsp; + Prepare AWS Region, User Pool ID, and App Client ID configurations. <br>&emsp; + Explore Callback URLs and Sign-out URLs. <br>&emsp; + Integrate login functionality and authentication session verification. <br>&emsp; + Prepare registration, account confirmation, and password recovery functionality. <br>&emsp; + Configure Guest Routes and Protected Routes based on authentication status. <br>&emsp; + Verify Access Token retrieval and prepare Bearer Token authentication for API Gateway requests. <br> - **Prepare frontend deployment using AWS Amplify Hosting:** <br>&emsp; + Review source code and build the React application. <br>&emsp; + Troubleshoot TypeScript and import errors. <br>&emsp; + Identify the build output directory. <br>&emsp; + Explore GitHub Repository integration with AWS Amplify Hosting. <br>&emsp; + Verify GitHub App repository access permissions. <br>&emsp; + Prepare Build, Deployment, and Environment Variable configurations. <br> - **Review implementation progress across team members:** <br>&emsp; + Infrastructure & DevOps: research AWS CodeCommit and AWS CodeBuild. <br>&emsp; + Backend & Database: implement storage services and API processing. <br>&emsp; + AI & Data Processing: research AI models, data processing, and Vector Search. <br>&emsp; + Frontend & Integration: develop interfaces, integrate authentication, and prepare system integration. <br> - Consolidate implementation progress, outstanding issues, and the development plan for Week 10. | 12/04/2026 | 12/04/2026 | [AWS Amplify Authentication](https://docs.amplify.aws/react/frontend/auth/) <br> [Amplify Hosting](https://docs.aws.amazon.com/amplify/latest/userguide/getting-started.html) <br> [AWS CodeCommit](https://docs.aws.amazon.com/codecommit/latest/userguide/welcome.html) <br> [AWS CodeBuild](https://docs.aws.amazon.com/codebuild/latest/userguide/welcome.html) |

### Week 9 Achievements:

* Applied AWS and Serverless Architecture knowledge to the development of the LostLink project.

* Established a frontend development environment using:
    * React.
    * TypeScript.
    * Vite.
    * React Router.

* Established an organized frontend source code structure to support application maintainability and scalability.

* Developed an initial Design System and reusable user interface components.

* Developed the overall LostLink application layout and navigation system.

* Developed initial versions of core application interfaces:
    * Login Page.
    * Registration Page.
    * Password Recovery Page.
    * Homepage.
    * LOST Item Listing Page.
    * FOUND Item Listing Page.
    * Report Creation Page.
    * Personal Report Management Page.

* Used Mock Data to support frontend development and testing while awaiting backend integration.

* Identified data structures required for displaying item information, reports, and search results.

* Developed an initial multimodal search interface supporting text and image inputs.

* Outlined user interfaces and business workflows for ownership verification, request approval, and item handover.

* Became familiar with integrating Amazon Cognito into React applications using AWS Amplify libraries.

* Learned how to manage authentication sessions, retrieve Access Tokens, and prepare authentication information for API requests.

* Learned how to configure Guest Routes and Protected Routes to control navigation based on user authentication status.

* Became familiar with the React application build process and prepared the deployment environment using AWS Amplify Hosting.

* Identified API integration requirements and data exchange mechanisms between the Frontend and Backend.

* Participated in researching AI-powered system features:
    * Image analysis and captioning using Amazon Nova.
    * Item classification based on visual characteristics.
    * Text and image representation using Multimodal Embeddings.
    * Item retrieval using Vector Search.

* Gained a clearer understanding of the relationship between user input, AI processing, and frontend result presentation.

* Improved collaboration skills across Infrastructure, Backend, AI, and Frontend team members.

* Identified areas requiring further improvement in Week 10, particularly multimodal search, report status management, notifications, and actual API integration.