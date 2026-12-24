# Week 12: LINE chatbot, part 1 (LINE channel, webhook idea, echo bot in Python on your own PC)

> **Class of Nov 17, 2026, first half.**

## 0. Today in plain words
We build a **LINE chatbot**. You send the bot a message in the LINE app → LINE forwards it to **our own Python program** → the program decides the answer → LINE shows the answer in the chat.

Plan for the day:
1. **This page:** make the bot account in LINE (a *channel*), get its two secrets, and write a small Python program that **repeats what you say** (an *echo bot*), running on your **own computer**.
2. **Week 11 page:** give your computer a public address (**ngrok**), connect the bot, add **Gemini AI** answers, then move the program **to the cloud** with **AWS Lambda** (serverless).

Why start locally? It's easier to understand and debug on your own PC. But a home PC is **not on 24/7** and usually has a **private IP**, so LINE can't reach it. That's why the program moves to the cloud later.

### Serverless reminder (the professor's intro)
- **Traditional server:** you pick the CPU, the memory and the OS, install everything, deploy your code, and watch the load and scaling yourself.
- **Serverless:** there *are* servers, but **you don't manage them**. You only write the **logic** and upload it; the cloud runs it and scales it. AWS's version is **Lambda** (week 11).

## 1. How a LINE bot works (webhook)
```
 You (LINE app) ──message──► LINE platform ──HTTP POST (webhook)──► your program (Flask, /)
                                   ▲                                        │
                                   └──────── reply (uses the token) ────────┘
```
- **Webhook** = a URL you register in the bot's settings. Every time someone messages the bot, **LINE calls that URL** with the message (as JSON).
- Your program can do anything with it, e.g. just send the same text back (echo), or ask an AI (week 11).
- The program needs **two keys** from LINE:
  | Key | Where | Used for |
  |---|---|---|
  | **Channel secret** | Basic settings tab | Check that a request really came from LINE (the `X-Line-Signature` header) |
  | **Channel access token** (long-lived) | Messaging API tab → **Issue** | Lets your program **send** replies as the bot |

  **Keep both secret.** Everyone's are different: copy **your own**.

## 2. Part A: Create the bot (LINE Developers + LINE Official Account)
1. Log in to **LINE Developers Console** (developers.line.biz/console) with your LINE account.
2. **Create a new provider.** A provider is "who offers the service" (a person, company or class). Name it anything, e.g. your student ID; the professor used `nqucsie`.

   ![Create a new provider in LINE Developers](images/w12-line-create-provider.jpg)

3. In the provider, **create a Messaging API channel**. Since 2024, LINE makes you **create a LINE Official Account first** (the tutorial notes this), so the button sends you to **LINE Official Account Manager**:
   - Account name: anything, e.g. `<yourname>bot` (the professor: `nqucsiebot`), your email, a category (e.g. education), then **Create**.
   - **Verified account (blue badge): not needed**. Choose *later*. A company would apply for it so users know the bot is official.
   - Accept the terms → **Next** → **Add friend**. The bot now appears in **your LINE chats**.
