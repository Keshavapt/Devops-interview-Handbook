# Scripting & Automation Handbook

> **Target Audience:** 5+ Years Experience
> **Role:** Senior DevOps / Platform Engineer
> **Interview Weightage:** ⭐⭐⭐⭐⭐

---

## Table of Contents

1. Introduction
2. Python vs Bash
3. Bash Fundamentals
4. Python Fundamentals
5. Linux Automation Using Bash
6. Infrastructure Automation
7. CI/CD Automation
8. Infrastructure as Code Automation
9. REST API Automation
10. JSON & YAML Handling
11. File Processing
12. Log Analysis

## 1. Introduction

Modern DevOps Engineers are expected to automate repetitive tasks, improve deployment speed, and reduce manual effort using scripting and Infrastructure as Code.

Interviewers generally do **not** expect a DevOps Engineer to solve complex Data Structures & Algorithms problems. Instead, they look for practical scripting skills and the ability to automate real-world infrastructure and deployment tasks.

Typical areas include:

- Linux automation
- Cloud automation
- CI/CD pipeline scripting
- Infrastructure provisioning
- API integrations
- Log analysis
- Monitoring automation
- Deployment automation

---
13. Monitoring & Alerting Automation
14. AWS Automation (boto3)
15. Kubernetes Automation
16. Git Automation
17. Real-world Automation Examples

## 2. Python vs Bash

Choosing the right scripting language is important.

| Bash                       | Python                |
| -------------------------- | --------------------- |
| Linux automation           | Complex automation    |
| File operations            | API integrations      |
| Service management         | AWS automation        |
| Cron jobs                  | Kubernetes automation |
| Deployment scripts         | Data processing       |
| Quick administrative tasks | Business logic        |

---

## When to Use Bash

Bash is best suited for Linux administration and lightweight automation.

Examples:

- Starting and stopping services
- Log rotation
- File management
- Deployment scripts
- Cron jobs
- Server maintenance
- Backup scripts

Example

```
Restart Nginx

↓

systemctl restart nginx
```

---

## When to Use Python


## 3. Bash Fundamentals

Every DevOps Engineer should be comfortable with common Linux commands.

---

## Navigation

```bash
pwd
ls -la
cd
mkdir
rmdir
```

---

## File Operations

```bash
cp
mv
rm
touch
cat
less
head
tail
```

---

## Searching

```bash
find
locate
grep
```

Example

```bash
grep "ERROR" application.log
```

---

## Text Processing


## 5. Linux Automation Using Bash

Automation is one of the core responsibilities of a DevOps Engineer.

Instead of performing repetitive tasks manually, scripts are used to ensure consistency and save time.

---
```bash
awk
sed
cut

## Common Automation Tasks

- Backup automation
- Log cleanup
- User creation
- Service restart
- Health checks
- Docker cleanup
- Certificate monitoring
- Cron jobs
- File synchronization

---
sort
uniq
tr
wc
```


## Example 1 - Log Cleanup

```
Server

↓

Find Logs Older Than 30 Days

↓

Compress

↓

Archive

↓


## Example 2 - Backup Automation

```
Database

↓

Backup

↓

Compress

↓

Upload to S3

↓


## Example 3 - Service Monitoring

```
Check Service Status

↓

Running?

↓

Yes

↓

Exit

↓


## Example 3 - Docker Cleanup

```
Unused Images

↓

Unused Containers

↓

Unused Volumes

↓

Remove

↓


## Example 4 - SSL Certificate Monitoring

```
Read Certificate

↓

Check Expiry Date

↓

Less Than 30 Days?

↓

Send Email

↓


## Example 5 - Backup Automation

```
Database

↓

Backup

↓

Compress

↓

Upload to S3

↓


## Example 5 - Cost Optimization

```
List EC2 Instances

↓

Idle?

↓

Generate Report

↓

Notify Team
```
Verification


## 6. Infrastructure Automation

Infrastructure automation enables teams to provision, modify, and manage infrastructure using code instead of manual operations.

Benefits

- Faster deployments
- Repeatable infrastructure
- Version controlled
- Reduced human errors
- Easier disaster recovery
- Consistent environments

---
↓

Notification
```
Slack Notification

## Traditional Approach

```
Login AWS Console

↓

Create VPC

↓

Create Subnets

↓

Create EC2

↓


## Automated Approach

```
Git Commit

↓

Terraform

↓

Create Infrastructure

↓

Validate

↓


## Common Infrastructure Automation Tasks

- Create VPC
- Create EC2
- Create Security Groups
- Create IAM Roles
- Create Load Balancer
- Create S3 Buckets
- Configure Networking
- Provision Kubernetes Clusters
- DNS Management
```
Deploy Application
```
Configure Security Groups

↓

Deploy Application

## Typical Workflow

```
Developer

↓

Modify Terraform Code

↓

Git Push

↓

Pipeline Trigger

↓


## 8. CI/CD Automation

---

## 9. Infrastructure as Code Automation

---
terraform fmt

↓

terraform validate

↓

terraform plan

↓


## 10. REST API Automation

---
Approval

↓

terraform apply

↓

Infrastructure Ready
```
```

Problems

- Time consuming
- Error prone

## 11. JSON & YAML Handling

---
- Difficult to reproduce
- No version control

---
```
Free Disk Space
```
No

↓

Restart Service

↓

Send Alert

## 12. File Processing

---
```
Verify

↓

Notify Team
```
Delete Old Files
```
Example

Count errors

```bash
grep ERROR app.log | wc -l
```

## 13. Log Analysis

---
```
Python is better when automation involves external systems or complex logic.

Examples:

- AWS automation (boto3)
- Kubernetes automation
- REST API calls
- Report generation
- Reading JSON/YAML
- Monitoring scripts
- Cloud automation

Example

```

## 14. Monitoring & Alerting Automation

---
Python Script

↓

Read AWS Resources

↓

Generate Report

↓

Email Team
```
18. Explain Your CI/CD Pipeline
19. Explain Your Terraform Implementation

## 15. AWS Automation (boto3)

---
20. Explain an Automation You Built
21. Common Python Interview Questions
22. Common Bash Interview Questions
23. Scenario-Based Interview Questions
24. Hands-on Coding Problems
25. 5-Minute Revision
26. Interview Tips

---


## 16. Git Automation

---

## 18. Explain Your CI/CD Pipeline

---

## 19. Explain Your Terraform Implementation

---

## 19. Explain an Automation You Built

---

## 21. Common Python Interview Questions

---

## 17. Real-world Automation Examples

## 22. Common Bash Interview Questions

---

## 23. Scenario-Based Interview Questions

---

## 24. Hands-on Coding Problems

---

## 25. 5-Minute Revision

---

## 26. Final Interview Tips

---

---