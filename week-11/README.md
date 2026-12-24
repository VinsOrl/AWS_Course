# Week 13 — HTTPS for an EC2 website with Cloudflare, then S3 (buckets, versioning, replication, lifecycle, static website, CLI)

> **Class of Nov 24, 2026.** 

## 0. The two topics in plain words

**Part 1 – HTTPS without a load balancer.** In week 8 we got HTTPS by putting a certificate on the **load balancer**. But what if you only have **one EC2 running Apache**? Today: get a free certificate from **Cloudflare** (valid **15 years**), install it in Apache, and let Cloudflare sit in front of the server.

**Part 2 – S3 (Simple Storage Service).** AWS's file storage in the cloud. You make a **bucket** (a container) and put **objects** (files) in it. We try: upload, private vs public access, versions, automatic copying to another bucket (replication), moving old files to cheaper storage (lifecycle), hosting a website straight from a bucket, and the `aws s3` commands.

## 1. Why Cloudflare? (the professor's reason)
- With AI, attacks are getting stronger. Any server on the public internet without protection can be taken down easily.
- **Cloudflare** (people in the industry just say **"CF"**) sits **between visitors and your server**. It blocks **DDoS** attacks, can check whether a visitor is a bot, and manages **DNS**. It also hands out free certificates for HTTPS.
- This topic is new this year.

### HTTPS needs two things
| Thing | What it is | Where it goes on the server |
|---|---|---|
| **Certificate** (證書) | A public "ID card" that proves the website is who it says it is | `/etc/ssl/certs/cloudflare.pem` |
| **Private key** (私鑰) | The secret half used for the encrypted connection. Never share it | `/etc/ssl/private/cloudflare.key` |

The professor used Cloudflare's **Origin Certificate**: the certificate for the connection **from Cloudflare to your server**. Visitors see Cloudflare's own public certificate, and Cloudflare talks to your EC2 with the origin certificate. That only works if traffic goes **through** Cloudflare, which is why the **Proxy** switch (step 4) must be on.

```
 Browser ──HTTPS (Cloudflare's cert)──► Cloudflare (proxy, orange cloud) ──HTTPS (Origin cert)──► EC2 Apache :443
```

## 2. Part 1 steps: HTTPS on EC2 with a Cloudflare Origin Certificate
The professor followed two Chinese tutorials (links shared in Telegram): realnewbie.com "Cloudflare + Let's Encrypt + Apache" and stackoverflow.max-everyday.com "cloudflare-ssl-free".

### 2.1 Basic HTTP web server
1. **Launch an EC2**: name `web`, **Ubuntu**, your key pair, and a **security group that allows SSH (22), HTTP (80) and HTTPS (443)** (one made in an earlier week). Everything else default.
2. Connect, then:
   ```bash
   sudo apt update
   sudo apt install -y apache2
   ```
3. Test `http://<EC2_PUBLIC_IP>`: the Apache default page appears, and the browser says **Not secure**. Goal: make it `https://`.

### 2.2 Create the Origin Certificate in Cloudflare
1. Log in to **Cloudflare** → pick your domain → left menu **SSL/TLS** → **Origin Server** → **Create Certificate**.
2. Settings: **private key type RSA (2048)**, the hostnames it protects (`<YOUR_DOMAIN>` and `*.<YOUR_DOMAIN>`, the default), **certificate validity 15 years** (the longest). Everything else default → **Create**.
3. The page shows two boxes: **top = Origin Certificate**, **bottom = Private Key**. Copy each one **exactly**, from `-----BEGIN…` to `-----END…-----` and nothing more. **The private key is shown only once.**

