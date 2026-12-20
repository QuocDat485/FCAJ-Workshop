---
title: "Week 6 Worklog"
date: 2026-11-09
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

### Week 6 Objectives:

* Strengthen knowledge of Git, GitHub, and source code management in software development.
* Explore DevOps and methods for automating application integration, testing, and deployment through CI/CD.
* Understand the functions of AWS CodeCommit, AWS CodeBuild, AWS CodePipeline, and GitHub Actions.
* Explore authentication between GitHub Actions and AWS using OpenID Connect (OIDC).
* Practice configuring IAM Roles for CI/CD without using long-term Access Keys.
* Learn application monitoring and resource activity tracking using Amazon CloudWatch and AWS CloudTrail.
* Acquire foundational knowledge of Infrastructure as Code (IaC).
* Practice deploying serverless resources using AWS CloudFormation and AWS Serverless Application Model (SAM).
* Consolidate application development, deployment, security, and monitoring workflows on AWS.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Develop a learning and hands-on practice plan for Week 6. <br> - Learn about DevOps and its role in software development, deployment, and operations. <br> - Review Git fundamentals: <br>&emsp; + Local Repository and Remote Repository. <br>&emsp; + Working Directory and Staging Area. <br>&emsp; + Commit, Branch, and Merge. <br> - Review basic Git commands: init, clone, add, commit, push, pull, branch, and merge. <br> - Explore source code management on GitHub, Pull Requests, Code Review, and gitignore. <br> - Learn about Continuous Integration, Continuous Delivery, and Continuous Deployment. <br> - Explore AWS CodeCommit and compare it with GitHub. <br> - Learn GitHub Actions components: Workflow, Event, Job, Step, Runner, and Action. <br> - **Practice:** <br>&emsp; + Create a Repository and upload sample application source code to GitHub. <br>&emsp; + Create a Branch to manage source code changes. <br>&emsp; + Create the .github/workflows directory and define a YAML Workflow. <br>&emsp; + Configure workflow triggers for Push and Pull Request events. <br>&emsp; + Monitor workflow execution results in GitHub Actions. | 11/09/2026 | 11/09/2026 | [Git Documentation](https://git-scm.com/book/en/v2) <br> [AWS CodeCommit](https://docs.aws.amazon.com/codecommit/latest/userguide/welcome.html) <br> [GitHub Actions](https://docs.github.com/en/actions/get-started/understand-github-actions) |
| 3 | - Explore AWS CodeBuild and its configuration components: <br>&emsp; + Build Project and Source Provider. <br>&emsp; + Build Environment and Build Image. <br>&emsp; + Service Role and Environment Variables. <br>&emsp; + Build Artifacts. <br> - Learn the structure of buildspec.yml: Install, Pre-build, Build, Post-build, and Artifacts. <br> - Explore AWS CodePipeline components: Pipeline, Stage, Action, Artifact, and Execution. <br> - Study the integration of CodeCommit or GitHub with CodeBuild and CodePipeline. <br> - **AWS CodeBuild practice:** <br>&emsp; + Prepare a Repository containing sample application source code. <br>&emsp; + Create a buildspec.yml file. <br>&emsp; + Create a Build Project and configure its execution environment. <br>&emsp; + Verify the IAM Service Role. <br>&emsp; + Build the application and inspect Build Logs and Artifacts. <br> - **GitHub Actions practice:** <br>&emsp; + Configure a Workflow to retrieve source code from the Repository. <br>&emsp; + Set up Node.js and install application dependencies. <br>&emsp; + Automate application validation and build tasks. <br> - Outline a CodePipeline workflow containing Source, Build, and Deploy stages. <br> - Analyze common CI/CD errors and explore approval mechanisms before production deployment. | 11/10/2026 | 11/10/2026 | [AWS CodeBuild](https://docs.aws.amazon.com/codebuild/latest/userguide/welcome.html) <br> [CodeBuild Buildspec](https://docs.aws.amazon.com/codebuild/latest/userguide/build-spec-ref.html) <br> [AWS CodePipeline](https://docs.aws.amazon.com/codepipeline/latest/userguide/welcome.html) |
| 4 | - Review AWS IAM, IAM Roles, and temporary security credentials. <br> - Compare long-term Access Keys with IAM Role-based authentication. <br> - Explore OpenID Connect (OIDC) and its components: <br>&emsp; + Identity Provider and OIDC Token. <br>&emsp; + IAM Role, Trust Policy, and Permissions Policy. <br>&emsp; + AWS STS and AssumeRoleWithWebIdentity. <br> - **OIDC Identity Provider configuration practice:** <br>&emsp; + Create an OpenID Connect Provider in AWS IAM. <br>&emsp; + Configure the Provider URL and Audience for GitHub Actions. <br> - **IAM Role configuration practice:** <br>&emsp; + Create an IAM Role using Web Identity. <br>&emsp; + Configure a Trust Policy to restrict authorized repositories and branches. <br>&emsp; + Attach a Permissions Policy following the principle of Least Privilege. <br> - **GitHub Actions Workflow configuration practice:** <br>&emsp; + Configure id-token: write and contents: read permissions. <br>&emsp; + Configure the AWS Credentials Action, IAM Role ARN, and AWS Region. <br>&emsp; + Authenticate with AWS through OIDC. <br>&emsp; + Verify caller identity using the aws sts get-caller-identity command. <br> - Learn CI/CD security principles and methods for restricting deployment permissions by environment. | 11/11/2026 | 11/11/2026 | [GitHub Actions OIDC with AWS](https://docs.github.com/en/actions/how-tos/secure-your-work/security-harden-deployments/oidc-in-aws) <br> [IAM OIDC Identity Provider](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_providers_create_oidc.html) <br> [AWS Credentials Action](https://github.com/aws-actions/configure-aws-credentials) |
| 5 | - Learn about Monitoring and Logging in application operations. <br> - Explore Amazon CloudWatch components: <br>&emsp; + Metrics and Logs. <br>&emsp; + Log Group and Log Stream. <br>&emsp; + Alarms, Dashboards, and Logs Insights. <br> - Explore AWS CloudTrail and compare it with Amazon CloudWatch. <br> - **Lambda log inspection practice:** <br>&emsp; + Invoke Lambda Functions using Test Events or Postman. <br>&emsp; + Inspect Log Groups and Log Streams. <br>&emsp; + Review Request ID, Duration, and Memory Usage. <br>&emsp; + Analyze errors and compare API responses with execution logs. <br> - Explore Log Retention and inspect Lambda Metrics: <br>&emsp; + Invocations. <br>&emsp; + Errors. <br>&emsp; + Duration. <br>&emsp; + Throttles and Concurrent Executions. <br> - Learn about CloudWatch Alarms, alarm states, and notifications through Amazon SNS. <br> - Become familiar with CloudWatch Logs Insights. <br> - **AWS CloudTrail practice:** <br>&emsp; + Inspect Event History and Management Events. <br>&emsp; + Filter events by Event Name and Event Source. <br>&emsp; + Identify the caller identity, event time, and associated resources. <br>&emsp; + Review IAM and Lambda configuration change history. | 11/12/2026 | 11/12/2026 | [Amazon CloudWatch](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/WhatIsCloudWatch.html) <br> [AWS CloudTrail](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-user-guide.html) <br> [Lambda Metrics](https://docs.aws.amazon.com/lambda/latest/dg/monitoring-metrics-types.html) <br> [CloudWatch Alarms](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch_Alarms.html) |
| 6 | - Learn about Infrastructure as Code (IaC) and the benefits of managing infrastructure through code. <br> - Compare resource deployment using AWS Management Console and Infrastructure as Code. <br> - Explore AWS CloudFormation: <br>&emsp; + Template, Stack, and Stack Events. <br>&emsp; + Change Set, Rollback, and Drift Detection. <br>&emsp; + Parameters, Resources, Outputs, Conditions, and Mappings. <br>&emsp; + Intrinsic functions: Ref, Fn::GetAtt, and Fn::Sub. <br> - Explore AWS Serverless Application Model (SAM) and supported serverless resource types. <br> - **AWS SAM deployment practice:** <br>&emsp; + Prepare AWS CLI and AWS SAM CLI. <br>&emsp; + Initialize a sample serverless project. <br>&emsp; + Create template.yaml to define Lambda, API Gateway, and DynamoDB resources. <br>&emsp; + Configure IAM Permissions, Environment Variables, and Stack Outputs. <br>&emsp; + Validate the Template using sam validate. <br>&emsp; + Build the application using sam build. <br>&emsp; + Deploy the Stack using sam deploy. <br> - **Post-deployment verification:** <br>&emsp; + Inspect the CloudFormation Stack, Stack Events, and resource list. <br>&emsp; + Verify the API Endpoint, Lambda Function, and DynamoDB Table. <br>&emsp; + Send test requests and inspect CloudWatch Logs. <br> - Explore AWS SAM integration with GitHub Actions or CodePipeline. <br> - Consolidate CI/CD, OIDC, IaC, and Monitoring workflows. <br> - Clean up experimental resources, review AWS Billing, and complete the Week 6 Worklog. | 11/13/2026 | 11/13/2026 | [AWS CloudFormation](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/Welcome.html) <br> [AWS SAM](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/what-is-sam.html) <br> [Deploying with AWS SAM](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/using-sam-cli-deploy.html) |

### Week 6 Achievements:

* Strengthened knowledge of Git, GitHub, and source code version control in software development.

* Learned how to manage repositories, branches, commits, pull requests, and code reviews to support collaborative application development.

* Understood the role of DevOps in connecting software development and system operations.

* Differentiated between the following concepts:
    * Continuous Integration.
    * Continuous Delivery.
    * Continuous Deployment.

* Understood the fundamental CI/CD workflow, from source code updates to building, testing, and deployment.

* Gained an understanding of the functions and use cases of:
    * AWS CodeCommit.
    * AWS CodeBuild.
    * AWS CodePipeline.
    * GitHub Actions.

* Became familiar with GitHub Actions Workflow structure and its Event, Job, Step, and Runner components.

* Learned how to create YAML Workflows to automate source code validation and application builds.

* Understood the structure of buildspec.yml and the functions of each build phase in AWS CodeBuild.

* Practiced configuring Build Projects, inspecting Build Logs and Artifacts, and analyzing the causes of build failures.

* Understood how AWS CodePipeline orchestrates Source, Build, and Deploy stages.

* Gained an understanding of OpenID Connect authentication and how GitHub Actions can access AWS without storing long-term Access Keys.

* Practiced configuring an OIDC Identity Provider and IAM Role for GitHub Actions.

* Understood the roles of Trust Policies, Permissions Policies, and temporary security credentials provided by AWS STS.

* Learned how to verify AWS caller identity during GitHub Actions Workflow execution.

* Understood CI/CD security principles, particularly restricting access permissions according to repositories, branches, and deployment responsibilities.

* Understood the functions and differences between Amazon CloudWatch and AWS CloudTrail.

* Acquired foundational knowledge of Amazon CloudWatch components:
    * Metrics.
    * Log Group.
    * Log Stream.
    * Alarms.
    * Dashboards.
    * Logs Insights.

* Practiced inspecting Lambda Logs and monitoring invocation counts, execution duration, memory usage, and application errors.

* Understood CloudWatch Alarm thresholds and notification mechanisms using Amazon SNS.

* Became familiar with CloudTrail Event History for reviewing AWS resource activities and configuration changes.

* Understood Infrastructure as Code and its benefits for managing infrastructure through templates.

* Acquired foundational knowledge of AWS CloudFormation components:
    * Template.
    * Stack.
    * Resources.
    * Parameters.
    * Outputs.
    * Change Set.
    * Rollback.

* Became familiar with AWS SAM and defining serverless resources using YAML.

* Practiced using AWS SAM CLI commands:
    * sam init.
    * sam validate.
    * sam build.
    * sam deploy.
    * sam delete.

* Understood the deployment process for Lambda, API Gateway, and DynamoDB resources through a CloudFormation Stack.

* Developed initial skills in designing automated development, deployment, and monitoring workflows for serverless applications on AWS.

* Continued improving resource management, troubleshooting, credential security, and cloud cost monitoring skills.

* Established foundational DevOps and infrastructure management knowledge to support workshop development and group projects in the upcoming weeks.