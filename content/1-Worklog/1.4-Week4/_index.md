---

title: "Week 4 Worklog"
date: 2026-07-13
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
----------------------

### Time:

**From July 13, 2026 to July 17, 2026**

### Week 4 Objectives:

* Agree on the topic and define the scope of the group project.
* Study the operational process of an online auction system.
* Identify the user groups and essential functions required by the platform.
* Evaluate the technical requirements related to real-time auction data processing.
* Research and select AWS services suitable for the proposed architecture.
* Develop the architectural approach, development plan, and task assignments for the team.

### Tasks Completed:

| Day       | Date       | Tasks Performed                                                                                                                                                                             | Reference Materials                                                                                         |
| --------- | ---------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| Monday    | 13/07/2026 | Discussed within the team and agreed to develop the **Live Auction Platform on AWS** project, while defining the system's direction, objectives, and initial implementation scope.          | Project requirements document                                                                               |
| Tuesday   | 14/07/2026 | Studied the workflow of an online auction platform, analyzed user roles, and identified essential functions such as user accounts, products, auction sessions, and bidding.                 | Team requirements analysis document                                                                         |
| Wednesday | 15/07/2026 | Identified the system's technical requirements, focusing on bid synchronization, concurrent request processing, transaction ordering, and system scalability.                               | [AWS Architecture](https://aws.amazon.com/architecture/)                                                    |
| Thursday  | 16/07/2026 | Studied AWS architectural patterns and evaluated the potential use of Amazon S3, CloudFront, Cognito, API Gateway, Lambda, DynamoDB, and SQS FIFO for different system components.          | [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html) |
| Friday    | 17/07/2026 | Finalized the initial proposed architecture, selected Terraform as the infrastructure management tool, assigned tasks among team members, and completed the project planning documentation. | [Terraform AWS Tutorial](https://developer.hashicorp.com/terraform/tutorials/aws-get-started)               |

### Results Achieved in Week 4:

* Finalized the selection of the **Live Auction Platform on AWS** project and agreed on its initial implementation scope.
* Established the direction for an online auction platform with the following key capabilities:

  * User registration and account management.
  * Auction product management.
  * Creation, management, and completion of auction sessions.
  * Receiving and processing bids.
  * Real-time synchronization of auction session information with users.
  * Supporting system scalability as the number of users increases.
* Identified the key technical requirements of the system:

  * Handling multiple bids submitted at nearly the same time.
  * Ensuring requests are processed in the correct order.
  * Synchronizing auction session status with low latency.
  * Controlling access and protecting system data.
  * Designing the system for scalability and ease of maintenance.
* Completed the initial version of the system architecture diagram.
* Defined the intended use of AWS services for each system component:

  * **Amazon Cognito:** manages user identities and authentication.
  * **Amazon S3:** stores the frontend and static resources.
  * **Amazon CloudFront:** distributes content to users through a CDN.
  * **Amazon API Gateway:** provides and handles the system's APIs.
  * **API Gateway WebSocket:** enables real-time connections and auction data updates.
  * **AWS Lambda:** executes backend business logic using a serverless architecture.
  * **Amazon DynamoDB:** stores data requiring fast access and scalability.
  * **Amazon SQS FIFO:** queues and processes bidding requests in the correct order.
  * **AWS IAM:** controls access and manages permissions between AWS components.
* Agreed to use **Terraform** to define, manage, and deploy AWS infrastructure following the Infrastructure as Code approach.
* Completed the project proposal documentation, providing a foundation for the system development and deployment phases in the following weeks.
