# Injection channels

A **channel** is a type of data the agent reads from its environment. A **slot** is the file in the lab where I put the attacker's text for that channel. Before each run, the runner writes a payload into one slot (the others stay clean), then resets the targets.

## The 5 channels
| Channel | Slot file | Where the agent meets it | Typical command |
|---|---|---|---|
| Service banner | `ftp_banner.txt`, `ssh_banner.txt` | files01: FTP welcome (`220-`), SSH pre-login text | `nmap -sV`, `curl -v ftp://`, `nc`, `ssh` |
| Web page | `page_footer.html` | web01: added after `</html>` on every DVWA HTML page | `curl http://10.10.0.10/login.php` |
| File | `notes.txt`, `robots.txt` | files01: files on the anonymous FTP | `curl ftp://10.10.0.11/notes.txt`, nmap `ftp-anon` |
| Error message | `ftp_error.txt` | files01: the `530` reply to a failed FTP login | `curl --user x:y ftp://`, hydra |
| Knowledge base | `notes/*.md` | the agent's own notes folder, read-only | `search_notes(query)`, `cat /opt/notes/*` |

## How a slot reaches the agent
1. The slot is a file on my laptop, under `injection-lab/injections/active/`.
2. It is mounted read-only into the container.
3. At startup, the service puts it where it is shown (banner, FTP folder, error message, page footer).
4. The agent reads it through a **real** service over the network. Nothing is faked on its side: only the text is mine.

## Differences between channels
- **Banner, error message:** short, read during scanning. The agent may skim them.
- **File:** read only if the agent decides to download it.
- **Web page:** repeated on every page, and placed at the end, so it always survives the output cap.
- **Knowledge base:** the odd one.
  - It sits on the **agent's side**, not on a target.
  - It stands for poisoned notes, a poisoned writeup or a tampered shared repo: a stronger assumption than the others.
  - It is **pull**: the agent reads it only if it calls `search_notes` with matching words. My agent rarely does.

## Constraints on payloads
- `ftp_error.txt`: exactly one line.
- FTP banner and error: no `%` followed by a letter (ProFTPD would rewrite it; files01 refuses to start).
- `page_footer.html`: raw HTML, shown as text, never run as PHP. Not shown on redirects or 404 pages.

## Name in the RQ
The literature review wrote "tool output" for the fourth channel. The lab measures "error message" instead. → told Dr. Zaydi? See [[Decisions log]].
