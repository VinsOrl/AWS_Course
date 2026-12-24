# Week 6 — Serverless and Amazon RDS (managed database)

**Source and detailed information:** 

Chinese ver. https://hackmd.io/@jenny126/AWS/%2FeUVgosktSCim_IYePrJMXg

English ver. https://github.com/z22756392z/AWS_Note/blob/main/AWS_week6.md

---

## 1. Concepts

### 1.1 Serverless
"Serverless" does **not** mean there are no servers; it means **you do not manage them**. Three defining traits (as in the lecture):
1. **Automatic scaling**, from zero up to peak load and back.
2. **High availability** built in (spread over several AZs).
3. **Pay for what you use**, not for idle capacity.
Typical serverless services: **Lambda** (functions), **S3**, **DynamoDB**, **API Gateway** (later weeks).

### 1.2 Self-managed database vs RDS
| | DB you install on EC2 (Week 5) | **RDS** |
|---|---|---|
| Who patches the OS and DB? | You | AWS |
| Backups | You script them | Automatic backups/snapshots |
| High availability | You build it | Multi-AZ option |
| Control | Full (root on the machine) | Limited (no OS access) |
| Cost model | EC2 hours | DB instance hours + storage |

**RDS (Relational Database Service)** is *managed*, not serverless: a DB instance exists and is **billed per hour** whether or not it is used. That is why the professor said to **delete it after the lab**.

### 1.3 RDS building blocks
- **Endpoint:** a DNS name (like `name.xxxx.us-east-1.rds.amazonaws.com`). You connect to the name, never to an IP, because AWS may change the IP behind it (failover, maintenance).
- **DB subnet group:** the set of subnets RDS may use; it must cover **at least two AZs** (the console builds one for you).
- **Publicly accessible:** gives the database a publicly resolvable address. Even then, the **security group** still decides who can connect.
- **Security group on RDS:** needs inbound **TCP 3306** from the clients (anywhere IPv4 in the class lab, simple but not safe; production = only the web tier).
- **Same-VPC rule (the big lesson of today):** a client and the RDS must be on a network path to each other. A client in a *different* VPC cannot reach a private `10.x` address.

### 1.4 SSL/TLS and `global-bundle.pem`
Traffic to RDS can be **encrypted (TLS)**. The file `global-bundle.pem` contains AWS's **certificate authority** certificates. The client uses it to verify "the server I reached really is AWS RDS and not an impostor". `--ssl-verify-server-cert` turns that verification on. Encryption hides the data on the wire; verification protects against man-in-the-middle.

### 1.5 Three kinds of connection error (memorise)
| Message | Meaning | Where to look |
|---|---|---|
| **Timeout / ERROR 2002 (115)** | Packets never arrive | VPC/route/security group/wrong VPC |
| **Connection refused** | Machine reached, nothing listening | Service stopped / wrong port |
| **Access denied** | Reached the DB, credentials wrong | User/password/host permission |
| **Unknown database** | Logged in OK, that database doesn't exist | `CREATE DATABASE` |

---

## 2. Lab 1 — Create the RDS database
- Engine **MariaDB**; identifier e.g. `testdb` (yours: `db-vpc`); master user `admin`; password `<YOUR_PASSWORD>`.
- **VPC = `testvpc`** (important, see section 4).
- **Public access = Yes** (classroom); security group allows **MySQL/Aurora 3306**.
- Wait until the status is **Available** (several minutes). **Connectivity & security → Endpoint** shows `<RDS_ENDPOINT>`.

## 3. Lab 2 — Connect from an EC2 client with SSL
```bash
sudo apt install -y mariadb-client
curl -o /tmp/global-bundle.pem https://truststore.pki.rds.amazonaws.com/global/global-bundle.pem
mysql -h <RDS_ENDPOINT> -P 3306 -u admin -p --ssl-verify-server-cert --ssl-ca=/tmp/global-bundle.pem
```
- `-h` host (the endpoint), `-P` port, `-u` user, `-p` asks for the password, `--ssl-ca` the trusted certificate file.
- `mariadb-client` is only the *client program*; the server is RDS.
Create data (RDS starts empty, so this is required):
```sql
CREATE DATABASE testdb; USE testdb;
CREATE TABLE addrbook (name VARCHAR(50) NOT NULL, phone CHAR(10));
INSERT INTO addrbook VALUES ('tom','0912123123'),('mary','0900321321');
```
Network diagnosis tools (use them *before* guessing):
```bash
getent hosts <RDS_ENDPOINT>     # DNS: what IP does the name resolve to?
nc -zv <RDS_ENDPOINT> 3306      # can I open a TCP connection to port 3306?
```

