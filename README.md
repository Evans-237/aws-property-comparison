# AWS Cloud-Native Property Search & Comparison Platform

An interactive portfolio demonstration of Evan Nguebou's AWS cloud computing project.

## Try the demo

Search an example address, add two or three properties, choose a maximum nightly budget and minimum number of bedrooms, and run the comparison. The original deterministic ranking formula rewards properties within budget and with enough bedrooms, and accounts for distance from the budget.

This static demonstration uses illustrative prices and property attributes. Sample coordinates are provided for selected examples; custom addresses are not geocoded. No backend calls, authentication credentials, real listings, paid AWS services, or collection of personal data are required. The in-memory cache is reset on page reload.

## Original implementation

The cloud deployment used Terraform and the following components:

- Amazon S3 and CloudFront for static web delivery
- Amazon Cognito for user authentication and API authorization
- API Gateway and AWS Lambda for search, profile and comparison endpoints
- DynamoDB for property caching and comparison jobs
- Aurora PostgreSQL Serverless for user profiles
- Docker and Amazon ECR for building and storing the Python comparison container
- ECS and AWS Fargate for running on-demand comparison tasks
- IAM access controls and CloudWatch logging

```mermaid
flowchart LR
    User[Browser] --> CDN[CloudFront]
    CDN --> S3[S3 frontend]
    User --> Cognito[Cognito]
    User --> API[API Gateway]
    API --> Search[Search Lambda]
    Search --> DynamoDB[(DynamoDB)]
    API --> Profile[Profile Lambda]
    Profile --> Aurora[(Aurora PostgreSQL)]
    API --> Compare[Comparison Lambda]
    Compare --> ECS[ECS Fargate]
    ECR[ECR Docker image] --> ECS
    ECS --> DynamoDB
```

Amazon EKS and Kubernetes are possible future extensions; they are not represented as part of the original deployed architecture.

## Local usage

The public demo is a self-contained `index.html` with embedded CSS and JavaScript. Serve this directory with any static web server, e.g. `python -m http.server 8000`, then visit localhost:8000. GitHub Pages can publish this demo directly from the root of the main branch. No build step is required.

This is an independent educational project. It is not affiliated with Airbnb.
