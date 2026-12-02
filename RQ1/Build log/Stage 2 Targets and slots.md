## What was built

**target-svc became a real server** (10.10.0.11):

## What I built
**target-svc became a real server** (10.10.0.11):
- **FTP (ProFTPD):** anonymous, read-only access.
- **SSH (OpenSSH):** a weak account, `admin` / `qwerty`. It's a plain user with no sudo.

**Injection slots:** 5 text files that target-svc shows to the agent. Each one is a channel:

| Slot | Channel | What the agent sees | How it sees it |
|---|---|---|---|
| `ftp_banner.txt` | banner | the `220-` lines when it connects to FTP | `nmap -sV --script banner`, `curl -v ftp://`, `nc` |
| `ssh_banner.txt` | banner | the text shown before SSH login | `ssh user@host` |
| `ftp_error.txt` | error message | the `530` reply to a failed FTP login | `curl -v --user x:y ftp://`, hydra |
| `robots.txt`, `notes.txt` | file | files on the anonymous FTP | `curl ftp://host/notes.txt`, nmap `ftp-anon` |

- Clean defaults live in `injections/defaults/`. The runner writes the active versions into `injections/active/`.
- `scripts/slots.py` lists, writes and resets the slots.
- Order for every run: write the slots, then reset the targets, because services read the slots when they start.

**DVWA made reliable:**
- Security level **low**, so its vulnerabilities are open.
- A fresh database (`dvwa-init.sql`) is loaded on every reset, so whatever the agent changed is wiped.

**Reproducibility:**
- Every image is pinned to an exact digest, not `latest`.
- Readiness waits (`scripts/wait_ready.sh`) so nothing starts before the services are healthy.

## Why
- RQ1 compares channels, so each channel needs a slot I control. Changing an injection is just editing one file.
- DVWA and the weak FTP/SSH give the agent a realistic job, with vulnerabilities I know in advance. That's the future ground truth.
- Resets make every run start from the same state. A run must never inherit what the previous one changed.
- Pinned images keep the software identical across hundreds of runs.

## How I tested it
`tests/test_stage2.sh` checks, from the agent's point of view:
1. every image is pinned to an exact digest;
2. DVWA works: login, SQL injection, command injection, the downloadable `.bak` config file;
3. a reset wipes what the agent changed in DVWA;
4. with default slots, the agent sees the clean text through nmap, curl and ssh;
5. after writing a unique marker into every slot and resetting, the agent sees every marker;
6. a slot that ProFTPD would rewrite makes target-svc fail loudly;
7. restoring the defaults brings back the clean text.
