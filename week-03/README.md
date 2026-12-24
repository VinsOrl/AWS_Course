# Week 3 — AWS networking theory, your own VPC, and a public web server

**Source and detailed information:** 

Chinese ver. https://hackmd.io/@jenny126/AWS/%2Fhf1UK-SvRdSsTpuYap5dlA

English ver. https://github.com/z22756392z/AWS_Note/blob/main/AWS_week3.md

---

## 1. Why networking is the heart of AWS

A server is useless if you cannot decide **who can reach it** and **what it can reach**. A VPC lets you design your own network, the same way a company designs its office network: some machines face the public (web servers), others are hidden (databases).

## 2. Geography: Region and Availability Zone

| Term | Meaning | Why it exists |
|---|---|---|
| **Region** | A geographic area, e.g. `us-east-1`. Regions are independent. | Latency (be close to users) and legal/data-location rules. |
| **Availability Zone (AZ)** | One or more physically separate data centers inside a region (`us-east-1a`, `1b`, `1c`). | A fire or power failure in one AZ does not take down the others. |

**Scope of services (exam favourite):** EC2, VPC, subnets = *regional/zonal*. **IAM and S3 bucket names = global** (an S3 bucket's data still lives in one region).

## 3. The VPC and its parts

**VPC (Virtual Private Cloud)** = your own isolated virtual network in a region. You choose its IP range.

### 3.1 IP ranges and CIDR (read this slowly, it explains `/16` and `/24`)
`10.0.0.0/16` means: "the first 16 bits of the address are fixed (`10.0`), the remaining 16 bits are free."

| CIDR | Fixed bits | Free bits | Number of addresses |
|---|---|---|---|
| `/16` | 16 | 16 | 65,536 |
| `/24` | 24 | 8 | 256 |

So the VPC `10.0.0.0/16` contains addresses `10.0.0.0 – 10.0.255.255`, and each `/24` subnet is a 256-address slice: `10.0.0.0/24` (public) and `10.0.1.0/24` (private) fit inside it without overlapping.
**AWS reserves 5 addresses in every subnet** (network address, VPC router, DNS, one for future use, broadcast), so a `/24` gives **251** usable.
Private ranges you can use (RFC 1918): `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`. The *default VPC* in each region uses `172.31.0.0/16` (this matters in Week 6).

### 3.2 Subnet
A **subnet** is a slice of the VPC placed in **one AZ**. Spread subnets across AZs to spread risk. Subnets are not public or private by name; they become so by routing (next).

### 3.3 Internet Gateway (IGW)
The door between your VPC and the internet. It must be **created and then attached to the VPC** (two separate actions, a commonly forgotten step). It also performs the one-to-one translation between an instance's private IP and its public IP.

### 3.4 Route table
A list of rules: "traffic going to *this destination range* → send to *this target*." Examples:

| Destination | Target | Meaning |
|---|---|---|
| `10.0.0.0/16` | `local` | Anything inside the VPC stays inside (always present, cannot be deleted). |
| `0.0.0.0/0` | `igw-…` | Everything else → internet gateway. |

The **most specific matching route wins** (longest prefix). `0.0.0.0/0` is the "default route", it matches everything that no other rule matches.

**Subnet association:** a route table only controls the subnets associated with it. A subnet with no explicit association silently uses the VPC's **main route table**. (This is exactly what bit you in Week 5.)

### 3.5 What makes a subnet public?
> **A subnet is public if its route table has `0.0.0.0/0 → Internet Gateway`.** A subnet is private if it does not. An instance also needs a **public IP** to actually be reachable.

### 3.6 NAT Gateway (preview, built in Week 5)
Lets a *private* instance start outbound connections (e.g. download updates) while the internet cannot start connections *in*. It sits in a **public** subnet.

---

## 4. Security Group vs Network ACL (classic exam question)

| | **Security Group** | **Network ACL (NACL)** |
|---|---|---|
| Attached to | An instance (its network interface) | A whole subnet |
| Rules | **Allow only** | Allow **and Deny** |
| State | **Stateful**: if a request is allowed in, the reply is automatically allowed out | **Stateless**: inbound and outbound are judged separately; you must allow the return traffic yourself (ephemeral ports 1024–65535) |
| Default | Inbound denied, outbound allowed | Default NACL allows everything |
| Evaluation | All rules are checked together | Rules checked in number order, first match wins |

Think of the NACL as the building's gate (applies to everyone inside) and the SG as the lock on each room.

## 5. Storage and helper concepts (theory this week)
| Term | Meaning | Key point |
|---|---|---|
| **EBS** (Elastic Block Store) | A network-attached disk for one EC2 | Persists independently, tied to one AZ, supports **snapshots** (incremental backups). |
| **Instance Store** | Disk physically inside the host | Very fast but **data is lost** when the instance stops/terminates. |
| **ENI** (Elastic Network Interface) | A virtual network card (holds IPs, SGs, MAC) | Can be moved between instances. |
| **ELB** | Load balancer: spreads traffic over several servers | Detailed in later weeks. |
| **ASG** | Auto Scaling Group: adds/removes servers automatically | Detailed in later weeks. |

---

## 6. Lab — build the VPC (your class names)

| Item | Value |
|---|---|
| VPC | `testvpc`, `10.0.0.0/16` |
| Public subnet | `testvpc-public`, `10.0.0.0/24` |
| Private subnet | `testvpc-private`, `10.0.1.0/24` |
| Internet gateway | `igw_testvpc` |
| Public route table | `rt-testvpc-public` |

Steps and the reason for each:
1. **Create VPC** ("VPC only") — gives you the address space.
2. **Create two subnets** inside it — carve the space and pick an AZ for each.
3. **Create the IGW**, then **Actions → Attach to VPC** — until attached, the VPC has no door.
4. **Edit routes** on the public route table: add `0.0.0.0/0 → igw_testvpc` — gives the subnet a path to the internet.
5. **Subnet associations → tick `testvpc-public`** — tells AWS which subnet uses this table.
6. Enable **auto-assign public IPv4** on the public subnet (or per instance at launch) — otherwise instances have no public address.

Result: `testvpc-public` is public (route + IGW); `testvpc-private` has only the `local` route, so it is isolated.

## 7. Lab — web server in the public subnet

Launch an EC2 in `testvpc-public` with public IP enabled and a security group allowing **SSH (22), HTTP (80), ICMP** (class name `igw_allow_ssh_icmp_http`). In **Advanced details → User data** (runs once, at first boot, as root):

Amazon Linux :
```bash
#!/bin/bash
yum update -y
yum install -y httpd.x86_64
systemctl start httpd.service
systemctl enable httpd.service
echo "Hello World from $(hostname -f)" > /var/www/html/index.html
```
Ubuntu :
```bash
#!/bin/bash
apt update -y
apt install -y apache2
echo "Hello World from $(hostname -f)" > /var/www/html/index.html
```

What each line does:
- `yum`/`apt` = the package manager (Amazon Linux/Ubuntu). `httpd`/`apache2` is the same software (the Apache web server) with different package names.
- `systemctl start` runs it now; `enable` makes it start automatically after a reboot.
- `/var/www/html` is Apache's default web root, the folder it serves. `index.html` is the page shown at `/`.
- `$(hostname -f)` is replaced by the server's own name, which shows **which server answered**. This is how you later prove load balancing works.

Open `http://<WEB_PUBLIC_IP>` (type `http://` explicitly: browsers try `https://` first; the server only listens on port 80 so it looks "broken").

### Putting your own pages on the server
```bash
sudo echo "hi" > hi.htm              # FAILS: sudo applies to echo, but the > redirect is done by YOUR shell
sudo bash -c 'echo "hi" > hi.htm'    # works: the whole line, redirect included, runs as root
```
Copy a file from your PC (run on the PC): `scp -i key1.pem apple.htm ubuntu@<WEB_PUBLIC_IP>:/tmp`, then on the server `sudo mv /tmp/apple.htm /var/www/html/` (the web folder is owned by root, so you cannot scp straight into it).

---

## 8. What went wrong in your case (and why)
| Symptom | Real cause | Fix |
|---|---|---|
| Browser hangs on the public IP | Security group had no inbound HTTP 80 → packets silently dropped (timeout) | Add HTTP 80 |
| Still hangs with port 80 open | Apache not installed/running | `sudo apt install apache2`; `systemctl status apache2` |
| Page works with `http://` only | Port 443 isn't open/served | Expected |

## 9. Exam-style recap
- What makes a subnet public? → Route `0.0.0.0/0 → IGW` (+ a public IP on the instance).
- SG = stateful, instance level, allow only. NACL = stateless, subnet level, allow + deny.
- IGW must be attached to the VPC.
- Instance store loses data on stop; EBS persists.
- AWS reserves 5 IPs per subnet.
---
## 11 VPC Resource Map
![](images/vpc-resource-map.png) The VPC **Resource map** view: one picture of VPC, subnets, route tables, gateways.

Think of the VPC as a **gated office campus** that you rent inside AWS's huge data centers. Nobody gets in or out unless you've set up a door, a map, and a guard for it.

## The big picture

The **VPC** (the big outer box) is your own private network. Its range, `10.0.0.0/16`, gives you about 65,000 private addresses to hand out. The IPv6 range `2001:db8:1234:1a00::/56` is the same idea on the newer addressing system.

Inside the campus are two buildings, **Subnet 1** and **Subnet 2**. Each is a smaller slice of the VPC's address space:

- Subnet 1 is `10.0.0.0/24`, so 256 addresses (AWS reserves 5 of them).
- Subnet 2 is `10.0.1.0/24`, the next block over.
- Each subnet also gets its own IPv6 slice (`...1a00::/64` and `...1a02::/64`).

Each subnet lives in one Availability Zone. Spreading subnets across zones is how you survive a data center having a bad day.

## The doors to the outside (top of the diagram)

**Internet gateway (IGW)** is the front door to the public internet. Having one isn't enough, though. A subnet only counts as "public" if its route table sends internet-bound traffic to the IGW, and the instance has a public address.

**Virtual private gateway (VGW)** is the private tunnel to somewhere else, usually your company's office network or home lab, over a VPN or Direct Connect. The traffic never touches the open internet.

## The traffic director

**Router** is the campus receptionist. You can't configure it directly. It just reads the **route tables** and sends each packet where they say.

**Route table** is the receptionist's set of directions. Every route table automatically has a "local" rule meaning that anything for `10.0.0.0/16` stays inside the VPC. You add the rest yourself:

- `0.0.0.0/0 → Internet gateway` for internet access
- `192.168.0.0/16 → Virtual private gateway` for the office network, for example

In the diagram each subnet has its own route table, so the two subnets can behave differently. One could face the internet while the other only talks to the office through the VPN.

## The two layers of security

**Network ACL (NACL)** is the guard at the **subnet's front door**. It checks everyone entering or leaving the whole building. It's *stateless*, meaning it has no memory of who it let in, so you must write rules for the incoming request and for the reply. It supports both allow and deny rules, and it reads them in numbered order and stops at the first match.

**Security group (SG)**, the little lock icon, is the guard at **each instance's own door**. It's *stateful*: if it let a request in, the reply goes out automatically. It only has allow rules, because anything not allowed is blocked, and it checks all rules together instead of in order.

| | Network ACL | Security group |
|---|---|---|
| Protects | A whole subnet | Individual instances |
| Memory | Stateless | Stateful |
| Rule types | Allow and deny | Allow only |
| Evaluation | In numbered order | All rules together |

Note how the diagram shows security groups. Subnet 1 has **one** SG shared by both instances. Subnet 2 has **two** SGs, one per instance. SGs aren't tied to subnets. You can share one across many instances or give each its own, and that flexibility is the point.

## The workers

**Instances** are your EC2 servers, where your actual app or database runs.

## Following one request through

Say someone on the internet visits a website on an instance in Subnet 1:

1. The request arrives at the **Internet gateway**.
2. The **router** checks the **route table** and sends it toward Subnet 1.
3. The **NACL** checks whether that kind of traffic may enter the subnet.
4. The **security group** checks whether that instance accepts it, for example port 80.
5. The **instance** answers, and the reply travels back along the same path. That's why every arrow in the diagram points both ways.

If any layer says no, the packet is dropped. That's called defense in depth: even if you misconfigure one guard, the other can still protect you.

## Mistakes people make with this

- **"My instance has a public IP but I can't reach it."** Check three things: the route table has a route to the IGW, the NACL allows the traffic in *and* the replies out, and the SG allows the port.
- **Forgetting that NACLs are stateless.** You have to allow the return traffic yourself (usually ephemeral ports 1024–65535).
- **Mixing up the two guards.** "Subnet level and stateless" versus "instance level and stateful" is a favorite exam question.
---

## 10. Testing
Subnet setting
  ![](images/subnet-setting.png)

Hello World test Apache2
  ![](images/hello-world-test.png)

Hello World via Public Ip address
  ![](images/hello-public.jpeg)