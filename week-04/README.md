# Week 4 — EBS storage, Elastic IP, a private database server, and the jump host

**Source and detailed information:** 

Chinese ver. https://hackmd.io/@jenny126/AWS/%2F-6TiN7OGRgytsg5Qjf-ihA

English ver. https://github.com/z22756392z/AWS_Note/blob/main/AWS_week4.md

---

## 1. Idea of the week: not everything should face the internet

A web server must be reachable. A **database** should not be: it holds your data, so the safest design is to give it **no public address at all** and let only the web server talk to it. This is the classic **two-tier architecture**:

```
Internet ──► [ web server ]  (public subnet, public IP)
                  │  private network only
                  ▼
             [ database ]    (private subnet, NO public IP)
```
If an attacker cannot route to the database, they cannot attack it directly. They would have to break into the web server first.

## 2. Vocabulary

| Term | Meaning | Key point |
|---|---|---|
| **Private subnet / private instance** | A subnet with no route to the IGW; an instance with no public IP. | Only reachable from inside the VPC. |
| **Elastic IP (EIP)** | A static public IPv4 address you own until you release it. | A normal public IP **changes** when you stop/start; an EIP stays. Costs money when unattached (and AWS now also charges for public IPv4 addresses in general, so release what you do not use). |
| **Bastion / jump host** | A public server you log in to first, then hop from it to private servers. | The only controlled "front door" into the private network. |
| **Port 3306** | The standard MySQL/MariaDB port. | Must be allowed in the DB's security group, from the web server only (ideally). |
| **MariaDB** | Open-source database, a fork of MySQL; compatible with MySQL clients. | Used for both the self-managed DB (W5) and RDS (W6). |

## 3. Lab 1 — subnet setting: auto-assign public IP
VPC → Subnets → select the public subnet → **Actions → Edit subnet settings → enable auto-assign public IPv4**.
Meaning: every instance launched in that subnet gets a public IP automatically, instead of you ticking it each time. (Never enable this on the private subnet.)

## 4. Lab 2 — database EC2 in the private subnet
- Name e.g. `db`; subnet **`testvpc-private`**; **Auto-assign public IP = Disable**.
- Security group: **SSH (22)** and **MYSQL/Aurora (TCP 3306)**.
  - The notes allow "Anywhere" to keep the lab simple. **In real life** the source for 3306 should be the web server's security group (or the VPC CIDR `10.0.0.0/16`) so only your own web tier can connect. Security groups can reference other security groups, which is the proper pattern.

## 5. Lab 3 — reaching the private server through the jump host
The DB has no public IP, so your laptop cannot connect directly. Method 1 (taught in the notes):
```bash
# 1) on the LAPTOP: copy the key onto the public server
scp -i ./key1.pem ./key1.pem ubuntu@<WEB_PUBLIC_IP>:~
# 2) log in to the public server
ssh -i ./key1.pem ubuntu@<WEB_PUBLIC_IP>
# 3) now on the public server: hop to the DB using its PRIVATE IP
ssh -i ./key1.pem ubuntu@<DB_PRIVATE_IP>
```
Why it works: the web server is *inside* the VPC, so the private address is routable from it (the `local` route).
Downside: a copy of your private key now sits on a public server, which is risky.

Method 2 (safer, the key never leaves your laptop), **ProxyJump**:
```bash
ssh -J ubuntu@<WEB_PUBLIC_IP> -i key1.pem ubuntu@<DB_PRIVATE_IP>
```
Method 3: `ssh-add key1.pem` then `ssh -A` (agent forwarding).
You can recognise where you are by the shell prompt: `ubuntu@web:~$` vs `ubuntu@db:~$`.

## 6. Installing MariaDB on the private server
The private server has **no route to the internet yet**, so `apt install` fails (`Network is unreachable`). That is not a bug; it is the design working. The fix is a **NAT Gateway** (Week 5).
```bash
sudo apt install -y mariadb-server         # Amazon Linux notes: sudo dnf install mariadb105-server
sudo systemctl enable --now mariadb        # start now + start on boot
sudo mysql_secure_installation             # sets root password, removes anonymous users/test DB
```
`mysql_secure_installation` is a hardening wizard: it removes insecure defaults that exist so a fresh install "just works".

## 7. EBS in practice — adding a disk to a server (class lab, verified)

### 7.1 Concept: what is EBS and why do we need it?
A server's first disk (root volume) holds the operating system. When you need **more space, or data that must outlive the server**, you attach an extra **EBS (Elastic Block Store) volume**. Think of it as a USB hard drive you can plug into a virtual server.

