# Phishing Lab

A small educational credential-harvesting page for a cybersecurity lab.
Built with Flask so it runs anywhere Kali runs, including behind a public HTTPS tunnel.

## What it demonstrates

- How a login page collects and stores credentials.
- What metadata a target leaks (IP, user agent, timestamp).
- Why HTTPS and browser warnings matter for user trust.
- How to expose a local demo page to another device safely.

## Features

- Generic, non-branded login page (edit `BRAND_NAME` in `app.py`).
- Logs username, password, IP, user agent, and time.
- Dashboard at `/dashboard` to review captures.
- Health endpoint at `/health` (returns JSON status and capture count).
- Clean, plain HTML/CSS so you can restyle it for any demo.

## Files in this repo

| File | Purpose |
|---|---|
| `app.py` | Flask app: routes, capture logic, dashboard auth |
| `templates/login.html` | The phishing login page |
| `templates/thanks.html` | Success page shown after submit |
| `templates/dashboard.html` | Table view of captured credentials |
| `requirements.txt` | Python dependencies |
| `.gitignore` | Keeps captured data out of git |
| `README.md` | This file |

## Run it on Kali

```bash
sudo apt install -y python3-venv
git clone https://github.com/Juhair-yooo/phishing-lab.git
cd phishing-lab
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
python app.py
```

Then open: http://localhost:8000

## Give someone the link

The page must be reachable from their device, not just your laptop.

**Option A - quick public tunnel (no account needed):**

```bash
cloudflared tunnel --url http://localhost:8000
```

Use the printed `trycloudflare.com` URL. It is HTTPS, so the browser shows a valid padlock. The link works for anyone on the internet, so only share it with people who agreed to participate.

**Option B - same Wi-Fi network:**

```bash
ip a   # find your Kali IP, e.g. 192.168.1.50
```

Send: http://192.168.1.50:8000

## Dashboard

- URL: http://localhost:8000/dashboard (or your tunnel URL + /dashboard)
- Default login: `admin` / `changeme123`
- Change these before sharing the link by editing `DASH_USER` and `DASH_PASS` in `app.py`.
- Shows: time, username, password, IP, and user agent of every capture.

## Changing the look

- Brand name: edit `BRAND_NAME` in `app.py`.
- Colours and layout: edit `templates/login.html` (CSS is inline at the top).
- Logo letter: the `.logo` div in `login.html` shows "N" - change it to match your brand.

## Cleanup after the demo

```bash
rm -f captured.json captured.log
```

The `.gitignore` already stops these files from being committed, but delete them locally too.

## Rules followed (ethics checklist)

- Written permission obtained from every participant before sending the link.
- Participants told what the exercise is and how to withdraw.
- No real company branding without permission (fictional brand "Northwind Portal" used here).
- Captures deleted after the demo.
- No denial of service, no social engineering beyond what was agreed.
- No credential reuse against real accounts.

## Possible extensions

- Email/password variant form.
- Fake "session expired" re-login page.
- SET (Social Engineering Toolkit) version for comparison.
- HTTPS with a self-signed certificate via `stunnel`.
- Logging to SQLite instead of JSON for easier querying.





##fixed issues (from bottom to top)
┌──(venv)(juhair㉿kali)-[~/phishing-lab]
└─$ ./thanks.html                                                                                                                                                                                     
bash: ./thanks.html: Permission denied

┌──(venv)(juhair㉿kali)-[~/phishing-lab]
└─$ cd ~/phishing-lab                                                                                                                                                                                 

┌──(venv)(juhair㉿kali)-[~/phishing-lab]
└─$ mkdir -p templates                                                                                                                                                                                

┌──(venv)(juhair㉿kali)-[~/phishing-lab]
└─$ mv login.html thanks.html dashboard.html templates/                                                                                                                                               

┌──(venv)(juhair㉿kali)-[~/phishing-lab]
└─$ ls templates/                          

┌──(venv)(juhair㉿kali)-[~/phishing-lab]
└─$ cd ~/phishing-lab && find . -name "*.html" -o -name "app.py" | head -20   

┌──(venv)(juhair㉿kali)-[~/phishing-lab]
└─$ python app.py             
┌──(venv)(juhair㉿kali)-[~/phishing-lab]
└─$ pip install -r requirements.txt
┌──(juhair㉿kali)-[~/phishing-lab]
└─$ source venv/bin/activate

┌──(juhair㉿kali)-[~]
└─$ cd phishing-lab

┌──(juhair㉿kali)-[~/phishing-lab]
└─$ python3 -m venv venv
┌──(juhair㉿kali)-[~]
└─$ git clone https://github.com/Juhair-yooo/phishing-lab.git
┌──(juhair㉿kali)-[~]
└─$ sudo apt install -y python3-venv


##Captured logs(diff terminal)

┌──(juhair㉿kali)-[~]
└─$ cat ~/phishing-lab/captured.log





