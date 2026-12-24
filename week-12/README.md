# Week 14 — S3 website on your own domain with HTTPS (Cloudflare), Cloudflare security rules & Turnstile, CORS between buckets, sending email with Python

> **Class of Dec 1, 2026.**

## 0. Today in plain words
1. **Finish last week's S3 website properly:** the S3 address is long and only **HTTP**. Put **Cloudflare** in front: your own name (`www.<YOUR_DOMAIN>`), **HTTPS**, and a free **CDN**.
2. **What Cloudflare's proxy (orange cloud) really does:** hides your server's IP and lets you add **security rules** (e.g. block a country). Bonus: **Turnstile**, Cloudflare's "are you human?" box.
3. **CORS:** why a web page **can't load files from another site** unless that site allows it, shown with two S3 buckets.
4. **Send an email from Python** through Gmail (useful for monitoring alerts).

## 1. Part A: S3 static website + own domain + HTTPS

### 1.1 Why
The S3 website endpoint `http://<bucket>.s3-website.<region>.amazonaws.com`:
- is **long and unprofessional**, a bad "face" for a company;
- uses **HTTP**, not HTTPS (browsers say *Not secure*).

### 1.2 The golden rule
**The bucket name must be exactly the hostname you will use**, e.g. a bucket called **`www.<YOUR_DOMAIN>`**. S3 decides which bucket to serve by looking at the host name in the request. (This is also why last week's `s3web` CNAME failed: the bucket had a different name.)

### 1.3 Steps
1. **Create bucket** → name **`www.<YOUR_DOMAIN>`** → everything else default → Create.
2. **Copy the website files** from last week's bucket: select `index.html` and `error.html` → **Actions → Copy** → destination = the new bucket. (Or upload them again.)
3. **Properties → Static website hosting → Edit → Enable** → index `index.html`, error `error.html` → Save.
4. **Permissions:** **Block public access → Edit → untick all → Save → confirm**, then **Bucket policy** with **your new bucket name**:
   ```json
   {
     "Version": "2012-10-17",
     "Statement": [{
       "Sid": "Statement1",
       "Effect": "Allow",
       "Principal": "*",
       "Action": "s3:GetObject",
       "Resource": "arn:aws:s3:::www.<YOUR_DOMAIN>/*"
     }]
   }
   ```
   Open the **bucket website endpoint** → Hello World (this is last week's lab, repeated).
5. **Cloudflare → DNS → Records → Add record:**
   - **Type CNAME**, **Name** `www` (so the full name = the bucket name),
   - **Target** = the **bucket website endpoint** from Properties → Static website hosting, **without `http://`** (e.g. `www.<YOUR_DOMAIN>.s3-website.us-east-2.amazonaws.com`),
   - **Proxy status: Proxied (orange)**. Needed for HTTPS → **Save**.

   ![CNAME www → S3 website endpoint, Proxied](images/w14-cloudflare-cname-www.jpg)

6. **Cloudflare → SSL/TLS → Overview → Configure → choose Flexible.**
   - **Flexible** = browser ↔ Cloudflare is **HTTPS**; Cloudflare ↔ origin is **HTTP**. That is what we need here because the **S3 website endpoint only speaks HTTP**. (Full/Full (strict) would make Cloudflare try HTTPS to S3 and fail.)
   - Compare week 13: there the EC2 had its own certificate, so Full (strict) was possible.

   ![SSL/TLS encryption mode: Flexible](images/w14-cloudflare-ssl-flexible.jpg)

7. Open **`https://www.<YOUR_DOMAIN>`** → Hello World with the **padlock** (click it to see the certificate).
8. Hand-in: one screenshot of the plain S3 address and one of your own HTTPS address.

### 1.4 Three advantages of this setup
1. **HTTPS** connection.
2. A **proper, professional domain name**.
3. **CDN for free**: with Proxied on, Cloudflare caches your site at locations around the world (a European visitor gets it from a European copy). The professor tested AWS's own CDN (**CloudFront**) last week, and the **free plan would not let him use it**, so Cloudflare takes its place in this course.

## 2. Part B: What the orange cloud (Proxy) does

### 2.1 DNS analytics
Cloudflare → **DNS → Analytics**: how often each name was queried, query types (A, CNAME…), and **source IPs/countries**, so you can see who is looking for your site.

### 2.2 Demo: Proxy hides your server's real IP
The professor made an A record `ssh.<YOUR_DOMAIN>` → his EC2's IP.
- **DNS only (grey):** `nslookup ssh.<YOUR_DOMAIN>` → answers the **real EC2 IP**.
- **Proxied (orange):** asked again → still the old IP! Why? His PC asks the **campus DNS server** (`10.10.10.3`), which had **cached** the old answer.
- Ask a DNS server without that cache: `nslookup ssh.<YOUR_DOMAIN> 8.8.8.8` → **Cloudflare's IPs** (several IPv4/IPv6 addresses), **not** the EC2's.

```
 Your PC ──► campus DNS (10.10.10.3, has a cache) ──► Cloudflare DNS
   Proxied: the answer is Cloudflare's own IPs → attackers never learn the real server IP
```
So: **Proxied hides the real server IP** (attackers can't hit it directly), and since all traffic passes through Cloudflare, it can **filter** it. Lesson: turn Proxy on from the start, before the real IP gets cached around the internet.

> Proxy works for web traffic (HTTP/HTTPS). For a real SSH server you'd keep **DNS only**; the SSH record here was just to show the IP hiding.

### 2.3 Security rules (a firewall in front of your site)
Cloudflare → **Security → Security rules → Create rule → Custom rule**.
1. You can describe the rule in words (**Create rule with AI**), e.g. *"only allow IP from Taiwan can access"* → **Submit** → it fills in `Country equals Taiwan`. Check what it made: AI can be wrong.
2. For the demo he flipped it: **name** `Block TWIP`, **field** *Country* **equals** *Taiwan*, **action** **Block** → **Deploy**.
3. Test (use a fresh browser or private window to avoid cache):
   - From Taiwan → **"Sorry, you have been blocked"**.
   - Turn on a VPN (**Touch VPN** browser extension) → choose **Canada** / **Australia** → check with a "what is my IP" site → the page loads.
4. Other conditions: continent, AS number, IP address, hostname, URI path, user agent (browser), cookies, SSL… Actions: Block, Managed Challenge, Skip…
5. **Rate limiting rules:** e.g. "more than N requests in M seconds from one IP → block". Helps against floods and DDoS.
6. **Delete the test rule afterwards**, or it will confuse you later.

![Create rule with AI: "only allow ip from Taiwan can access"](images/w14-cloudflare-rule-with-ai.jpg)

> These features only work for **Proxied** records: Cloudflare can only filter traffic that passes through it. **DNS only** = no protection.

### 2.4 Cloudflare Turnstile (a friendlier CAPTCHA)
**Problem:** bots fill in forms, brute-force passwords and scrape sites. The old defence is a **CAPTCHA** ("type the letters you see"), which annoys humans. **Turnstile** shows the small Cloudflare spinner that checks you're human automatically.

Files from the professor (Telegram): `form.htm` (plain form: name + phone + Submit), `form2.htm` (same form + Turnstile), `turnstile.txt` (to note your keys).
1. Cloudflare → search **Turnstile** (Quick search) → **Add widget** → name it, add your **hostname/domain** → Create.
2. You get a **Site Key** (public, goes in the page) and a **Secret Key** (private, for the server). Save both in `turnstile.txt`.
3. `form2.htm` differs from `form.htm` in **two places**:
   ```html
   <!-- 1. in <head>: load Cloudflare's Turnstile script -->
   <script src="https://challenges.cloudflare.com/turnstile/v0/api.js" async defer></script>

   <!-- 2. right before the Submit button: the widget, with YOUR site key -->
   <div class="cf-turnstile" data-sitekey="<YOUR_SITE_KEY>"></div>
   <button type="submit">送出</button>
   ```
   (Standard Turnstile snippet; check it matches his file. Use **your own** site key; keys belong to your registration.)
4. Hosting it from the S3 bucket gave him problems, so he served it from an **EC2 with Apache**:
   ```bash
   scp -i <KEY>.pem form.htm form2.htm ubuntu@<EC2_PUBLIC_IP>:/tmp/     # copy to /tmp first
   ssh -i <KEY>.pem ubuntu@<EC2_PUBLIC_IP>
   sudo cp /tmp/form*.htm /var/www/html/                                 # then into the web root
   ```
5. Open `http://<your site>/form2.htm` → the widget shows **"Verifying… you are human"** → tick → Submit.
- *Note:* real protection also needs the **server** to check the token with Cloudflare using the **Secret Key** (the `siteverify` API). The class demo only shows the front-end part.
- Hand-in: screenshot of your form with the Turnstile check.

## 3. Part C: CORS (Cross-Origin Resource Sharing)

### 3.1 Words first
- **Origin** = **protocol + host name + port**. E.g. `https://www.example.com:443` (HTTPS = 443, HTTP = 80).
- **Same origin:** `http://www.example.com/a.html` and `http://www.example.com/b.html` (same protocol, host, port).
- **Cross origin:** `http://www.example.com` vs `http://other.example.com` (different host → different origin).
- **CORS rule:** if a page from origin A uses JavaScript to fetch something from origin B, the **browser asks B first** whether A is allowed. B answers with headers like `Access-Control-Allow-Origin: <A>` and which methods (GET/PUT/DELETE…) it allows. If B says nothing, **the browser blocks it**.
- **Important:** you configure CORS on the site that **owns the resource** (B), not on the page that asks (A).

```
 Browser ──GET index2.html──► bucket 1 (origin A)
    │  index2.html's script wants extra.html from bucket 2 (origin B)
    └──► bucket 2: "may origin A read this?"  ── CORS rule says yes → loaded / no rule → blocked
```

### 3.2 Lab files (from Telegram)
`index.html`, `index2.html`, `extra.html`, `apple.jpg`, `cors_config.json`.
- `index.html`: title *My First Web Page*, text **I love apple**, picture `apple.jpg`, and a script that loads **`extra.html`** (which says *"This extra page has been successfully loaded!"*) into the page.
- `index2.html`: the same, but loads `extra.html` **from the other bucket's website URL**.

### 3.3 Steps
1. **Bucket 1** (any website bucket from before, e.g. `s3-<yourname>-web1`): delete the old files, upload `index.html`, `extra.html`, `apple.jpg`. Open the website endpoint → apple + "successfully loaded" (**same origin works**).
2. **Edit `index2.html`**: replace the `extra.html` URL with **bucket 2's website endpoint** (bucket 2 = another website bucket, e.g. `www.<YOUR_DOMAIN>`). Upload `index2.html` to **bucket 1**.
3. Upload **`extra.html` to bucket 2**.
4. Open `<bucket 1 endpoint>/index2.html` → the apple shows but the extra text **does not load**: cross origin, no permission. (Browser console: *blocked by CORS policy*.)
5. **Bucket 2 → Permissions → Cross-origin resource sharing (CORS) → Edit** → paste (put **bucket 1's** website endpoint as the allowed origin):
   ```json
   [
     {
       "AllowedHeaders": ["*"],
       "AllowedMethods": ["GET"],
       "AllowedOrigins": ["http://s3-<yourname>-web1.s3-website.<REGION>.amazonaws.com"],
       "ExposeHeaders": [],
       "MaxAgeSeconds": 3000
     }
   ]
   ```
   - `AllowedOrigins` = **who** may load my files (bucket 1's site; no trailing `/`).
   - `AllowedMethods: GET` = they may only **read**.
   - `MaxAgeSeconds` = how long the browser may remember this answer.
6. Save → refresh `index2.html` → now **"This extra page has been successfully loaded!"** appears.
7. Hand-in: screenshot of `index2.html` loading the extra page.

![CORS configuration on bucket 2 allowing GET from bucket 1's website](images/w14-s3-cors-config.jpg)

**What went wrong (in class):** it still failed after adding CORS. The professor had **not changed the URL inside `index2.html`** to his own second bucket. After fixing that and re-uploading, it worked. He also pasted his config into an AI chat to check it, a reasonable way to debug. **Use your own URLs, not the ones in the sample files.**

## 4. Part D: Send an email from Python with Gmail
**Why:** monitoring scripts can email you when, say, CPU or memory is too high (or send a LINE message instead).

1. Turn on Google 2-Step Verification if it isn't already, then open the **Google App Passwords** page (myaccount.google.com/apppasswords), name it e.g. `Python email` → **Create** → copy the 16-letter password and **remove the spaces**.
   **You do not use your normal Gmail password**; the program logs in with the **app password**.
2. New project:
   ```bash
   uv init test-gmail --python=3.12
   cd test-gmail
   uv sync
   source .venv/bin/activate
   vim sendmail.py
   ```
3. Code (only standard library; rebuilt from the screen, *(check)* against the professor's file):
   ```python
   import smtplib
   from email.mime.text import MIMEText

   def send_email(sender_email, sender_password, receiver_email, subject, message):
       try:
           msg = MIMEText(message, 'plain', 'utf-8')
           msg['Subject'] = subject
           msg['From'] = sender_email
           msg['To'] = receiver_email

           with smtplib.SMTP_SSL('smtp.gmail.com', 465) as server:   # Gmail's SMTP over SSL
               server.login(sender_email, sender_password)
               server.send_message(msg)
           print("郵件已成功寄送")
       except Exception as e:
           print(f"寄送電子郵件時發生錯誤：{e}")

   # fill in your own details
   sender_email = "<YOUR_GMAIL>"
   sender_password = "<YOUR_APP_PASSWORD>"      # 16 letters, no spaces
   receiver_email = "<RECEIVER_EMAIL>"
   subject = "測試郵件"
   message = "這是一封測試郵件，由 Python 程式碼寄送，Hello World"

   send_email(sender_email, sender_password, receiver_email, subject, message)
   ```
4. `python sendmail.py` → *郵件已成功寄送* → check the receiver's inbox.
5. Hand-in: screenshot of the received mail.
- **Security:** the app password works like your password for sending mail. Don't commit or share it; **revoke it** on the App Passwords page when done (the professor deleted his after showing it).

## 5. Course announcements
- Remaining topics: building a full **email server** (send + receive + webmail) and **Terraform** (heard as "Telephone"): write config files locally, and the cloud builds it; the same idea carries over to GCP/Azure.
- Classes end in **week 15**. **Week 16: no class, but the final notes must be handed in by Dec 24**. **No notes = fail.**

## 6. What went wrong (in class)
| Problem | Cause | Fix |
|---|---|---|
| `nslookup` still showed the real EC2 IP after switching to Proxied | The campus DNS server (`10.10.10.3`) had **cached** the old answer | Ask another resolver: `nslookup <name> 8.8.8.8` → Cloudflare IPs |
| Turnstile form didn't work from the S3 bucket | Not solved in class *(check)*: likely the widget's allowed hostname or the HTTP-only S3 endpoint | Served `form2.htm` from an EC2 Apache (`/var/www/html`) instead |
| `index2.html` still couldn't load `extra.html` after adding CORS | The URL inside `index2.html` still pointed at the **sample** bucket | Put **your** bucket 2 URL in `index2.html`, re-upload |
| CORS test confusing | Allowed origin must be **bucket 1's** website endpoint exactly (`http://`, no trailing `/`) | Copy it from bucket 1 → Properties → Static website hosting |

## 7. Exam recap
- S3 website on your own domain: **bucket name = hostname** (`www.<domain>`), CNAME → **bucket website endpoint** (no `http://`), **Proxied**, SSL/TLS **Flexible** (S3 website = HTTP only).
- Benefits: **HTTPS**, **professional domain**, **CDN** caching.
- **Proxied** hides the origin IP (Cloudflare IPs are returned) and enables **security rules**, **rate limiting**, **Turnstile**. DNS only = none of that. DNS caches can show old answers; test with another resolver (`nslookup name 8.8.8.8`).
- **Turnstile** = CAPTCHA replacement: script tag + `cf-turnstile` div with the **site key**; the **secret key** stays on the server.
- **Origin = protocol + host + port.** CORS is set on the server that **owns** the resource: `AllowedOrigins`, `AllowedMethods`, `AllowedHeaders`, `MaxAgeSeconds`.
- Gmail from code: **app password** + `smtplib.SMTP_SSL('smtp.gmail.com', 465)`.

## 8. Security note
- **Gmail app password** = a password for your mailbox. Keep it out of code you share and GitHub; revoke it after the lab.
- **Turnstile secret key** stays on the server only (the site key is public).
- **Delete the test security rule** (Block TW), or you'll lock yourself out later.
- Proxied (orange) records hide your origin IP. A DNS-only record (like the `ssh` demo) shows it to everyone.

## 9. Clean up
Delete the Cloudflare test security rule; terminate the demo EC2; empty/delete extra buckets; revoke the Gmail app password; delete the Turnstile widget if unused.
