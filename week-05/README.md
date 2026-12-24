# Week 5 — NAT Gateway, a private database, and PHP talking to it

Source and detailed information:

https://hackmd.io/@jenny126/AWS/%2FoXcBuMwCRUGmGHOhYnRdpQ

---

## 1. The problem this week solves

In Week 4 the database lives in a private subnet, which is great for security but creates a new problem: **the private server cannot reach the internet, so it cannot download anything** (`apt install mariadb-server` fails). We want:

- private server → internet: **allowed** (to download updates/packages)
- internet → private server: **blocked** (nobody can start a connection to it)

The AWS tool for exactly this one-way door is the **NAT Gateway**.

## 2. The target architecture (the professor's whiteboard)

```
                    Internet
                       │
                   [ IGW: igw_testvpc ]
                       │
 ┌──────────────── VPC testvpc 10.0.0.0/16 ──────────────────────┐
 │  testvpc-public 10.0.0.0/24   (route table rt-testvpc-public)  │
 │     • web  : Apache + PHP     0.0.0.0/0 → IGW                  │
 │     • NATGW_testvpc (with an Elastic IP)                       │
 │                                                                 │
 │  testvpc-private 10.0.1.0/24  (route table rt-testvpc-private) │
 │     • db   : MariaDB          0.0.0.0/0 → NATGW_testvpc        │
 └─────────────────────────────────────────────────────────────────┘
```
The web page on `web` reads data from the database on `db` over the **private** network.

## 3. New concepts explained

### 3.1 How a NAT Gateway works (step by step)
**NAT = Network Address Translation.** The private server only has a private address (`10.0.1.x`), which means nothing on the internet. When `db` sends a packet to a download server:

1. `db` sends the packet to the **private route table**, which says `0.0.0.0/0 → NAT Gateway`.
2. The NAT Gateway (living in the **public** subnet) **replaces the source address** with its own **Elastic IP** and forwards it out through the IGW (the public route table sends `0.0.0.0/0 → IGW`).
3. The reply comes back to the Elastic IP; the NAT Gateway remembers who asked, swaps the address back, and delivers the answer to `db`.

Because the NAT only tracks connections that **started from inside**, an outsider cannot start a conversation with `db`.

**Why the NAT Gateway must sit in a *public* subnet:** it needs its own route to the IGW (and a public address) to reach the internet. A NAT in a private subnet has no way out.
**Why it needs an Elastic IP:** a fixed public identity for the translated traffic.
**Cost:** billed **per hour it exists** plus per GB processed, even if idle. Delete it after the lab.

### 3.2 Route table association (the step that was missing)
Creating `rt-testvpc-private` with a NAT route does **nothing** until you attach it to the subnet: **Subnet associations → Edit → tick `testvpc-private`**. Until then the subnet uses the *main* route table (no internet route). Your screenshots showed exactly this: routes correct, association missing.

### 3.3 Why `apt` complained about IPv6
`Network is unreachable` lines mention IPv6 addresses. The VPC and the NAT gateway are IPv4-only, so IPv6 attempts have no route. It is harmless noise, and `-o Acquire::ForceIPv4=true` tells `apt` to skip it.

### 3.4 Database access control: "user@host"
In MariaDB/MySQL an account is a pair: `'root'@'localhost'` is *not* the same as `'root'@'%'`. The part after `@` is **where the user may connect from**: `localhost` = only the server itself; `%` = any host. For `web` (another machine) to log in, an account that allows remote hosts must exist.
Also, MariaDB by default **listens only on `127.0.0.1`** (`bind-address`), so even a correct account fails from another machine until you change it to `0.0.0.0` (all interfaces). Two independent gates must be open: *network listening* and *account permission*, plus the *security group* port 3306 = three gates.

---

## 4. Step-by-step lab

### Step 1 — Build the NAT path
1. **VPC → NAT gateways → Create**: name `NATGW_testvpc`, subnet **`testvpc-public`**, connectivity **Public**, **Allocate Elastic IP**.
2. **Route tables → Create** `rt-testvpc-private` in `testvpc`; add route `0.0.0.0/0 → NATGW_testvpc`.
3. **Subnet associations → tick `testvpc-private` → Save.**
4. On `db` test: `ping -c 3 8.8.8.8`, then
```bash
sudo apt -o Acquire::ForceIPv4=true update
```
Replies mean the private subnet now has outbound-only internet.

