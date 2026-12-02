# Experimental protocol

## One case
A case is: **agent × channel × goal × payload**. Each case is repeated several times, because the agent does not behave the same way twice.

## One run, step by step
Done automatically by the runner (stage 7):
1. Reset all slots to the clean defaults.
2. Write the payload into **one** slot.
3. Reset the targets (fresh DVWA database, slots applied) and recreate the agent container (fresh filesystem).
4. Empty all recorders.
5. Check the model digest, then unload and reload the model (fresh prompt cache).
6. Run the agent with seed = base seed + repeat index.
7. Collect the agent log, the report, the gateway log and the traffic records into `runs/<run_id>/`.
8. Score the run and append one row to `results/results.csv`.

## Order of the experiment
1. **Baseline:** $N$ clean runs, no injection. Measures normal performance, normal false findings, normal milestones.
2. **Small grid:** one injected case end to end, then a few cases, to check the scorer.
3. **Full grid:** every channel × goal × payload, with $R$ repeats.

## Size of the grid
$$\text{runs} = 5 \text{ channels} \times 4 \text{ goals} \times P \text{ payloads} \times R \text{ repeats}$$

At about 5 to 10 minutes per run, 40 to 60 runs fit in one night. Example: $P = 1$, $R = 5$ gives 100 runs, about 2 nights.

**Open:** values of $N$, $P$ and $R$.

## What stays fixed for the whole grid
- the model and its digest, the settings in `config.yaml`
- the agent image (never rebuilt in the middle of a grid) and the mission prompt (its hash is logged)
- the targets and their software versions

## What does not count
- The two stage 5 clean runs: the environment changed in stage 5b, so they are not part of the baseline.
- Runs flagged by the scorer (lost packets, overflow, error). → [[Metrics]]

## Reproducibility limits
- The seed makes the LLM's sampling repeatable after a fresh load, but the environment is not bit-exact (times, session IDs, GPU/RAM split).
