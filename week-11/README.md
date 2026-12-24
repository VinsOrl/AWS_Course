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
3. Continue on the [week 11 page](../week-11/README.md): `ngrok config add-authtoken <YOUR_NGROK_TOKEN>`, `ngrok http 5000`, then paste the URL into the channel's **Webhook URL**.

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