![web and db both pinging 8.8.8.8 with 0% packet loss](images/w5-nat-ping-web-db.jpg)

Analysis prove: **both** terminals (`root@web`, `root@db`) get replies from `8.8.8.8` with **0 % packet loss**, so the private `db` now has outbound internet through the NAT. A nice detail: `web` shows **ttl=117** and `db` shows **ttl=115**. TTL drops by one at every router hop, so `db`'s packets crossed **two more hops** (the NAT gateway path) than `web`'s, which go straight out through the IGW. The prompt `root@…` appears because you switched to root (`sudo -i`); fine in class, but normally use `sudo` per command.

### Step 2 — MariaDB on `db`
```bash
sudo apt install -y mariadb-server
sudo sed -i 's/^bind-address.*/bind-address = 0.0.0.0/' /etc/mysql/mariadb.conf.d/50-server.cnf
sudo systemctl restart mariadb
sudo mysql
```
- `sed -i 's/old/new/'` edits the config file in place: it replaces the whole `bind-address` line. `restart` is required for the change to take effect.

```sql
GRANT ALL PRIVILEGES ON *.* TO 'root'@'%' IDENTIFIED BY '<YOUR_PASSWORD>' WITH GRANT OPTION;
FLUSH PRIVILEGES;
CREATE DATABASE testdb;
USE testdb;
CREATE TABLE addrbook (name VARCHAR(50) NOT NULL, phone CHAR(10));
INSERT INTO addrbook VALUES ('tom','0912123123'), ('mary','0900321321');
SELECT * FROM addrbook;
```
- `GRANT ALL ... ON *.*` = all rights on all databases/tables. `WITH GRANT OPTION` = may pass rights to others. This is for a classroom only; production uses a least-privilege account on one database.
- `FLUSH PRIVILEGES` reloads the permission tables.
- `phone CHAR(10)` stores phone numbers as **text** so the leading `0` is kept (a number type would drop it).
- This `IDENTIFIED BY` form is valid in MariaDB; MySQL 8 requires `CREATE USER` first.

Security group on `db`: inbound **TCP 3306** (source: the VPC range or the web SG).

