---
title: "Blog 1 - Live Auction on AWS Serverless"
date: 2026-08-09
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

## LIVE-AUCTION: BUILDING A REAL-TIME AUCTION PLATFORM ON AWS SERVERLESS

How can an auction platform always maintain the latest price when multiple users place bids at nearly the same time? This is the real-world problem behind our team's Live-Auction project.

Initially, the project was a familiar web application consisting of a React/Vite frontend, a FastAPI backend, and a MySQL database. As we analyzed the requirements of an auction system in greater depth, we realized that the architecture also needed to handle real-time updates, concurrent bidding, authentication, image storage, scheduled state transitions, and failure recovery. The challenge was not simply to move the existing code to AWS, but to determine which operations needed to remain synchronous and which parts should be separated into smaller services following an event-driven approach.

The current demo is not intended to handle the traffic of a large-scale commercial auction platform. During the initial stage, accurately estimating the required scale and operating costs remained challenging, while the FastAPI/MySQL components were retained for local development. Nevertheless, the serverless architecture has been deployed and tested around specific auction use cases. This provides a solid foundation for the team to further expand and improve the system.

The main architectural ideas include:

**Completing the frontend delivery flow:** The React/Vite applications are built as static assets and delivered through Amazon CloudFront from private Amazon S3 buckets. The bidder application and admin dashboard have separate deployment artifacts. Product images are delivered through a dedicated media distribution so that image traffic does not compete with API requests.

**Centralized authentication with Amazon Cognito:** The Cognito User Pool handles registration, account confirmation, login, password recovery, and token refresh. Groups are used to separate regular users from administrators. A Lambda post-confirmation function completes user initialization after sign-up, while both REST and WebSocket APIs validate Cognito JWTs before allowing protected operations.

**Separating Lambda functions by responsibility:** The REST API is connected to specialized handlers instead of concentrating all business logic into a single large backend process. `session-service` manages auction sessions and rules, `item-service` handles items and presigned image uploads, `query-service` provides catalog and bid history data, while `admin-command` handles moderation, scheduled transitions, and audit queries.

**Real-time auction rooms with API Gateway WebSocket:** Bidders connect to the WebSocket API, join an item's room, and receive updated auction states without relying on polling. `ws-authorizer` validates the token when a connection is established. `ws-handler` stores connections and room membership in DynamoDB, validates the bidder's context, and accepts only valid commands.

**Ordered and safe bid processing:** Bids are not written directly from the browser to the current-price record. The WebSocket handler sends each bid to Amazon SQS FIFO using a message group for each item. The `bid-processor` Lambda validates the minimum increment and session status, then uses a conditional DynamoDB update to prevent two concurrent bids from overwriting each other. An idempotency record ensures that repeated requests do not change the result, while the bid event records both accepted and rejected outcomes.

**Broadcasting results to all participants:** After processing a bid, the `broadcast` Lambda reads the active connections in the room and sends the result through the API Gateway Management API. Stale connections are removed during this process so that a disconnected browser does not affect the remaining participants.

**Automating the auction session lifecycle:** Scheduled start, close, and transition events can be triggered by EventBridge Scheduler and delivered to `admin-command`. A Scheduler dead-letter queue retains failed invocations so that operators can inspect them instead of silently losing events.

**Repeatable infrastructure deployment:** Terraform modules provision identity, data, messaging, compute, API, edge, security, observability, backup, and CI/CD components according to their dependency order. CodeBuild packages deterministic Lambda artifacts together with frontend assets, while CodePipeline and CodeDeploy support controlled promotion of a specific version.

**Observability from the beginning:** CloudWatch collects Lambda logs and custom bid metrics, while alerts can be configured when latency increases, functions fail, bids are rejected, or messages appear in the DLQ. CloudTrail, AWS Config, IAM Access Analyzer, versioned audit storage, and AWS Backup provide operational evidence and recovery mechanisms when running the system in a real AWS account.

The biggest lesson our team learned is that serverless does not mean ignoring architectural decisions. The system still requires clear boundaries, appropriate access patterns, controlled retry behavior, properly scoped permission policies, and concrete strategies for handling failed connections or messages. AWS provides the building blocks, but correctness comes from how those building blocks are connected.

There are still many opportunities to expand the platform, including larger-scale load testing, multi-Region disaster recovery exercises, additional notification capabilities, and more advanced analytics. Within the current scope, Live-Auction demonstrates that a real-time auction workflow can be divided into independent services that are easier to test and can be deployed repeatedly using Terraform.

Our team would greatly appreciate feedback on the bidding flow, the boundaries between the serverless services, and possible approaches to improving the platform's reliability in the future.

[Blog 1 Link](https://www.facebook.com/groups/awsstudygroupfcj/posts/2239889186776041/?notif_id=1786288772325285&notif_t=tagged_with_story&ref=notif)

## Results Achieved:

Understand how to build a Live Auction architecture using the Serverless model.
Understand how to handle concurrent bids using SQS FIFO and DynamoDB.
Understand the role of WebSocket in providing real-time auction updates.
Learn how to use Terraform to deploy AWS infrastructure.