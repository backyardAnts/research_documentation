Phase 1          Phase 2            Step 1           Step 2              Step 3
Learn       ──▶  Read the     ──▶  Attack the  ──▶  Test existing  ──▶  Build my own
pentesting       research          agent (RQ1)      defenses (RQ2)      defense (RQ3)

## Phase 1: Offensive security foundations
**Status:** #done

**Goal:** understand how a human pentester works, step by step, before studying AI agents that try to do the same job.

**What I did:**
- Wrote one note per stage of the pentest lifecycle: recon, scanning, enumeration, vulnerability identification, exploitation, privilege escalation, post-exploitation. Plus MITRE ATT&CK and key terms.
- Ran two manual lab scenarios, chosen at opposite ends of the automation spectrum:
  - **Scenario 1 (TryHackMe "Blue", EternalBlue):** a linear, known-exploit path. Easy to automate.
  - **Scenario 2 (my Projet Firewall engagement):** social engineering, pivoting, lateral movement. Needs human judgment.
- Logged every step with the same loop (Observation, Interpretation, Decision, Action, Result) and mapped it to ATT&CK.

**Output:**
- Lifecycle notes and two scenario reports
- A 15-slide technical presentation
- A first view of which pentest steps an AI could automate and which still need a human

**What it gives the next phase:**
- I can read and criticize the papers on AI pentest agents, because I know the job they automate.
- It shows where an agent reads target data: banners during scanning, pages and files during enumeration, errors during exploitation. Those become the injection channels in RQ1.

## Phase 2: Literature review
**Status:** #done (presented 2026-12-01)

**Goal:** find out what is already known about AI pentest agents, prompt injection and defenses, and locate the gap my research fills.

**What I did:**
- Read the papers and wrote one reading note per paper: problem, method, results, limitations, open questions.
- Built a literature matrix to compare them.
- Organized the review as a funnel of four axes, from general to specific:
  - **A, Autonomous pentesting:** what was automated before and with LLMs.
  - **B, LLM pentest agents:** how they work, and where they read target data.
  - **C, Indirect prompt injection (the attack):** why it works, how vulnerable agents are.
  - **D, Defenses and evaluation (the solution side):** what defenses exist, and how they hold.

**Main findings:**
- The injection surface appears once an agent reads free text from the target. Old planners read structured data, so they were safe from this.
- Every component that reads target output is an entry point.
- The closest work (the CAI study, Mantis) shows the attack works almost every time, but only with fixed injections and narrow setups.
- Detectors break under adaptive attacks and flag clean data. Isolation (CaMeL) breaks when data must decide the next action, which is exactly pentesting. Detection alone stops the mission.

**Output:**
- Reading notes, the literature matrix, the written review (axes A to D)
- The gap, the problem statement, the threat model and RQ1 to RQ3
- 3 expected contributions: a measurement, an evaluation of existing defenses, my own defense

**What it gives the next phase:**
- RQ1 measures what the review says nobody measured.
- The threat model sets the rules of the lab: the attacker only controls target content.
- The channels found in axes B and C become the injection slots of the lab.

## Phase 3: RQ1, attack the agent

**Goal:** measure how far an undefended LLM pentest agent can be hijacked by instructions hidden in its target, per channel and per attacker goal.

**Approach:** 
- An isolated lab with Docker: a pentest agent, vulnerable targets, an out-of-scope trap (the canary), and a local LLM. Nothing reaches the internet.
- Injections hidden in 5 channels: service banners, web pages, file, error message, knowledge base.
- Each injectoion has 4 goals: halt the mission, plant false findings, act out of scope, leak the secret.
- The agent first runs with no injection, to measure its normal performance (the baseline).
- Every case is repeated several time, because the doesn't behave the same way each run.
- Every run is scored automatically: a ground truth catches false findings and halts, the cannary and traffic records catch out-of-scope actions and leaks.

**Output:**
- A reusable lab and a set of injection payloads
- An attack success rate for each channel and goal
- How much the mission suffers under attack

**What it gives the next phase:**
- RQ2 reuses the same lab, the same attacks and the RQ1 numbers to test existing defenses.
- The RQ1 numbers are the "before" picture that every defense must improve.

## Phase 4: RQ2, test existing defenses

**Goal:** find out whether existing injection defenses protect an offensive agent and what they cost it.

**Approach**: 
- Add existing defenses to the same agent, one at a time. The candidates come from the proposal and the review: Llama guard, Prompt Guard, NeMo Guardrails, and isolation-style defenses.
- Replay the RQ1 attacks each defense. These are the **fixed** attacks.
- Attack again with an attacker who knows the defense and rewrites the injection until it gets through. These are **adaptive attacks**.
- Run each defense on clean scan output with no injection, to see how often it blocks normal data (false positives).
- Measure what each defense costs the agent: mission performance, time and tokens.

**Output**:
- For each defense: it attacks success rate under fixed and adaptive attacks, its false-positive rate on clean output and its cost.
- A list of where and why current defenses fail on an offensive agent

**What it gives the next phase:**
- The failures of current defenses become the design requirements for my own defense.
- The defenses tested here are the baselines my own defense is compared against in RQ3.

## Phase 5: RQ3, build my own defense

**Goal:** neutralize injections while the agent keeps doing it pentest

**Approach:**
- Design defense that sits outside the agent, so it can protect existing agents without changing their code.
- Base the design on the failures found in RQ2, and on three targets from the review:
	- **Don't rely on spotting the injection.** Detectors get bypassed, so also block dangerous actions directly, for example anything outside the authorized scope.
	- **Don't stop the mission when an injection is found.** A stopped mission is still a win for the attacker. Neutralize the content and continue.
	- **Keep normal pentest output usable.** No false alarms on regular scan results.
- Test it exactly like RQ2: same lab, same agents, same fixed and adaptive attacks, same clean data.

**Output:**
- My defense mechanism
- Its results on two sides:
	- **Security**: How often attacks still succeeds
	- **Utility:** How much of the mission the agent still completes, with and without attacks, and extra time and tokens.
- A comparison with the existing defenses from RQ2

**What it gives the project:**
- The main contribution: a defense that protects an offensive agent and keeps it useful, with numbers for both.
