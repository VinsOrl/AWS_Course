# Week 8 — Load balancer, target groups and ASG binding (in progress)

> **Week of Oct 27, 2026.** Agenda from the professor: (1) **Load Balancer → Target Group**, (2) **binding the Auto Scaling Group to the Target Group**, (3) how to get a **free domain/certificate so the site can use HTTPS** (to be taught). Sections marked *to fill in* will be completed after class.

## 1. Concepts

**Load balancer (ALB):** one public address that spreads incoming requests over several servers. Users never talk to a server directly, so a server can fail or be replaced without the site going down.

**Target group:** the list of servers (targets) the load balancer sends traffic to, plus the **health check** (path, e.g. `/`, and how often). Only **healthy** targets get requests.

**Listener:** the rule on the load balancer, "port 80 (later 443) → forward to this target group".

**ASG bound to a target group:** the ASG registers each new instance in the target group automatically and removes terminated ones. Then scaling out/in needs no manual work. With health check type **ELB**, the ASG also replaces instances that the load balancer finds unhealthy.

**Flow:** user → ALB (listener) → target group (healthy targets) → one of the ASG instances.

### Target group stickiness (load balancer setting)
By default each request may go to a **different** server. **Stickiness** (session affinity) makes the load balancer send the **same user to the same server** for a set time.
- How: the ALB sets a **cookie** (load-balancer generated `AWSALB`, or an application cookie); the browser sends it back and the ALB routes by it.
- Where: Target group → Attributes → **Turn on stickiness**, choose type and **duration** (1 second to 7 days).
- Use when: the app keeps session data **in the server's memory**.
- Downsides: load can become uneven, and if that server dies or is scaled in, the user loses the session.
- Better design (Week 7): keep servers **stateless** and store sessions in a shared place (RDS/ElastiCache), then stickiness is not needed.
- Observation: with stickiness on, refreshing the page keeps showing the **same** `Hello World from ip-...`; with it off, the name alternates.

## 2. Lab: change the page and roll it out with Instance refresh (done)

Goal: change the Hello World text to start with **NQU** on all ASG servers.

1. EC2 → **Launch templates** → select the template → **Actions → Modify template (Create new version)**. In **Advanced details → User data** change the echo line to:
   `echo "<h1>NQU Hello World from $(hostname -f)</h1>" > /var/www/html/index.html`
2. **Actions → Set default version** to the new version (the ASG uses "Default").
3. EC2 → Auto Scaling groups → my group → **Instance refresh** tab → **Start instance refresh**: minimum healthy percentage (class: **90%**, an earlier try used 50%), instance warmup about **120 s**, strategy **Rolling**.
4. The ASG replaces instances in batches (old ones terminated, new ones built from the new version because **user data only runs on a new instance**).
5. Open a server address: it shows `Hello World NQU ip-...` (the text order depends on the echo line you wrote).

Why a refresh is needed: editing the template never changes running servers; only new ones use the new version.

![Instance refresh tab](images/w8-instance-refresh-tab.png)
![NQU page](images/w8-nqu-hello-page.png)

### 2.1 Report: how the refresh went (my Sydney lab)
- **Instance management:** 4 instances listed during the refresh. Two old ones are **Terminating**, two are **InService**, all from `template_new`. The ASG temporarily runs old and new side by side so the site never goes fully down.
- **Instance refresh tab:** status **In progress, 25%, "2 instances left to update"**. Settings: Rolling strategy, minimum healthy **90%**, warmup **120 seconds**, auto rollback disabled, skip matching enabled (skips instances that already match the new template).
- **Activity:** "Waiting for instances to warm up": the ASG waits the warmup time before counting a new instance as ready.
- **Why 90% min healthy matters:** the ASG launches replacements first and removes old ones only after the new ones are ready, so the page stays up.

![Instance management during refresh](images/w8-asg-instance-management.png)
![Instance refresh progress](images/w8-instance-refresh-progress.png)
![Refresh activity](images/w8-instance-refresh-activity.png)

## 3. Lab: Application Load Balancer `lb-new` (done, via the professor's steps)
- **Type:** Application Load Balancer, **internet-facing**, IPv4, status **Active** (account id, DNS name and ARN blurred).
- **Network:** class VPC with subnets in two AZs at first. An ALB needs at least two AZs.
- **Listener:** **HTTP:80 → forward to target group `tg-default-demo` (100%)**, stickiness **Off**.
- **ASG binding:** ASG `asg_new` → Integrations → Load balancing → Load balancer target groups = `tg-default-demo` (EC2 → Auto Scaling groups → group → Integrations → Edit). New instances now register in the target group automatically.

![Load balancer details](images/w8-lb-details.png)
![Listener and rules](images/w8-lb-listener.png)

### Problem: one target was "Unused" (and the fix)
- **Symptom:** Target group → Targets showed one instance **Healthy** and the other **Unused**: "Target is in an Availability Zone that is not enabled for the load balancer".
- **Why:** `lb-new` covered only 2 AZs, but the ASG put the second server in a third AZ. The ALB cannot send traffic to a zone it does not cover.
- **Fix:** EC2 → Load Balancers → `lb-new` → **Network mapping → Edit subnets** → tick the missing AZ and its subnet → Save. After 1-2 minutes the target became **Healthy**.
- **Rule:** enable the load balancer in **every AZ the ASG uses**.

### Proof that the load balancer works
Opening the ALB's **DNS name** (`http://lb-new-....elb.amazonaws.com`, blurred) and refreshing: the page alternates between `ip-172-31-9-23` and `ip-172-31-26-117`, so requests are spread over both ASG instances. (Testing with a server's IP only proves that one server works.)

![Alternating servers](images/w8-lb-alternating.png)
![It works](images/w8-lb-works.png)

### Chain now complete
user → ALB `lb-new` (listener HTTP:80) → target group `tg-default-demo` → ASG `asg_new` → 2 instances.

## 4. Free account/certificate and HTTPS (to fill in after class)
- How the professor gets a free domain/certificate and enables HTTPS (listener 443).

## 5. Exam recap (draft)
- ALB distributes traffic to a target group; unhealthy targets receive nothing.
- ASG attached to a target group registers/deregisters instances automatically.
- Stickiness = same client, same target (cookie); avoid by keeping servers stateless.
- Instance refresh rolls a new launch template version out to existing instances.
