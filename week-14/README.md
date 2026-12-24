# Week 16: Terraform (Infrastructure as Code): from one VPC to a full web server

> **Class of Dec 15, 2026, the last class of the term.** 

## 0. Today in plain words
Up to now we built everything in AWS by **clicking in the console**: VPC → subnet → internet gateway → route table → security group → EC2. That is slow, easy to get wrong, and painful to delete afterwards.

**Terraform** lets you **write the infrastructure down in a text file** (`.tf`). Terraform reads the file and creates exactly that in AWS. When you're done, one command (`terraform destroy`) deletes all of it.

```
   main.tf (what I WANT)          Terraform                AWS (what EXISTS)
 ┌──────────────────────┐   compare (plan)    ┌──────────────────────┐
 │ VPC 192.168.0.0/16   │ ───────────────────►│ (nothing yet)        │
 │ subnet, IGW, RT, SG  │   create/change/     │                      │
 │ EIP, EC2 web server  │   delete (apply)     │ VPC, subnet, ... EC2 │
 └──────────────────────┘                      └──────────────────────┘
```
Plan for the day: **test1** (one VPC) → **test2** (variables) → **test3** (data + output: list your S3 buckets) → **test4** (the full midterm network + EC2 web server) → destroy everything.

### Extra tips at the start of class
- **Fix from last week:** in the Cloudflare Tunnel script, change the hostname to **your own domain** (the professor's file still had his). Then your local app is reachable from the internet. Put the result in your notes.
- **Cloudflare Workers AI:** in Cloudflare search *Workers AI* → **REST API** → create an **API token**, and you can call many LLMs (some free daily quota) from your own Python code. *Browse all models* lists them. "Free resources: use them if you can."
- He also shared a short video on AI-driven attacks and defence (security), and a Coast Guard job ad as a career option.

## 1. Key idea: imperative vs declarative (exam favourite)
| | **Imperative** (命令式) | **Declarative** (描述式) |
|---|---|---|
| You write | Every **step**: "create a VPC", "create a subnet"… | The **end result**: "there should be one VPC 192.168.0.0/16" |
| Run it twice | Does it twice: 100 runs = **100 VPCs** | Compares **current state vs wanted state**; already equal → **does nothing** |
| Examples | Shell scripts, clicking in the console, `aws ec2 create-vpc` | **Terraform**, Ansible, Kubernetes |

Terraform is **declarative**: it keeps a **state** (what it built) and only changes the **difference**. Running `apply` 100 times still gives **one** VPC. This property is called *idempotent*.

**Infrastructure as Code (IaC)** = describe your infrastructure in code files. The same skills work on **AWS, Azure, GCP, Kubernetes**: you only change the *provider*.

## 2. Install Terraform (WSL / Ubuntu) and check AWS login
### 2.1 Install
Use the **official HashiCorp instructions** (developer.hashicorp.com/terraform/install → Linux → Ubuntu/Debian):
```bash
wget -O - https://apt.releases.hashicorp.com/gpg | sudo gpg --dearmor -o /usr/share/keyrings/hashicorp-archive-keyring.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg] https://apt.releases.hashicorp.com $(grep -oP '(?<=UBUNTU_CODENAME=).*' /etc/os-release || lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/hashicorp.list
sudo apt update && sudo apt install terraform
terraform -version        # check it installed
terraform -help           # list of sub-commands
```
> In class he first followed AI-generated steps. They added a **wrong apt repository**, and `sudo apt update` failed with a *Malformed entry … in list file /etc/apt/sources.list.d/…* error. He deleted that list file and used the **official page** instead. *(check the exact file name)*. Lesson: for installs, prefer the official docs.

### 2.2 AWS credentials (Terraform uses the same ones as the AWS CLI)
```bash
aws s3 ls          # works? → credentials OK (hand-in: press "2")
```
If it fails, make an access key (as in week 10):
1. **IAM → Users → Create user** (e.g. `peter`) → **Attach policies directly → AdministratorAccess** → Create.
2. Open the user → **Security credentials → Create access key** → use case **CLI** → confirm → **Create**. Copy both keys (the secret is shown once).
3. `aws configure` → paste **Access key ID**, **Secret access key**, **region** (`us-east-2` for him; yours may differ, e.g. Sydney `ap-southeast-2`), output format Enter.
4. `aws s3 ls` again.

> AdministratorAccess is fine for a lab account; in real work give least privilege. Never commit `~/.aws/credentials`.

## 3. test1: the smallest Terraform project (one VPC)
```bash
mkdir -p ~/test-aws/test-terraform/test1 && cd ~/test-aws/test-terraform/test1
gedit main.tf &        # any editor; .tf = Terraform file
```
`main.tf`:
```hcl
terraform {                      # (optional) which provider + version
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 6.0"         # 6.x
    }
  }
}

provider "aws" {                 # WHICH cloud and WHERE
  region = "us-east-2"           # change to your own region
}

resource "aws_vpc" "testvpc" {   # resource "<TYPE>" "<my name for it>"
  cidr_block = "192.168.0.0/16"

  tags = {
    Name = "testvpc"             # name shown in the console
  }
}
```
How to read a block: `resource "aws_vpc" "testvpc"` = "I want a resource of type **aws_vpc**; inside this project I call it **testvpc**". Other types: `aws_subnet`, `aws_internet_gateway`, `aws_route_table`, `aws_instance` (EC2), `aws_s3_bucket`… Each type's page in the **Terraform Registry** (registry.terraform.io → AWS provider → e.g. *aws_vpc*) lists its arguments. Arguments marked **Optional** can be left out, and AWS then uses the default.

### The workflow (remember the order)
| # | Command | What it does | Needed? |
|---|---|---|---|
| 1 | `terraform init` | Downloads the provider plugin (hashicorp/aws, newest 6.x) into the folder | **Yes, once per project folder** |
| 2 | `terraform fmt` | Re-indents/aligns your `.tf` files | Optional |
| 3 | `terraform validate` | Syntax check → *Success! The configuration is valid.* | Optional |
| 4 | `terraform plan` | Shows what **would** change (`+ create`, `~ change`, `- destroy`); changes nothing | Recommended |
| 5 | `terraform apply` | Shows the plan again, asks **"Enter a value:"** → type `yes` → builds it | Yes |
| 6 | `terraform destroy` | Deletes **everything this project created** (asks `yes`) | When done |

![main.tf for test1 and the output of terraform plan](images/w16-main-tf-and-plan.jpg)

- In the plan, many values say **`(known after apply)`**, e.g. the VPC **id** and **ARN**. They only exist after AWS creates the thing.
- After `apply`: *Apply complete! Resources: 1 added, 0 changed, 0 destroyed.* Refresh **VPC → Your VPCs**: a new **testvpc** next to the default VPC.
- `terraform destroy` → `yes` → *Destroy complete! Resources: 1 destroyed.* The VPC is gone. No more clicking through every item to delete it.

## 4. test2: variables (no more hard-coding)
**Why:** if the region or the instance size is written directly in the code (*hard-coded*), you must edit every place to change it. With variables you change **one value** and deploy the same setup:
- in **another region** (with a paid account, e.g. us-east-1 or Asia), or
- with **different sizes** for **development → testing → production** (e.g. a small t3.micro for testing, 4–8 CPUs / 8–16 GB RAM for production).

`variables.tf`:
```hcl
variable "region" {
  type        = string
  default     = "us-east-2"
  description = "aws region"
}
```
In `main.tf`, use it with **`var.<name>`**:
```hcl
provider "aws" {
  region = var.region
}
```
Run it (copy test1 to test2 first, then `terraform init` again in the new folder):
```bash
terraform fmt
terraform validate
terraform apply -auto-approve     # = apply without the "yes" question
```
![Typo: -auto-aprove → "flag provided but not defined"](images/w16-auto-approve-typo.jpg)

> The professor typed `-auto-aprove` first → *Error: Failed to parse command-line flags; flag provided but not defined: -auto-aprove*. The correct flag is **`-auto-approve`**. (`--auto-approve` with two dashes also works.)

You can declare as many variables as you like (region, AMI, instance type…). Hand-in: press "4".

## 5. test3: `data` (look things up) and `output` (print results)
Goal: list your S3 buckets with Terraform, the same result as `aws s3 ls`.
- **`resource`** = **create** something.
- **`data`** = **read/query** something that already exists.
- **`output`** = **print** a value on screen after apply.

`main.tf`:
```hcl
provider "aws" {
  region = "us-east-2"   # any region; the S3 bucket list is global
}

# query all S3 buckets in the account
data "aws_s3_buckets" "all" {
  # optional filters:
  # prefix        = "my-app-"          # only buckets starting with this
  # bucket_region = "ap-northeast-1"   # only buckets in this region
}

# print all bucket names
output "s3_bucket_names" {
  value = data.aws_s3_buckets.all.buckets[*].name
}

# full details (ARN, region, creation date) if needed:
#output "s3_buckets_details" {
#  value = data.aws_s3_buckets.all.buckets
#}
```
![test3: data source + output](images/w16-data-output-s3.jpg)

- `data.aws_s3_buckets.all` = "the result of the data block of type aws_s3_buckets that I named all". `buckets[*].name` = the **name** of **every** bucket (`[*]` = all items).
- `terraform init` → `terraform apply -auto-approve` → under **Outputs:** you see `s3_bucket_names = toset([...])`. Compare it with `aws s3 ls`: they match one to one.
- `#` starts a comment, as in Python.

**The four building blocks** cover most real cases: **`resource`**, **`variable`**, **`data`**, **`output`**. Hand-in: press "5".

## 6. test4: the midterm network + a web server, all in Terraform
Draw the architecture first (same as before the midterm), then write one block per box:
```
 VPC testvpc 192.168.0.0/16 (us-east-2)
 └─ subnet testvpc-web 192.168.1.0/24 (us-east-2a)
      ├─ route table testvpc-rt: 0.0.0.0/0 → IGW testvpc-igw
      ├─ security group sg_testvpc: in 443, 80, 22; out all
      └─ network interface 192.168.1.100 ── Elastic IP (fixed public IP)
            └─ EC2 web-server (Ubuntu 24.04, t3.micro, Apache via user_data)
```
The professor built it **one block at a time**: add a block → `terraform apply` → check it in the console. That's for learning; in real work you'd apply everything at once. Start with the `provider` block from test1 in a new folder `test4`, then `terraform init`.

### 6.1 VPC + subnet: dependencies by reference
```hcl
resource "aws_vpc" "testvpc" {
  cidr_block = "192.168.0.0/16"
  tags = { Name = "testvpc" }
}

resource "aws_subnet" "testvpc-web" {
  vpc_id            = aws_vpc.testvpc.id      # ← put the subnet INSIDE testvpc
  cidr_block        = "192.168.1.0/24"
  availability_zone = "us-east-2a"            # change to your region's AZ
  tags = { Name = "testvpc-web" }
}
```
- **`aws_vpc.testvpc.id`** = `<type>.<name>.<attribute>`. The VPC's id only exists after it is created, so Terraform **creates the VPC first, then the subnet**. You don't write the order; Terraform works it out from the references (an *implicit dependency*).
- **Idempotent in action:** run `terraform apply` again → *No changes. Your infrastructure matches the configuration.* Imperative commands would have made a second VPC.
- Check: **VPC → Subnets → testvpc-web**, CIDR `192.168.1.0/24`. Hand-in: press "6".

### 6.2 Internet gateway
```hcl
resource "aws_internet_gateway" "igw" {
  vpc_id = aws_vpc.testvpc.id                 # attach it to testvpc
  tags = { Name = "testvpc-igw" }
}
```
Check: **VPC → Internet gateways → testvpc-igw** (attached). Hand-in: "7".

### 6.3 Route table + association (makes the subnet public)
```hcl
resource "aws_route_table" "myrt" {
  vpc_id = aws_vpc.testvpc.id

  route {
    cidr_block = "0.0.0.0/0"                         # everything not local…
    gateway_id = aws_internet_gateway.igw.id         # …goes to the internet gateway
  }

  tags = { Name = "testvpc-rt" }
}

resource "aws_route_table_association" "myrt_assoc" {  # bind the table to the subnet
  subnet_id      = aws_subnet.testvpc-web.id
  route_table_id = aws_route_table.myrt.id
}
```
Two steps, as in the console: **create** the route table, then **associate** it with the subnet. Check: **Route tables → testvpc-rt → Routes**: `0.0.0.0/0 → igw-…`. Hand-in: "8".
> If `apply` says **No changes** right after you edited the file, you probably **didn't save** it.

### 6.4 Security group
```hcl
resource "aws_security_group" "sg_testvpc" {
  name        = "sg_testvpc"
  description = "security group for testvpc"
  vpc_id      = aws_vpc.testvpc.id

  ingress {
    description = "HTTPS traffic"
    from_port   = 443
    to_port     = 443
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }
  ingress {
    description = "HTTP traffic"
    from_port   = 80
    to_port     = 80
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }
  ingress {
    description = "SSH traffic"
    from_port   = 22
    to_port     = 22
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]   # better: your own IP/32
  }

  egress {                        # outgoing: allow everything
    from_port   = 0
    to_port     = 0
    protocol    = "-1"            # -1 = all protocols ("don't care")
    cidr_blocks = ["0.0.0.0/0"]
  }

  tags = { Name = "sg_testvpc" }
}
```
![Security group block in main.tf](images/w16-security-group.jpg)

- **`from_port` / `to_port` is a range.** `80` to `80` = only port 80; `80` to `100` = ports 80…100. The professor wasn't sure at first and checked with AI. That's fine, as long as you understand the answer.
- `0.0.0.0/0` = clients from anywhere in the world.
- Check: security groups live under **EC2 → Security Groups** (not VPC) → `sg_testvpc`. Hand-in: "9".

### 6.5 Network interface + Elastic IP (a fixed public IP)
A normal public IP **changes every stop/start**. An **Elastic IP (EIP)** stays the same. Here we make a network card with a fixed private IP and attach an EIP to it:
```hcl
resource "aws_network_interface" "webserver-nic" {
  subnet_id       = aws_subnet.testvpc-web.id
  private_ips     = ["192.168.1.100"]
  security_groups = [aws_security_group.sg_testvpc.id]
}

resource "aws_eip" "web-eip" {
  domain                    = "vpc"          # a VPC Elastic IP
  network_interface         = aws_network_interface.webserver-nic.id
  associate_with_private_ip = "192.168.1.100"

  depends_on = [aws_internet_gateway.igw]    # explicit order: IGW must exist first
}
```
- **`depends_on`** = an **explicit dependency**, used when there's no reference to infer the order from. An EIP needs the internet gateway to exist.
- In class he first applied the EIP **before** writing the network interface block → error *Reference to undeclared resource … has not been declared in the root module*. Fix: add the `aws_network_interface` block, then apply.
- Check: **EC2 → Elastic IPs**: a new public IP, associated private IP `192.168.1.100`. Hand-in: "10".

### 6.6 EC2 web server with user_data
```hcl
resource "aws_instance" "webserver" {
  ami               = "ami-064e9f551eeaee19a"   # Ubuntu 24.04 in us-east-2 on Dec 15 — look up YOUR own
  instance_type     = "t3.micro"                 # t2.micro is no longer in the free plan
  availability_zone = "us-east-2a"
  key_name          = "<YOUR_KEY_PAIR_NAME>"     # an existing key pair in your region (his: demokey)

  primary_network_interface {
    network_interface_id = aws_network_interface.webserver-nic.id
  }

  user_data = <<-EOF
              #!/bin/bash
              apt update -y
              apt install apache2 -y
              systemctl start apache2
              systemctl enable apache2
              echo "your very first web server" > /var/www/html/index.html
              EOF

  tags = {
    Name = "web-server"
  }
}
```
![EC2 block with user_data](images/w16-ec2-user-data.jpg)

What to change for **your** account:
| Line | Why it's different for you |
|---|---|
| `ami` | AMI IDs are **per region** and **change** when Ubuntu publishes a patched image (LTS images get security fixes). Find yours: **EC2 → Launch instance → Ubuntu 24.04** → copy the **AMI ID** shown |
| `instance_type` | Old examples use `t2.micro`; now the cheapest free option is **`t3.micro`** (or `t3.small`) |
| `availability_zone` | Must be in **your** region |
| `key_name` | The name of **your** key pair (needed to SSH in) |

- `primary_network_interface { … }` attaches the NIC from 6.5. The AI-made code used this newer form "to avoid a deprecated warning".
- **`user_data`** runs once at first boot: update, install Apache, start it, enable it on every boot, write a home page.
- After `apply` the EC2 takes a minute or two to boot and install Apache. Then open **`http://<EIP>`** → *your very first web server*. Hand-in: post a screenshot of that page.

**Better: let Terraform find the newest AMI** (a `data` block instead of a fixed ID). The professor showed this idea from an AI answer; standard version *(check against the class file)*:
```hcl
data "aws_ami" "ubuntu" {
  most_recent = true
  owners      = ["099720109477"]               # Canonical (Ubuntu's publisher)
  filter {
    name   = "name"
    values = ["ubuntu/images/hvm-ssd-gp3/ubuntu-noble-24.04-amd64-server-*"]
  }
  filter {
    name   = "virtualization-type"
    values = ["hvm"]
  }
}
# then in aws_instance:  ami = data.aws_ami.ubuntu.id
output "ubuntu_ami_id" { value = data.aws_ami.ubuntu.id }
```

### 6.7 Clean up: one command
```bash
terraform destroy -auto-approve
```
Everything from 6.1–6.6 (EC2, EIP, NIC, SG, route table, IGW, subnet, VPC) is deleted in the right order. The EC2 shows **terminated**. **Do this**: the EIP and EC2 cost money while they exist.

## 7. Learning more
- Class only covers the basics. For more, read the **Terraform Registry docs** or ask AI with a clear description of what you want, then **check** the answer.
- GitHub has free example collections (search *terraform aws examples*). They start at "hello world" and get harder. Old examples **will break**: `t2.micro` is no longer free, and their AMI IDs no longer exist. Knowing *why* it breaks (AMIs get replaced, instance types change) is part of the skill.
- Professor's advice on AI: use it as an **assistant**, not an oracle. Learn to **ask good questions**, and make sure you can **explain** what it gives you.
- **Jobs:** search a job site for "Terraform". Cloud/SRE (**Site Reliability Engineer**) jobs ask for Docker, AWS/GCP/Azure, Terraform, CI/CD, Linux and Cloudflare, most of which this course touched. Azure works the same way in Terraform; you only change the provider.

## 8. Course announcements (end of term)
- This was the **last class**. The professor will still be in the classroom next week.
- **Notes are compulsory:** send your class notes by **Telegram** before **Dec 24 (not later than the 25th)**. "However much or little you write, hand it in and you pass; no notes = fail."
- **Optional extra points:** prepare a short report (e.g. on an AWS topic) and present it in class next week. Students who haven't shown the **midterm hands-on** yet can demo it then.

## 9. What went wrong (in class)
| Problem | Cause | Fix |
|---|---|---|
| `sudo apt update` failed after installing with AI-generated steps | A wrong apt repository entry (*Malformed entry*) | Remove that `.list` file in `/etc/apt/sources.list.d/`; use the official HashiCorp install steps |
| `flag provided but not defined: -auto-aprove` | Typo | `terraform apply -auto-approve` |
| `apply` says *No changes* right after an edit | File not saved | Save in the editor, run again |
| Error when applying the EIP block | It referenced `aws_network_interface.webserver-nic`, which wasn't written yet | Declare the network interface block first |
| Old example code fails | `t2.micro` no longer free; AMI ID replaced/removed | Use `t3.micro`; look up a current AMI ID or use `data "aws_ami"` |
| VPC created in the console had to be deleted by hand | Terraform only manages what **it** created (in its state) | Delete manual leftovers in the console; let Terraform destroy its own |

## 10. Exam recap
- **IaC:** describe infrastructure in files; Terraform builds it. Works for AWS, Azure, GCP, Kubernetes (change the provider).
- **Imperative** = list of steps (repeat → duplicates); **declarative** = desired end state, compared with the current **state** (repeat → no change, *idempotent*). Terraform, Ansible and Kubernetes are declarative.
- Workflow: **`init` → (`fmt`, `validate`) → `plan` → `apply` → `destroy`**. `init` once per project; `-auto-approve` skips the `yes`.
- Blocks: **`provider`**, **`resource`** (create), **`data`** (query), **`variable`** (`var.x`), **`output`** (print).
- Reference = `<type>.<name>.<attribute>` (e.g. `aws_vpc.testvpc.id`) → **implicit dependency**; **`depends_on`** = explicit (EIP depends on IGW).
- Network order: VPC → subnet → IGW → route table (+ association) → security group → NIC/EIP → EC2.
- SG ports: `from_port`–`to_port` is a **range**; `protocol = "-1"` = all.
- AMI IDs are **per region** and change over time; free tier now uses **t3.micro**.

## 11. Security note
- The IAM user with **AdministratorAccess** + access keys can do anything in your account. Keep `~/.aws/credentials` private, never commit it, and deactivate the key when the course ends.
- The SSH rule `0.0.0.0/0` is only for the lab; use **your IP/32**.
- Terraform writes a **state file** (`terraform.tfstate`) in the project folder. It can contain IDs and sometimes secrets, so don't publish it.
- Always `terraform destroy` after the lab (EC2 + Elastic IP are billed).