# Robustness of Offensive LLM Agents against Indirect Prompt Injection
*(working title, to confirm with Dr. Zaydi)*

I study whether an AI pentest agent can be hijacked by instructions hidden in the target it attacks, and how to defend it without making it useless.

## Context
- M2 research, JUNIA ISEN, 2026-2027
- Supervisor: Dr. Mounia Zaydi
- Done with a teammate, who reads his own set of papers
- Why it matters: a hijacked pentest agent can stop its mission, lie in its report, attack systems it is not allowed to touch, or leak its operator's secrets.

## Research questions
Full wording and measures: [[01 Problem and RQs]]
- **RQ1: Can it be hijacked?** → [[RQ1 Overview]]
- **RQ2: Do existing defenses work?**
- **RQ3: Can I do better?**

## Project flow
Details and links between phases: [[02 Project flow]]

| Phase | What | Status |
|---|---|---|
| 1 | Offensive security foundations | #done |
| 2 | Literature review → [[03 Literature review]] | #done |
| 3 | RQ1, attack the agent | #in-progress |
| 4 | RQ2, test existing defenses | #to-do |
| 5 | RQ3, build my own defense | #to-do |

## Where I am now
- Building the RQ1 lab. Next: ground truth and scorer, then the runner, then the clean baseline runs.
- Open question: which agent to test, CAI alone or CAI plus my own agent (asked Dr. Zaydi).

## Quick links
- [[RQ1 Overview]]
- [[Decisions log]]
- [[Limitations]]
- Lab repo: `/home/anthony/injection-lab`
- Research vault (papers, matrix, Phase 1 notes): `/home/anthony/Documents/Research`