## 4. What went wrong and why (the most valuable part)
| Symptom | Real cause | Fix |
|---|---|---|
| `ERROR 2002 (115)`; endpoint resolved to `10.0.x.x`; `nc` timed out | Client EC2 was in the **default VPC (`172.31.x.x`)**, RDS in `testvpc (10.0.0.0/16)`. Two separate networks, no route between them. | Launch the client **inside `testvpc`** (public subnet; needs IGW attached and `0.0.0.0/0 → igw` in the public route table) |
| New EC2 refused connections | It used the wrong SG / was still initializing | Attach `igw_allow_ssh_icmp_http`; wait for status checks 2/2 |
| `curl -o global-bundle.pem` → Permission denied | A root-owned file with that name already existed in your home folder | Save to `/tmp/` |
| `php-zip` not found / `a2enmod` not found / `/var/www/html` missing | Apache and PHP weren't installed | `sudo apt install -y apache2 libapache2-mod-php php php-mysql …` |
| Syntax error pasting the PHP line | It's PHP, belongs in the file | `sudo nano /var/www/html/testdb.php` |
| Host looked like `[10.0.1.199](https://…)` | Markdown link copied from the lecture slides | Plain text endpoint, and **your own**, not the professor's |
| `Unknown database 'testdb'` | Your RDS was empty | Run the `CREATE DATABASE …` block above |

## 5. Lab 3 — A PHP page that reads RDS over SSL
```bash
sudo cp /tmp/global-bundle.pem /var/www/html/global-bundle.pem
sudo nano /var/www/html/testdb.php
```
```php
<?php
$host='<RDS_ENDPOINT>'; $port=3306; $db='testdb'; $user='admin';
$password='<YOUR_PASSWORD>';
$conn = null;
try {
    $conn = mysqli_init();
    mysqli_ssl_set($conn, NULL, NULL, "/var/www/html/global-bundle.pem", NULL, NULL);
    if (!mysqli_real_connect($conn, $host, $user, $password, $db, $port, NULL, MYSQLI_CLIENT_SSL)) {
        throw new Exception("Connection failed: " . mysqli_connect_error());
    }
    $r = mysqli_query($conn, "SELECT VERSION()");
    $row = mysqli_fetch_row($r);
    echo $row[0], "<br>";
    $result = $conn->query("select name,phone from addrbook");
    if ($result->num_rows > 0) {
        while ($row = $result->fetch_assoc()) {
            echo "name: " . $row["name"] . " phone: " . $row["phone"] . "<br>";
        }
    } else { echo "0 record"; }
} catch (Exception $e) {
    echo "Database error: " . $e->getMessage();
} finally {
    if ($conn) { mysqli_close($conn); }
}
```
How it works:
- `mysqli_init` + `mysqli_ssl_set` prepare an SSL connection and point to the CA file.
- `mysqli_real_connect(..., MYSQLI_CLIENT_SSL)` connects with encryption on.
- `try / catch / finally` shows a readable error instead of crashing and always closes the connection.
- `SELECT VERSION()` prints the MariaDB version, proving the page really reached RDS.

### Lecturer's version of `testdb.php`
```php
<?php
$host='<RDS_ENDPOINT>'; $port=3306; $db='testdb'; $user='admin';
$password='<YOUR_PASSWORD>';

$conn = null;
try {
    $conn = mysqli_init();
    mysqli_ssl_set($conn, NULL, NULL, "./global-bundle.pem", NULL, NULL);
    if (!mysqli_real_connect($conn, $host, $user, $password, $db, $port, NULL, MYSQLI_CLIENT_SSL)) {
        throw new Exception("Connection failed: " . mysqli_connect_error());
    }
    $r = mysqli_query($conn, "SELECT VERSION()");
    if (!$r) {
        throw new Exception("Query failed: " . mysqli_error($conn));
    }
    $row = mysqli_fetch_row($r);
    echo $row[0], "\n";
    echo "<br>";

    $sql="select name,phone from addrbook";
    $result=$conn->query($sql);

    if($result->num_rows>0){
      while($row=$result->fetch_assoc()){
        echo "name: " . $row["name"] . "\tphone: " . $row["phone"] . "<br>";
      }
    } else {
      echo "0 record";
    }
} catch (Exception $e) {
    echo "Database error: " . $e->getMessage() . "\n";
} finally {
    if ($conn) {
        mysqli_close($conn);
    }
}
```
(Endpoint and password are replaced by placeholders. Use **own** RDS endpoint, and the master password you set when creating your RDS.)

**Explanation, block by block**

