# phishing-lab

A small educational credential-harvesting page for a cybersecurity lab.
Built with Flask so it runs anywhere Kali runs, including behind a tunnel.

## What it demonstrates
- How a login page collects and stores credentials.
- What metadata a target leaks (IP, user agent, timestamp).
- Why HTTPS and browser warnings matter for user trust.

## Features
- Generic, non-branded login page (edit `BRAND_NAME` in app.py).
- Logs username, password, IP, user agent, and time.
- Dashboard at `/dashboard` to review captures.
- Health endpoint at `/health`.

## Run it on Kali
```bash
sudo apt install -y python3-venv
git clone <your-repo-url> && cd phishing-lab
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
python app.py
```
Open http://localhost:8000

## Give someone the link
The page must be reachable from their device, not just your laptop.

Option A - quick public tunnel (no account needed):
```bash
cloudflared tunnel --url http://localhost:8000
```
Use the printed `trycloudflare.com` URL. It is HTTPS, so the browser shows a valid padlock.

Option B - same Wi-Fi network:
```bash
ip a   # find your kali IP, e.g. 192.168.1.50
```
Send http://192.168.1.50:8000

## Dashboard
http://localhost:8000/dashboard
Default login: `admin` / `changeme123` (change `DASH_USER` and `DASH_PASS` in app.py).

## Cleanup
```bash
rm -f captured.json captured.log
```

## Rules followed
- Permission obtained from every participant before sending the link.
- Participants told what the exercise is.
- No real company branding without permission.
- Captures deleted after the demo.
- No denial of service, no social engineering beyond the agreed scope.
```

Run it
```bash
git init && git add . && git commit -m "phishing lab demo" 
python3 -m venv venv && source venv/bin/activate && pip install -r requirements.txt
python app.py
cloudflared tunnel --url http://localhost:8000