| Property | What it means |
|---|---|
| **Block storage** | A raw disk. It has no folders/files until you **format** it with a file system (ext4 here). |
| **Network-attached** | It is not inside the host machine (unlike *instance store*, Week 3), so it **survives stop/terminate** (extra volumes survive terminate by default; the *root* volume is deleted with the instance unless "Delete on termination" is off). |
| **Same AZ only** | A volume lives in **one Availability Zone** and can only be attached to an instance in that **same AZ**. |
| **One instance at a time** | Normally attached to one instance (special multi-attach exists only for certain io1/io2 volumes). |
| **Snapshots** | Point-in-time backups, stored by AWS (in S3 behind the scenes). **Incremental**: only changed blocks are stored after the first one. A snapshot can create a new volume in *another AZ or region*, which is how you "move" a disk. |
| **Billing** | Per **GB-month provisioned**, even if the volume is not attached or empty. |

Common volume types: **gp3/gp2** (general-purpose SSD, default), **io1/io2** (provisioned IOPS SSD for databases), **st1/sc1** (HDD, cheap, throughput/archive).
Compare: **Instance store** = fast local, lost on stop. **EBS** = persistent, one server. **EFS** (later weeks) = shared network file system for many servers.

### 7.2 Steps
1. **EC2 → Elastic Block Store → Volumes → Create volume**: type gp3, size **10 GiB**, **AZ = the same AZ as your instance** (check it on the instance's *Details* tab).
2. Select the volume → **Actions → Attach volume** → choose the instance; device name `/dev/sdf`.
   On modern (Nitro) instances Linux shows it as **`/dev/nvme1n1`** (the root disk is `nvme0n1`), so the name you typed is not the name you see.
3. On the instance, list disks: `lsblk` (the new 10 GB disk appears with no mount point).
4. **Format** it (a new volume is raw): 
```bash
sudo mkfs -t ext4 /dev/nvme1n1
```
   *Danger:* `mkfs` **erases everything**. Run it only on a brand-new volume, never on one restored from a snapshot or holding data.
5. Create a mount point (an empty folder that will "become" the disk) and **mount** it:
```bash
sudo mkdir /mydata
sudo mount -t ext4 /dev/nvme1n1 /mydata
```
6. Check and test:
```bash
df -h            # shows /dev/nvme1n1 mounted on /mydata
cd /mydata
touch a b c d    # create four empty test files
ls               # a  b  c  d  lost+found
```

![EBS volume formatted, mounted on /mydata, test files created](images/w4-ebs-mount.jpg)

### 7.3 Analysis
- First line: `dmesg(1) may have more information after failed mount system call` is the tail of the error `mount: wrong fs type, bad option, bad superblock…`. That appears when you **mount a disk that has no file system yet**. The cure is exactly what came next: format with `mkfs -t ext4`, then mount again. (The top of the screenshot is cut off, so this is the likely explanation.)
- `/dev/nvme1n1  9.8G  2.1M  9.3G  1%  /mydata`: a "10 GiB" volume shows ~9.8G because AWS sizes are in GiB (1024-based) and ext4 keeps some space for itself; `Avail 9.3G` is lower still because ext4 **reserves ~5 % for root**. `2.1M` used = file-system metadata and journal, before any file of yours.
- `/dev/root 6.7G` is the OS disk on `/`; `nvme0n1p13`/`p15` are the boot partitions. The prompt `ip-172-31-8-45` is a **private 172.31.x.x** address, i.e. this instance was in the **default VPC**.
- `lost+found`: a directory `mkfs` creates automatically; file-system repair (`fsck`) puts recovered fragments there. Normal, leave it alone.

### 7.4 Making the mount permanent
`mount` lasts only until reboot. To mount automatically, put the disk's **UUID** (not `/dev/nvme1n1`, device names can change) into `/etc/fstab`:
```bash
sudo blkid /dev/nvme1n1                     # copy the UUID
echo 'UUID=<UUID>  /mydata  ext4  defaults,nofail  0  2' | sudo tee -a /etc/fstab
sudo mount -a                               # test the line; an error here = fix it BEFORE rebooting
```
`nofail` lets the server still boot if the volume is missing (without it, a bad fstab line can hang the boot).

### 7.5 Proof that EBS persists (typical demo)
`sudo umount /mydata` → detach the volume in the console → attach it to another instance **in the same AZ** → `sudo mount /dev/nvme1n1 /mydata` (**no mkfs this time**) → `a b c d` are still there. Take a **snapshot** (Volume → Actions → Create snapshot) to back it up.

### 7.6 Cleanup
`umount` → detach → **Delete volume** (an unattached volume still bills) → delete old **snapshots** you no longer need.

## 8. Exam-style recap
- Why put the database in a private subnet? → it cannot be reached from the internet.
- How do you reach a private instance? → via a bastion/jump host (SSH to the public one, then to the private IP), or `ssh -J`.
- Elastic IP: fixed public address; unattached = billed.
- Ports: SSH 22, HTTP 80, HTTPS 443, MySQL 3306.
- EBS: block storage, same AZ as the instance, persistent, needs `mkfs` + `mount`, backed up by incremental snapshots, billed while it exists.
- New volume + `mount` fails with "wrong fs type" → no file system yet → `mkfs`.
- Why use UUID in `/etc/fstab`? → device names (`/dev/nvme1n1`) can change.

