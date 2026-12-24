# Week 2 — Billing alerts, notifications, and SSH from your own computer

**Source and detailed information:** 

Chinese ver. https://hackmd.io/@jenny126/AWS/%2FLVFzx0-2SLWq5UkuYDS4Ew

English ver. https://github.com/z22756392z/AWS_Note/blob/main/AWS_week2.md

---

## 1. Why this week matters: you pay for what you forget

AWS bills by usage. Most mistakes in this course are not technical, they are *forgotten resources*. A few examples you will meet later:

| Resource | How it bills | Typical trap |
|---|---|---|
| EC2 instance | per second/hour while running | left running overnight |
| NAT Gateway (W5) | per hour + per GB | created for a lab, never deleted |
| Elastic / public IPv4 address | per hour | allocated but unused |
| RDS database (W6) | per hour | "just a test DB" left alive |
| EBS snapshots / AMIs | per GB-month | kept after the lab |

A **billing alarm** emails you when your estimated charges pass a number you choose. It is a safety net, not a replacement for cleaning up.

---

## 2. Vocabulary

| Term | Meaning |
|---|---|
| **SNS (Simple Notification Service)** | A messaging service using **publish/subscribe**: someone *publishes* a message to a **topic**; everyone *subscribed* receives it (email, SMS, other AWS services). |
| **Topic** | A named channel (e.g. `BillSNS`). |
| **Subscription** | "Send this topic's messages to this address." Email subscriptions must be **confirmed** by clicking a link, otherwise nothing is delivered. |
| **CloudWatch** | AWS's monitoring service: collects **metrics** (numbers over time) and can raise **alarms**. |
| **Metric** | A measured value, e.g. *Total Estimated Charge (USD)* or *CPU utilization*. |
| **Alarm** | A rule on a metric: "if it goes above X, do Y". States: `OK`, `ALARM`, `INSUFFICIENT_DATA`. |
| **SSH** | Secure Shell: an encrypted remote terminal. |
| **SCP** | Secure Copy: file copy that uses SSH. |

How the two services work together:

```
Estimated charges (CloudWatch metric) ──> over threshold? ──> ALARM
                                                              │
                                      CloudWatch alarm action ▼
                                           SNS topic "BillSNS" ──> your email
```

---

## 3. Lab 1 — SNS topic (the "mail sender")
1. **SNS → Topics → Create topic** → type **Standard**, name `BillSNS`.
   *Standard vs FIFO:* Standard = high throughput, order not guaranteed (fine for emails); FIFO = strict order, for queues.
2. **Create subscription** → protocol **Email** → your address → open the confirmation email and confirm. Status moves *Pending confirmation → Confirmed*.
3. **Publish message** (subject `TestBillSNS`, any body) and check your inbox. This test proves the pipeline works before you rely on it.

## 4. Lab 2 — CloudWatch billing alarm
- **CloudWatch → Alarms → Billing → Create alarm** → metric **Billing → Total Estimated Charge (USD)** → pick a threshold (for a student lab, a few dollars) → notification: send to `BillSNS` → name it → create.
- Billing metrics exist **only in `us-east-1`**, so make sure that region is selected, otherwise the metric is missing.
- You may need to enable "Receive Billing Alerts" in the billing preferences first.

---

## 5. Lab 3 — SSH and SCP from your own machine

```bash
chmod 400 key1.pem
ssh -i key1.pem ec2-user@<WEB_PUBLIC_IP>
scp -i key1.pem <local-file> ec2-user@<WEB_PUBLIC_IP>:/tmp
```
Line by line:

- **`chmod 400 key1.pem`** — permission 400 means "owner can read, nobody else can do anything". SSH **refuses** a private key that other users could read (`UNPROTECTED PRIVATE KEY FILE`), because a readable private key is no longer private.
- **`ssh -i key1.pem user@ip`** — `-i` = identity file (your private key); `user` is the account name that exists on the server (see below); `ip` = the instance's public address.
- **`scp -i key1.pem file user@ip:/tmp`** — same login rules; the part after `:` is the destination path *on the server*. Use `-r` to copy folders.

### Which username? Depends on the OS image (AMI)
| AMI | Default user |
|---|---|
| Amazon Linux | `ec2-user` |
| Ubuntu (**your class**) | `ubuntu` |
| Debian | `admin` |

So the command is `ssh -i key1.pem ubuntu@<WEB_PUBLIC_IP>`.

### Direction matters
`scp` copies *from the machine you run it on*. If you run `scp -i ./key1.pem ./key1.pem …` on the server, there is no `key1.pem` there → `No such file or directory`. Run it on the laptop that holds the file.

### Common SSH failures and what they mean
| What you see | Meaning |
|---|---|
| `Connection timed out` | Network/firewall: SG has no port 22, wrong IP, or no public IP. |
| `Connection refused` | Reached the machine but nothing is listening (service not running, or instance still booting). |
| `Permission denied (publickey)` | Wrong user name or wrong key file. |
| `UNPROTECTED PRIVATE KEY FILE` | Run `chmod 400`. |

---

## 6. Exam-style recap
- SNS = publish/subscribe notifications; CloudWatch = metrics + alarms.
- Billing metric lives only in `us-east-1`.
- `chmod 400` because SSH rejects keys readable by others.
- Timeout → firewall/network; Refused → no service listening; Permission denied → credentials.

## 7. Testing
**My budget spend**
![](images/budget.png)

**Connecting to server via ssh cloud console**
![](images/ssh-server.png)

**Pinging ip address**
![](images/ssh2.png)

**Hello Test!**

![](images/htm.png)
