# Week 15 — Dynamic DNS with Cloudflare + cron, Docker images to AWS (ECR → ECS Express Mode), Cloudflare Tunnel

> **Class of Dec 8, 2026.**

## 0. Today in plain words
1. **Dynamic DNS (DDNS):** an EC2 without an Elastic IP gets a **new public IP after every stop/start**. Instead of paying for a fixed IP, the server **tells Cloudflare its current IP** every 10 minutes, so `web.<YOUR_DOMAIN>` always points to it.
2. **Containers on AWS:** build/modify a Docker image locally → push it to **ECR** (AWS's image storage) → run it with **ECS Express Mode** (AWS builds the cluster, service and URL for you).
3. **Cloudflare Tunnel:** publish a service running on your own PC (e.g. Flask on port 5000) to the internet **without any server**, like ngrok but through Cloudflare. (Not finished in class.)

| Word | Easy meaning |
|---|---|
| **DDNS** | DNS name that updates itself when the machine's IP changes |
| **Elastic IP** | A fixed public IP you rent from AWS (costs money when not attached/in use) |
| **Spot instance** | Spare AWS capacity sold very cheap, but AWS can take it back at short notice |
| **API token** | A key that lets a script change your Cloudflare settings (here: DNS records only) |
| **cron / crontab** | Linux's timer: run a command at set times |
| **Image / container** | Image = the packaged app (a template); container = an image that is running |
| **ECR** | Elastic Container **Registry**: AWS's place to **store images** (like Docker Hub) |
| **ECS** | Elastic Container **Service**: AWS's service that **runs containers** |
| **Cloudflare Tunnel** | Outbound tunnel from your PC to Cloudflare, so the internet can reach a local service |

## 1. Background: Elastic IP vs dynamic IP, and Spot
- Remember: without an **Elastic IP**, an EC2's public IP **changes every time it restarts**. With one, it stays fixed (free-tier accounts don't see the charge, but companies pay for it).
- **DDNS** solves the changing IP differently: keep the IP dynamic, but update the DNS record automatically. Visitors always use the **domain name**, never the IP.
- **Spot (Spot savings):** AWS rents out idle machines very cheaply. When paying customers need the capacity, **your Spot machine can be shut down**. Good for jobs that use many nodes and can survive losing one or two (big computations); bad for a website that must stay up. Not covered this term, just know the word.

## 2. Part A: Cloudflare DDNS for an EC2

### 2.1 Launch the server
- EC2 → Launch: any name, Ubuntu, the free tier's biggest type **m7i-flex.large** (2 vCPU, 8 GB RAM), disk **100 GB** (he wanted room for later; the default is fine for DDNS). SG with SSH (and HTTP if you will host a site).
- Connect with **EC2 Instance Connect** (the browser "Connect" button). The professor used it because copy-paste into SSH was giving him trouble.

### 2.2 Make a placeholder DNS record in Cloudflare
Cloudflare → your domain → **DNS → Records → Add record**:
- **Type A**, **Name** `web` (→ `web.<YOUR_DOMAIN>`), **IPv4** any dummy value (he typed `4.4.4.4`), **Proxy status: DNS only** (grey cloud).
- The script will overwrite the IP with the real one.

### 2.3 Create a Cloudflare API token (permission to edit DNS)
1. Cloudflare → **Manage account / Settings** → **Account API tokens** → **Create Token** → **Create Custom Token** ("Start from scratch").
2. **Permissions:** **Zone → DNS → Edit** (the professor ticked DNS **Read** and **Edit**).
3. **Zone resources:** **Specific zone** → your domain (only this domain, not all of them).
4. **Continue to summary** → check it's your domain → **Create Token** → **copy the token** (shown once; keep the page open until it's pasted).

Why: the script will use this token to log in to Cloudflare's API and change **only** the DNS records of **this** domain (least privilege).

