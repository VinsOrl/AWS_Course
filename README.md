# AWS Course Notes — NQU

Weekly **course notes** (concepts first, then labs, then what went wrong) for the AWS cloud course. Week 1 started **Sep 8, 2026**. Source material: jenny126's HackMD notes (https://hackmd.io/@jenny126/AWS/) plus what the professor actually did in class.

> Personal data (IPs, account ID, endpoints, passwords, keys) is replaced by placeholders such as `<WEB_PUBLIC_IP>`, `<RDS_ENDPOINT>`, `<YOUR_PASSWORD>`. Blur these in screenshots too.

## Weeks
| Week | Date | Topic | 
|---|---|---|---|
| [1](week-01/README.md) | Sep 8 | Cloud basics, first EC2 | 
| [2](week-02/README.md) | Sep 15 | Billing alarms, SSH | 
| [3](week-03/README.md) | Sep 22 | VPC, subnets, IGW, web server |
| [4](week-04/README.md) | Sep 29 | EIP, private DB, jump host |
| [5](week-05/README.md) | Oct 6 | NAT, MariaDB, PHP ↔ DB |
| [6](week-06/README.md) | Oct 13 | Serverless, RDS |
| [7](week-07/README.md) | Oct 20 | New account + zero-spend budget, scalability, ASG |
| [8](week-08/README.md) | Oct 27 | Load balancer, target groups, ASG binding, HTTPS |
| 9 | Nov 3 | Test week: full demo (VPC, ASG, ALB, db) |
| [10](week-10/README.md) | Nov 10 | Flask on EC2 behind a load balancer; IAM, AWS CLI, boto3 |
| [12](week-12/README.md) | Nov 17 (1st half) | LINE Messaging API channel, echo bot with Flask (local) |
| [11](week-11/README.md) | Nov 17 (2nd half) | ngrok, LINE + Gemini bot, Lambda + layer + API Gateway, Elastic Beanstalk |
| [13](week-13/README.md) | Nov 24 | Cloudflare Origin Certificate HTTPS on Apache; S3 (versioning, replication, lifecycle, static site, CLI) | 
| [14](week-14/README.md) | Dec 1 | S3 site on own domain via Cloudflare; security rules, Turnstile; CORS; Gmail from Python |
| [15](week-15/README.md) | Dec 8 | Cloudflare DDNS + cron, Spot, Docker → ECR → ECS Express, Cloudflare Tunnel |
| [16](week-16/README.md) | Dec 15 | Terraform: init/plan/apply/destroy, variables, data/output, VPC → EC2 web server |


## Weekly routine
After each class, tell Claude the week is done, send the screenshots, and say what the professor changed from the notes. A new `week-NN/` folder is added and the index updated.

## Always-delete checklist (to avoid bills)
NAT Gateway, Elastic IPs, RDS, extra EC2s, AMIs + snapshots, unused IGW.
