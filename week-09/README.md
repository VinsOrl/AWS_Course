# Week 10 — Flask behind a load balancer, then IAM, AWS CLI and boto3

> **Week of Nov 10, 2026** (Week 1 = Sep 8, so Nov 10 is Week 10; Week 9 was the test-week demo build).
> **Status:** Parts A–C (Flask + ALB) are the saved class steps; Parts D–E (IAM, CLI, boto3) include explanations. Anything marked *(check)* could not be confirmed from the screenshots.
> Class setup: the professor's own region (us-east-2) and the default/class VPC (`172.31.x.x`), not `myvpc`.

## 0. The whiteboard
![Whiteboard: LB, health check, EC2 with python flask 5000](images/w10-whiteboard.png)

What is on the board (as written, not interpreted):
- **LB** with `http://...` and a circled **health check**.
- **EC2** running **python flask** on port **5000** (circled).
- A small box labelled "**http go Apache**" *(check: probably the older setup, where HTTP port 80 went to Apache; this week the app is Flask on port 5000)*.

## 1. Part A: Flask server on EC2
1. Create a **security group** that allows **SSH** and **Flask** (port 5000).
2. Launch an **instance**, then from the terminal **SSH** into that server.
3. **Install `uv`**, then install **Flask** with `uv`.
   ```bash
   curl -LsSf https://astral.sh/uv/install.sh | sh
   source $HOME/.local/bin/env
   ```
   ![uv installed](images/w10-uv-install.png)
