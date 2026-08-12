---
title: "Week 7 Worklog"
date: 2026-08-03
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

### Time:

**From August 3, 2026 to August 7, 2026**

### Week 7 Objectives:

- Evaluate the stability of the Live Auction system after deployment on AWS.
- Verify the integration between the user interface and backend components.
- Test account-related processes, authentication, and access control.
- Evaluate the operation of the auction functionality and real-time data synchronization mechanism.
- Record, analyze, and resolve issues encountered during the testing process.
- Review the Infrastructure, IAM Policies, and configurations of AWS resources.
- Perform an overall system review before entering the finalization stage of the project.

### Tasks Completed:

| Day | Date | Tasks Performed | Reference Materials |
| --- | --- | --- | --- |
| Monday | 03/08/2026 | Developed a set of test cases for the system, checked the user interface, navigation paths, and frontend delivery through Amazon CloudFront. | Team testing documentation |
| Tuesday | 04/08/2026 | Evaluated the complete account workflow, including registration, account confirmation, login, and access control using Amazon Cognito; also reviewed the permissions assigned to IAM Roles. | [Amazon Cognito User Pools](https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-user-pools.html) |
| Wednesday | 05/08/2026 | Tested the REST APIs and Lambda functions, focusing on product management, auction sessions, data validation, and the results stored in DynamoDB. | [AWS Lambda Testing](https://docs.aws.amazon.com/lambda/latest/dg/testing-guide.html) |
| Thursday | 06/08/2026 | Tested the WebSocket mechanism and real-time bid submission process, while also verifying the queuing and sequential processing of requests through Amazon SQS FIFO. | [API Gateway WebSocket APIs](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-websocket-api.html) |
| Friday | 07/08/2026 | Fixed the issues identified during testing, reviewed the Terraform configuration, performed an end-to-end test of the business workflow, and evaluated the overall completion status of the project. | Team source code and deployment documentation |

### Results Achieved in Week 7:

- Completed a set of **test cases** for evaluating the system's functionality.
- Confirmed that the frontend could be accessed and delivered reliably through **Amazon CloudFront**.
- Successfully tested the account-related workflows:
  - Creating a new account.
  - Confirming an account.
  - Logging in and logging out.
  - Performing password recovery.
  - Verifying access permissions for authentication-required functions.
- Evaluated the main business functions of the platform:
  - Retrieving the product list.
  - Viewing product details.
  - Adding and updating product information.
  - Creating and managing auction sessions.
  - Joining an auction session.
  - Submitting bids and verifying the processing results.
  - Monitoring the status and history of bids.
- Verified the interaction between the components in the architecture:
  - **Frontend ↔ Amazon Cognito**
  - **Frontend ↔ Amazon API Gateway**
  - **API Gateway ↔ AWS Lambda**
  - **AWS Lambda ↔ Amazon DynamoDB**
  - **AWS Lambda ↔ Amazon SQS FIFO**
  - **API Gateway WebSocket ↔ Client connections**
- Confirmed that the real-time auction session update mechanism operated as designed.
- Tested the process of sending bid requests to **SQS FIFO** and processing them in the correct order.
- Identified and resolved several issues during the integration process, including:
  - Incorrect or missing environment variable configurations.
  - CORS issues between the frontend and API.
  - Missing or incorrect access permissions between AWS services.
  - Incorrect data validation and processing within Lambda.
  - WebSocket disconnections or failure to maintain connections.
  - Inaccurate synchronization of status information on the frontend.
  - Several Infrastructure configuration issues in Terraform.
- Reviewed the **IAM Policies** and adjusted permissions according to the **least privilege** principle.
- Checked the status of AWS resources and monitored logs to identify issues during system operation.
- Completed an end-to-end test of the main workflow, from user login and system access to joining an auction session and submitting a bid.
- Identified the final tasks that needed to be addressed and completed in **Week 8**.