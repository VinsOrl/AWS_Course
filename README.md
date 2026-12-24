# AWS Course Notes — NQU

Weekly **course notes** (concepts first, then labs, then what went wrong) for the AWS cloud course. Week 1 started **Sep 8, 2026**. Source material: jenny126's HackMD notes (https://hackmd.io/@jenny126/AWS/) plus what the professor actually did in class.

> Personal data (IPs, account ID, endpoints, passwords, keys) is replaced by placeholders such as `<WEB_PUBLIC_IP>`, `<RDS_ENDPOINT>`, `<YOUR_PASSWORD>`. Blur these in screenshots too.

## Weeks
| Week | Date | Topic | Status |
|---|---|---|---|
| [1](week-01/README.md) | Sep 8 | Cloud basics, first EC2 | from notes |
| [2](week-02/README.md) | Sep 15 | Billing alarms, SSH | from notes |
| [3](week-03/README.md) | Sep 22 | VPC, subnets, IGW, web server | notes + class setup |
| [4](week-04/README.md) | Sep 29 | EIP, private DB, jump host | from notes |
| [5](week-05/README.md) | Oct 6 | NAT, MariaDB, PHP ↔ DB | verified in class |
| [6](week-06/README.md) | Oct 13 | Serverless, RDS | verified in class |
| [7](week-07/README.md) | Oct 20 | New account + zero-spend budget, scalability, ASG | verified in class (ASG lab done) |
| [8](week-08/README.md) | Oct 27 | Load balancer, target groups, ASG binding, HTTPS | in progress |
| 9 | Nov 3 | Test week: full demo (VPC, ASG, ALB, db) | notes pending (no page yet) |
| [10](week-10/README.md) | Nov 10 | Flask on EC2 behind a load balancer; IAM, AWS CLI, boto3 | notes written |
| [12](week-12/README.md) | Nov 17 (1st half) | LINE Messaging API channel, echo bot with Flask (local) | from video |
| [11](week-11/README.md) | Nov 17 (2nd half) | ngrok, LINE + Gemini bot, Lambda + layer + API Gateway, Elastic Beanstalk | from video |
| [13](week-13/README.md) | Nov 24 | Cloudflare Origin Certificate HTTPS on Apache; S3 (versioning, replication, lifecycle, static site, CLI) | from video |
| [14](week-14/README.md) | Dec 1 | S3 site on own domain via Cloudflare; security rules, Turnstile; CORS; Gmail from Python | from video |
| [15](week-15/README.md) | Dec 8 | Cloudflare DDNS + cron, Spot, Docker → ECR → ECS Express, Cloudflare Tunnel | from video |
| [16](week-16/README.md) | Dec 15 | Terraform: init/plan/apply/destroy, variables, data/output, VPC → EC2 web server | from video |

(Week dates 2–4 are computed from Sep 8 + 7 days each; fix them if the class skipped a week.)

**Numbering note (weeks 11–15):** folder numbers are one ahead of the professor's calendar. He calls Nov 17 week 11, Nov 24 week 12, Dec 1 week 13, Dec 8 week 14, Dec 15 week 15. `week-12` holds the **first half of Nov 17** (it comes before `week-11` in class order). Each page's header gives the real date.

## Extras
- [Glossary](glossary.md): every term in one table, updated each week.

## Folder layout
```
aws/
├── README.md            ← this index
├── glossary.md          ← all terms in one place
└── week-NN/
    ├── README.md        ← the write-up
    └── images/          ← that week's screenshots
```

## Conventions
- Class names: `testvpc`, `testvpc-public` (10.0.0.0/24), `testvpc-private` (10.0.1.0/24), `igw_testvpc`, `NATGW_testvpc`, `rt-testvpc-public/private`, instances `web`, `db`, `web2`, key `key1.pem`, SG `igw_allow_ssh_icmp_http`.
- Ubuntu uses `apt`, login user `ubuntu`.
- "Notes" = HackMD (Amazon Linux, 192.168.x.x). "Class" = Ubuntu, 10.0.0.0/16.

## Weekly routine
After each class, tell Claude the week is done, send the screenshots, and say what the professor changed from the notes. A new `week-NN/` folder is added and the index updated.

## Always-delete checklist (to avoid bills)
NAT Gateway, Elastic IPs, RDS, extra EC2s, AMIs + snapshots, unused IGW.
