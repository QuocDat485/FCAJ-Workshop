---
title: "Week 10 Worklog"
date: 2026-12-07
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### Week 10 Objectives:

* Receive mentor feedback on the LostLink system architecture and proposed solution.
* Review existing issues and refine the system implementation approach.
* Improve the frontend based on backend requirements and changes.
* Support dataset preparation and Multimodal AI experiments.
* Research Vector Search, Automatic Matching, and search evaluation metrics.
* Gradually integrate the frontend with the backend and prepare for workshop completion.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Present the project progress and LostLink architecture to the mentor. <br> - Receive feedback and identify areas for improvement. <br> - Refine task assignments among team members: <br>&emsp; + Trinh: Migrate CI/CD from AWS CodeCommit and CodeBuild to GitHub Actions and research IAM Role OIDC. <br>&emsp; + Man: Improve report processing statuses and API implementation. <br>&emsp; + HGiang: Research and clarify the Vector Search solution. <br>&emsp; + QDat: Add the Notification feature. <br> - Adjust the frontend development and system integration plan. | 12/07/2026 | 12/07/2026 | [GitHub Actions](https://docs.github.com/en/actions) <br> [OIDC in AWS](https://docs.github.com/en/actions/how-tos/secure-your-work/security-harden-deployments/oidc-in-aws) |
| 3 | - Review and improve existing frontend interfaces. <br> - Study the AI report processing lifecycle: PENDING, PROCESSING, READY, and FAILED. <br> - Update TypeScript data types and prepare report status indicators. <br> - Verify Amazon Cognito, Access Tokens, and Authorization Headers. <br> - **Support AI dataset preparation:** <br>&emsp; + Collect item images from different viewing angles. <br>&emsp; + Organize Gallery Images, Query Images, and Text Queries. <br>&emsp; + Define item identifiers and Ground Truth for evaluation. | 12/08/2026 | 12/08/2026 | [React Documentation](https://react.dev/learn) <br> [DynamoDB Streams & Lambda](https://docs.aws.amazon.com/lambda/latest/dg/with-ddb.html) |
| 4 | - Support Amazon Nova experiments through Amazon Bedrock Runtime. <br> - Prepare the AWS CloudShell and Python Boto3 environment. <br> - **Multimodal AI practice:** <br>&emsp; + Image Captioning and Image Classification. <br>&emsp; + Design prompts to extract item attributes in JSON format. <br>&emsp; + Examine response latency and token usage. <br>&emsp; + Generate Text Embeddings and Image Embeddings. <br> - Support Amazon S3 Vectors configuration and testing: <br>&emsp; + Vector Bucket and Vector Index. <br>&emsp; + Float32, 1024 dimensions, and Cosine Distance. <br>&emsp; + Vector Keys and Metadata. | 12/09/2026 | 12/09/2026 | [Bedrock Converse API](https://docs.aws.amazon.com/bedrock/latest/userguide/conversation-inference.html) <br> [Nova Embeddings](https://docs.aws.amazon.com/nova/latest/userguide/nova-embeddings.html) <br> [S3 Vector Indexes](https://docs.aws.amazon.com/AmazonS3/latest/userguide/s3-vectors-indexes.html) |
| 5 | - **Conduct Vector Search experiments:** <br>&emsp; + Text-to-Image Search. <br>&emsp; + Image-to-Image Search. <br>&emsp; + Top-K retrieval and similarity distance analysis. <br> - Research bidirectional Automatic Matching between LOST and FOUND reports. <br> - Explore Metadata Filtering, Similarity Thresholds, and Contextual Ranking. <br> - Study evaluation metrics: Hit@K, MRR, Latency, and Cost. <br> - Analyze experimental limitations. <br> - Prepare frontend approaches for displaying search results and matching suggestions. | 12/10/2026 | 12/10/2026 | [Nova Multimodal Embeddings](https://docs.aws.amazon.com/nova/latest/userguide/nova-embeddings.html) <br> [Amazon S3 QueryVectors API](https://docs.aws.amazon.com/AmazonS3/latest/API/API_S3VectorBuckets_QueryVectors.html) |
| 6 | - Collaborate with the backend team to integrate available APIs. <br> - Configure the API Base URL and Authorization Headers. <br> - Gradually replace mock data with actual backend data. <br> - Test authentication, report management, and item search workflows. <br> - Review Amazon Cognito, JWT Authorizer, CORS, and AWS Amplify Hosting configurations. <br> - Use Postman, Browser Developer Tools, and CloudWatch Logs for troubleshooting. <br> - Review overall project progress and prepare the system demo and workshop documentation for Week 12. | 12/11/2026 | 12/11/2026 | [API Gateway JWT Authorizer](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-jwt-authorizer.html) <br> [API Gateway CORS](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-cors.html) <br> [AWS Amplify](https://docs.amplify.aws/react/) |

### Week 10 Achievements:

* Received and analyzed mentor feedback, identifying key areas for improvement in the LostLink system.

* Agreed on improvements to the system components:
  * CI/CD migration to GitHub Actions with IAM Role OIDC.
  * AI processing lifecycle for reports.
  * Vector Search and Automatic Matching strategies.
  * Notification feature.
  * Frontend and backend integration.

* Reviewed and improved frontend interfaces to accommodate changes in backend data structures and report processing statuses.

* Supported the preparation of a dataset for multimodal item search experiments:
  * Gallery Images.
  * Query Images.
  * Text Queries.
  * Ground Truth.

* Participated in AI experiments using Amazon Nova and Amazon Bedrock:
  * Image Captioning.
  * Image Classification.
  * Text Embedding.
  * Image Embedding.

* Gained an understanding of vector storage and retrieval using Amazon S3 Vectors, including how metadata can be associated with report data stored in Amazon DynamoDB.

* Participated in research and experiments involving Text-to-Image Search and Image-to-Image Search.

* Understood the proposed approach to bidirectional Automatic Matching between LOST and FOUND reports using:
  * Vector Similarity.
  * Metadata Filtering.
  * Similarity Thresholds.
  * Contextual Ranking.

* Identified evaluation metrics for assessing search system performance:
  * Hit@K.
  * Mean Reciprocal Rank (MRR).
  * Latency.
  * Cost.

* Started integrating the frontend with actual backend APIs, verifying Access Token authentication and response data handling.

* Gained practical experience in CORS troubleshooting, environment variable management, API debugging, and CloudWatch Logs.

* Identified remaining tasks required for complete LostLink system integration and workshop development in Week 12.