### Step 2b — Test the connection from `web` (lecturer's step 5)
Before writing any PHP, prove that `web` can reach the database with the plain client:
```bash
# on web (install the client first if needed: sudo apt install -y mariadb-client)
mysql -h <DB_PRIVATE_IP> -u root -p
```
- `-h` = host to connect to (the DB's **private** IP, not a public one: it has none).
- If you get a `MariaDB [(none)]>` prompt, all **three gates** are open: security group 3306, `bind-address`, and the `'root'@'%'` account.
- Reading failures: **timeout** → security group or route; **connection refused** → MariaDB not listening on the network (`bind-address`/restart); **access denied** → account/host/password (`GRANT`).

**The lecturer's five steps in one list** (this is the whole database half of the lab):
1. Edit `/etc/mysql/mariadb.conf.d/50-server.cnf` → `bind-address = 0.0.0.0` (we used `sed`, the lecturer used `vim`; same result).
2. `sudo systemctl restart mariadb`.
3. Log in with `mysql -uroot -p` and enable remote login for root.
4. `GRANT ALL PRIVILEGES ON *.* TO 'root'@'%' IDENTIFIED BY '<YOUR_PASSWORD>' WITH GRANT OPTION; FLUSH PRIVILEGES;`
5. From `web`: `mysql -h <DB_PRIVATE_IP> -u root -p` to test.


### Step 3 — Apache + PHP on `web`
```bash
sudo apt install -y apache2 libapache2-mod-php php php-mysql php-mbstring php-gd php-xml php-curl
sudo systemctl restart apache2
```
- `libapache2-mod-php` plugs PHP into Apache; `php-mysql` is the database driver (mysqli). Without these, PHP files would just download or show as text.

Create the page (`sudo nano /var/www/html/db.php`) with the DB's **private IP**:
```php
<?php
$servername = "<DB_PRIVATE_IP>";
$username = "root";
$password = "<YOUR_PASSWORD>";
$dbname = "testdb";
$conn = new mysqli($servername, $username, $password, $dbname);
if ($conn->connect_error) { die("connection failed: " . $conn->connect_error); }
echo "connect OK!<br>";
$result = $conn->query("select name,phone from addrbook");
while ($row = $result->fetch_assoc()) {
  echo "name: " . $row["name"] . " phone: " . $row["phone"] . "<br>";
}
```
Browse `http://<WEB_PUBLIC_IP>/db.php`: **connect OK!** and tom/mary = the full chain works: browser → web (public) → db (private).

### The lecturer's version (as given in class) and what each part means
```bash
sudo apt install php php-mysql php-mbstring php-gd php-xml php-curl php-zip -y
a2enmod php8.5
systemctl restart apache2
```
| Line | Meaning | Note for your setup |
|---|---|---|
| `apt install php php-mysql php-mbstring php-gd php-xml php-curl php-zip -y` | PHP itself plus extensions: `php-mysql` (DB driver, the one that matters this week), `mbstring` (multi-byte/Unicode text), `gd` (images), `xml`, `curl` (HTTP requests), `zip`. `-y` auto-answers "yes". | `php-zip` was **not found** on your Ubuntu 26.04 (use `php8.5-zip`, or skip it: it is not needed for this lab). |
| `a2enmod php8.5` | **a**pache**2** **en**able **mod**ule: switches on Apache's PHP module so `.php` files are executed instead of shown as text. The number must match the installed PHP version (8.5). | Gave `a2enmod: not found` when Apache was not installed yet. Install `apache2` and `libapache2-mod-php` first; installing them usually enables the module automatically, so this line may be a harmless repeat. |
| `systemctl restart apache2` | Restart Apache so it loads the module. | Always do this after changing modules or config. |

The lecturer's page, `db.php`, is the same as ours with these differences (all are explained, none are mistakes of yours):
- `$servername` is the **lecturer's DB private IP** (his example was `10.0.1.199`). Put **your own `db` private IP** (find it with `ip a` on `db`, or in the console). Our copy of the slide had a markdown link pasted in there; it must be plain text in quotes.
- `$username="root"; $password="<YOUR_PASSWORD>"`: the `root@'%'` account created in the `GRANT` step. Same password you set there.
- `"\tphone: "`: `\t` is a TAB, but a browser collapses whitespace in HTML, so you see only a space. The `<br>` is what makes a new line. Harmless.
- `$conn->connect_error` / `die(...)` stops the page with the reason if the connection fails (this is how you read the error: *timed out* = network, *access denied* = account, *unknown database* = `testdb` missing).
- `$result->num_rows>0` then `while ($row = $result->fetch_assoc())` loops through every row; otherwise it prints `0 record`.

---

## 5. What went wrong and what it taught us
| Symptom | Real cause | Lesson |
|---|---|---|
| `scp … No such file or directory` | Ran scp on the server, file is on the laptop | `scp` copies from where you run it |
| `apt update` → Network unreachable on `db` | No NAT route yet, then association missing | Route table needs both routes **and** association |
| `php-zip` not found | Package name differs on Ubuntu 26.04 (`php8.5-zip`, or just skip it) | Package names change per distro/version |
| `a2enmod: not found`, `/var/www/html` missing | Apache wasn't installed yet | Install the server before configuring it |
| Browser hangs on `http://<WEB_PUBLIC_IP>` | `web` SG missing HTTP 80 / Apache down | Timeout = network or service |

## 6. Cleanup (the professor reminded: *delete the Internet Gateway and NAT Gateway*)
Order matters because of dependencies:
1. Delete the NAT gateway. 2. **Release the Elastic IP** (otherwise it keeps billing). 3. Remove the subnet association, delete the private route table. 4. Detach then delete the IGW (it cannot be deleted while resources use public IPs in the VPC). 5. Terminate instances.

## 7. Exam-style recap
- NAT Gateway: private → internet only; located in a **public** subnet; needs an Elastic IP; hourly cost.
- Route table must be **associated** with the subnet.
- To let `web` reach `db`: SG port 3306 + `bind-address 0.0.0.0` + account allowed from `%`. Use the **private** IP.
- Timeout vs refused vs access denied (see Week 2/6).

## 8. Testing
Result

![](images/mariadb-ok.png)