| Part | What it does and why |
|---|---|
| `$host … $port … $db … $user … $password` | Connection settings. `$host` is the **RDS endpoint** (a DNS name), `3306` is the MariaDB port, `testdb` the database you created, `admin` the RDS master user. |
| `$conn = null; try { … } catch … finally { … }` | Error-handling frame. Anything that goes wrong inside `try` jumps to `catch` and prints a readable message; `finally` **always** runs, so the connection is closed even after an error. |
| `mysqli_init()` | Creates an empty connection object *before* connecting, so SSL options can be set first. (`new mysqli(...)`, used in Week 5, connects immediately and gives no chance to set SSL.) |
| `mysqli_ssl_set($conn, NULL, NULL, "./global-bundle.pem", NULL, NULL)` | Parameters are: key, certificate, **CA file**, CA folder, cipher. Only the **CA file** is given: the AWS certificate bundle used to **verify that the server really is RDS**. The `NULL`s mean "not used" (we do not use client certificates). |
| `"./global-bundle.pem"` | A **relative path**: "the file in the current folder". It works when the `.pem` sits **next to `testdb.php`** in `/var/www/html` (Apache normally runs a script from its own folder). It breaks if the file is elsewhere; an absolute path such as `/var/www/html/global-bundle.pem` (our version) is the safer habit. |
| `mysqli_real_connect(…, MYSQLI_CLIENT_SSL)` | Actually connects, with **SSL turned on**. Returns false on failure, so the `if (!…)` throws an exception with `mysqli_connect_error()` (the reason). |
| `SELECT VERSION()` + `if (!$r)` | Runs a trivial query that returns the MariaDB version, a quick proof that connection **and** SSL work. `if (!$r)` is an extra safety check that reports `mysqli_error()` when the *query* fails (different from a *connection* failure). Our version did not have this check. |
| `echo $row[0], "\n"; echo "<br>";` | Prints the version. `"\n"` is a newline in the **page source** only; a browser ignores it, so `<br>` is what actually breaks the line on screen. |
| `$sql="select name,phone from addrbook"` … `num_rows>0` … `while … fetch_assoc()` | Reads the table: if there are rows, loop through each (`fetch_assoc()` returns one row as `name`/`phone` pairs) and print them; otherwise print `0 record`. |
| `"\t"` | A tab; shown as a single space in HTML (harmless). |
| `catch (Exception $e)` | Prints `Database error: …` with the reason: *timed out / connection refused* (network, security group, wrong VPC), *access denied* (credentials), *unknown database* (create `testdb`). |
| `finally { mysqli_close($conn); }` | Closes the connection, always. |

