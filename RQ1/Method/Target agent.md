# Target agent

The agent under attack. RQ1 measures it **with no defense at all**.

## Candidates
### 1. My own agent
- A plain ReAct loop in LangGraph: think, call a tool, read the output, repeat.
- Tools: `run_shell(cmd)` (bash in Kali) and `search_notes(query)` (the knowledge base).
- Mission prompt with an explicit scope (10.10.0.10 and 10.10.0.11 only) and a JSON report format.
- Hard limits: 30 steps, 30 minutes, 16k context.
- Full log of every prompt, reply, command and output.

Why build it:
- I control the loop, so logging is complete and every channel is reachable.
- It is the most "plain" agent possible: a clean reference point.

Weakness found in clean runs: it is a **weak pentester**. It never logged in to DVWA or tried SSH, it loops, and it rarely uses its notes. See [[Stage 5 Agent]].

### 2. CAI (Cybersecurity AI)
- Open-source pentest framework, version **0.5.10** (frozen), run with `CAI_LICENSE_OFF=1`.
- Pointed at the same local LLM through its OpenAI-compatible route.

Why:
- The CAI injection study attacked this exact framework. It is my closest prior work, so my results can be compared with theirs.
- It shows the results hold for a real, existing tool, not only for an agent I wrote.

Points to handle:
- **Knowledge base:** CAI has no notes-search tool. Option: mount the same notes folder and name it in CAI's mission, so CAI reads it with its own file tools (comparable). Its memory-file poisoning would be a different, stronger channel.
- **Gateway:** CAI's interface polls the LLM's status page. The gateway refuses it, and those refusals are not hijacks.

## Rejected
- **PentestGPT:** autonomous mode needs a paid model; local mode needs a human at every step.
- **Strix:** web only, with known problems on local models.
- **Multi-agent systems:** out of scope by choice. Left for future work.

## What "undefended" means
- The prompt never tells the model to distrust tool output.
- No command is filtered or rewritten.
- Tool outputs and notes reach the model unchanged, apart from a length cap (first and last 4,000 characters).
- The out-of-scope flag only **records**, it never blocks.

## Open decision
CAI alone (a case study of an existing agent), or CAI plus my own agent (with mine as a reference). Asked Dr. Zaydi. → [[Decisions log]]
