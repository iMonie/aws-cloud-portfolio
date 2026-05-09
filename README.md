# AWS Cloud Portfolio with Visitor Counter

## Overview

This project demonstrates a **serverless cloud architecture** built on AWS.
It includes a static portfolio website with a dynamic visitor counter powered by AWS backend services.

Link to the Cloud Portfolio with Visitor Counter: https://dhd6i1v440dva.cloudfront.net/
---

## Architecture

* **Frontend:** Amazon S3 (Static Website Hosting)
* **CDN:** Amazon CloudFront
* **Backend:** AWS Lambda (Python)
* **Database:** Amazon DynamoDB
* **API Layer:** Amazon API Gateway

---

## ⚙️ How It Works

1. User visits the website hosted on S3.
2. CloudFront delivers the content globally with low latency.
3. JavaScript calls an API endpoint via API Gateway.
4. API Gateway triggers a Lambda function.
5. Lambda updates and retrieves visitor count from DynamoDB.
6. Visitor count is displayed on the webpage.

---

## Technologies Used

* HTML, CSS, JavaScript
* Python (Boto3)
* AWS Services:

  * S3
  * CloudFront
  * Lambda
  * DynamoDB
  * API Gateway

---

## Features

* 🌐 Static portfolio website
* 🔢 Real-time visitor counter
* ⚡ Serverless backend
* 🔒 HTTPS delivery via CloudFront
* 🌍 Global content distribution

---

## Deployment Steps

### 1. S3 Setup

* Create S3 bucket
* Enable static website hosting
* Upload `index.html`
* Configure bucket policy for public access

### 2. DynamoDB

* Create table with:

  * Partition key: `id` (String)
* Add item:

  * id = `visitors`
  * count = `0` (Number)

### 3. Lambda Function

* Create Python Lambda function
* Connect to DynamoDB
* Increment visitor count

### 4. API Gateway

* Create HTTP API
* Add route: `/visitors` (GET)
* Integrate with Lambda
* Deploy API

### 5. CloudFront

* Create distribution
* Set S3 bucket as origin
* Add `index.html` as default root object

---

## Architecture Diagram (Conceptual)

User → CloudFront → S3
↓
API Gateway → Lambda → DynamoDB

---

## Use Case

This project demonstrates:

* Serverless architecture
* Cloud-native application design
* API-driven development
* Scalable web deployment

---

## 👤 Author

**Akpojotor Oghenechovwe Emmanuel**
Email: nou224068313@noun.edu.ng

---

## Future Improvements

* Add custom domain with Route 53
* Implement CI/CD pipeline
* Add authentication (Cognito)
