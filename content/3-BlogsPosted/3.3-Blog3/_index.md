---
title: "Blog 3 - Optimizing Storage Costs on Amazon S3"
date: 2026-08-09
weight: 3
chapter: false
pre: " <b> 3.3. </b> "
---

**## OPTIMIZING STORAGE COSTS ON AMAZON S3: UNDERSTANDING STORAGE CLASSES AND LIFECYCLE POLICIES**

When I first started learning AWS, I thought S3 was simply: upload a file, download it when needed, and that's it.

Today, I want to share something that beginners often overlook: S3 Storage Classes and Lifecycle Policies — a powerful combination that can reduce storage costs by 70–90% with little to no code changes.

### THE PROBLEM: NOT ALL FILES ARE "EQUALLY IMPORTANT"

Imagine that you have an S3 bucket storing application logs, user-uploaded images, and database backup files.

This week's logs: accessed frequently for debugging.

Last month's logs: only occasionally needed for reference.

Logs from six months ago: almost never accessed, but regulations require them to be retained for one year for auditing purposes.

If you keep everything in S3 Standard throughout its entire lifecycle, you are paying the highest price for data that nobody accesses 90% of the time. This is one of the most common mistakes that can lead to unnecessary costs for new AWS users.

### MAIN STORAGE CLASSES — A QUICK COMPARISON

**S3 Standard**

Designed for frequently accessed data. It provides low latency but has the highest storage cost among the "hot storage" classes. It is suitable for website assets and data used by active applications.

**S3 Standard-IA (Infrequent Access)**

Data can still be accessed quickly when needed, while the storage cost is significantly lower than S3 Standard. The trade-off is that data retrieval incurs an additional fee. It is suitable for backups and disaster recovery data.

**S3 One Zone-IA**

Similar to Standard-IA, but data is stored in only one Availability Zone instead of multiple AZs. It is even cheaper, but carries a higher risk if that Availability Zone experiences a failure. It should only be used for data that can be recreated, such as a second copy of data already stored elsewhere.

**S3 Glacier Instant Retrieval**

Provides low-cost storage while still allowing data to be retrieved almost instantly. It is suitable for medical images or infrequently accessed media that may occasionally need to be viewed immediately.

**S3 Glacier Flexible Retrieval**

Even cheaper, but retrieving data can take from several minutes to several hours. It is suitable for periodic backups.

**S3 Glacier Deep Archive**

The lowest-cost option of all, costing only a small fraction of S3 Standard. The trade-off is that data retrieval can take up to 12 hours. It is intended for long-term data retention required by regulations or compliance requirements, where the data is almost never accessed.

### SO WHERE DOES THE "AUTOMATION" COME IN? — LIFECYCLE POLICIES

The great thing is that you do not have to manually move every file between storage classes. S3 Lifecycle Policies allow you to define rules so that S3 automatically performs these transitions over time.

For example, a practical lifecycle rule could be:

- **Day 0–30:** File remains in S3 Standard (frequent access).
- **Day 30–90:** Automatically transition to Standard-IA.
- **Day 90–180:** Automatically transition to Glacier Flexible Retrieval.
- **After 365 days:** Transition to Glacier Deep Archive.
- **After 7 years:** Automatically delete the file (Expiration).

The entire process happens automatically. You do not need a cron job or a Lambda function — you only need to configure the policy once through the S3 Console, or through Infrastructure as Code such as Terraform or CloudFormation.

### SOME IMPORTANT CONSIDERATIONS

Transitioning between storage classes also incurs costs (request costs), so avoid creating overly frequent transition rules, such as moving files every single day. For small amounts of data, frequent transitions can sometimes cost more than the storage savings.

Files smaller than 128 KB generally should not be transitioned to IA or Glacier classes, because minimum billable storage charges can cause the total cost to increase rather than decrease.

Standard-IA and Glacier classes also have minimum storage duration charges. If you delete the data before the required minimum storage period, you may still be charged for the minimum duration.

Lifecycle Policies can be applied based on prefixes or tags. This allows you to separate data such as `logs/` and `backups/` within the same bucket and apply different lifecycle rules to each category.

S3 is not simply a "place to store files." It is a tiered storage system, and understanding your data lifecycle can help you significantly reduce operating costs — something many real-world projects only recognize as a "hidden cost" after receiving the bill.

### KEY TAKEAWAY

Before optimizing your code, sometimes optimizing **how you store your data** is the fastest way to save money.

[Link blog 3](https://www.facebook.com/groups/awsstudygroupfcj/posts/2239357320162561/)


## Results Achieved:

Understand the differences between Amazon S3 Storage Classes.
Learn how to select an appropriate Storage Class based on data access frequency.
Understand how to use S3 Lifecycle Policies to automatically transition and delete data.
Learn several important considerations for reducing storage costs on S3.