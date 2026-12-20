---
title: "Week 5 Worklog"
date: 2026-11-02
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

### Week 5 Objectives:

* Explore application modernization approaches and differentiate between Monolithic Architecture, Microservices Architecture, and Serverless Architecture.
* Understand how to organize and separate Frontend, Backend, and Database components.
* Explore Amazon Cognito and practice implementing user authentication.
* Understand JSON Web Tokens (JWTs) and the token types used in authentication.
* Practice integrating Amazon Cognito with Amazon API Gateway to secure APIs.
* Explore AWS Amplify and practice deploying React applications using Amplify Hosting.
* Integrate AWS services to build a full-stack serverless application.
* Understand configuration management, CORS configuration, and end-to-end application testing.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Develop a learning and hands-on practice plan for Week 5. <br> - Learn about Application Modernization and its objectives. <br> - Explore and compare application architecture models: <br>&emsp; + Monolithic Architecture. <br>&emsp; + Microservices Architecture. <br>&emsp; + Serverless Architecture. <br> - Compare scalability, deployment, maintenance, and operational complexity across architecture models. <br> - Explore application architecture layers: <br>&emsp; + Presentation Layer. <br>&emsp; + Business Logic Layer. <br>&emsp; + Data Layer. <br> - Understand the roles of APIs and authentication services. <br> - **Analyze and design a sample application architecture:** <br>&emsp; + React and AWS Amplify Hosting for the Frontend. <br>&emsp; + Amazon Cognito for user authentication. <br>&emsp; + Amazon API Gateway and AWS Lambda for the Backend. <br>&emsp; + Amazon DynamoDB for data storage. <br> - Outline a full-stack serverless architecture and define interactions between components. | 11/02/2026 | 11/02/2026 | [Microservices Architecture](https://aws.amazon.com/microservices/) <br> [AWS Serverless](https://aws.amazon.com/serverless/) <br> [Event-Driven Architecture](https://aws.amazon.com/event-driven-architecture/) |
| 3 | - Explore Amazon Cognito and differentiate between Authentication and Authorization. <br> - Learn about Amazon Cognito components: <br>&emsp; + User Pool and Identity Pool. <br>&emsp; + App Client. <br>&emsp; + User Attributes and User Groups. <br> - Learn about JSON Web Tokens (JWTs): <br>&emsp; + Header, Payload, and Signature. <br>&emsp; + ID Token, Access Token, and Refresh Token. <br>&emsp; + JWT Claims such as sub, iss, aud, exp, and token_use. <br> - **Practice:** <br>&emsp; + Create a Cognito User Pool. <br>&emsp; + Configure email-based sign-in, password policies, and email verification. <br>&emsp; + Create a Public App Client without a Client Secret. <br>&emsp; + Explore Callback URLs and Sign-out URLs. <br>&emsp; + Explore Amazon Cognito Managed Login. <br>&emsp; + Test user registration, account confirmation, sign-in, and sign-out. <br>&emsp; + Inspect tokens issued after authentication. <br>&emsp; + Test incorrect password scenarios. <br> - Learn security principles for storing and using tokens. | 11/03/2026 | 11/03/2026 | [Amazon Cognito User Pools](https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-user-pools.html) <br> [Cognito App Clients](https://docs.aws.amazon.com/cognito/latest/developerguide/user-pool-settings-client-apps.html) <br> [Cognito JWT](https://docs.aws.amazon.com/cognito/latest/developerguide/amazon-cognito-user-pools-using-tokens-with-identity-providers.html) |
| 4 | - Review CRUD APIs developed in Week 5. <br> - Explore API protection using Amazon Cognito and JWT Authorizers. <br> - Learn about Identity Source, Issuer URL, Audience, and Authorization Scopes. <br> - Explore the Authorization Header and Bearer Tokens. <br> - **Practice integrating Cognito with API Gateway:** <br>&emsp; + Identify the User Pool ID and App Client ID. <br>&emsp; + Create and configure a JWT Authorizer. <br>&emsp; + Configure Identity Source, Issuer URL, and Audience. <br>&emsp; + Attach the Authorizer to protected API routes. <br>&emsp; + Deploy API configuration changes. <br> - **Test APIs using Postman:** <br>&emsp; + Send API requests without authentication tokens. <br>&emsp; + Send API requests with valid Access Tokens. <br>&emsp; + Test invalid tokens and explore expired token handling. <br>&emsp; + Differentiate between HTTP 401 Unauthorized and HTTP 403 Forbidden. <br> - Learn how to extract user information from JWT Claims. <br> - Explore RBAC, Cognito User Groups, Authorization Scopes, and data ownership verification. | 11/04/2026 | 11/04/2026 | [API Gateway JWT Authorizer](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-jwt-authorizer.html) <br> [Cognito Authorization Scopes](https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-user-pools-define-resource-servers.html) |
| 5 | - Explore AWS Amplify and differentiate between Amplify Hosting and Amplify frontend libraries. <br> - Learn about Build, Deployment, HTTPS, and Git repository integration. <br> - Compare Amazon S3 Static Website Hosting with AWS Amplify Hosting. <br> - Review React fundamentals: <br>&emsp; + Components, Props, and State. <br>&emsp; + Hooks, Event Handling, and Rendering. <br> - **Frontend development practice:** <br>&emsp; + Prepare the Node.js and npm environment. <br>&emsp; + Initialize a React project using Vite. <br>&emsp; + Organize the source code structure. <br>&emsp; + Develop registration, login, and data listing interfaces. <br>&emsp; + Implement forms for creating and updating data. <br>&emsp; + Test the user interface on Localhost. <br> - **Amplify Hosting deployment practice:** <br>&emsp; + Verify the application build process. <br>&emsp; + Create an Amplify application and configure its source code. <br>&emsp; + Configure build settings and deploy the application. <br>&emsp; + Verify deployment status and access the hosted website. <br>&emsp; + Test rendering, navigation, and troubleshoot deployment errors. | 11/05/2026 | 11/05/2026 | [React Documentation](https://react.dev/learn) <br> [Vite](https://vite.dev/guide/) <br> [AWS Amplify Hosting](https://docs.aws.amazon.com/amplify/latest/userguide/getting-started.html) <br> [AWS Amplify Authentication](https://docs.amplify.aws/react/frontend/auth/) |
| 6 | - Review the full-stack serverless application architecture. <br> - **Practice integrating the Frontend with Cognito:** <br>&emsp; + Install and configure AWS Amplify libraries. <br>&emsp; + Integrate user registration, account confirmation, sign-in, and sign-out. <br>&emsp; + Verify authentication sessions and retrieve Access Tokens. <br>&emsp; + Restrict frontend access for unauthenticated users. <br> - **Practice integrating the Frontend with API Gateway:** <br>&emsp; + Configure the API Base URL. <br>&emsp; + Send HTTP requests with Bearer Tokens. <br>&emsp; + Integrate CRUD operations and display application data. <br>&emsp; + Handle unsuccessful backend responses. <br> - Explore and configure CORS: <br>&emsp; + Allowed Origins. <br>&emsp; + Allowed Methods and Allowed Headers. <br>&emsp; + Preflight Requests. <br> - Manage Development and Production environment variables while ensuring AWS Access Keys and Secret Keys are not exposed in frontend source code. <br> - **Application testing:** <br>&emsp; + Test user registration, sign-in, and sign-out. <br>&emsp; + Verify access to protected pages and APIs. <br>&emsp; + Test data creation, retrieval, updates, and deletion in DynamoDB. <br>&emsp; + Analyze errors using Browser Developer Tools and CloudWatch Logs. <br> - Review and clean up unused AWS resources and complete the Week 5 Worklog. | 11/06/2026 | 11/06/2026 | [API Gateway CORS](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-cors.html) <br> [Amplify Authentication](https://docs.amplify.aws/react/frontend/auth/) <br> [Amplify Environment Variables](https://docs.aws.amazon.com/amplify/latest/userguide/environment-variables.html) <br> [Vite Environment Variables](https://vite.dev/guide/env-and-mode.html) |

### Week 5 Achievements:

* Understood the concept of Application Modernization and its objectives in cloud computing environments.

* Differentiated between application architecture models:
    * Monolithic Architecture.
    * Microservices Architecture.
    * Serverless Architecture.

* Understood the advantages, limitations, and use cases of each architecture model.

* Learned how to separate responsibilities between the Frontend, Backend, Database, and Authentication Service.

* Understood the role of Amazon Cognito in user identity management and authentication.

* Differentiated between Authentication and Authorization.

* Gained an understanding of Amazon Cognito core components:
    * User Pool.
    * Identity Pool.
    * App Client.
    * User Attributes.
    * User Groups.

* Practiced creating and configuring User Pools, App Clients, and authentication settings for web applications.

* Became familiar with user registration, email verification, sign-in, and sign-out workflows using Amazon Cognito.

* Understood the structure of JSON Web Tokens and the purposes of different token types:
    * ID Token.
    * Access Token.
    * Refresh Token.

* Learned how to protect APIs using JWT Authorizers in Amazon API Gateway.

* Learned how to configure Identity Source, Issuer URL, and Audience, and attach Authorizers to protected API routes.

* Practiced testing API access using Postman with and without authentication tokens.

* Understood the differences between HTTP 401 Unauthorized and HTTP 403 Forbidden.

* Gained an understanding of application-level authorization using RBAC, Cognito User Groups, Authorization Scopes, and data ownership.

* Strengthened React fundamentals and learned how to organize user interface components.

* Practiced developing registration, login, and data management interfaces.

* Understood AWS Amplify Hosting and gained hands-on experience deploying React applications:
    * Configure source code.
    * Establish build and deployment settings.
    * Verify deployment status.
    * Access and test the hosted website.

* Learned how to integrate Amazon Cognito with React applications using AWS Amplify libraries.

* Learned how to connect the Frontend to Amazon API Gateway and send authenticated requests containing Bearer Tokens.

* Understood the causes of CORS errors and how to configure CORS according to application deployment environments.

* Learned how to manage application configuration using Development and Production environment variables.

* Became familiar with end-to-end application testing, from user authentication to data access and management.

* Developed an initial full-stack serverless application model integrating:
    * React.
    * AWS Amplify Hosting.
    * Amazon Cognito.
    * Amazon API Gateway.
    * AWS Lambda.
    * Amazon DynamoDB.

* Gained additional experience in log inspection, connection troubleshooting, and configuration management across AWS services.

* Established the foundational knowledge required for exploring DevOps, CI/CD, Monitoring, and Infrastructure as Code in the following week.