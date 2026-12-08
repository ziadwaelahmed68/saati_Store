# ⌚ SAATI STORE

## Secure Cloud Applications, DevOps & Compliance by Design

<p align="center">
  <strong>A Secure, Scalable, Cloud-Native E-Commerce Platform Built on AWS.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/AWS-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white" alt="AWS">
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker">
  <img src="https://img.shields.io/badge/Amazon_ECS-FF9900?style=for-the-badge&logo=amazonecs&logoColor=white" alt="Amazon ECS">
  <img src="https://img.shields.io/badge/AWS_Fargate-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white" alt="AWS Fargate">
  <img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white" alt="GitHub Actions">
  <img src="https://img.shields.io/badge/DevSecOps-8A2BE2?style=for-the-badge" alt="DevSecOps">
  <img src="https://img.shields.io/badge/CloudFront-8C4FFF?style=for-the-badge&logo=amazoncloudfront&logoColor=white" alt="CloudFront">
</p>


## 📊 Project Infographic

<p align="center">
  <img src="https://github.com/user-attachments/assets/fe4267b7-28a0-4b01-97d1-cb7fc8463425" alt="SAATI STORE Project Infographic" width="100%">
</p>

---

## 📌 Table of Contents

- [Project Overview](#project-overview)
- [Project Screenshots](#project-screenshots)
- [Architecture Overview](#architecture-overview)
- [Technology Stack](#technology-stack)
- [Technical Skills](#technical-skills)
- [AWS Infrastructure](#aws-infrastructure)
- [Application Architecture](#application-architecture)
- [DevSecOps Pipeline](#devsecops-pipeline)
- [Security Implementation](#security-implementation)
- [Monitoring and Threat Detection](#monitoring-and-threat-detection)
- [Deployment Workflow](#deployment-workflow)
- [Project Structure](#project-structure)
- [AWS Infrastructure Screenshots](#aws-infrastructure-screenshots)
- [Project Status](#project-status)
---

<a id="project-overview"></a>

## 🚀 Project Overview

SAATI STORE is a cloud-native e-commerce application designed to demonstrate the implementation of secure, scalable, and containerized applications using Amazon Web Services (AWS).


 https://github.com/user-attachments/assets/41136da3-9956-4bed-8d5f-92eaff968c8c


The project combines cloud infrastructure, containerization, automated deployment, and DevSecOps security practices into a unified architecture.

The backend is organized into four independent application services:

- **Authentication Service:** Handles user authentication.
- **Products Service:** Manages product-related operations.
- **Images Service:** Handles product image operations.
- **Orders Service:** Manages customer orders.

The application services are deployed using Amazon ECS with AWS Fargate. An Application Load Balancer distributes incoming API requests between the backend services.

Amazon CloudFront delivers frontend content, while Amazon S3 provides storage for frontend assets and product images.

The project also incorporates automated security scanning, container image signing, CI/CD automation, infrastructure monitoring, and threat detection.

### Project Information

| Category | Details |
|---|---|
| Project Name | SAATI STORE |
| Project Type | Cloud-Native E-Commerce |
| Cloud Provider | Amazon Web Services |
| AWS Region | Frankfurt |
| Region Code | `eu-central-1` |
| Compute Platform | Amazon ECS / AWS Fargate |
| Containerization | Docker |
| CI/CD Platform | GitHub Actions |
| Security Approach | DevSecOps |

[Back to Table of Contents](#table-of-contents)

---

<a id="project-screenshots"></a>

## 🖥️ Project Screenshots

This section showcases the SAATI STORE e-commerce application interface and its main features.

### 1. Homepage

<p align="center">
  <img width="1900" height="872" alt="Screenshot 2026-12-08 135415" src="https://github.com/user-attachments/assets/ac201a85-7d76-4c73-b644-2964ec8f91dc" />
</p>

### 2. Products Page

<p align="center">
  <img src="https://github.com/user-attachments/assets/1c07c3ba-fc88-4491-9894-6aa523436570" alt="SAATI Store Products Page" width="100%">
</p>

### 3. Product Details

<p align="center">
  <img src="https://github.com/user-attachments/assets/705eabde-c966-41a6-80fc-a819e13e2d46" alt="SAATI Store Product Details" width="100%">
</p>

### 4. Checkout Page

<p align="center">
  <img src="https://github.com/user-attachments/assets/ef6e1d63-9fa0-434b-a1f1-8cd1a45f45dc" alt="SAATI Store Shopping Cart" width="100%">
</p>

### 5. Login and Registration

<p align="center">
  <img src="https://github.com/user-attachments/assets/49b2c505-81b5-42a5-b407-137fa8dbe003" alt="SAATI Store Authentication" width="100%">
</p>

### 6. Orders Page

<p align="center">
  <img src="https://github.com/user-attachments/assets/09fa131b-527c-41aa-b6d4-2bcc1c955f83" alt="SAATI Store Final Application View" width="100%">
</p>

[Back to Table of Contents](#table-of-contents)

---

<a id="project-objectives"></a>

## 🎯 Project Objectives

- Design and deploy a cloud-based e-commerce platform.
- Build a containerized application architecture.
- Deploy application services using Amazon ECS and AWS Fargate.
- Configure application traffic routing using an Application Load Balancer.
- Deliver frontend content through Amazon CloudFront.
- Integrate Amazon S3 for application and image storage.
- Use Amazon DynamoDB for product and order data.
- Implement user authentication using Amazon Cognito.
- Automate CI/CD workflows using GitHub Actions.
- Integrate security scanning into the software development lifecycle.
- Secure GitHub-to-AWS authentication using OIDC.
- Implement container image signing using Cosign.
- Integrate AWS monitoring and threat detection services.

[Back to Table of Contents](#table-of-contents)

---

<a id="architecture-overview"></a>

## 🏗️ Architecture Overview

<p align="center">
  <img src="https://github.com/user-attachments/assets/1d4a3591-06ad-4da9-a3b8-4de11c349e7a" alt="SAATI STORE Architecture Diagram" width="100%">
</p>

[Back to Table of Contents](#table-of-contents)


---

<a id="technology-stack"></a>

## 🛠️ Technology Stack

### ☁️ Cloud Infrastructure

<p>
  <img src="https://img.shields.io/badge/AWS-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white" alt="AWS">
  <img src="https://img.shields.io/badge/Amazon%20VPC-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white" alt="Amazon VPC">
  <img src="https://img.shields.io/badge/Amazon_ECS-FF9900?style=for-the-badge&logo=amazonecs&logoColor=white" alt="Amazon ECS">
  <img src="https://img.shields.io/badge/AWS_Fargate-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white" alt="AWS Fargate">
  <img src="https://img.shields.io/badge/Amazon_ECR-FF9900?style=for-the-badge&logo=amazonecr&logoColor=white" alt="Amazon ECR">
  <img src="https://img.shields.io/badge/Amazon_S3-569A31?style=for-the-badge&logo=amazons3&logoColor=white" alt="Amazon S3">
  <img src="https://img.shields.io/badge/Amazon_DynamoDB-4053D6?style=for-the-badge&logo=amazondynamodb&logoColor=white" alt="Amazon DynamoDB">
  <img src="https://img.shields.io/badge/CloudFront-8C4FFF?style=for-the-badge&logo=amazoncloudfront&logoColor=white" alt="CloudFront">
  <img src="https://img.shields.io/badge/Amazon_Cognito-DD344C?style=for-the-badge&logo=amazonaws&logoColor=white" alt="Amazon Cognito">
  <img src="https://img.shields.io/badge/AWS_WAF-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white" alt="AWS WAF">
</p>

### 🐳 Development and Containerization

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask&logoColor=white" alt="Flask">
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript">
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5">
  <img src="https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white" alt="CSS3">
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker">
  <img src="https://img.shields.io/badge/Docker_Compose-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker Compose">
</p>

### 🔐 DevSecOps and Security

<p>
  <img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white" alt="GitHub Actions">
  <img src="https://img.shields.io/badge/Gitleaks-8B0000?style=for-the-badge" alt="Gitleaks">
  <img src="https://img.shields.io/badge/Trivy-1904DA?style=for-the-badge" alt="Trivy">
  <img src="https://img.shields.io/badge/Semgrep-3B3B3B?style=for-the-badge" alt="Semgrep">
  <img src="https://img.shields.io/badge/Cosign-5C2D91?style=for-the-badge" alt="Cosign">
  <img src="https://img.shields.io/badge/OWASP_ZAP-00549E?style=for-the-badge&logo=owasp&logoColor=white" alt="OWASP ZAP">
  <img src="https://img.shields.io/badge/OIDC-4A90E2?style=for-the-badge" alt="OIDC">
  <img src="https://img.shields.io/badge/Pytest-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white" alt="Pytest">
</p>

### 📊 Monitoring and Threat Detection

<p>
  <img src="https://img.shields.io/badge/Amazon_CloudWatch-FF4F8B?style=for-the-badge&logo=amazonaws&logoColor=white" alt="Amazon CloudWatch">
  <img src="https://img.shields.io/badge/AWS_CloudTrail-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white" alt="AWS CloudTrail">
  <img src="https://img.shields.io/badge/Amazon_GuardDuty-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white" alt="Amazon GuardDuty">
  <img src="https://img.shields.io/badge/Amazon%20SNS-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white" alt="Amazon SNS">
</p>

[Back to Table of Contents](#table-of-contents)

---

<a id="technical-skills"></a>

## 💡 Technical Skills

### Cloud Computing and AWS

- AWS Cloud Architecture
- Cloud Infrastructure Deployment
- Amazon VPC Configuration
- Subnet and Availability Zone Design
- Internet Gateway and Routing
- Security Group Configuration
- Amazon ECS and Fargate Deployment
- Application Load Balancing
- Amazon S3 Storage Management
- DynamoDB Integration
- CloudFront Distribution

### Containerization and Deployment

- Docker Containerization
- Docker Image Management
- Amazon ECR
- Container Orchestration
- ECS Task Definitions
- ECS Service Deployment
- Container Image Signing

### DevSecOps and Cybersecurity

- CI/CD Pipeline Automation
- DevSecOps Implementation
- Secrets Detection
- Software Composition Analysis (SCA)
- Static Application Security Testing (SAST)
- Dynamic Application Security Testing (DAST)
- Vulnerability Assessment
- IAM and OIDC Authentication
- Container Supply Chain Security

### Monitoring and Operations

- CloudWatch Logging
- CloudTrail Activity Monitoring
- GuardDuty Threat Detection
- SNS Security Notifications
- Cloud Monitoring and Alerting

[Back to Table of Contents](#table-of-contents)

---

<a id="aws-infrastructure"></a>

## ☁️ AWS Infrastructure

### 1. AWS Region and VPC

The infrastructure is deployed in the AWS Frankfurt Region.

**VPC Configuration**

| Parameter | Value |
|---|---|
| VPC Name | `saati-vpc` |
| CIDR Block | `10.0.0.0/16` |
| AWS Region | `eu-central-1` |
| Internet Gateway | `saati-igw` |
| Availability Zones | 3 |

The architecture uses three public subnets distributed across:

- `eu-central-1a`
- `eu-central-1b`
- `eu-central-1c`

### 2. Internet Gateway

The Internet Gateway named `saati-igw` is included in the VPC architecture to provide internet connectivity through the configured routing.

### 3. Amazon ECS and AWS Fargate

Amazon Elastic Container Service manages the application's containerized workloads.

**ECS Cluster:**

`saati-store-cluster`

**Compute Platform:**

AWS Fargate

**Application Services:**

| ECS Service | Responsibility |
|---|---|
| `saati-auth` | Authentication |
| `saati-products` | Product Management |
| `saati-images` | Image Management |
| `saati-orders` | Order Management |

The architecture depicts these application services across three Availability Zones.

### 4. Application Load Balancer

The Application Load Balancer named `saati-alb` distributes incoming application requests to the appropriate backend services.

**Path-Based Routing**

| API Path | Backend Service |
|---|---|
| `/api/auth/*` | Authentication |
| `/api/products/*` | Products |
| `/api/images/*` | Images |
| `/api/orders/*` | Orders |

### 5. Amazon ECR

Amazon Elastic Container Registry stores Docker images used by the application services.

The CI/CD pipeline builds container images and pushes them to ECR.

Cosign is integrated into the image delivery workflow to sign container images.

### 6. Amazon S3

The project uses two S3 storage components:

**Frontend Bucket**

Stores static frontend application files.

**Images Bucket**

Stores product images used by the e-commerce application.

### 7. Amazon CloudFront

Amazon CloudFront acts as the Content Delivery Network (CDN).

It delivers frontend content and participates in the application request flow.

The deployment pipeline also triggers CloudFront cache invalidation after frontend synchronization.

### 8. Amazon DynamoDB

Amazon DynamoDB provides NoSQL data storage for the Products and Orders components.

### 9. Amazon Cognito

Amazon Cognito User Pool provides the user authentication component.

The authentication flow includes:

- User Registration
- User Sign-In
- JWT Token Generation
- JWT Token Verification

### 10. AWS WAF

AWS Web Application Firewall is included in the architecture to provide web application traffic protection.

[Back to Table of Contents](#table-of-contents)

---

<a id="application-architecture"></a>

## 🔄 Application Architecture

The application follows a service-oriented architecture consisting of four backend components.

### Authentication Service

Responsible for authentication-related application requests.

### Products Service

Responsible for product-related operations and product data access.

### Images Service

Responsible for image-related application operations and product image handling.

### Orders Service

Responsible for customer order operations.

### Customer Request Flow

1. The customer accesses the frontend over HTTPS.
2. CloudFront delivers frontend content.
3. The frontend communicates with backend APIs.
4. The Application Load Balancer routes incoming API requests.
5. The appropriate ECS service processes each request.
6. Backend services interact with the relevant AWS storage and database services.
7. Cognito supports authentication and JWT-based identity verification.

[Back to Table of Contents](#table-of-contents)

---

<a id="devsecops-pipeline"></a>

## 🔐 DevSecOps Pipeline

The project integrates security practices into the CI/CD lifecycle using GitHub Actions.

The pipeline consists of two main stages:

- Continuous Integration (CI)
- Continuous Deployment (CD)

### 1. Continuous Integration (CI)

The CI workflow is designed to run on the development branch and pull requests targeting the main branch.

**CI Pipeline Stages**

| Step | Tool | Function |
|---|---|---|
| 1 | Gitleaks | Secrets Scanning |
| 2 | Trivy | Dependency Vulnerability Scanning |
| 3 | Semgrep | Static Code Analysis |
| 4 | Pytest | Automated Unit Testing |
| 5 | Security Reports | Security Report Upload |

#### Gitleaks – Secrets Scanning

Scans the source code repository for accidentally exposed credentials and sensitive information.

#### Trivy – Software Composition Analysis

Scans project dependencies and filesystem components for known vulnerabilities.

The pipeline is configured to focus on HIGH and CRITICAL severity findings, as represented in the project architecture.

#### Semgrep – SAST

Performs static source code analysis to identify potential security issues.

#### Pytest – Automated Testing

Executes automated unit tests to validate application functionality.

#### Security Reports

The workflow uploads generated security reports as GitHub Actions artifacts.

### 2. Continuous Deployment (CD)

The CD workflow is designed for the main branch.

**CD Pipeline Stages**

| Step | Technology | Function |
|---|---|---|
| 1 | AWS OIDC | AWS Authentication |
| 2 | Docker | Container Image Build |
| 3 | Amazon ECR | Image Registry |
| 4 | Cosign | Image Signing |
| 5 | Amazon S3 | Frontend Synchronization |
| 6 | CloudFront | Cache Invalidation |
| 7 | OWASP ZAP | Dynamic Security Testing |

#### AWS OIDC Integration

GitHub Actions uses OpenID Connect (OIDC) to assume an AWS IAM role.

This approach avoids relying on long-lived AWS access keys stored in GitHub repository secrets.

#### Docker Build and Image Publishing

Docker builds application container images.

The images are pushed to Amazon ECR for use by the container deployment environment.

#### Cosign Image Signing

Cosign signs container images to help establish image authenticity and integrity.

#### S3 Synchronization

The deployment workflow synchronizes frontend files with the Amazon S3 frontend bucket.

#### CloudFront Invalidation

After frontend synchronization, CloudFront cache invalidation is triggered to make updated content available.

#### OWASP ZAP – DAST

OWASP ZAP performs Dynamic Application Security Testing against the deployed application.

[Back to Table of Contents](#table-of-contents)

---

<a id="security-implementation"></a>

## 🛡️ Security Implementation

Security is incorporated into multiple layers of the project architecture.

### Identity and Access Management

- AWS IAM Roles
- GitHub OIDC Authentication
- Temporary AWS Credentials

### Application Security

- Amazon Cognito
- JWT-Based Authentication
- AWS WAF

### Source Code Security

- Gitleaks
- Semgrep
- Trivy

### Container Security

- Docker Image Management
- Amazon ECR
- Cosign Image Signing

### Application Security Testing

- Pytest
- OWASP ZAP

### Infrastructure Monitoring

- CloudTrail
- CloudWatch
- GuardDuty
- SNS

[Back to Table of Contents](#table-of-contents)

---

<a id="monitoring-and-threat-detection"></a>

## 📊 Monitoring and Threat Detection

The architecture integrates AWS monitoring and security services to provide visibility into application and infrastructure activities.

### Amazon CloudWatch

Used for collecting and monitoring application and container logs.

### AWS CloudTrail

Provides visibility into AWS account activity and API events.

### Amazon GuardDuty

Provides threat detection capabilities by analyzing supported AWS data sources.

### Amazon SNS

Provides a notification mechanism for security alerts and monitoring events.

### CloudWatch Alarms

Used to monitor configured metrics and generate alerts when defined conditions are met.

[Back to Table of Contents](#table-of-contents)

---

<a id="deployment-workflow"></a>

## 🚀 Deployment Workflow

The deployment architecture describes the following lifecycle:

1. Developer pushes code to GitHub.
2. GitHub Actions starts the CI workflow.
3. Gitleaks performs secret scanning.
4. Trivy checks dependencies for vulnerabilities.
5. Semgrep performs static code analysis.
6. Pytest executes unit tests.
7. Security reports are uploaded.
8. GitHub Actions assumes the AWS IAM role using OIDC.
9. Docker builds container images.
10. Container images are pushed to Amazon ECR.
11. Cosign signs container images.
12. Frontend files are synchronized with Amazon S3.
13. CloudFront cache invalidation is triggered.
14. OWASP ZAP performs dynamic application security testing.

[Back to Table of Contents](#table-of-contents)

---

<a id="project-structure"></a>

## 📁 Project Structure

The following is a suggested documentation structure. Adjust filenames to match the actual repository.

```text
SAATI_STORE/
│
├── backend/
│
├── frontend/
│
├── tests/
│
├── .github/
│   └── workflows/
│
├── docs/
│   ├── architecture/
│   │   └── saati-architecture.png
│   │
│   ├── application/
│   │   ├── homepage.png
│   │   ├── products.png
│   │   ├── product-details.png
│   │   ├── cart.png
│   │   ├── authentication.png
│   │   └── final-result.png
│   │
│   ├── video/
│   │   ├── Presentation Video.mp4
│   │
│   └── screenshots/
│       ├── vpc.png
│       ├── subnets.png
│       ├── ecs.png
│       ├── ecs-services.png
│       ├── alb.png
│       ├── ecr.png
│       ├── s3.png
│       ├── cloudfront.png
│       ├── dynamodb.png
│       ├── cognito.png
│       ├── cloudwatch.png
│       └── guardduty.png
│
├── app.js
├── app.py
├── docker-compose.yml
└── README.md
```

[Back to Table of Contents](#table-of-contents)

---

<a id="aws-infrastructure-screenshots"></a>

## 📸 AWS Infrastructure Screenshots

Add screenshots from the actual AWS Console to demonstrate the deployed infrastructure.

### 1. VPC Configuration

![VPC Configuration](https://github.com/user-attachments/assets/eca290b7-04ef-4187-9d4a-bf3ba7e975a1)


### 2. Subnets and Availability Zones

![Subnets and Availability Zones](https://github.com/user-attachments/assets/313cb5d5-7e4e-4aef-81d5-d2acdc7bd341)


### 3. ECS Cluster

![ECS Cluster](https://github.com/user-attachments/assets/a2c166ee-244f-4782-8d42-8e80fbba84ea)

### 5. Application Load Balancer

![Application Load Balancer](https://github.com/user-attachments/assets/3fed6583-08a3-4360-bb78-39aabe8a381b)

### 6. Amazon ECR

![Amazon ECR](https://github.com/user-attachments/assets/c6ca2b9e-84fc-48b9-8eef-4b2345a8c210)

### 7. Amazon S3

#### Frontend Bucket
![Amazon S3 – Frontend Bucket](https://github.com/user-attachments/assets/ad0a3a8f-ba5e-49d6-b1b5-defcc321536b)

#### Products Bucket
![Amazon S3 – Products Bucket](https://github.com/user-attachments/assets/e428b6a1-aa52-46b8-b23b-ecac4e3bd4ee)

### 8. Amazon CloudFront

![Amazon CloudFront](https://github.com/user-attachments/assets/c3ef641c-902c-4f83-a669-f3039b75cb84)

### 9. Amazon DynamoDB

![Amazon DynamoDB](https://github.com/user-attachments/assets/7c6b0a1f-7c79-48d7-8511-670f7fad8cf1)

### 10. Amazon Cognito

![Amazon Cognito](https://github.com/user-attachments/assets/e09a11bd-fe05-427a-995d-f822ed257e2b)

### 11. Amazon CloudWatch

![Amazon CloudWatch](https://github.com/user-attachments/assets/ccadd658-121e-4596-9d43-da68be1f2e64)

### 12. AWS CloudTrail

![AWS CloudTrail](https://github.com/user-attachments/assets/90eea025-b5ab-4be1-9ebe-a9abadbeaf6e)

[Back to Table of Contents](#table-of-contents)

---
## 👥 Team Members

- Mohamed Mostafa Abdelgwad
- Ziad Wael Ahmed
- Samia Samy Mohamed
- Sameh Mohamed Abdelmageed
- Ahmed Ehab Ahmed Alfeky
---

<a id="project-status"></a>

## 📌 Project Status

SAATI STORE documents a cloud-native e-commerce architecture with containerized application services and a security-focused DevSecOps delivery pipeline.

The documentation covers:

- AWS infrastructure architecture.
- Containerized application services.
- CI/CD pipeline design.
- Automated security scanning.
- Container image signing.
- Cloud monitoring and threat detection.

Actual deployment configurations, execution evidence, and AWS Console screenshots should be added as implementation details are verified.

---

<p align="center">
  <strong>SAATI STORE</strong>
  <br>
  Secure Cloud Applications, DevOps & Compliance by Design
  <br><br>
  Built with AWS | Docker | GitHub Actions | DevSecOps
</p>
