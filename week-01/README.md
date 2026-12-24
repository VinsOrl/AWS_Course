# Week 1 — Cloud basics and your first EC2 server

**Source and detailed information:** 

Chinese ver. https://hackmd.io/@jenny126/AWS/%2FfqyJNaucT4-cBPQp0E_2rg

English ver. https://github.com/z22756392z/AWS_Note/blob/main/AWS_week1.md

---

## 1. The big picture: what "cloud" actually means

Before cloud, a company that wanted a website bought physical servers, put them in a room, paid for electricity, cooling, and staff, and had to guess how much capacity it would need in advance. Buy too little and the site crashes on a busy day; buy too much and money sits idle.

**Cloud computing** means renting computing resources (computers, disks, networks) over the internet from a provider like AWS, **on demand**, and **paying only for what you use**. Three ideas matter for the whole course:

| Idea | Meaning | Where you will see it |
|---|---|---|
| **On-demand** | You create a server in minutes, not weeks | Launching EC2 |
| **Pay-as-you-go** | Billed by time/amount used, so a forgotten resource keeps costing money | Billing alarms (W2), NAT/RDS cleanup |
| **Elastic** | Capacity grows and shrinks with load | Auto Scaling |

### The three pillars (the course is built on these)
| Pillar | AWS service | What it is, in plain words |
|---|---|---|
| **Compute** | **EC2** (Elastic Compute Cloud) | A rented virtual computer (a "server"). |
| **Storage** | **S3** (Simple Storage Service) | An unlimited online file store: backups, data, static websites. |
| **Network** | **VPC** (Virtual Private Cloud) | Your own private network inside AWS, where you decide what is public and what is hidden. |

Everything later in the course (RDS, Load Balancer, Lambda…) is built by combining these three.

### Other concepts introduced
- **Auto Scaling**: add servers automatically when load rises, remove them when it drops, so you do not pay for idle machines.
- **Serverless**: you give AWS your code or data and AWS handles servers, scaling and patching. (Properly covered in Week 6.)
- **Infrastructure as configuration**: servers and networks can be described in JSON/YAML files (later: Terraform) instead of clicking in the console, which makes them repeatable.
- Cache/DB software mentioned in the notes: **Redis** and **Memcached** (in-memory caches that make websites faster).

---

## 2. Vocabulary for this week

| Term | Meaning | Why it matters |
|---|---|---|
| **Region** | A geographic area with several data centers (e.g. `us-east-1`, N. Virginia). | Almost every resource lives in ONE region. If you "lose" a server, check the region selector top-right first. |
| **Root user** | The account owner login (the email you registered). Full power over everything, including billing. | Used for the first login. In real life you would create restricted IAM users (later week). |
| **AMI** (Amazon Machine Image) | A template of an operating system (plus optional software) used to create a server. | Choosing "Amazon Linux" or "Ubuntu" at launch = choosing an AMI. |
| **Instance** | One running virtual server created from an AMI. | "EC2 instance" = "an EC2 server". |
| **Instance type** | The hardware size (CPU, RAM, network). | See table below. |
| **Key pair** | A matched pair of cryptographic keys for login. | You log in with a file, not a password. |
| **Security group (SG)** | A virtual firewall attached to the instance. | The #1 cause of "it times out". |
| **Public IP / Private IP** | Public = reachable from the internet; private = only inside the VPC. | You will use both all semester. |
| **User data** | A script you paste at launch; runs automatically on first boot. | Lets you install and configure software with no manual typing. |

### Reading an instance type name: `t2.micro`
- **Letter = family (purpose):** `t` burstable general purpose, `m` balanced (memory + CPU), `c` compute/CPU-optimized, `r` RAM-optimized.
- **Number = generation:** higher = newer hardware.
- **Suffix = size:** nano < micro < small < medium < large < xlarge… bigger = more CPU/RAM = more cost.
- **`t2.micro`** is the free-tier-eligible size the notes use. (Check your account's current free-tier rules; AWS updates them.)

---

## 3. Lab 1 — Launch an EC2 instance (every choice explained)

1. **EC2 → Instances → Launch instances**, give a **Name** (just a label tag).
2. **OS / AMI:** notes use *Amazon Linux 2023*, 64-bit x86. *(Your class later used Ubuntu — see Week 3. The differences are only package manager and login user.)*
3. **Instance type:** `t2.micro`.
4. **Key pair → Create new:** type **RSA**, format **`.pem`**.
   - *How it works:* AWS keeps the **public** half and installs it on the server. You keep the **private** half (the file you download). When you connect, your computer proves it owns the private key. AWS **cannot give you the file again**, so lose it and you lose SSH access.
   - Never share it or upload it to GitHub: anyone with the file can log in to your server.
5. **Network settings → Edit:**
   - *Auto-assign public IP = Enable*: without it the server has only a private IP and you cannot reach it from home.
   - *Create security group* with **SSH (22)** and **HTTP (80)** rules. Notes use a group named `sg_test`.
6. **Storage:** default (an EBS disk, explained in Week 3).
7. **Advanced details → User data (optional):** a script that runs once at first boot as root.

   ```
   #!/bin/bash
   # install httpd (Linux 2 version)
   apt update -y
   apt install -y apache2
   systemctl start apache2
   systemctl enable apache2
   echo "<h1>Hello World from $(hostname -f)</h1>" > /var/www/html/index.html
   ```
   ![](images/advanced-detail.png)
8. **Launch instance.**

### Why a security group blocks things by default
A security group is a whitelist: **everything inbound is denied until you add an allow rule**. Outbound is allowed by default. So a brand-new server cannot be pinged, browsed, or SSH'd unless you open the right port:

| Rule | Port / protocol | Used for |
|---|---|---|
| SSH | TCP 22 | Remote terminal login |
| HTTP | TCP 80 | Web pages |
| HTTPS | TCP 443 | Encrypted web pages |
| All ICMP – IPv4 | ICMP (no port) | `ping` |

---

## 4. Lab 2 — Connect and test

- Select the instance → **Connect → EC2 Instance Connect**: a shell opens in the browser, no key file needed.
- `ip a` (or `ifconfig`): shows the **private** IP only. Interesting detail: the public IP is *not configured on the server itself*. AWS performs a one-to-one translation between the public and private address at its network edge (the Internet Gateway, Week 3).
- `ping 8.8.8.8`: pings Google's DNS server. A reply proves the server has **outbound internet access**.
- To ping the server **from your own PC**: add an inbound **All ICMP – IPv4** rule, then `ping <PUBLIC_IP>`. Before the rule, requests simply time out. This is a perfect, simple demo of how security groups work.

---

## 5. Cleanup and cost

- **Stop** = shut down, keep the disk (you still pay a little for disk storage; a public IP may change on restart).
- **Terminate** = delete the instance (and by default its root disk). This is what you do at the end of a lab.
- Habit to build now: **before you close the laptop, check the EC2 list for anything still running.**

---

## 6. Exam-style recap
- Compute = EC2, Storage = S3, Network = VPC.
- Why can't I ping my instance? → ICMP not allowed in the security group.
- Why does SSH need a `.pem` file? → public/private key authentication; AWS stores only the public half.
- `t2.micro`: t = family, 2 = generation, micro = size.
- Stop vs Terminate: stop pauses, terminate destroys.

---
![](images/w1-security-group-rules.png) The launch page's network section or the SG inbound rules (nothing sensitive).

![](images/w1-ec2-running.png)

Instance list showing *Running*.