4. In **LINE Official Account Manager → Settings**:
   - **Response settings / 回應設定:** turn **Auto-response OFF** (otherwise LINE's canned replies answer instead of your program) and **Webhook ON** (we fill in the URL in week 11).
   - **Messaging API → Enable**, choose **your provider** (e.g. `nqucsie`) → OK. This links the official account to the developer channel.
5. Back in **LINE Developers → your provider → your channel:**
   - **Basic settings** → scroll down → copy **Channel secret**.
   - **Messaging API** tab → bottom → **Channel access token (long-lived) → Issue** → copy it.
   - On the same tab you can see **Auto-reply messages: Disabled**, **Greeting messages: Enabled**, and the **Webhook URL** field (week 11).

   ![Messaging API tab: auto-reply disabled, channel access token (hidden)](images/w12-messaging-api-token.jpg)

6. Hand-in check in class: "press 2 when you have the token and the secret."

> Clean-up seen in class: the professor **deleted an old channel and provider** (Basic settings → **Delete this channel**, then the provider) and **deleted an old LINE Official Account** in the Account Manager. You must delete the channel(s) before the provider.

## 3. Part B: The echo bot (Python, Flask, on your PC)
### 3.1 Project with `uv`
Linux or WSL (the professor used **WSL Ubuntu on Windows**; Mac works too). `uv` was taught before; it makes the project folder and its own virtual environment.
```bash
uv init test-linebot --python=3.12     # new project with Python 3.12
cd test-linebot
uv sync                                # creates .venv
source .venv/bin/activate              # prompt now starts with (test-linebot)
uv pip install line-bot-sdk flask python-dotenv   # (check) exact install line; these 3 are what app.py imports
vim app.py
```
![uv init / uv sync / activate](images/w12-uv-init-linebot.jpg)

### 3.2 `app.py` (as used in class)
The professor posted the code on Telegram. It uses the **older v2 style** of `line-bot-sdk` (still works; it only prints warnings):
```python
import os, logging
from flask import Flask, request, abort
from dotenv import load_dotenv
from linebot import LineBotApi, WebhookHandler
from linebot.exceptions import InvalidSignatureError
from linebot.models import MessageEvent, TextMessage, TextSendMessage, ImageSendMessage

load_dotenv()                      # can read keys from a .env file

line_token  = "<YOUR_CHANNEL_ACCESS_TOKEN>"   # paste your own (class file had "" here)
line_secret = "<YOUR_CHANNEL_SECRET>"

if not line_token or not line_secret:
    raise ValueError("LINE token or secret is missing")

line_bot_api = LineBotApi(line_token)     # used to SEND replies
handler = WebhookHandler(line_secret)     # used to CHECK and route incoming events

app = Flask(__name__)
app.logger.setLevel(logging.DEBUG)

@app.route("/", methods=['POST'])         # LINE posts here (route is "/")
def callback():
    signature = request.headers['X-Line-Signature']   # proof the call came from LINE
    body = request.get_data(as_text=True)
    app.logger.info("Request body: " + body)
    try:
        handler.handle(body, signature)   # checks the signature, then calls handle_message
    except InvalidSignatureError:
        abort(400)                        # fake/wrong request → 400 Bad Request
    return 'OK'

@handler.add(MessageEvent, message=TextMessage)   # runs for every text message
def handle_message(event):
    user_message = event.message.text
    reply_text = ("你說了：" + user_message)       # "You said: ..."
    line_bot_api.reply_message(
        event.reply_token,                        # one-time token to answer THIS message
        TextSendMessage(text=reply_text))

if __name__ == "__main__":
    app.run(host='0.0.0.0', port=5000, debug=True)
```
How to read it:
- **`@app.route("/")`**: Flask runs `callback()` when someone POSTs to `/`. In week 11 the webhook URL is just the ngrok address (no `/callback`) for this bot.
- **Signature check**: LINE signs every request with your channel secret; `handler.handle` checks it, so strangers can't fake messages.
- **`reply_token`**: each incoming message carries a one-time token; you use it to reply to that message.
- **`host='0.0.0.0'`** = listen on all network cards (not only localhost); **port 5000**.
- The professor's warning: people push code to **GitHub**, and anyone can then read hard-coded keys. The proper way is a **`.env`** file plus `load_dotenv()`. In class he hard-coded them anyway ("engineers are lazy") just to keep the demo short.
- Better practice: put the keys in a `.env` file (`LINE_TOKEN=...`) and read them with `os.getenv(...)`, so they never end up in code you share. `load_dotenv()` is already there for that.

### 3.3 Run it
```bash
python app.py
```
![Flask running on port 5000, with v2 deprecation warnings](images/w12-flask-running.jpg)

You should see `Running on http://127.0.0.1:5000` and `Debugger is active!`. The yellow/long **`LineBotSdkDeprecatedIn30`** warnings say "LineBotApi/WebhookHandler are the old v2 classes, use `linebot.v3`". They are **only warnings**; the bot still works.

### 3.4 Last step of this half: sign up for ngrok
The program runs, but it sits on your PC's **private IP**, so LINE (on the internet) can't reach it. The fix used in class is **ngrok**: it gives your local port 5000 a public HTTPS address.
1. Go to **ngrok.com → Sign up** (free; Google/GitHub login works).
2. In the dashboard choose **Linux** as your platform and run the install command it shows (an `apt` install) in WSL/Ubuntu.
3. Continue with [part 2 below](#week-11--line-bot-part-2-ngrok-webhook-gemini-ai-aws-lambda--api-gateway-elastic-beanstalk): `ngrok config add-authtoken <YOUR_NGROK_TOKEN>`, `ngrok http 5000`, then paste the URL into the channel's **Webhook URL**.

## 4. What went wrong (in class)
| Problem | Cause | Fix |
|---|---|---|
| `ModuleNotFoundError: No module named 'linebot.v3'; 'linebot' is not a package` (the exact text depends on the imports; with the v2 code above it's *cannot import name 'LineBotApi' from 'linebot'*) | The file was saved as **`linebot.py`**, so Python imported *your file* instead of the LINE library | Rename: `mv linebot.py app.py` (never name a file like a library: `flask.py`, `linebot.py`, …) |
| `if name == "main":` in the pasted code; the server never starts | Copying from Telegram **ate the underscores** (`__name__`, `__main__` got shown as bold markdown) | Type it back: `if __name__ == "__main__":` |
| Pasted code still broken in odd places | Telegram formatting changed the text | Download the professor's `app.py` file instead of copy-pasting, then paste in **your own** token and secret |
| Long `LineBotSdkDeprecatedIn30` warnings | Code uses the v2 classes | Ignore for now (or rewrite with `linebot.v3`, as the week 11 Gemini code does) |
| Bot answers with LINE's automatic message instead of your program | **Auto-response** still on in Official Account Manager | Response settings → Auto-response **off**, Webhook **on** |

## 5. Exam recap
- **Webhook:** LINE **POSTs** each message to your URL; your program replies through the API.
- Two keys: **channel secret** (verify `X-Line-Signature`) and **channel access token** (send replies). Each student has their own; never share.
- Order: **provider → LINE Official Account → enable Messaging API → channel**; auto-response **off**, webhook **on**.
- Local PC problems: not 24/7, **private IP** → use **ngrok** for testing, **Lambda/cloud** for real (week 11).
- **Serverless:** you write the logic; the cloud handles servers, OS and scaling.
- Don't name your script after a library (`linebot.py`).

## 7. Things to confirm
- The exact `pip` install line (the code needs `line-bot-sdk`, `flask`, `python-dotenv`).
- The exact wording of the LINE Official Account Manager settings (the professor's account was in Chinese; he switched one window to English).


---

# Week 11 — LINE bot (part 2): ngrok webhook, Gemini AI, AWS Lambda + API Gateway, Elastic Beanstalk

> **Class of Nov 17, 2026**

## 0. The big picture (read this first)

Last part of class we had a **LINE bot** whose "brain" was a small **Flask** program (`app.py`) on our own computer. This week answers one question: **how does a message typed in the LINE app reach our code, and how do we stop needing our own computer for it?**

```
 You type "Hi" in LINE
        │
        ▼
 LINE platform (on the internet)
        │  HTTP POST to the "Webhook URL"
        ▼
 ┌───────────── version 1 (local) ─────────────┐   ┌──────── version 2 (cloud) ────────┐
 │ ngrok public URL  ──tunnel──►  your PC:5000 │   │ API Gateway URL ──► Lambda function│
 │                    Flask app.py             │   │            (no server to manage)   │
 └─────────────────────────────────────────────┘   └───────────────────────────────────┘
        │
        ▼
 Your code replies → LINE shows "你說了：Hi" (or the Gemini AI answer)
```

| Word | Easy meaning |
|---|---|
| **Webhook** | "Call me back at this URL." You give LINE a URL; every time someone messages the bot, LINE sends the message to that URL with an HTTP **POST**. |
| **ngrok** | A tunnel. Your PC has a **private IP** that the internet cannot reach. ngrok gives you a public `https://….ngrok…` address and forwards everything sent there to a port on your PC. |
| **Lambda** | **Function as a Service (FaaS)**. You upload only a function; AWS runs it when an event comes in. No EC2, no OS, no patching. You pay per run. |
| **Lambda layer** | A zip of extra libraries (e.g. `line-bot-sdk`) that your function can import. Lambda has no `pip install`, so you bring the libraries yourself. |
| **Trigger** | The event that starts a Lambda: an HTTP request (API Gateway), a file uploaded to S3, a timer, etc. |
| **API Gateway** | The AWS "front door" that gives your Lambda a public HTTPS URL. |
| **CloudWatch Logs** | Where Lambda writes everything it prints and every error. "凡走過必留下痕跡" (everything you do leaves a trace). |
| **Elastic Beanstalk** | AWS **PaaS**: upload your app, and AWS builds the EC2, security group, IP, (optional) load balancer and auto scaling for you. |

## 1. Part A: Publish the local Flask bot with ngrok

**Why we need it:** LINE lives on the public internet. Our Flask bot runs on our own PC (or a VM) at `localhost:5000`, which has a private IP. LINE cannot "see" it. ngrok builds a tunnel from a public URL to our port 5000.

```
 LINE ──► https://xxxx.ngrok-free.app ──(tunnel)──► ngrok agent on your PC ──► localhost:5000 (Flask)
```

The free ngrok plan has limits; the main one: **only one tunnel (one exposed server) at a time**. Enough for today.

1. **Sign up** at ngrok.com, log in, open *Getting Started → Setup & Installation*, choose **Linux**.
2. **Install** (the apt method shown on the ngrok page; the professor ran this in WSL Ubuntu):
   ```bash
   curl -sSL https://ngrok-agent.s3.amazonaws.com/ngrok.asc \
     | sudo tee /etc/apt/trusted.gpg.d/ngrok.asc >/dev/null \
     && echo "deb https://ngrok-agent.s3.amazonaws.com bookworm main" \
     | sudo tee /etc/apt/sources.list.d/ngrok.list \
     && sudo apt update && sudo apt install ngrok
   ```
   *Why the first lines?* Ubuntu's normal software list does not include ngrok, so we first tell `apt` where ngrok's own repository is (and its signing key), then `apt update` and install.
3. **Add your authtoken** (each person has their own; copy it from the ngrok dashboard, *Your Authtoken*):
   ```bash
   ngrok config add-authtoken <YOUR_NGROK_AUTHTOKEN>
   ```
   The token proves to ngrok who you are, so it can build a secure tunnel for you. Keep it private.
4. **Start the Flask bot** in one terminal (`python app.py`, it listens on port 5000), then in a **second terminal**:
   ```bash
   ngrok http 5000
   ```
   ngrok prints a *Forwarding* line like `https://<random>.ngrok-free.app -> http://localhost:5000`. That public URL = your port 5000. (If your server were Apache on port 80, it would be `ngrok http 80`.)
5. **Give the URL to LINE:** LINE Developers console → your provider → your channel → **Messaging API** tab → **Webhook settings** → **Edit** → paste the ngrok URL → **Update** → **Verify** (must say **Success**) → turn **Use webhook** **on**.
   - The part-1 echo bot listens on `@app.route("/", methods=['POST'])`, so the plain ngrok URL is right. The Gemini version below listens on **`/callback`**, so for that one you add `/callback` to the end.
6. **Test:** open your bot in the LINE app, type `Hi`. The echo bot answers **你說了：Hi** (it adds "你說了：" in front of whatever you type).
7. To share your result in class: take a screenshot of the chat (you send something, the bot repeats it).

> **Important:** the free ngrok URL **changes every time you restart `ngrok http 5000`**. Each time, paste the new URL into Webhook settings again and Verify.

**Copying files off a VM:** a student had built the bot in a VM. To copy files between the VM and Windows, use **WinSCP** (taught earlier): new session → the VM's IP, username, password → drag the files across.

## 2. Part B: Make the bot smart with Google Gemini

The echo bot only repeats you. Now the bot sends your message to **Gemini** (Google's large language model) and replies with the AI's answer.

1. **Get a Gemini API key:** go to **aistudio.google.com**, log in, click **Get API key** (bottom-left) → **Create API key** → copy it.
2. Stop the running programs (**Ctrl+C** in both terminals) and install the Google library into the same `uv` project:
   ```bash
   uv pip install line-bot-sdk flask google-genai
   ```
   (`line-bot-sdk` and `flask` were already installed in part 1; the new one is **`google-genai`**.)
3. Edit the program: `gedit app.py` (the professor used gedit; vim/nano also fine), delete the old content and paste the new code (shared in Telegram). Put in **your** channel access token, channel secret and Gemini key:
   ```python
   import os
   from flask import Flask, request, abort
   from linebot.v3 import WebhookHandler
   from linebot.v3.exceptions import InvalidSignatureError
   from linebot.v3.messaging import (Configuration, ApiClient, MessagingApi,
                                     ReplyMessageRequest, TextMessage)
   from linebot.v3.webhooks import MessageEvent, TextMessageContent
   from google import genai

   app = Flask(__name__)

   # LINE and Gemini settings (your own values; never share them)
   line_configuration = Configuration(access_token='<YOUR_CHANNEL_ACCESS_TOKEN>')
   line_handler = WebhookHandler('<YOUR_CHANNEL_SECRET>')
   gemini_client = genai.Client(api_key='<YOUR_GEMINI_API_KEY>')

   @app.route("/callback", methods=['POST'])
   def callback():
       signature = request.headers['X-Line-Signature']   # LINE signs every request
       body = request.get_data(as_text=True)
       try:
           line_handler.handle(body, signature)           # checks the signature, then calls handle_message
       except InvalidSignatureError:
           abort(400)                                     # not really from LINE → reject
       return 'OK'

   @line_handler.add(MessageEvent, message=TextMessageContent)
   def handle_message(event):
       user_message = event.message.text

       # ask Gemini
       response = gemini_client.models.generate_content(
           model='gemini-2.5-flash',      # pick the model you need
           contents=user_message
       )
       ai_reply = response.text

       # reply to the user through LINE
       with ApiClient(line_configuration) as api_client:
           line_bot_api = MessagingApi(api_client)
           line_bot_api.reply_message_with_http_info(
               ReplyMessageRequest(
                   reply_token=event.reply_token,
                   messages=[TextMessage(text=ai_reply)]
               )
           )

   if __name__ == "__main__":
       app.run(host="0.0.0.0", port=5000, debug=True)
   ```
   **How it flows:** LINE POSTs to `/callback` → we check the signature → `handle_message` gets the text → Gemini (`gemini-2.5-flash`) makes `ai_reply` → we send it back with the **reply token** (a one-time ticket that lets us answer that exact message).
4. Run it again: `python app.py`, then `ngrok http 5000`, then paste the **new** ngrok URL + `/callback` into Webhook settings and Verify.
5. Ask the bot anything (the morning class asked "how do I become Dwayne Johnson?" and got a full AI answer).

### What went wrong (in class)
| Problem | Cause | Fix |
|---|---|---|
| **404 Not Found** on Verify | The new code's route is `/callback`, but the Webhook URL was still the plain ngrok address that the echo bot (route `/`) used | Add **`/callback`** at the end of the URL ("我忘了要加這個斜線callback") |
| `name 'ReplyMessageRequest' is not defined` | The professor's pasted import line was `from linebot.v3.messaging import Configuration, ApiClient, MessagingApi, TextMessage`: **`ReplyMessageRequest` was missing** | Add `ReplyMessageRequest` to that import (as in the code above) |
| `Flask(name)` / `if name == "main"` errors *(check)* | The professor warned to fix the double underscores ("這邊減減"). Telegram turns `__text__` into formatting, so `__name__` can lose its underscores when you copy code from chat | Make sure it reads `__name__` and `"__main__"` |
| Bot stops answering after restarting ngrok | Free ngrok URL changed | Update the Webhook URL again |

The professor did not finish debugging his own Gemini version in class ("we'll try it at home"); the echo version worked.

## 3. Part C: Move the bot to the cloud with AWS Lambda

**Why:** with ngrok, your PC must stay on, the program must keep running, and the URL keeps changing. **Lambda** runs the code in AWS whenever LINE calls, always available, no server to look after.

**What Lambda is (Function as a Service):** you choose only the **runtime** (Python, Java, Node.js, …) and upload the **logic**. AWS decides the hardware, OS and scaling. It runs when a **trigger/event** happens.
- Example the professor gave: a photo-sharing site. When a user uploads a photo to **S3** (an event), a Lambda can automatically shrink the photo and save the smaller copy somewhere else. Others: copying files to another region, compressing, sorting files.

### C1. Create the function
1. AWS console → **Lambda** → **Create function**.
2. **Author from scratch**.
3. **Function name:** e.g. `lambda_LineBot` (the professor likes to start names with what the thing is, like `lambda_…`, as he did with security groups).
4. **Runtime:** **Python 3.12** (3.13/3.14 are offered too; 3.12 is his habit. What matters is that it **matches the Python you use to build the layer**).
5. **Create function**.

### C2. Why a layer? (the tricky part, listen carefully)
On your PC you just `uv pip install something`. **Lambda has no terminal and no pip.** Anything not built into Lambda's Python (like `line-bot-sdk`) must be **downloaded on your own computer, zipped, uploaded as a layer, and attached** to the function. Lambda puts layer files under `/opt/python`, which is on the import path, **so the top folder inside the zip must be called `python`**.

### C3. Build the layer zip on your PC (WSL/Linux)
```bash
# 1. make an empty folder called python and go into it
mkdir python
cd python

# 2. install line-bot-sdk INTO this folder (-t . = "target: here"),
#    not into the system's normal library folder
pip install line-bot-sdk -t .

# 3. go back up and zip the whole python folder
cd ..
zip -r line-bot-sdk-layer.zip python/
```
You get `line-bot-sdk-layer.zip` (fairly big: it also contains `pydantic`, `aiohttp`, `yarl`, …).
- `-t .` is the key: it puts the files **here**, so we can zip them. Without it, pip installs into the system location and there is nothing to zip.
- Build on **Linux** (WSL counts) with the **same Python version** as the function (3.12), because some packages contain compiled `.so` files for one OS/Python (the zip output showed `…cpython-312-x86_64-linux-gnu.so`). A zip built on Windows Python may fail on Lambda.
- To get the zip from WSL to Windows for the upload, copy it to a Windows folder (or use WinSCP from a VM).

### C4. Upload the layer
1. Lambda console → left menu **Layers** → **Create layer**.
2. **Name:** `line-bot-sdk`. **Upload a .zip file** → choose `line-bot-sdk-layer.zip`. **Compatible runtimes:** Python 3.12 (optional but tidy). **Create**.
3. Each upload of the same layer name makes a new **version**. Yours should be **version 1** (the professor's was 2 because he had uploaded once before).


### C5. Attach the layer to the function
1. Go back: **Lambda → Functions → `lambda_LineBot`**.
2. Scroll to the **bottom** of the Code tab → **Layers** → **Add a layer**.
3. **Custom layers** → (refresh the list if empty) → choose `line-bot-sdk` → **Version 1** → **Add**.
4. The function now shows **Layers (1)**.

![Layer line-bot-sdk attached to the function (URL and ARNs blacked out)](images/w11-lambda-layer-added.jpg)

### C6. Test that the library loads
Paste this test code into `lambda_function.py`. It only imports the SDK and returns "Hello from Lambda!":
```python
import json
import os
from linebot.v3.messaging import (
    Configuration,
    ApiClient,
    MessagingApi,
    ReplyMessageRequest,
    TextMessage
)

def lambda_handler(event, context):
    # here we can start handling events from the LINE webhook
    print("成功載入 line-bot-sdk 套件！")   # "line-bot-sdk loaded!"
    return {
        'statusCode': 200,
        'body': json.dumps('Hello from Lambda!')
    }
```
1. **Deploy** (the banner says *Successfully updated the function*).
2. **Test** → **Create new test event** → Event name `Test` (leave the rest) → **Test**.
3. Success = **Status: Succeeded**, `"statusCode": 200`, body `"Hello from Lambda!"`. If the import failed you would see `No module named 'linebot'` instead, meaning the layer is wrong.

![Test succeeded: statusCode 200, Hello from Lambda!](images/w11-lambda-test-hello.jpg)

### C7. The real LINE bot code in Lambda
Replace the test code with the bot code (shared in Telegram) and put in **your** channel secret and channel access token. The visible part of the professor's code (the reply loop) is exact; the signature-check part in the middle was not shown on screen, so that part below is written the standard line-bot-sdk v3 way *(check against the Telegram file)*:
```python
import json
import os
from linebot.v3.webhook import WebhookParser
from linebot.v3.exceptions import InvalidSignatureError
from linebot.v3.messaging import (
    Configuration, ApiClient, MessagingApi, ReplyMessageRequest, TextMessage
)

# 1. LINE credentials (better: Lambda → Configuration → Environment variables)
CHANNEL_ACCESS_TOKEN = os.environ.get('LINE_CHANNEL_ACCESS_TOKEN', '<YOUR_CHANNEL_ACCESS_TOKEN>')
CHANNEL_SECRET = os.environ.get('LINE_CHANNEL_SECRET', '<YOUR_CHANNEL_SECRET>')

configuration = Configuration(access_token=CHANNEL_ACCESS_TOKEN)
parser = WebhookParser(CHANNEL_SECRET)

def lambda_handler(event, context):
    # API Gateway gives us the HTTP request inside "event"
    signature = event['headers'].get('x-line-signature', '')
    body = event.get('body', '')
    try:
        events = parser.parse(body, signature)       # check it really came from LINE
    except InvalidSignatureError:
        return {'statusCode': 400, 'body': 'Invalid signature'}

    with ApiClient(configuration) as api_client:
        messaging_api = MessagingApi(api_client)
        for line_event in events:
            # only handle "message" events whose message type is "text"
            if line_event.type == 'message' and line_event.message.type == 'text':
                reply_token = line_event.reply_token
                user_message = line_event.message.text

                # build the reply text
                reply_text = f"你輸入的是：{user_message}"

                # prepare the reply
                reply_message_request = ReplyMessageRequest(
                    reply_token=reply_token,
                    messages=[TextMessage(text=reply_text)]
                )
                # send it back to the user
                messaging_api.reply_message(reply_message_request)

    return {
        "statusCode": 200,
        "body": json.dumps({"message": "OK"})
    }
```
Then **Deploy** and check the banner says it updated.

### C8. Give Lambda a public URL: API Gateway trigger
LINE needs an HTTPS URL to POST to. Lambda alone has none, so we add a **trigger**.
1. In the function's diagram at the top → **Add trigger**.
2. **Source:** **API Gateway**.
3. **Intent:** **Create a new API**. **API type:** **HTTP API** (cheaper/simpler than REST API).
4. **Security:** **Open** (anyone can call the URL; LINE's signature check in the code is what protects it). The professor first forgot this field, got an error, then chose Open.
5. **Add**.

![Add trigger: API Gateway, Create a new API, HTTP API, Security = Open](images/w11-add-trigger-api-gateway.jpg)

6. The diagram now shows **API Gateway → lambda_LineBot (+ Layers)**. Scroll down to **Configuration → Triggers**: copy the **API endpoint**, which looks like
   `https://<API_ID>.execute-api.<REGION>.amazonaws.com/default/lambda_LineBot`

![Trigger created; the API endpoint (blacked out) is what you paste into LINE](images/w11-api-gateway-endpoint.jpg)

7. LINE Developers → **Messaging API** → **Webhook settings** → **Edit** → paste the API endpoint (as is, **no** `/callback`; the path is already part of it) → **Update** → **Verify** → Success → **Use webhook** on.
8. **Test:** type `123` in LINE → the bot replies **你輸入的是：123**. Now it works **with your PC turned off**.
9. **Proof it really is Lambda:** the professor changed the text to `f"@@@@你輸入的是：{user_message}"`, clicked **Deploy**, and the next reply started with `@@@@`. (Every code change needs **Deploy** before it takes effect.)

### C9. When it does not work: CloudWatch Logs
Lambda code is hard to debug because you cannot watch it run. So:
1. In the function → **Monitor** tab → **View CloudWatch logs**.
2. Open the newest **log stream** (the times are **UTC**; Taiwan is **UTC+8**, so 15:30 in class shows as 07:30).
3. You see every step and every `print`. Look for the word **ERROR**. A common one: Python **indentation** errors after pasting code.

**CloudWatch** in general = AWS's monitoring service: servers and services keep logs and metrics there.

### Lambda recap in one breath
Code on your side → zip libraries into a **layer** → **function** (runtime + code + layer) → **trigger** (API Gateway URL) → paste URL in LINE **webhook** → messages run your function → read **CloudWatch** when something fails.

## 4. Part D: Elastic Beanstalk (demo by the professor)

**What it is:** a **PaaS** (Platform as a Service). You only bring the **application code**; Beanstalk creates the **network, security group, EC2, Elastic IP, S3 bucket, load balancer and auto scaling** for you. Supports Java, .NET, PHP, Node.js, Python, Ruby, Go, Docker.

**Why it matters:** remember everything we built by hand this term: VPC → subnets → internet gateway → route tables → EC2 → target group → auto scaling group → load balancer → then upload the code. Beanstalk does all of that with a few clicks.

**Why we still learned it by hand:** when an automated setup breaks, you can only find the broken piece if you understand each piece. Beginners build it step by step; production teams often use Beanstalk (or Terraform).

Environments idea: **development** (cheap, just check it works) → **testing** → **production** (best hardware).

### Steps (as demonstrated)
1. Console → **Elastic Beanstalk** → **Create application**.
2. **Environment tier:** Web server environment.
3. **Application name:** `BS_Demo`. **Environment name:** `BSDemo-env` (the domain can be left blank).
4. **Platform:** **PHP**, branch **PHP 8.5 running on 64bit Amazon Linux 2023** (newest).
5. **Application code:** **Sample application** (Beanstalk's own Hello-World page). For a real project you would choose **Upload your code** (local file) or a file in **S3**.
6. **Presets:** **Single instance** (one EC2, no load balancer, fine for a test).
7. Everything else **default** → **Create**. *(check: newer consoles also ask for a service role and an EC2 instance profile; use the default/create option they offer.)*
8. Watch the **Events** tab: it creates an **S3 bucket** for environment data, a **security group**, an **Elastic IP** (so the public IP stays the same across reboots), then launches the **EC2**. In the EC2 console a new instance called **`BSDemo-env`** appears by itself.

![Beanstalk launching BSDemo-env (PHP 8.5 on Amazon Linux 2023); account details blacked out](images/w11-beanstalk-launching.jpg)

9. When it says **Environment successfully launched**, click the **Domain** link: the sample PHP page opens. We never touched EC2 or firewall rules.
10. **Clean up:** first **Terminate environment** (Actions → Terminate), then **Delete application**. Deleting takes a while.

## 5. Course announcements
- Next: **S3** (storage buckets) and **Terraform** (the speech recognizer heard "Telephone"). Terraform = write the **configuration** of your cloud (VPC, EC2, security groups…) as simple readable files; running it creates everything. It works for AWS, **GCP** and **Azure**, unlike the CLI/SDK whose commands are long and hard to remember. (Recall from week 10: three ways to control AWS = **console, CLI, SDK**.)
- Classes run to **week 15**. **Week 16:** hand in your **notes**, and the **videos** are accepted until week 16. Stay to the end and you pass; do the work for a higher grade.
- Professor's asides: look after your health (sleep, eat properly), and cloud-operations (運維) jobs pay roughly NT$38k–50k/month for new graduates (shift work adds pay), more with a master's degree, because companies run on AWS.

## 6. Exam recap
- **Webhook** = a URL you give LINE; LINE POSTs each message to it. Must answer **Success** on Verify.
- **ngrok** = tunnel from a public URL to `localhost:<port>`: `ngrok config add-authtoken …`, then `ngrok http 5000`. Free URL changes on restart; free plan = one tunnel.
- Webhook URL must match the Flask route: echo bot (`/`) = ngrok URL; Gemini bot (`/callback`) = ngrok URL **+ `/callback`**. Lambda bot = the **API Gateway endpoint** as is.
- **Lambda** = FaaS: runtime + code, runs on a **trigger**, no servers. Libraries go in a **layer** zip whose top folder is **`python/`** (`pip install pkg -t .`, `zip -r x.zip python/`). Build with the same Python version, on Linux.
- Every code change → **Deploy**. Test with a **test event** (expect 200).
- **API Gateway (HTTP API, Open)** gives Lambda a public HTTPS URL.
- Debug with **Monitor → View CloudWatch logs**; times are **UTC**.
- **Elastic Beanstalk** = PaaS: upload code, AWS builds EC2/SG/EIP/S3/(ALB, ASG). Delete: terminate environment, then delete the application.

