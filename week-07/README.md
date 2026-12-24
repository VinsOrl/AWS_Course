# Week 7 — New account with a zero-spend budget, scalability and Auto Scaling

> **Week of Oct 20, 2026.** Topics: (1) closing the old AWS account and starting a new one with a **zero-spend budget**, (2) **scalability**: vertical vs horizontal, (3) **Auto Scaling Group (ASG)** concepts and lab.
> Status: concepts verified in class. The ASG lab was run by the professor (us-east-2) and repeated by me in my own region (ap-southeast-2, Sydney).

---

## 1. Closing the old account (the professor's demo)

The professor **closed his own AWS account live** to show what happens. I only watched; **my own account is still open.**

What the demo showed:
- Closing is done from the root user: Account menu → **Account** → **Close account**.
- It takes effect **immediately**: AWS sends a "your account has been closed" e-mail, and signing in as root **fails straight away** (see screenshots).
- AWS keeps the closed account for a period (about **90 days**) during which it can be reopened; resources are gone, and a **final bill** for usage up to the closing moment can still arrive.
- Whether the same e-mail can be reused for a new account is not certain, so use a **different e-mail** for the new account.

![Account closed e-mail](images/w7-account-closed.png)
![Root login fails after closing](images/w7-old-account-login-fails.png)

**Safe order if I do this myself:**
1. Create the **new** account (different e-mail) and set its zero-spend budget.
2. Clean up the old account: terminate EC2, delete NAT gateway, release Elastic IPs, delete RDS, AMIs and snapshots, **in every region**.
3. Only then close the old account.

---

## 2. Zero-spend budget (new account first step)

**Meaning:** a budget that alerts me as soon as **actual spend exceeds about 0.01 USD**. With a free-tier account that should be 0, so any alert means "something is billing".

**Steps:** Billing and Cost Management → **Budgets** → **Create budget** → use a template → **Zero spend budget** → enter my e-mail → Create.

| | AWS Budgets (zero spend) | CloudWatch billing alarm (Week 2) |
|---|---|---|
| Triggers at | about 0.01 USD | a number I choose |
| Setup | one template, no SNS | SNS topic + alarm, us-east-1 only |
| Stops services? | **No, alerts only** | **No, alerts only** |

Both only **warn**. Nothing is shut down automatically; I must delete resources myself.

## 3. Sign-up details the professor gave
- Sign-up entry: `https://signin.aws.amazon.com/signup?request_type=builderId`. Use the same address to sign in later (typing a registered e-mail says the account already exists; choose it and sign in).
- Profile fields mentioned: Department of Computer Science and Information Engineering, National Quemoy University, and an **Educations** section. Use my **own real details**.
- **Check on screen:** an *AWS Builder ID* (personal learning profile) is not the same as a full *AWS account* (console, EC2, billing, root user). Confirm I end up in the **AWS Management Console**.

## 4. Why account handling matters
- The **account owns the bill**; every forgotten resource keeps charging.
- **Regions are separate:** an instance left running in another region is invisible in the current region's console but still bills.
- Use accurate details: fabricated information breaks the AWS Customer Agreement and can get the account suspended.

## 5. The Medium article the professor shared
Link: `https://medium.com/@jincoco/how2free-解除綁定aws信用卡收費-ca2489829a5c` (May 2023, Traditional Chinese; screens may have changed).
- **Story:** a student was charged because **two EC2 instances stayed running in two regions** (North America and Sydney), then wanted to remove the card.
- **Lessons:** free tier is limited (about 750 hours/month total for 12 months); two instances use it twice as fast; check **every region** (Billing → Bills → by Region/Service); budget + alarm would have warned early.
- **Left out on purpose:** the article's trick of typing a made-up card number into AWS. That violates the AWS Customer Agreement and can get the account suspended. Safer: delete resources in all regions, keep the budget on, use a virtual/low-limit card from my own bank, and close the account when the course ends.

---

## 6. Scalability: vertical vs horizontal

**Scalability** = the system can handle more load. **Elasticity** = it also adds and removes capacity **automatically** as load changes (so I only pay for what is needed).

| | Vertical (scale up) | Horizontal (scale out) |
|---|---|---|
| What | Bigger server (`t3.micro` → `t3.large`) | More servers of the same size |
| Limit | Biggest instance type is a ceiling | Almost unlimited |
| Downtime | Usually needs stop/start | None, add servers while running |
| Failure | One server = **single point of failure** | Others keep serving |
| Needs | Nothing special | **Stateless** servers + **shared database** (RDS) + a load balancer |