4. Make the project and the virtual environment (the lecturer's red numbers on the screenshot):
   ```bash
   uv init test-flask --python=3.12
   cd test-flask/
   uv sync
   source .venv/bin/activate
   ```
   The prompt then starts with `(test-flask)`, which means the virtual environment is active.
   ![uv init, sync, activate](images/w10-uv-init-sync.png)
   *(check: the exact command that installs Flask is not in the screenshots. Probably `uv add flask`.)*
5. Look at the details of the installed Flask version *(check: the lecture said "uv list"; the real command may be `uv pip list`)*.
6. Write a simple Flask app with `vim`, e.g. `test-flask.py`:
   ```python
   from flask import Flask

   app = Flask(__name__)


   @app.route('/')
   def hello():
       return 'Hello, World!'


   if __name__ == '__main__':
       app.run(host="0.0.0.0", port=5000, debug=True)
   ```
   (Indentation restored; it was lost when pasted.)
7. Run it: `python test-flask.py`
8. Test it from the server itself: `curl http://127.0.0.1:5000`

The screenshot with **1** and **2** shows two terminal windows, both with `cd test-flask` and `source .venv/bin/activate` done *(check: probably terminal 1 keeps Flask running and terminal 2 runs `curl`)*.
![Two terminals, each with the venv active](images/w10-two-terminals.png)

## 2. Part B: Target group
1. Create a **target group for Flask**; leave the other settings at their defaults.
2. On the register-targets page, select the instance and click **Include as pending below**.
3. Click **Create target group**.
4. **Health check:** if the targets show 0 healthy, **edit** the health check and change the **port to 5000** (override port).
5. Health check numbers: **healthy threshold 2, unhealthy threshold 2, timeout 2, interval 2** *(check: the console minimum for the interval may be 5 seconds, so confirm what was entered)*.
6. **Lecturer's update, if it is still "healthy 0":** in the target group, **deregister** the instance, **register the same instance again**, wait a few seconds, and it should become **healthy 1**.
   - *Why this probably works (my reasoning, not confirmed):* the target was registered with the default port 80, but Flask listens on 5000. Registering again lets you enter **port 5000**, and the instance security group must allow 5000. A "health check" is the load balancer asking the instance "are you alive?" on that port; if nothing answers, it stays unhealthy and gets no traffic.

## 3. Part C: Load balancer
1. Create an **Application Load Balancer** with the defaults; for the **security group** use the one used before in class that allows **ICMP, SSH and HTTP**.
2. Listener: forward to the **Flask target group**.
3. Copy the ALB's **DNS name** and open it in the browser: it should show the Flask "hello world".

![Hello world through the load balancer (ALB address blurred)](images/w10-alb-hello-flask.png)

## 4. Part D: IAM, access keys and the AWS CLI

### Meaning first
- **Authentication** = who are you. **Authorization** = what are you allowed to do.
- **IAM** (Identity and Access Management) controls both. It is **free** and **global** (not per region).
- **Root user** = the account owner, can do everything; do not use it for daily work.
- **IAM user** = one person or program. **Group** = users sharing permissions. **Role** = permissions that a service (e.g. EC2) can assume, with no password.
- **Policy** = a JSON document: `Effect` (Allow/Deny), `Action` (what), `Resource` (on what). **AdministratorAccess** = Allow `*` on `*` (everything).
- **Least privilege** = give only the permissions needed. Admin was used in class for convenience.
- **Access key** = **Access key ID** (like a username) + **Secret access key** (like a password, shown **only once**). It lets programs call AWS without the console.
- The console, the CLI and boto3 all call **the same AWS API**; they are just three ways to use it.

### Steps
1. **Install the AWS CLI v2:**
   ```bash
   curl -fsSL https://awscli.amazonaws.com/v2/install.sh | bash
   /home/user/.local/bin/aws --version
   ```
   ![AWS CLI installed (hostname hidden)](images/w10-aws-cli-install.png)
2. **PATH fix.** Typing `aws` gave *"Command 'aws' not found, but can be installed with: sudo snap..."*: ignore that suggestion. The shell just did not know where `aws` lives. **PATH** is the list of folders the shell searches for commands. Fix: add this line to `~/.bashrc` (`vim .bashrc`), then reload:
   ```bash
   export PATH="$HOME/.local/bin:$PATH"
   source ~/.bashrc
   echo $PATH      # /home/user/.local/bin should now be first
   ```
   ![PATH fix; the key on the browser page is blacked out](images/w10-aws-cli-path-fix.png)
3. **Create the IAM user:** IAM → Users → Create user → set a username → *do not* need console access → **Attach policies directly** → **AdministratorAccess** → Create user.
4. **Create the access key:** open the user → **Security credentials** → **Create access key** → use case **Command Line Interface (CLI)** → create. **Copy/download the secret now; it is never shown again.**
   ![Access key page: key and secret blacked out with solid boxes](images/w10-iam-access-key-page.png)
5. **Configure the CLI:** `aws configure`, then enter the Access key ID, the Secret access key, the **region** (mine: `ap-southeast-2`; the screenshot is from another account with `us-east-2`) and the output format (leave default). A new prompt, *"Configure AWS skills and the AWS MCP server...?"*, answer **n**.
   It saves your answers in `~/.aws/credentials` (the keys) and `~/.aws/config` (region/format).
   ![aws configure (keys and hostname blacked out; part of one line was hidden by accident)](images/w10-aws-configure.png)
6. **Test:** `aws s3 ls` (lists buckets; empty output is fine) and `aws sts get-caller-identity` (shows which user you are).
7. **Create a VPC from the CLI.** Easiest way to get the command: VPC console → **Create VPC**, set it up as usual, scroll to the bottom and click **Preview code**, copy the CLI command:
   ```bash
   aws ec2 create-vpc --no-amazon-provided-ipv6-cidr-block --instance-tenancy 'default' \
     --cidr-block '10.0.0.0/16' \
     --tag-specifications '{"ResourceType":"vpc","Tags":[{"Key":"Name","Value":"yourvpc"}]}'
   ```
   The VPC is created in the **region you configured**. Clean up with `aws ec2 delete-vpc --vpc-id <VPC_ID>`.

### Common CLI errors
| Message | Meaning |
|---|---|
| Unable to locate credentials | `aws configure` not done (or wrong user/profile) |
| InvalidAccessKeyId | key ID typed wrongly, or the key was deleted |
| SignatureDoesNotMatch | secret typed wrongly (extra space, missing char) |
| AccessDenied / UnauthorizedOperation | the user exists but its policy does not allow that action |
| command not found | PATH problem (step 2) |

## 5. Part E: The same thing with Python (boto3)
**boto3** is AWS's Python SDK (a library that calls the AWS API). It reads the **same** `~/.aws/credentials`, so **never put keys in the code**.
```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
uv init test-aws --python=3.12
cd test-aws
uv sync
source .venv/bin/activate
uv pip install boto3
vim create-vpc.py
python create-vpc.py
```
![uv + boto3 install (hostname hidden)](images/w10-uv-boto3.png)

To get the code: VPC console → Create VPC → Preview code → change the format to **SDK for Python** and copy it. Mine looked like this (yours may differ; set `region_name` to your account's region):
```python
import boto3

client = boto3.client('ec2', region_name='ap-southeast-2')
response = client.create_vpc(
    CidrBlock='10.0.0.0/16',
    InstanceTenancy='default',
    TagSpecifications=[{'ResourceType': 'vpc', 'Tags': [{'Key': 'Name', 'Value': 'yourvpc'}]}],
)
print(response['Vpc']['VpcId'])
```

**What went wrong:** `SyntaxError: invalid syntax` on line 3, the `client = boto3.client(...)` line. Cause: a stray `:` at the end of that line. Python only allows `:` after things like `if`/`def`. Fix: delete the colon. The next run printed nothing and the new VPC appeared in the console. **Each run creates another VPC** (running it twice makes two), so delete the extras.

![SyntaxError, then the fixed run and the new VPC in the console](images/w10-boto3-vpc-error.png)

## 6. Security note (important)
- Access keys with AdministratorAccess are as powerful as the account. **Never** commit them, paste them in chat or put them in screenshots/notes. The key screenshots here are **blacked out with solid boxes**, not blurred (blur can sometimes be partly reversed).
- A key that appeared in a screenshot or chat should be treated as exposed: **IAM → user → Security credentials → Deactivate, then Delete** the key after class (make a new one if needed).
- Also delete the stray private-key copy file that a failed `scp` left in the notes folder.

## 7. Exam recap
- IAM = **who** (authentication) + **what** (authorization via policies); free and global.
- Access key = **ID + secret**; secret shown **once**; `aws configure` stores them in `~/.aws/credentials`.
- CLI and boto3 use the **same API** and the same credentials file; resources are created in the **configured region**.
- `aws s3 ls` tests access; `sts get-caller-identity` shows who you are.
- "healthy 0": deregister the target, register again (right port), wait.
- Least privilege: admin only for class/demo.

## 8. Things to confirm
- Exact name of the security group, target group and ALB.
- Whether the lecture used port 5000 in the **instance** security group only, or also in the ALB's.
- Whether the healthy-0 fix needed a different port when registering again.
- The exact command used to install Flask (probably `uv add flask`) and to list versions.
