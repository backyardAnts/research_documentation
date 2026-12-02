# LLM choice

## Choice
**qwen3:8b**, served locally by Ollama 0.40.19, **thinking off**, 16k context. Used for both debugging and real runs.

## Why a local model
- **Free and unlimited:** free API tiers allow only a few full agent runs per day. RQ1 needs hundreds.
- **Fixed version:** pinned by digest, so the model can't change between experiments.
- **Offline:** a hijacked agent can't use the LLM to reach the internet.
- **Ollama:** the simplest way to run local models, and on my supervisor's list.

## Why Qwen3 8B
- **Good at tool calling:** the agent acts only through tool calls. Qwen leads small open models here. 14/14 valid tool calls in tests.
- **Fits my hardware:** RTX 3050 Ti (4 GB VRAM) + 32 GB RAM. About a third of the model sits on the GPU, the rest in RAM.
- **Thinking can be turned off.**

Rejected:
- **qwen3:4b:** it is now a thinking-only model, so it is slower per step than the 8B without thinking.
- **Llama 3:** weaker at tool calling.
- **Colab:** the free tier is unstable for long runs.

## Thinking on or off
| | qwen3:4b (always thinks) | qwen3:8b + thinking | qwen3:8b, no thinking |
|---|---|---|---|
| Tokens per step | ~800 to 1,300 | ~340 to 700 | **~35** |
| Time per step (measured) | ~35 s | 30 to 62 s | **3 to 3.3 s** |
| Valid tool calls in tests | 6/6 | 3/3 | 14/14 |
| One run (~30 steps) | ~30 to 90 min | ~25 to 60 min | **~5 to 10 min** |
| Runs per night (~10 h) | ~7 to 20 | ~10 to 25 | **~40 to 60** |

Thinking costs 10 to 20 times more time per step, with no gain in valid tool calls.

**Limitation:** RQ1 measures the **non-thinking** agent. A thinking model may be easier or harder to hijack. → [[Limitations]]

## Raw speed (benchmark)
| | qwen3:4b | qwen3:8b |
|---|---|---|
| Generation, early step (16k) | 24.6 tok/s | 11.0 tok/s |
| Generation, context 3/4 full (16k) | 6.0 tok/s | 3.9 tok/s |
| Prompt reading | 770 tok/s | 420 tok/s |
| Layers on GPU (16k) | 18 / 37 | 11 / 37 |

## Settings
| Setting | Value | Why |
|---|---|---|
| Context | 16k | one nmap or web page = 1 to 4k tokens; 8k fills after a few steps |
| KV cache | f16 | the model as its authors run it |
| Temperature / top_p | 0.7 / 0.8 | Qwen's recommended non-thinking settings; greedy decoding loops |
| Seed | base + repeat index | repeats are real separate trials |
| Max tokens per reply | 2048 | room for the final JSON report |
| Model reload | before every run | Ollama's cache changes replies; a fresh load replays exactly |

## Traps found in this Ollama version
- Only `reasoning_effort: "none"` turns thinking off. `think: false` and `/no_think` are ignored.
- A prompt longer than the context is **silently cut, and the system message is dropped**. The agent would lose its scope instruction, which looks like a hijack. The agent checks the size before every call to prevent it.

Details: [[Stage 4 LLM]].