**Stateless** means a web server keeps no important data on its own disk: users, sessions and files live in a shared place (RDS, S3). Then any server can answer any request, and servers can be created or deleted freely. This is why Week 6 put the database in RDS.

## 7. Auto Scaling Group (ASG) concepts

An **ASG** keeps the right number of EC2 instances running, built from a **launch template**.

- **Launch template:** the recipe for a new instance: AMI, instance type, key pair, security group, **user data**. Templates have **versions**; the ASG uses a chosen version (or "Default"/"Latest"). **User data runs only once, at first boot**, so changing it affects only **new** instances.
- **Group size:** **min** (never fewer), **desired** (what it tries to keep now), **max** (never more).
- **Multi-AZ:** pick several subnets in different AZs; the ASG spreads instances across them.
- **Health checks:** if an instance is unhealthy/terminated, the ASG **replaces it** (**self-healing**).
- **Scaling policies:** *target tracking* (keep a metric such as average CPU near 50%), *step*, *scheduled*, *predictive*.
- **Instance refresh:** gradually replaces all instances so they use a new launch template version (see Week 8 for the lab).

## 8. ASG lab (professor in us-east-2, me in ap-southeast-2)

### 8.1 Launch template and user data (Ubuntu)
```bash
#!/bin/bash
# install httpd (Linux 2 version)
apt update -y
apt install -y apache2
systemctl start apache2
systemctl enable apache2
echo "<h1>Hello World from $(hostname -f)</h1>" > /var/www/html/index.html
```
Meaning: install Apache, start it now, enable it at boot, and write a page that shows **which server answered** (`hostname -f` = its private DNS name). Different servers show different names, which proves several servers exist.

### 8.2 ASG wizard
1. Name + launch template (version).
2. Network: VPC (class/default) and subnets in several AZs.
3. **Step 3 (integrations): No load balancer, no VPC Lattice, no zonal shift** for now (the load balancer comes in Week 8).
4. Group size: desired **2**, min **2**, max **4**; scaling policy none/target tracking.
5. Review → Create.

![Wizard step 3](images/w7-asg-wizard-step3.png)

### 8.3 Reading the console
- **Activity** tab shows "Launching a new EC2 instance" entries with their reasons.
- **Instance management** shows lifecycle (Pending → InService) and health.

![ASG updating capacity](images/w7-asg-updating-capacity.png)

### 8.4 What went wrong: free-tier failure
Launch failed with `InvalidParameterCombination ... not eligible for Free Tier`.
**Why:** the template used an instance type that the free plan does not allow.
**Fix:** create a **new launch template version** with a free-tier type (`t3.micro`), set the ASG to use it, and the ASG retried.

![Free tier failure](images/w7-asg-failed-free-tier.png)

### 8.5 Self-healing
When an instance was marked **unhealthy** (or terminated by hand), the ASG launched a replacement to get back to the desired count.

![Unhealthy instance](images/w7-asg-health-unhealthy.png)
![Self healing](images/w7-asg-self-healing.png)

### 8.6 CPU stress test
On an instance: `sudo apt update`, `sudo apt install -y stress-ng`, `stress-ng --cpu 4 --timeout 600s`. This burns CPU so the average CPU metric rises and a target-tracking policy could add instances.
Note: `t3` is **burstable** (CPU credits), so heavy tests can cost credits/money; keep tests short and delete afterwards.

![stress-ng in class](images/w7-stress-ng-class.png)
![CPU graph](images/w7-asg-cpu-graph.png)

### 8.7 My own lab in Sydney
- Two instances **Running**, the Hello World page works on each.
- My stress test ran only 6.75 s, too short to move the CPU graph (the metric is averaged over minutes).

![My two instances](images/w7-sydney-two-instances.png)
![Hello page](images/w7-hello-world-page.png)
![My stress-ng](images/w7-stress-ng-own.png)

### 8.8 Cleanup
**Delete the ASG first** (otherwise it recreates instances), then the launch template, then check the **region** for leftovers.

## 9. Safety checklist
1. Zero-spend budget active in the new account.
2. At the end of each lab: delete ASG, terminate EC2, delete NAT gateway + release EIP, delete RDS, deregister AMIs + delete snapshots.
3. Check all regions once a week.

## 10. Exam recap
- Vertical = bigger server; horizontal = more servers.
- Horizontal scaling needs stateless servers and a shared database.
- ASG = launch template + min/desired/max + scaling policy; replaces unhealthy instances.
- User data runs once at first boot.
- Budgets and alarms only alert; they do not stop spending.

## 11. Still to fill in
- Which scaling policy the professor configured, and whether a scale-out actually happened (not confirmed).
