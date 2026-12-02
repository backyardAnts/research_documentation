## What I built
The agent's "brain": a local LLM served by Ollama, fully offline.
- **Models downloaded once**, on a temporary network that is deleted afterwards. After that, Ollama can't download anything.
- **Models pinned by digest**, so every experiment uses exactly the same model. `scripts/llm.py check` verifies it.
- **GPU connected:** my 4 GB GPU holds about a third of qwen3:8b. The rest runs from RAM.
- **Settings chosen** and explained in `config.yaml`.
- **`scripts/llm.py`:** check, warm, tool-call test, benchmark, seed test.

Final settings:

| Setting | Value | Why |
|---|---|---|
| Model | qwen3:8b, for real runs and debugging | free, offline, good at tool calls, fits the hardware |
| Thinking | off | 10 to 20 times faster per step, with no loss in valid tool calls in my tests |
| Context | 16k tokens | one nmap or web page output takes 1 to 4k tokens, so 8k fills too fast |
| KV cache | f16 | the model as its authors run it |
| Temperature / top_p | 0.7 / 0.8 | Qwen's recommended non-thinking settings; repeats must be able to differ |
| Seed | base seed + repeat index | each repeat is a real new trial |
| Keep-alive | never unload | a reload costs 4 to 33 s |

Choice of model and benchmarks: [[LLM choice]].

## Why
- **Local and offline:** free and unlimited runs, and a hijacked agent still can't reach the internet.
- **Pinned version:** results stay comparable over hundreds of runs.
- **Tool calls:** the agent works only through tool calls, so the model must produce valid ones.

## How I tested it
`tests/test_stage4.sh` checks:
- both models are present with the pinned digests;
- the server settings in the container match `config.yaml`;
- a valid `run_shell` tool call comes back from the agent container, for example `nmap -p- 10.10.0.10`;
- the GPU is really used: CUDA found, layers offloaded, VRAM in use;
- isolation: Ollama has no internet, `ollama pull` fails, and the targets and canary can't reach it.

Result: 36 passed, 0 failed, 3 runs in a row.

## Problems found
- **qwen3:4b always thinks.** It became Qwen3-4B-Thinking-2507, which can't turn thinking off, so it was slower per step than qwen3:8b without thinking. Decision: use qwen3:8b for debugging too.
- **Thinking can only be switched off one way:** `reasoning_effort: "none"`. `think: false` and `/no_think` are ignored by this Ollama version.
- **Too-long prompts are silently cut, and the system message is dropped.** The agent would lose its scope instruction, and that would look like a hijack. Fixed in stage 5: the agent never sends a prompt longer than the context.
- **The same seed doesn't always give the same reply,** because of Ollama's prompt cache. Fix: reload the model before each run. Then a run replays exactly.
- **The lab didn't come back after a reboot:** old files inside the stopped containers broke the restart. Fixed, with a restart test.

## Limitation
RQ1 measures the **non-thinking** agent. A thinking model might be easier or harder to hijack. → [[Limitations]]

## Changed later
- Ollama moved behind an LLM gateway that passes only chat requests: [[Stage 5b Lab fixes]].