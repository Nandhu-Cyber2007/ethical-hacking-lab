# Legal Scope and Isolated Lab

**Author:** Nandhini Devi D
**Course task:** Ethical Hacking, Task 2: Legal Scope and Isolated Lab  
**Date:** 20 December 2026

## 1. What this project is

I built a small practice lab on my own computer. It runs one intentionally vulnerable web application (OWASP Juice Shop) that is reachable only from my own machine. I also wrote personal Rules of Engagement (ROE) that say exactly what I may and may not test.

## 2. Lab setup

| Item | Value |
|---|---|
| Host computer | My own laptop (Windows) |
| Target | OWASP Juice Shop (official Docker image `bkimminich/juice-shop`) |
| Runs as | Docker container named `juice-shop` |
| Address | `http://127.0.0.1:3000` (localhost only) |
| Owner | Me. I installed it myself. |

### Commands I ran

```bash
docker pull bkimminich/juice-shop
docker run -d --name juice-shop -p 127.0.0.1:3000:3000 bkimminich/juice-shop
docker ps
```

`127.0.0.1:3000:3000` means that only my own computer can open the app. Other devices on my Wi-Fi and the internet cannot reach it.

## 3. Topology diagram

```mermaid
flowchart LR
    subgraph HOST["My laptop (owned by me)"]
        B["Browser / test tools"] -->|"http://127.0.0.1:3000"| J["Docker container: OWASP Juice Shop"]
    end
    N["Home Wi-Fi / Public internet"] -. "BLOCKED: port bound to localhost only" .-x J
    O["Other people's devices and systems"] -. "OUT OF SCOPE: never tested" .-x B
```

## 4. Isolation checks (evidence)

| # | Check | Evidence file |
|---|---|---|
| 1 | `docker ps` shows `127.0.0.1:3000->3000/tcp` | `screenshots/01-docker-ps.png` |
| 2 | Juice Shop opens at `http://127.0.0.1:3000` | `screenshots/02-juice-shop-home.pn.png` |
| 3 | The same app does NOT open from my phone using my laptop's Wi-Fi IP (`192.168.29.219:3000`) | `screenshots/03-phone-cannot-open.png.jpeg` |

My laptop also has a VPN adapter. The lab port is bound to `127.0.0.1` only, so it is not exposed through the VPN either.

![docker ps](screenshots/01-docker-ps.png)
![Juice Shop home](screenshots/02-juice-shop-home.pn.png)
![Phone cannot open](screenshots/03-phone-cannot-open.png.jpeg)

## 5. Rules of Engagement

### 5.1 Target

- Only target: OWASP Juice Shop running at `http://127.0.0.1:3000` on my own laptop.
- I own this system and installed it myself.

### 5.2 Time window

- From 20 December 2026 until the end of this course. Testing only happens when I start the container myself.

### 5.3 Allowed techniques

- Manual browsing and inspecting the app in my browser.
- Reading page source and using browser developer tools.
- Low-rate scanning tools pointed only at `127.0.0.1:3000`.
- Proof of impact using only the fake data inside Juice Shop.

### 5.4 Not allowed (exclusions)

- Scanning or testing any public IP, website, college network, or Wi-Fi.
- Testing EdVyro, another student, a friend's device, or any third-party account.
- Denial of service, credential stuffing, phishing, malware, persistence, or destructive payloads.
- Testing outside the target and time window above.
- Publishing real secrets or anyone's personal information.

### 5.5 Stop conditions

I stop immediately and write down what happened if:

1. A tool or request goes to any address other than `127.0.0.1`.
2. I see real personal data that is not part of Juice Shop.
3. The app or my computer becomes unstable.
4. I am unsure whether something is in scope. Unsure means stop and re-read this document.

### 5.6 Reporting

Findings later use this order: scope, methodology, finding title, affected component, evidence, impact, reproducible steps, remediation, retest result.

## 6. Signed statement

I, **Nandhini Devi D**, confirm that the only system I will test is the OWASP Juice Shop instance that I installed and own on my own computer, reachable only at `127.0.0.1:3000`. I will not test any system I do not own or control, and I will follow the rules above.

**Signature:** Nandhini Devi D  
**Date:** 20 December 2026

## 7. Reference

- [OWASP Juice Shop project](https://owasp.org/www-project-juice-shop/)

