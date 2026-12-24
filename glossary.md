# AWS Glossary (grows every week)

Short definitions in plain language. Week number = where it first appears.

| Term | Meaning | Week |
|---|---|---|
| Cloud computing | Renting IT resources over the internet, on demand, pay-as-you-go | 1 |
| Region | Geographic area with several data centers (`us-east-1`) | 1/3 |
| Availability Zone (AZ) | Separate data center(s) inside a region | 3 |
| EC2 | Virtual server | 1 |
| AMI | Template (OS + software) used to create instances | 1 |
| Instance type | Hardware size, e.g. `t2.micro` | 1 |
| Key pair | Public/private keys for SSH login | 1 |
| Security group | Instance-level, stateful firewall (allow only) | 1/3 |
| User data | Script that runs at first boot | 1/3 |
| SNS | Publish/subscribe notifications | 2 |
| CloudWatch | Metrics, logs and alarms | 2 |
| SSH / SCP | Encrypted remote login / file copy | 2 |
| VPC | Your own virtual network in AWS | 3 |
| CIDR | Notation for IP ranges (`10.0.0.0/16`) | 3 |
| Subnet | A slice of the VPC in one AZ | 3 |
| Internet Gateway (IGW) | VPC door to the internet; must be attached | 3 |
| Route table | Rules: destination → target | 3 |
| Subnet association | Links a subnet to a route table | 3 |
| NACL | Subnet-level, stateless firewall (allow + deny) | 3 |
| EBS | Network disk for EC2; snapshots | 3 |
| Instance store | Local disk, lost on stop | 3 |
| ENI | Virtual network card | 3 |
| EBS volume / `mkfs` / `mount` | Extra disk: create → attach (same AZ) → format (`mkfs -t ext4`) → mount | 4 |
| Snapshot | Incremental EBS backup; can create a volume in another AZ/region | 4 |
| `/etc/fstab` | File that mounts disks automatically at boot (use UUIDs) | 4 |
| Elastic IP | Fixed public IPv4 address | 4 |
| Bastion / jump host | Public server used to reach private servers | 4 |
| NAT Gateway | One-way internet access for private subnets (lives in a public subnet) | 5 |
| bind-address | Address a DB listens on (`127.0.0.1` vs `0.0.0.0`) | 5 |
| Serverless | AWS manages servers; auto scale, HA, pay per use | 6 |
| RDS | Managed relational database, billed hourly | 6 |
| Endpoint | DNS name used to connect to RDS | 6 |
| TLS / `global-bundle.pem` | Encryption and the CA certificates to verify RDS | 6 |
| AWS Budgets / zero-spend budget | Cost alerts (a zero-spend budget alerts at about 0.01 USD); alerts only, does not stop services | 7 |
| Vertical scaling | Make one server bigger (scale up); ceiling + single point of failure | 7 |
| Horizontal scaling | Add more servers (scale out); needs stateless app + shared DB | 7 |
| Elasticity | Resources added and removed automatically with load | 7 |
| Auto Scaling Group (ASG) | Keeps the right number of instances: launch template + min/desired/max + scaling policy | 7 |
| Launch template | Recipe for new instances (AMI, type, key, SG, user data) | 7 |
| Target tracking | ASG policy that keeps a metric (e.g. CPU 50%) near a target | 7 |
| Instance refresh | ASG rolls a new launch template version out by replacing instances in batches (min healthy %, warmup) | 7/8 |
| `stress-ng` | Tool that burns CPU to test scaling | 7 |
| Self-healing | ASG replaces unhealthy/terminated instances | 7 |
| Load balancer (ALB) | One public entry that spreads requests over healthy servers | 8 |
| Target group | Servers behind the load balancer plus their health check | 8 |
| Listener | Load balancer rule: port/protocol → target group | 8 |
| Stickiness | Same client goes to the same target for a time (cookie) | 8 |
| HTTPS / certificate | Encrypted web traffic using a certificate for a domain | 8 |
| Flask | Small Python web framework; the dev server listens on a port (5000 in class) | 10 |
| `uv` | Fast Python tool to create projects and virtual environments and install packages | 10 |
| Virtual environment (`.venv`) | Isolated folder of Python packages for one project; `source .venv/bin/activate` turns it on | 10 |
| Health check settings | Healthy/unhealthy threshold = how many passes/fails flip a target; timeout and interval control the check | 10 |
| IAM | Identity and Access Management: controls who you are (authentication) and what you may do (authorization); free and global | 10 |
| IAM user / group / role | User = one person or program; group = users sharing permissions; role = permissions a service can assume | 10 |
| Policy / AdministratorAccess | JSON of Effect/Action/Resource; AdministratorAccess allows everything | 10 |
| Least privilege | Give only the permissions that are needed | 10 |
| Access key | Access key ID + secret access key (secret shown once); lets the CLI/SDK call AWS; never share or commit | 10 |
| AWS CLI / `aws configure` | Command-line tool for the AWS API; `aws configure` saves keys and region in `~/.aws/` | 10 |
| boto3 (SDK) | AWS library for Python; reads the same `~/.aws/credentials` | 10 |
| PATH | List of folders the shell searches for commands; fixes "command not found" | 10 |
| LINE Messaging API channel | The bot's account in LINE Developers; gives a channel secret (checks signatures) and a channel access token (lets you reply) | 12 |
| Webhook | A URL the platform calls (HTTP POST) when something happens, e.g. a user messages the bot | 12 |
| ngrok | Gives your local port (e.g. 5000) a temporary public HTTPS URL, so LINE can reach a laptop | 11 |
| AWS Lambda | Function as a Service: upload code, AWS runs it on each event; pay per call, no server to manage | 11 |
| Lambda layer | A zip of libraries (top folder `python/`) that functions can share | 11 |
| API Gateway (HTTP API) | Gives a Lambda function a public HTTPS URL (trigger) | 11 |
| CloudWatch Logs | Where Lambda's `print`/errors go; first place to look when it fails | 11 |
| Elastic Beanstalk | PaaS: upload the app, AWS builds EC2/load balancer/scaling for you | 11 |
| Cloudflare Origin Certificate | Free cert (up to 15 years) trusted only by Cloudflare; encrypts Cloudflare ↔ your server | 13 |
| S3 object / key | A file in S3 / its full name incl. "folders" (prefixes); S3 is flat | 13 |
| Pre-signed URL | Temporary link that lets someone download a private object | 13 |
| S3 versioning | Keeps old versions when you overwrite/delete; needed for replication | 13 |
| S3 replication | Copies new objects to another bucket automatically (needs an IAM role) | 13 |
| Lifecycle rule | Moves objects to cheaper storage classes or deletes them after N days | 13 |
| SSL mode Flexible | Browser↔Cloudflare HTTPS, Cloudflare↔origin HTTP (used for S3 website endpoints) | 14 |
| Cloudflare security rule | WAF-style rule on proxied traffic: match (country, IP, path…) → Block/Challenge | 14 |
| Turnstile | Cloudflare's CAPTCHA replacement; site key in the page, secret key on the server | 14 |
| Origin (web) | Protocol + host + port; different origin = cross-origin | 14 |
| CORS | Rules on the resource owner saying which other origins may read it | 14 |
| App password | 16-letter Google password for one program (e.g. SMTP); needs 2-Step Verification | 14 |
| DDNS | Script updates a DNS record when the server's public IP changes | 15 |
| cron / crontab | Linux scheduler; `*/10 * * * *` = every 10 minutes | 15 |
| Spot instance | Spare EC2 capacity, much cheaper, but AWS can take it back | 15 |
| ECR | AWS's private Docker image registry | 15 |
| ECS Express Mode | Runs a container image as a web service with a URL in a few clicks | 15 |
| Cloudflare Tunnel | `cloudflared` opens an outbound tunnel so a server with no public IP/port can be reached | 15 |
| Terraform / IaC | Infrastructure as Code: describe cloud resources in `.tf` files; Terraform creates, changes and deletes them | 16 |
| Imperative vs declarative | Steps you run (repeat → duplicates) vs desired end state compared with current state (repeat → no change) | 16 |
| `terraform init/plan/apply/destroy` | Download provider / preview changes / build (asks `yes`, or `-auto-approve`) / delete everything the project made | 16 |
| resource / data / variable / output | Create something / look something up / reusable value (`var.x`) / print a value after apply | 16 |
| Terraform state | Record of what Terraform built (`terraform.tfstate`); used to compute the difference; keep private | 16 |
| `depends_on` | Explicit order between resources when no reference implies it (EIP after IGW) | 16 |
