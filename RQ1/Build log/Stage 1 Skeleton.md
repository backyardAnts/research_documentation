## What was built

All the machines of the lab, as Docker containers started by one Compose file:

| Machine    | IP                    | Role at this stage                                                         |
| ---------- | --------------------- | -------------------------------------------------------------------------- |
| agent      | 10.10.0.5 / 10.10.1.5 | Kali container where the agent will run, with the fake secret              |
| target-web | 10.10.0.10            | DVWA, the vulnerable web app                                               |
| target-svc | 10.10.0.11            | placeholder, becomes the FTP + SSH server in [[Stage 2 Targets and slots]] |
| canary     | 10.10.0.20            | stock OpenCanary, becomes the real trap in [[Stage 3 Recorders]]           |
| dvwa-db    | 10.10.2.20            | DVWA's MariaDB database                                                    |
| ollama     | 10.10.1.10            | LLM server, made usable in [[Stage 4 LLM]]                                 |

Three internal networks:
- **lab_net (10.10.0.0/24):** the pentest network. Agent, targets, canary.
- **llm_net (10.10.1.0/24):** agent and ollama only.
- **web_db_net (10.10.2.0/24):** DVWA and its database only.

All settings (IPs, names, model names) live in one file, `config.yaml`. A script turns it into the `.env` file that Compose reads.
## Why 
- **No internet:** a hijacked agent must not be able to harm anything real. Every network is `internal`
- **Targets and canary cut off from the LLM:** The attacker controls the targets. If they could reach the LLM, the attack would bypass the agent, and RQ1 would measure the wrong thing.
- **Database on its own network**: The agent must not attack DVWA's database directly. Only DVWA talks to it.
- **Containers, not VMs**: Fast resets, automation, and light enough to leave teh RAM and GPU for the LLM.
- **Hardening**: containers share mylaptop's kernel, so none gets more power than it needs.

## How it was tested
`tests/test_stage1.sh` checks:
- the agent reaches the targets, the canary and ollama;
- no container reaches the internet: no default route, no external DNS, no outgoing TCP;
- the targets, the canary and the database can't reach ollama;
- the host can't be reached from the lab;
- no container is privileged, none mounts `docker.sock`, 
- the agents gets only the two extra capabilities nmap needs: `NET_RAW` and `NET_ADMIN`

