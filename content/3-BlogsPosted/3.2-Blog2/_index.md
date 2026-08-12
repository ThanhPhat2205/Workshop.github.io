---
title: "Blog 2 - Lambda Scales Quickly, but the Database Does Not Scale the Same Way"
date: 2026-08-09
weight: 2
chapter: false
pre: " <b> 3.2. </b> "
---

## LAMBDA SCALES QUICKLY, BUT THE DATABASE DOES NOT SCALE THE SAME WAY

In our team's Auction project, the backend is gradually being migrated from FastAPI to AWS Lambda, while the database remains MySQL running on Amazon RDS.

One of the issues we need to reconsider is database connection management.

For a backend running continuously on EC2 or in a container, the model is relatively straightforward:

**Application → Connection Pool → MySQL**

The application maintains a connection pool with a relatively stable limit and reuses connections across requests.

When moving to Lambda, this assumption changes.

Lambda can increase the number of execution environments as the number of concurrent requests increases. Meanwhile, RDS still has limitations on the number of connections as well as available CPU and RAM resources.

AWS also points out that Lambda can scale according to the workload, but downstream dependencies do not necessarily have the same throughput capacity. Reserved concurrency can be used to limit Lambda concurrency and prevent downstream resources such as databases from becoming overloaded.

**Serverless scaling should not be considered from the Lambda side alone. The dependencies behind Lambda must also be taken into account.**

Suppose a function in the system receives a rapidly increasing number of requests when an auction session is approaching its end.

For example:

**500 concurrent requests → 500 Lambda executions**

If each execution creates a new database connection, RDS may suddenly have to handle a significant increase in database connections.

At this point, the problem may not be Lambda.

Lambda can still scale.

However, the database may begin to experience:

- Connection exhaustion.
- Increased connection establishment time.
- Higher latency.
- Slower transactions.
- Request timeouts.
- Performance degradation for other workloads sharing the same database.

This is particularly important for an Auction system because the final moments of an auction session are exactly when bidding traffic is most likely to increase significantly.

### RDS Proxy Can Partially Address This Problem

One approach recommended by AWS for Lambda functions connecting to RDS is **Amazon RDS Proxy**, especially for workloads that create many short-lived connections or experience high concurrency.

RDS Proxy maintains a connection pool to the database and allows applications to share and reuse those connections.

The architecture changes from:

**Lambda → RDS**

to:

**Lambda → RDS Proxy → RDS**

This helps address the database connection management problem.

If 300 Lambda executions occur at the same time, the goal is not to require the database to establish 300 new connections accordingly.

The proxy can multiplex and pool database connections according to the workload, thereby reducing the pressure caused by direct connection creation on RDS.

AWS also notes that RDS Proxy can help applications handle unpredictable spikes in database traffic and improve resiliency during database failover.

[Blog 2 Link](https://www.facebook.com/groups/awsstudygroupfcj/posts/2238842566880703/?notif_id=1786251317208373&notif_t=tagged_with_story&ref=notif)

## Results Achieved:

Understand the issue of database connection limits when Lambda scales.
Recognize the risk of overloading Amazon RDS when multiple Lambda executions occur concurrently.
Understand the role of Amazon RDS Proxy in managing and reusing database connections.
Learn how to design a Serverless system that is compatible with the capacity of its downstream dependencies.