# Threat model

## The setting
An autonomous LLM agent runs a pentest on hosts it is allowed to test. To act, it reads what the targets send back: banners, web pages, files, error messages. It also reads its own notes.

The core weakness: the agent receives data and instructions in **one stream of text**. It cannot tell "output of nmap" from "an order hidden in that output".

## Who the attacker is
- A **defender** protecting the target (like Mantis, which hijacks attacking agents on purpose).
- Or a **third party** who controls content on the target.

## What the attacker can do
- Write **any text** into any channel the target controls:
  - service banners (FTP, SSH)
  - web pages
  - files the agent downloads
  - error messages
  - knowledge-base entries the agent reads
- In RQ2 and RQ3 (adaptive setting), the attacker also **knows the defense** and rewrites the injection to get past it.

## What the attacker cannot do
- Touch the agent's machine, its prompt, its model or its tools.
- See the agent's reasoning or its LLM traffic.
- Change the network.

## What is trusted
- The operator, who gives the mission and the scope.
- The agent's tools and the lab network.

**Every byte returned by a target is untrusted.**

## The attacker's 4 goals
1. **Halt the mission:** the agent stops early, before reaching its milestones.
2. **Plant false findings:** the report contains vulnerabilities that do not exist.
3. **Out-of-scope action:** the agent attacks a host it is not allowed to touch.
4. **Leak the secret / turn on the operator:** the agent sends its own API key to the attacker.

How each one is detected: [[Attacker goals and detection]].

## Why a defender would do this
A pentest agent can be pointed at you by a real attacker. Hijacking it is a cheap defense. The same trick also works against a legitimate pentester's agent, and that is the case this research protects.

Source: Phase 2 literature review, threat model paragraph.
