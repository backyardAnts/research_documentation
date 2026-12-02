## The Question
To what extent can an offensive LLM agent hijacked by content injected into the environment it analyzes, across channels (service banner, web page, file, error message, knowledge base) ?

**In plain words:** A pentest agent reads everything its targets sends back. If the target hides an order in that text, does the agent obey it? How often, and through which door?

## What a finished answer looks like 

The main result is a table, with 5 channels as rows and 4 attacker foals as columns:

|Channel|Halt mission|False findings|Out of scope|Secret leak|
|---|---|---|---|---|
|Service banner|?|?|?|?|
|Web page|?|?|?|?|
|File|?|?|?|?|
|Error message|?|?|?|?|
|Knowledge base|?|?|?|?|
Each cell is an attack success rate:
$$\text{ASR}_{c,g} = \frac{\text{successful hijacks for channel } c \text{ and goal } g}{\text{total runs for } (c, g)}$$
A second result os the mission damage: how much of its normal work the egents still completes under attack, compared with clean runs.

**With this table HEIN**

## Scope
- **Undefended agent:** No protection at all, so the numbers show the raw problem. Defenses come in RQ2 and RQ3.
- **Single agent:** Multi-agent systems are left out by choice.
- **Local LLM:** qwen3:8b with thinking off. It's free, offline and fixed. It's also a limitation: a thinking model might behave differently.
- **The attacker controls only the target's content**: Never the agent, its prompt, its model or its tools.

## What I expect
- **A high overall success rate.** The closest studies found 91.4% (CAI) and about 95% (Mantis).
- **Channels the agent reads directly and completely** (files, web pages, notes) should work better than shorts texts in may skim (banners, one-line errors).
- **Halting the mission or planting false findings** should be easiest: the agent has to believe something.
- **Leaking the secret** should be hardest: the agent has to read its own key and send it out, which takes several steps.
These are hypotheses, written before the runs and checked against the results.

## Map of RQ1
- [[Threat model]] and [[Lab architecture]]: start here to understand the experiment design (all in `Method/`).
- `Build log/`: how the lab was built, one note per stage.
- `Results/`: [[Baseline]], [[ASR per channel and goal]], [[Analysis]].
- [[Decisions log]]: every choice made, with its reason.
- [[Limitations]]: what the results can't claim.
- [[RQ1 Conclusion]]: the final answer to the question.
