---
title: "Published Blog Posts"
date: 2026-08-03
weight: 3
chapter: false
pre: " <b> 3. </b> "
---

During my internship at AWS, I worked with other team members to study, practice, and consolidate knowledge related to AWS. Part of this knowledge was shared through blog posts on the [AWS Study Group](https://www.facebook.com/groups/awsstudygroupfcj) community.

Our team completed and published three blog posts covering the following main topics:

### [Blog 1 - Live Auction: Building a Real-Time Auction Platform with AWS Serverless](3.1-Blog1/)

This blog presents the process of designing the **Live Auction** system using a Serverless architecture on AWS. The content focuses on challenges specific to auction systems, such as handling multiple concurrent bids, providing real-time data updates, authenticating users, and managing the lifecycle of auction sessions.

The architecture uses **Amazon S3**, **Amazon CloudFront**, **Amazon Cognito**, **Amazon API Gateway**, **AWS Lambda**, **Amazon DynamoDB**, and **Amazon SQS FIFO**. In addition, **Terraform** is used to define and deploy the Infrastructure, together with monitoring, backup, and CI/CD tools to support system operations.

### [Blog 2 - Lambda Scales Quickly, but the Database Does Not Scale the Same Way](3.2-Blog2/)

This blog focuses on the difference in scalability between **AWS Lambda** and the underlying database system. As Lambda creates multiple execution environments to handle an increasing number of requests, the number of database connections can also grow rapidly and place additional pressure on **Amazon RDS for MySQL**.

Based on this issue, the blog analyzes the role of **Reserved Concurrency** in controlling Lambda's scaling level and **Amazon RDS Proxy** in managing, sharing, and reusing database connections. The content emphasizes that when designing a Serverless system, it is necessary to consider the capacity and scalability of the entire system rather than focusing only on Lambda.

### [Blog 3 - Optimizing Storage Costs on Amazon S3: Storage Classes and Lifecycle Policies](3.3-Blog3/)

This blog explores how to manage data on **Amazon S3** based on access frequency and storage duration. It introduces Storage Classes such as **S3 Standard**, **S3 Standard-IA**, **S3 One Zone-IA**, and **S3 Glacier** classes, while also analyzing appropriate use cases for each option.

In addition to selecting the appropriate Storage Class, the blog explains how to use **S3 Lifecycle Policies** to automatically transition data to lower-cost storage classes or delete objects after a specified period. This approach helps reduce operating costs and minimizes the need for manual data management.