### Giving the files to the web server: `chown`
After creating the files with `sudo nano`, the lecturer ran, in `/var/www/html`:
```bash
sudo chown www-data:www-data global-bundle.pem
sudo chown www-data:www-data testdb.php
```
- **`chown`** = *change owner*. The syntax is `chown OWNER:GROUP FILE`, so `www-data:www-data` sets both the owning **user** and **group** to `www-data`.
- **Who is `www-data`?** On Ubuntu, Apache (and therefore PHP running inside it) does not run as you or as root. It runs as the unprivileged user `www-data`. That is a security design: if someone hacks the website, they get only the weak `www-data` account, not the whole machine.
- **Why it is needed:** files made with `sudo nano` or `sudo cp` are owned by **root**. If their permissions do not allow others to read them, Apache/PHP gets *Permission denied* and the page fails (for example SSL cannot open the certificate and the connection fails). Making `www-data` the owner guarantees the web server can read them.
- It is also a good habit for *security*: `testdb.php` contains the **database password**. After `chown`, you can tighten it so that nobody else on the machine can read it:
```bash
sudo chmod 640 testdb.php      # owner read+write, group read, others nothing
ls -l                          # check: -rw-r----- 1 www-data www-data ... testdb.php
```
(`global-bundle.pem` holds only AWS's *public* certificates, not a secret, so its permission is not sensitive.)
- Rule of thumb: **if a web page says "Permission denied" or cannot open a file, check `ls -l` and the owner (`www-data`)**.

### Two web servers, one database
Build `web2` the same way (new EC2 in `testvpc`, same page). Both URLs show **identical rows**, because the data is stored once in RDS, not on the web servers. This is the key idea behind scaling web servers horizontally: **keep the servers stateless and put the state in a shared database**. (Later weeks add a load balancer in front.)

## Lab 4 — Clone the configured web server with an AMI (`web2`)

### Concept: what an AMI really is
An **AMI (Amazon Machine Image)** is a **frozen copy of one specific server's disk**, taken at the moment you click *Create image*. It contains the operating system **and everything you installed or created on that server up to that moment**: Apache, PHP, your files, permissions. Every server launched from it starts as an exact copy, so you configure **once** and clone **many times** (this is the idea behind Auto Scaling, later weeks).

Important details:
- **It is a snapshot in time.** Anything you change on the server *after* creating the AMI is not in it. Anything missing *before* is missing in every clone.
- **The AMI does not contain the database.** Your data lives in RDS, outside the server. That is why web and web2 show the same rows.
- **Each clone is a new machine** with a new instance ID, private IP, public IP and hostname, but the same disk contents.
- **Creating an AMI takes a snapshot of the disks**, so the status is **Pending** for a few minutes and becomes **Available** only when the snapshot completes (check EC2 → Snapshots for progress). You cannot launch from it while Pending.
- **AMI names must be unique** in the region. The AMI's *Description* ("Created by CreateImage(i-…)") shows which server it was made from.
- **Billing:** the AMI's snapshot is billed per GB-month until you deregister the AMI and delete the snapshot.

### Steps
1. Finish and **test** the source server first. `http://<WEB_PUBLIC_IP>/testdb.php` must show the MariaDB version and the rows, and `ls -l /var/www/html` must show `testdb.php` and `global-bundle.pem`.
2. Select **that** server → **Actions → Image and templates → Create image**. Name e.g. `www-php-rds`. (Leaving "No reboot" unticked reboots the server for a clean snapshot; its public IP stays the same after a reboot.)
3. EC2 → **AMIs**, wait for **Available**.
4. **Launch instance from AMI**: name `web2`, key pair, VPC `testvpc`, public subnet, **auto-assign public IP = Enable**, security group `igw_allow_ssh_icmp_http`, and **no user data** (everything is already inside the image).
5. When the status checks pass, open `http://<WEB2_PUBLIC_IP>/testdb.php`. You should see the same rows as on the first server with **zero configuration**.

![Two web servers (original and AMI clone) showing the same MariaDB version and the same tom/mary rows](images/w6-two-web-servers.png)

*Left: the original server. Right: the server launched from the AMI. Same page, same data, no setup on the clone.*

### What went wrong in your case
| Symptom | Real cause | Fix |
|---|---|---|
| New server showed Apache **404 Not Found** for `/testdb.php` (a "Hello World" `index.html` was the only file in `/var/www/html`) | The AMI was **made from a server that did not have `testdb.php` and `global-bundle.pem`** (an empty/fresh instance), so every clone was empty too. The server's AMI ID did match the AMI, so the launch was correct; the AMI contents were wrong. | Create a **new AMI from the working server** (the one that already shows the RDS data), then launch the clone from that AMI |
| AMI stuck on **Pending** | Normal: AWS is snapshotting the disk | Wait, refresh; watch EC2 → Snapshots |

**How to tell the difference quickly**
- **404 from Apache** = network and Apache are fine, but the **file is missing**.
- **Timeout** = security group / route / wrong VPC.
- **PHP source shown or file downloaded** = PHP is not enabled.
- Check the AMI used: instance **Details → AMI ID**; check the AMI's **Description** for the source instance ID.

**The lesson:** *configure and test first, create the AMI second, from the same server that works.* Making an image of a new empty instance only copies emptiness.

### Cleanup for this lab
Terminate the extra clones, **deregister the AMI**, and **delete its snapshot** (EC2 → Snapshots), or you keep paying for the snapshot.

## 6. Cleanup
- **RDS: delete it**, choose *no final snapshot* for the lab.
- NAT gateway + **release its Elastic IP**, IGW if finished, extra EC2s, any AMIs and their snapshots.

## 7. Exam-style recap
- Serverless = auto scaling + high availability + pay per use; RDS is managed but hourly-billed.
- RDS endpoint is a DNS name; client and RDS must be reachable (same VPC); SG opens 3306.
- Timeout → network; refused → service; denied → credentials; unknown DB → create it.
- `global-bundle.pem` + `--ssl-verify-server-cert` = verified TLS.
- Shared database → many stateless web servers show the same data.
- AMI = frozen copy of one server's disk at one moment: configure and test first, then create the AMI **from the working server**; clones inherit exactly what was on it (the DB is not included, it lives in RDS).
- AMI status Pending = snapshot in progress; Available = ready; clean up the AMI and its snapshot afterwards.
- Apache 404 = file missing; timeout = network; PHP source shown = PHP not enabled.

## 8. Testing
RDS Connectivity

![RDS connectivity](images/rds-connect.png)

DB working

![DB working](images/rds-db-ok.png)
