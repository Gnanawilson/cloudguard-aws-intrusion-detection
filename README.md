# CloudGuard — Automated Cloud Intrusion Detection and Prevention System

A serverless firewall on AWS that detects SSH brute-force attacks, scores the threat, blocks the attacking IP automatically, and alerts the owner — with a live monitoring dashboard.

Built by [Gnana Wilson T](https://github.com/Gnanawilson) · Integrated M.Tech CSE, SKCET Coimbatore

## What it does

- **Detects SSH brute-force attacks** against an EC2 instance using Amazon CloudWatch log/metric monitoring.
- **Scores every threat** automatically, so repeated failed logins from one source are treated as an attack, not noise.
- **Blocks the attacker** by updating the EC2 security group to deny the offending IP address — no manual step.
- **Alerts instantly** through Amazon SNS (email/SMS), so the owner knows an attack happened and was stopped.
- **Shows it live** on a monitoring dashboard served through API Gateway and Amazon S3.

## How it works

```text
Attacker ──► EC2 instance (SSH)
                │
                ▼
        CloudWatch detects repeated failed logins
                │
                ▼
        Lambda scores the threat
                │
        ┌───────┴────────┐
        ▼                ▼
  Security group     SNS alert
  blocks the IP      (email / SMS)
        │
        ▼
  Dashboard (API Gateway + S3) shows the event live
```

1. SSH login attempts on the EC2 instance are watched by **CloudWatch**.
2. When failed attempts cross the threshold, **Lambda** runs the threat-scoring logic (Python).
3. A high score triggers an automatic **security-group update** that blocks the source IP.
4. **SNS** sends an email/SMS alert with the attack details.
5. The **dashboard** (API Gateway + S3) displays blocked IPs and attack history.

## Tech stack

| Layer | Technology |
|---|---|
| Compute | Amazon EC2, AWS Lambda (Python) |
| Detection | Amazon CloudWatch |
| Prevention | EC2 Security Groups |
| Alerts | Amazon SNS (email / SMS) |
| Dashboard | Amazon API Gateway, Amazon S3 |
| Language | Python |

## Why serverless?

The detection and response path runs only when an attack happens. Lambda + CloudWatch + SNS means there is no always-on security server to pay for or maintain — the firewall wakes up, blocks the IP, sends the alert, and goes back to sleep.

## Status

Project overview complete. Source code, deployment steps and dashboard screenshots are being added to this repository — check back soon.

## Author

**Gnana Wilson T** — [GitHub](https://github.com/Gnanawilson) · [LinkedIn](https://www.linkedin.com/in/gnana-wilson-2a449a290) · [LeetCode](https://leetcode.com/u/GNANA_WILSON)
