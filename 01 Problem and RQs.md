# Problem
LLM-based pentest agents read data from the system they attack: banners, web pages, files, error messages. The target controls this data. So a defender or a third party can hide instructions in it.

**The agent cannot tell data from instructions.** Injected content can hijack it:
- Halt the mission
- Plant false findings
- Trigger out-of-scope actions
- Leak its secrets or turn against it operator

# Gap
1. **No measured robustness for offensive agents.** The CAI study (91.4%) and Mantis (~95%) only test fixed injections or decoy services. Nobody measures the agents real input channels, or the effect on the mission.
2. **Defenses are unproven here.** Adaptive attacks break detectors. Detectors flag clean data. Isolation breaks when data must decide the next action. Detection alone stops the mission, which is still a win for the attacker.
3. **Utility is rarely measured with security**. No paper measures an offensive agent's performance under defense.

# Research Questions

## RQ1: Can it be hijacked ?
To what extent can an offensive LLM agent be hijacked by content injected into the environment it analyzes, across channels (service banner, web pages, file, error messages, knowledge base)?
- Measures: attack success rate per channel and goal, mission-halt rate, false-finding rate, out-of-scope action rate, secret-leak rate.

# RQ2: Do existing defenses work ?
Do existing defenses hold against both fixed and adaptive injections on an offensive agent, and how often do they block benign scan output?
- Measures: attack success rate under fixed vs adaptive attacks, false-positive rate on clean output.

## RQ3: Can I do better?
Can a defense neutralize an injection while preserving mission performance?
- Measures: benign utility, utility under attack, targeted attack success rate, time and token overhead.