### 2.4 Install the DDNS script on the EC2
The script is a public GitHub project (`marchfun1/cloudflare-ddns`): one script `cloudflare-ddns.sh` + a config file.
```bash
git clone https://github.com/marchfun1/cloudflare-ddns.git
cd cloudflare-ddns
chmod +x cloudflare-ddns.sh             # allow the script to run
cp ddns.conf.example ddns.conf          # make your own config from the example
vim ddns.conf
```
Fill in the first group (names from the repo's example file):
```bash
apitoken1="<YOUR_CLOUDFLARE_API_TOKEN>"
zonename1="<YOUR_DOMAIN>"       # e.g. nqucsie115.dpdns.org
recordname1="web"                # the record from 2.2 (empty = the root domain)
recordtype1="A"                  # A = IPv4, AAAA = IPv6
proxied1="false"                 # DNS only
```
The second group (`apitoken2`…) can stay empty. Optional log settings: `logfile="cloudflare-ddns.log"`, `max_log_size=1048576` (1 MB).

```bash
chmod 600 ddns.conf     # only you can read it: it holds the token
./cloudflare-ddns.sh
```
Output: `[web.<YOUR_DOMAIN>] IP successfully updated to: <EC2_PUBLIC_IP>`. Refresh Cloudflare's DNS page: the `web` record now has the EC2's real public IP.

**What went wrong (permissions):** the professor first ran `chmod 640` on the **script** and said "660" out loud. The real rule comes from the script itself: on the first run it warned *"Config file … permissions are too open (permissions 664), which may leak the API Token. Recommended action: chmod 600"*. So: **`chmod +x` the script, `chmod 600` the config.**

![First run: the script warns about permissions, then chmod 600 ddns.conf (public IP blacked out)](images/w15-ddns-first-run.jpg)

Hand-in: screenshot of the Cloudflare record showing the EC2's current IP.

### 2.5 Make it automatic with cron
If the EC2 restarts, its IP changes, so run the script every 10 minutes:
```bash
pwd                   # copy the full path of the script folder
crontab -e            # first time: pick an editor (he chose 2 = vim)
```
Add this line at the bottom:
```
*/10 * * * * /home/ubuntu/cloudflare-ddns/cloudflare-ddns.sh
```
Save, then `crontab -l` lists your jobs.

**How to read a crontab line**: five time fields, then the command:
```
 ┌ minute (0-59)   ┌ hour (0-23)   ┌ day of month (1-31)   ┌ month (1-12)   ┌ day of week (0-7, Sun = 0 or 7)
 */10              *               *                       *                *       command
```
- `*` = any ("don't care"). `*/10` in the minute field = **every 10 minutes**.
- Example from the crontab help text: `0 5 * * 1 tar -zcf /var/backups/home.tgz /home/` = every Monday at 05:00, back up /home.
- Use **full paths** in cron (cron doesn't start in your folder).

![crontab -e with the */10 line](images/w15-crontab-every-10-min.jpg)

**Why the professor stressed cron:** it is the base of all scheduled automation. When you ask an AI agent to "every morning, check my Gmail and the news and email me a report", underneath it is a timer like cron. Ops example: every 5 minutes, check if the web server answers; if not, restart it.

## 3. Part B: Docker image → ECR → ECS Express Mode

### 3.1 The idea
```
 Docker Hub ──pull──► your PC: run container, change it ──commit──► new image (apache2:v1)
                                                                        │ docker tag + docker push
                                                                        ▼
                                                    ECR repository (stores images)
                                                                        │
                                                                        ▼
                                             ECS Express Mode (runs it, gives a URL)
```
- **ECR** = where images are stored (private or public). **ECS** = what runs containers. Easy to mix up: **R = Registry (storage), S = Service (running)**.
- Doing ECS by hand means: make a **cluster** (group of machines) → define a **task** (what to run) → create a **service** (keep it running and expose it). **Express Mode** does all three from one form. Still "serverless-like": you don't manage the machines.

### 3.2 Create an ECR repository
Console → **Elastic Container Registry** → **Private registry → Repositories → Create repository**:
- **Name:** a namespace + image name, e.g. `nqucsie115/web` (project / which container; one project can have many containers).
- **Image tag mutability:** default (*Mutable*: the same tag, like `v1`, can be overwritten; *Immutable* forbids that).
- **Encryption:** default → **Create**.

### 3.3 Build the image locally (revision of Docker basics)
```bash
sudo docker pull ubuntu/apache2                                  # an Apache image from Docker Hub
sudo docker run -d --name apache2-container -p 8080:80 ubuntu/apache2
sudo docker ps                                                   # container is Up, 0.0.0.0:8080->80
```
- `-p 8080:80` = port **8080 on your machine** → port **80 inside the container**. Open `http://<WSL_IP>:8080` → Apache page.
- Add your own page inside the running container:
  ```bash
  sudo docker exec -it apache2-container bash     # a shell inside the container
  cd /var/www/html
  echo "hi NQU" > hi.htm
  exit
  ```
  Test `http://<WSL_IP>:8080/hi.htm`.
- **Freeze the changed container into a new image** and test it:
  ```bash
  sudo docker commit <first 3 chars of CONTAINER ID> apache2:v1
  sudo docker run -d -p 8081:80 apache2:v1       # run the new image on 8081, check hi.htm
  sudo docker ps
  sudo docker rm -f <container id> <container id>   # remove both test containers (-f = even if running)
  ```
  (`docker images` lists images; `docker ps` lists running containers. The professor's ID started with `c52`; use your own from `docker ps`.)

### 3.4 Push the image to ECR
First check the CLI still works (`aws s3 ls`). If not, `aws configure` again. If your old access key is gone, make a new IAM user (e.g. `Mary`) → **Attach policies directly → AdministratorAccess** → Create → **Security credentials → Create access key → CLI** → put the key ID, secret and your region into `aws configure`.

The professor followed an iThome article. The commands:
```bash
REGISTRY=<ACCOUNT_ID>.dkr.ecr.<REGION>.amazonaws.com        # e.g. ...dkr.ecr.us-east-2.amazonaws.com
REPOSITORY_URI=$REGISTRY/nqucsie115/web

# 1. log Docker in to ECR (the password is a temporary token from the CLI, valid 12 h)
aws ecr get-login-password --region <REGION> | docker login --username AWS --password-stdin "$REGISTRY"

# 2. give the local image its full ECR name
docker tag apache2:v1 "$REPOSITORY_URI:v1"
docker images            # now also shows <ACCOUNT_ID>.dkr.ecr.<REGION>.amazonaws.com/nqucsie115/web  v1

# 3. upload
docker push "$REPOSITORY_URI:v1"
```
Why so fussy: Docker decides **where** to push from the image's **name**. The name must be `registry-address/repository:tag`, and AWS requires the login first.
Afterwards: ECR → your repository → **Images** shows `v1` (about 53.57 MB, compressed).

![docker tag to the long ECR name (account ID blacked out)](images/w15-docker-tag-ecr.jpg)

**What went wrong (in class)**
| Symptom | Cause | Fix |
|---|---|---|
| `Invalid endpoint: https://api.ecr..amazonaws.com` (note the `..`) and `Cannot perform an interactive login from a non TTY device` | `$AWS_REGION` was never set, so the region was empty | Type the region yourself: `--region us-east-2` (Sydney: `ap-southeast-2`) |
| `"REPOSITORY_URI:v1" is not a valid repository/tag … must be lowercase` | Forgot the `$`, so Docker got the literal text `REPOSITORY_URI` | `"$REPOSITORY_URI:v1"` |
| Push refused although "Login Succeeded" | Logged in as the **normal user**, but ran `sudo docker push`. The login is saved in *that user's* `~/.docker/config.json`; root has none | Use the **same user** for `docker login` and `docker push` (no `sudo` on one and not the other) |
| Warning `credentials are stored unencrypted in ~/.docker/config.json` | Normal for a class machine | Can ignore (or set up a credential helper) |

### 3.5 Run it with ECS Express Mode
Console → **Elastic Container Service** → **Express Mode**:
1. **Image URI:** **Browse ECR images** → your repository → tag **v1**.
2. **Task execution role:** **Create new role** → refresh → choose it (`ecsTaskExecutionRole`).
3. **Infrastructure role:** **Create new role** → refresh → choose it (`ecsInfrastructureRoleForExpressServices`).
4. **CPU architecture:** **x86_64** (choose ARM only if you built the image on an ARM machine, e.g. an Apple-silicon Mac).
5. **Create**. It now creates the **cluster**, **task definition**, **service**, a security group (HTTP 80) and logs. Takes several minutes; wait until everything is **green**.
6. Top right: **Application URL** → open it → Apache page; add `/hi.htm` → your page.

![ECS Express Mode form: image URI, task execution role, infrastructure role, CPU architecture](images/w15-ecs-express-mode.jpg)

**Why two roles?** Same idea as week 13: **users** are people, **roles** are permissions for **AWS services acting on other resources**. ECS must pull the image from ECR and write logs (**task execution role**) and must create machines, load balancer and networking (**infrastructure role**).
If "Create new role" isn't offered or fails (a student's case): **IAM → Roles → Create role → AWS service → Elastic Container Service**, attach the policy for that purpose (e.g. `AmazonECSTaskExecutionRolePolicy`; for the second one the *ECS Infrastructure Role for Express* policy), name them as above, then pick them in the form.

### 3.6 Updating the app (version 2)
Run the image locally again, add another page (e.g. `hello.htm` with "Hello NQU"), `docker commit … apache2:v2`, then repeat **login → tag (`:v2`) → push**, and deploy the new image in ECS. It takes a while before the new version is live.

### 3.7 Delete it (order matters)
**task → service → cluster**:
1. **Task definitions** → select → **Actions → Deregister**.
2. Cluster → **Services** → select → **Delete service**.
3. **Delete cluster**.
Then delete the image/repository in ECR if you don't need it. Knowing how to clean up after a deployment is part of the skill.

## 4. Part C: Cloudflare Tunnel (unfinished in class)
**Problem:** a server on your own PC (private IP) can't be reached from the internet. **ngrok** solves it, but the free plan allows only one tunnel. **FRP** works too, but you must run your own FRP server (e.g. on AWS). **Cloudflare Tunnel** needs **no server of your own**: a small program `cloudflared` on your PC opens an outbound tunnel to Cloudflare, and Cloudflare sends visitors of `something.<YOUR_DOMAIN>` through it.

Following blog.miniasp.com "How to install and configure Cloudflare Tunnel service on Ubuntu":
```bash
# 1. install cloudflared (Cloudflare's CLI, like the AWS CLI for AWS)
wget https://github.com/cloudflare/cloudflared/releases/latest/download/cloudflared-linux-amd64.deb
sudo dpkg -i cloudflared-linux-amd64.deb

# 2. log in: a browser opens → pick your domain → Authorize
cloudflared tunnel login          # saves ~/.cloudflared/cert.pem

# 3. a local service to publish (Flask from week 10, port 5000)
uv init test-flask --python=3.13 && cd test-flask   # write the hello app, mind __name__ / __main__
python app.py &                                      # then: curl http://127.0.0.1:5000

# 4. create the tunnel and a DNS name for it
tunnel_name="dev-<yourname>"
cloudflared tunnel create $tunnel_name
cloudflared tunnel route dns $tunnel_name $tunnel_name-5000     # → CNAME dev-<yourname>-5000.<YOUR_DOMAIN>
tunnel_id=$(cloudflared tunnel info $tunnel_name | grep -oP 'Your tunnel \K([a-z0-9-]+)')
echo $tunnel_id

# 5. config file: which hostname goes to which local port
cat <<EOF > ~/.cloudflared/config.yml
tunnel: $tunnel_name
credentials-file: /home/<YOUR_LINUX_USER>/.cloudflared/$tunnel_id.json

ingress:
  - hostname: $tunnel_name-5000.<YOUR_DOMAIN>
    service: http://localhost:5000
  - service: http_status:404
EOF

# 6. run it (in the foreground)
cloudflared tunnel run
```
- **`cat <<EOF > file … EOF`** ("here document"): everything between the two `EOF` markers is written into the file. The marker can be any word, as long as start and end match.
- `ingress` = routing rules: requests for that hostname go to `localhost:5000`; anything else gets **404**.
- In Cloudflare: **Networking → Tunnels** shows the tunnel and its status.

**What went wrong (two bugs visible on screen):**
1. `Tunnel credentials file '/home/test1/.cloudflared/….json' doesn't exist`: the blog's Linux user was `test1`; his is `user`. Fix the path to **your** home folder (`echo $HOME`).
2. It still didn't load at the end of class. On screen, the `config.yml` still said `hostname: $tunnel_name-5000.miniasp.com` (**the blog's domain**), while the DNS route created `dev-…-5000.nqucsie115.dpdns.org`. The hostname in `ingress` must be **your own** domain, or Cloudflare falls through to the 404 rule. *(My reading of the screenshot; the professor said he'd post the fixed steps.)*

## 5. Course announcements
- **Next week (Dec 15, last teaching class):** **Terraform** (heard as "Telephone"). Describe VPC, subnets, IPs, firewall rules, VMs, load balancers in files; one tool for AWS, GCP and Azure. Avoids the long CLI/SDK parameters.
- **Week 16:** hand in your **notes**. **Optional extra credit:** come to class in week 16 and give a short presentation (slides) on an AWS or Cloudflare feature **not** taught in class. Students who never handed in the **midterm demo video** should submit it in finals week or demo it in class in week 16.
- **Careers:** example job ad, TSMC **SRE (Site Reliability Engineer)**. Asks for a CS degree, ~3 years' experience, Python/Go/JavaScript, **Ansible/Terraform**, Linux admin, compute/storage/networking, **DNS**, monitoring, Git. Most of it is what this course covers; the missing piece is experience.
- The professor also shared LINE privacy settings to check (in the Telegram group) and information about the STEM teacher-training master's programme (teaching as an alternative career).

## 6. Exam recap
- No Elastic IP → public IP changes on restart. **DDNS** = server reports its IP to DNS. Cloudflare needs an **API token** with **Zone → DNS → Edit** on **that zone only**.
- Config with secrets → `chmod 600`. Script → `chmod +x`.
- **crontab**: `m h dom mon dow command`; `*/10 * * * *` = every 10 min; `crontab -e` / `crontab -l`; use full paths.
- **Spot** = cheap spare capacity that can be taken back.
- Image vs container; `docker run -p host:container`, `exec -it … bash`, `commit`, `ps`, `images`, `rm -f`.
- **ECR = image storage, ECS = runs containers.** Push = `aws ecr get-login-password | docker login …` → `docker tag image REGISTRY/repo:tag` → `docker push`. Same user for login and push.
- ECS by hand = cluster → task definition → service; **Express Mode** does it for you and gives an **Application URL**. Needs a **task execution role** and an **infrastructure role**. Delete in the order **task → service → cluster**.
- **Cloudflare Tunnel** = publish a local service with no server and no open ports: `cloudflared tunnel login / create / route dns / run` + `config.yml` ingress.

## 7. Clean up (avoid bills)
Terminate the m7i-flex.large EC2 (100 GB disk!) and remove the cron job if you keep the instance; delete the ECS service and cluster and the ECR images; delete the Cloudflare API token if you no longer use it; `cloudflared tunnel delete <name>` for unused tunnels; delete the extra IAM user/access key if you made one.