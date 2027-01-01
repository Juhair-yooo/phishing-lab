# Phishing Lab

A small educational credential-harvesting page for a cybersecurity lab.
Built with Flask so it runs anywhere Kali runs, including behind a public HTTPS tunnel.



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



**Option A - quick public tunnel (if u wanna give the link to someone else):**

```bash
cloudflared tunnel --url http://localhost:8000
```

Use the printed `trycloudflare.com` URL. It is HTTPS, so the browser shows a valid padlock. The link works for anyone on the internet, so only share it with people who agreed to participate.

**Option B - same Wi-Fi network:**

```bash
ip a   # find your Kali IP, e.g. 192.168.1.50
```

Send: http://192.168.1.50:8000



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





## fixed issues (from bottom to top)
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


## Captured logs(diff terminal)

┌──(juhair㉿kali)-[~]
└─$ cat ~/phishing-lab/captured.log


## ⚠️ Disclaimer

This project is shared for educational purposes only.

The author provides this code "as is", with no warranty of any kind, and accepts no responsibility or liability for how anyone else uses it, any damage it causes, or any consequences — legal or otherwise — arising from its use or misuse.
By using, copying, or modifying this code, you agree that you are solely responsible for your own actions and for complying with the laws that apply to you.
If any part of this project can be used to test, access, or affect systems or accounts, it is intended only for systems and accounts you own, or have explicit permission to test. Using it against anything else may be illegal where you live.
License

Released under the MIT License — free to use, copy, modify, and distribute, with no warranty, as stated in the license text.