### 2.3 Put them on the server
```bash
sudo su -                        # these folders need root
cd /etc/ssl/certs
vim cloudflare.pem               # paste the CERTIFICATE (top box), :wq
cd /etc/ssl/private
vim cloudflare.key               # paste the PRIVATE KEY (bottom box), :wq
```
(Pasting into the browser-based terminal sometimes failed for him; paste with the browser terminal's own paste option, or `Shift+Insert`.)

### 2.4 Tell Apache to use port 443 with that certificate
The config file is **`/etc/apache2/sites-available/000-default.conf`** (the tutorial page did not say which file; this is it on Ubuntu). It already has the port-80 site at the bottom. Add a **port 443** site **above** it:
```apache
<VirtualHost *:443>
    ServerAlias <YOUR_DOMAIN>
    DocumentRoot /var/www/myweb

    SSLEngine on
    SSLCertificateFile /etc/ssl/certs/cloudflare.pem
    SSLCertificateKeyFile /etc/ssl/private/cloudflare.key

    <Directory /var/www/myweb/>
        AllowOverride All
        Require all granted
    </Directory>
</VirtualHost>
```
- `ServerAlias` = your domain name. `DocumentRoot` = the folder with the website files (a new one, `myweb`).
- `SSLEngine on` + the two file paths = "use HTTPS with this certificate and key".
- **Keep the port-80 part for now.** Remove it only after HTTPS works, or you won't know which part is broken.

![Port-443 VirtualHost on top, the original port-80 one below](images/w13-apache-443-vhost.jpg)

### 2.5 Website folder, enable SSL, check, restart
```bash
sudo mkdir -p /var/www/myweb
echo "hi https" | sudo tee /var/www/myweb/hi.htm     # a test page
sudo a2enmod ssl                  # switch on Apache's SSL module
sudo apache2ctl configtest        # must print "Syntax OK"
sudo systemctl restart apache2
```

### 2.6 Point the domain at the EC2 (Cloudflare DNS)
1. Note the EC2 **public IP**.
2. Cloudflare → your domain → **DNS → Records** → **Add record** (or edit the existing one): **Type A**, **Name** = your domain (or `@`), **IPv4 address** = `<EC2_PUBLIC_IP>`.
3. **Proxy status: ON (orange cloud, "Proxied")**. The professor forgot this at first, and it is the step that matters most: the Origin Certificate is trusted only by Cloudflare, so traffic must go through Cloudflare.
4. **Save.** Changes are not always instant; wait a little.
5. *(check)* The tutorial on screen also says to change Cloudflare **SSL/TLS → Overview → encryption mode** from **Flexible** to **Full (strict)**, so the Cloudflare→EC2 leg is encrypted too. The professor did not show this step.

### 2.7 Test
- Open `https://<YOUR_DOMAIN>/hi.htm`. The address bar shows the **padlock**.
- **Chrome kept saying "Not secure" for him** because of its **cache**. A different browser (Edge) worked straight away. Try a private window or another browser before assuming it is broken.
- Hand-in: a screenshot of your site working over https.

### 2.8 Optional: send all HTTP visitors to HTTPS
Once 443 works, edit the port-80 part of `000-default.conf`: comment out its old lines with `#` and add a permanent redirect:
```apache
<VirtualHost *:80>
    ServerAlias <YOUR_DOMAIN>
    # send HTTP traffic permanently to HTTPS
    Redirect permanent / https://<YOUR_DOMAIN>/
</VirtualHost>
```
```bash
sudo systemctl restart apache2
```
`Redirect permanent` = HTTP status **301**: "this page has moved to https for good", and the browser follows it automatically.

### Why this method (vs the morning class)
The other class used **Let's Encrypt** (via certbot). Those certificates are short-lived (90 days; the professor said "half a year") and must be **renewed automatically**. A **Cloudflare Origin Certificate lasts 15 years**. The result for visitors is the same. **Cloudflare + AWS** is a common combination in practice.

## 3. Part 2: S3 basics (concepts)

### 3.1 Objects, keys and values (key-value storage)
- Everything you store in S3 is an **object** (a file) inside a **bucket** (儲存桶).
- Each object has a **key** = its **full path**: `s3://my-bucket/my_folder1/another_folder/my_file.txt`.
  - Key = **prefix** (`my_folder1/another_folder/`) + **object name** (`my_file.txt`).
- The **value** = the file's content.
- **There are no real folders.** S3 is **flat**; the console just *shows* prefixes as folders.
- One object can be up to **5 TB**. Big uploads (over **5 GB**) must be split into parts (**multipart upload**).
- S3 can **encrypt** data in transit and at rest (default encryption is on).

### 3.2 Region vs global name
- A bucket **lives in one region** (his: us-east-2; some students' free accounts: Sydney).
- But the bucket **name is globally unique**: if anyone, anywhere, already has `1234567`, you can't create `1234567` in any region.
- Naming habit: start with what it is, then your name, then the purpose: `s3-<yourname>-bucket1`, `s3-<yourname>-bucket2`, `s3-<yourname>-web1`.

### 3.3 Storage classes (why there are many prices)
Like SSD vs hard disk vs **tape**: faster storage costs more.
| Class | Use for | Easy picture |
|---|---|---|
| **Standard** | Files used every day | SSD |
| **Standard-IA** (Infrequent Access) | Used about once a month (e.g. after 30 days) | Slower, cheaper |
| **Glacier Instant Retrieval** | About once a quarter (90 days), still need it instantly | |
| **Glacier Flexible Retrieval** | Archives; minutes to hours to get back | |
| **Glacier Deep Archive** | Maybe once a year or never (e.g. after 180 days) | Tape: cheapest |
| **Intelligent-Tiering** | Let AWS move it automatically by usage | |

Example: a phone company records every call; those logs are read once or twice, then almost never, but there are huge amounts, so keeping them in Standard costs a fortune. Side note: tape is popular again because AI model checkpoints are huge and tape is the cheapest place to keep them.

## 4. Part 2 steps: S3 in the console

### 4.1 Create two buckets
1. Console → **S3** (pin it to the favourites bar with the star) → **Create bucket**.
2. **Bucket type:** General purpose. **Name:** `s3-<yourname>-bucket1`.
3. **Object Ownership:** ACLs **disabled** (recommended).
4. **Block all public access:** **ON** (default). Your data is private.
5. **Bucket Versioning:** **Disable** for now (we turn it on later).
6. **Default encryption:** default. → **Create bucket**. (If it fails, the name is probably taken.)
7. Make a second one the same way: `s3-<yourname>-bucket2`.

### 4.2 Upload and the "Access Denied" lesson
1. Open bucket1 (it says *No objects*) → **Upload** → **Add files** → pick a picture (rename it to something short, e.g. `1.png`) → **Upload**. You see name, upload time, size, **storage class Standard**.
2. Click the object:
   - **Open** button → the picture shows.
   - Copy the **Object URL** (`https://<bucket>.s3.<region>.amazonaws.com/1.png`) into a new tab → **AccessDenied**.
3. **Why the difference?** The bucket blocks public access, so the plain URL is refused. The **Open** button makes a **pre-signed URL**: a link with a temporary signature that works for a short time only (minutes up to hours), then expires.

### 4.3 Versioning (keep old copies)
1. Make `a.txt` with `hi`, upload, Open → `hi`.
2. Change it to `hi123`, upload again, Open → `hi123`. **Without versioning, the new file simply replaces the old one.**
3. Bucket → **Properties** → **Bucket Versioning** → **Edit** → **Enable** → Save.
4. Change `a.txt` again (`hi123456`) and upload. The list still shows one file, but now there is a **Show versions** switch: turn it on and you see the **old and new versions** listed. Open each to compare.
5. **Version ID:** files uploaded **before** versioning was on have version ID **`null`** (that's why they were overwritten). After enabling, **each upload gets its own version ID**; the newest is shown, older ones are hidden but kept.
6. To get an old version back: select that version → **Open** / **Download**.
- Why it's useful: you upload release 1.0, then 1.1 breaks everything; roll back to the old version (similar idea to Git history).

### 4.4 Replication (automatic backup to another bucket)
Idea: **異地備份** (off-site backup). Upload once to bucket1, and S3 copies it to bucket2 by itself, normally a bucket in **another region/country**, so one disaster can't destroy both. (Free accounts can only use the same region; same-region backup is only practice.)
1. **Enable versioning on bucket2 too.** Replication requires versioning on **both** buckets.
2. bucket1 → **Management** → **Replication rules** → **Create replication rule**.
3. **Name:** `s3-replication-rule1`. **Status:** Enabled.
4. **Source:** bucket1. **Rule scope:** **Apply to all objects in the bucket**.
5. **Destination:** **Choose a bucket in this account** → **Browse S3** → bucket2. (Here you could pick a bucket in any region.)
6. **IAM role:** **Create new role** (explained below).
7. **Encryption:** leave off. Other settings default → **Save**.
8. "Replicate existing objects?" → **No** (only new uploads will be copied) → **Submit**.
9. Test: upload `c.txt` to bucket1 → open bucket2 and refresh: after a short wait `c.txt` appears.

![Create replication rule: source bucket, apply to all objects, destination bucket](images/w13-s3-replication-rule.jpg)

**Users vs roles (important concept)**
- **IAM user / group** = permissions for a **person** (week 10: a user who may only use S3, or only EC2).
- **IAM role** = permissions for a **resource acting on another resource**. EC2, S3, Lambda are resources.
- Here *you* only uploaded to bucket1. It is **bucket1 (S3)** that writes the copy into bucket2, so S3 needs a **role** allowing it to read bucket1 and write bucket2. Without the role the copy would be refused. "Create new role" makes one for you.

### 4.5 Lifecycle rules (move old files to cheaper storage)
bucket → **Management** → **Lifecycle rules** → **Create lifecycle rule**: name `s3-lifecycle-rule1`, apply to **all objects**, tick **Transition current versions of objects between storage classes**, then add steps, e.g.
- after **30 days** → **Standard-IA**
- after **90 days** → **Glacier Instant Retrieval** / Flexible Retrieval
- after **180 days** → **Glacier Deep Archive**

S3 then moves files automatically. Only shown, not saved (Cancel): we can't wait 30 days in class. Remember it exists for when a company stores lots of data and wants to save money.

### 4.6 Host a static website from a bucket
A website with no server-side code (plain HTML/CSS/JS, e.g. information pages) doesn't need EC2 at all.
1. On your PC make two files:
   - `index.html` → `Hello World`
   - `error.html` → `error` (shown when a page doesn't exist)
2. **Create bucket** `s3-<yourname>-web1` (all defaults) → **Upload** both files.
3. bucket → **Properties** → scroll to the bottom → **Static website hosting** → **Edit** → **Enable** → **Host a static website** → **Index document** `index.html`, **Error document** `error.html` → **Save**.
4. The same section now shows the **Bucket website endpoint** (`http://<bucket>.s3-website.<region>.amazonaws.com`). Open it → **403 Forbidden**. Why? Two locks:

**S3 has two locks on public access**
| Lock | Where | What it decides |
|---|---|---|
| 1. **Block public access** | Permissions → Block public access (bucket settings) | *May* the public get in at all? |
| 2. **Bucket policy** | Permissions → Bucket policy | *What* may they do (read? write? list?) |

5. **Lock 1:** **Permissions** → **Block public access** → **Edit** → **untick** *Block all public access* → Save → type `confirm`. Refresh the site → **still 403**: lock 2 is empty, and S3 allows only what a policy explicitly allows (a **whitelist**).
6. **Lock 2:** **Permissions** → **Bucket policy** → **Edit** → paste (change the bucket name to **yours**):
   ```json
   {
     "Version": "2012-10-17",
     "Statement": [
       {
         "Sid": "Statement1",
         "Effect": "Allow",
         "Principal": "*",
         "Action": "s3:GetObject",
         "Resource": "arn:aws:s3:::s3-<yourname>-web1/*"
       }
     ]
   }
   ```
   - `Effect: Allow`, `Principal: "*"` = **anyone**; `Action: s3:GetObject` = may **read/download** objects (not upload, delete or list); `Resource: …/*` = **every object in this bucket**.
   - **ARN** = Amazon Resource Name, the unique ID of any AWS resource (`arn:aws:s3:::bucket-name`). The editor shows your bucket's ARN above the box. You can also use **Policy examples** or **Add actions** on the right instead of pasting.
7. **Save changes**, refresh → **Hello World**. Try a page that doesn't exist (`/112.html`) → your **error.html** shows.
8. Hand-in: screenshot showing the S3 website address and Hello World.

![Bucket policy: allow everyone s3:GetObject on every object in the bucket](images/w13-s3-bucket-policy.jpg)

### 4.7 A nicer name for the S3 site (unfinished)
The endpoint is long and ugly. The professor tried a **CNAME** record in Cloudflare (`s3web.<YOUR_DOMAIN>` → the S3 website endpoint without `http://`, proxy off). It **did not work in class**; he will fix it next week.
*(Likely reason, from the course notes: for the S3 website endpoint the **bucket name must be exactly the hostname**, e.g. a bucket called `s3web.<YOUR_DOMAIN>`, because S3 picks the bucket by the requested host name.)*

## 5. CloudFront and CDN (preview)
**CDN = Content Delivery Network.** Copies (caches) your static content at **edge locations** around the world (Europe, US, Asia…). A visitor is sent to the **nearest** copy:
1. The visitor's IP shows roughly where they are.
2. **DNS** answers with the closest cache location.
3. The content comes from there, not from your real server.

Benefits: faster for users, traffic spread out, much less load on the origin server. The focus is the **content**, not *which* server has it (old way: "go to that one IP"). AWS's CDN is **CloudFront**, coming in a later class, usually with an S3 static site as the origin.

## 6. S3 with the AWS CLI
In WSL (CLI installed in week 10). If the key no longer works, make a new access key for your IAM user and run `aws configure` again.
```bash
aws configure                                   # access key, secret, region, format
aws s3 ls                                       # list your buckets
echo hi > hi.htm
aws s3 cp hi.htm s3://s3-<yourname>-bucket1     # upload one file
aws s3 ls s3://s3-<yourname>-bucket1            # list files in a bucket

mkdir ttt && cd ttt
aws s3 cp s3://s3-<yourname>-bucket1 . --recursive   # download EVERYTHING into this folder

echo "123456" > c.txt
aws s3 sync . s3://s3-<yourname>-bucket1        # upload only what changed (here: c.txt)

aws s3 mv <src> <dst>                           # move / rename
aws s3 rm s3://s3-<yourname>-bucket1/c.txt      # delete one file
```
| Command | Meaning |
|---|---|
| `ls` | list buckets, or files in a bucket |
| `cp` | copy (local → S3 = upload, S3 → local = download) |
| `--recursive` | needed for **a whole bucket or folder** (many files) |
| `sync` | compare both sides and copy **only new or changed files** (like `rsync`) |
| `mv` / `rm` | move / delete |

### What went wrong (in class)
| Command | Result | Why |
|---|---|---|
| `aws s3 cp s3://bucket/* .` | `fatal error … (404) … Key "*" does not exist` | `aws s3` does **not** understand `*` wildcards |
| `aws s3 cp s3://bucket .` | Nothing downloaded | Copying a whole bucket needs **`--recursive`** |
| `aws s3 cp s3://bucket . --recursive` | Downloaded all 5 files | ✔ |

![aws s3 ls / cp --recursive / sync in the terminal](images/w13-aws-s3-cli.jpg)

## 7. Deleting a bucket
A bucket **must be empty** before you can delete it: select it → **Empty** (type *permanently delete*) → then **Delete** (type the bucket name). With versioning on, Empty also removes the old versions. CLI shortcut: `aws s3 rb s3://<bucket> --force` (empties then removes).

## 8. Exam recap
- HTTPS needs a **certificate + private key**. Cloudflare **Origin Certificate**: RSA 2048, up to **15 years**; cert → `/etc/ssl/certs/…pem`, key → `/etc/ssl/private/…key`.
- Apache: `<VirtualHost *:443>` with `SSLEngine on`, `SSLCertificateFile`, `SSLCertificateKeyFile`; `a2enmod ssl`; `apache2ctl configtest`; `systemctl restart apache2`.
- Cloudflare DNS **A record → EC2 IP** with **Proxy ON**. HTTP→HTTPS: `Redirect permanent / https://domain/`.
- S3 = **object** storage, **key** = full path (prefix + name), **value** = content, **flat** (no real folders), max **5 TB** per object.
- Bucket is **regional**, bucket **name is global**.
- Object URL on a private bucket → **AccessDenied**; console **Open** = **pre-signed URL** (temporary).
- **Versioning:** before enabling, version ID = `null` (overwrite); after, every upload gets a version ID and old ones are kept.
- **Replication:** versioning on **both** buckets; needs an **IAM role** (resource acting on a resource). **User** = people, **role** = resources.
- **Lifecycle:** Standard → Standard-IA → Glacier (Instant / Flexible) → Deep Archive.
- **Static website:** enable hosting + index/error docs; public needs **both** Block Public Access **off** **and** a **bucket policy** (`s3:GetObject`, `Principal "*"`, `arn:aws:s3:::bucket/*`).
- CLI: `aws s3 ls | cp | sync | mv | rm`, `--recursive` for folders, no `*` wildcards. Empty a bucket before deleting it.
- **CDN/CloudFront** = cached copies near users.

## 9. Clean up (avoid bills)
Terminate the EC2; empty and delete the test buckets (especially with replication + versioning, which keep extra copies); delete the replication IAM role if you no longer need it; keep the Cloudflare origin key private (revoke the certificate in Cloudflare if it leaks).
