# AI Agent Cost Simulator

[![Try it live](https://img.shields.io/badge/Try%20it-live-2ea44f?style=for-the-badge)](https://vijeta-kavthekar.github.io/ai-agent-cost-simulator/)

**Live:** https://vijeta-kavthekar.github.io/ai-agent-cost-simulator/

A single-page calculator that estimates the **Cost Per Transaction (CPT)** of a small AI agent system, and shows how much model routing, context compression and prompt caching would save. It's built for individuals and small teams running a handful of agents on one specific task, not for large platforms.

> **Estimates only, not financial advice.** All prices and defaults are synthetic samples. Check your provider's current price list before you budget.

## What it shows

The page is organised in four layers, plus optional reliability settings and decision panels.

1. **Guided discovery.** You start with business inputs, not token sliders. Pick a use case (Simple FAQ, Standard task, Deep research) and a monthly transaction volume. The use case fills in sensible technical defaults: reasoning steps, tool calls, prompt and context sizes. Open **Advanced** to override any of them.
2. **Token and topology engine.**
   - **Compounding loop.** Every LLM call is modelled explicitly. Step *N* input = static prompt (system prompt + tool schemas) + task context + the outputs and tool results of steps 1 to *N*−1. Input grows with every step, so total input grows roughly with the square of the step count. The "Why it compounds" chart plots input tokens per call.
   - **Topology.** *Single-agent loop* or *Supervisor + Workers*. In Supervisor + Workers, a frontier supervisor plans, delegates short sub-tasks (about 3 steps each) to workers that start with fresh, smaller contexts, reads back short summaries, and writes the final answer. That adds orchestration calls, but it lets routine worker steps run on a cheap model. A "Topology check" panel shows what the other topology would cost with the same levers.
3. **Optimisation levers** (each can be switched on or off):
   - **Model routing:** the share of calls (or worker calls, under Supervisor + Workers) sent to the cheap model.
   - **Context compression / pruning:** the share of history kept at each step. History follows `h(k) = r · h(k−1) + new(k−1)`, so with `r < 1` it levels off instead of growing without limit.
   - **Prompt / semantic caching:** static tokens (system prompt, tool schemas) are separated from dynamic tokens. A cache discount and a cache hit rate apply to the static part only.
4. **Infra and guardrails.**
   - Per-transaction non-LLM costs: vector DB reads, code-execution sandbox seconds, tracing per LLM call, and a fixed monthly gateway and observability cost. Every value is editable.
   - **Fixed monthly cost is always charged.** It is spread across volume in the per-transaction figure, and it still shows as a fixed cost per month when volume is 0.
   - **SLA guardrails:** a rough latency estimate (time to first token plus generation speed per call) and an **accuracy-risk flag** that warns when aggressive compression or heavy use of a small model is likely to hurt a complex use case. If the "cheap" model you picked actually costs more than the frontier model for your token mix, the flag shows **Routing increases cost** instead of a green Low-risk badge.
5. **Reliability, guardrails and evals** (optional, all off by default). These describe the scenario, so they apply to baseline and optimised alike.
   - **Retries and failures:** an error rate per LLM call and a max retry count. Each call costs `1 + e + e² + … + eᴿ` expected attempts (tokens, latency and tracing included).
   - **Guardrail layers:** moderation, PII detection and output validation, each with its own cost per 1,000 LLM calls (defaults $0.20, $0.50, $1.00) and a small latency add.
   - **Evals and observability:** share of transactions sampled for an eval, cost per eval, and a monthly eval platform fee (added to the fixed monthly cost).

### Reasoning pattern

A selector in the agent design panel reshapes the loop. ReAct is the default and matches the use-case presets.

| Pattern | What changes |
|---|---|
| ReAct | The plain think, act, observe loop. |
| Reflection | After the loop, a critique call and a revise call per review round (2 rounds at 10+ steps), each re-reading the history. Under Supervisor + Workers the supervisor reflects. |
| Plan-and-execute | A frontier planner call writes the plan, executor steps see the plan plus compact results (about 60% of history kept), and a frontier call writes the final answer. Planner calls are never routed to the cheap model. |
| RAG | About half the reasoning steps and tool calls, 1.5× retrieved context and 2× vector DB reads. |

### Results

**Output:** headline CPT, monthly and annual run-rate, Baseline (frontier model only, no levers) against Optimised side by side, the amount and percentage saved, and a stacked cost breakdown (LLM input, cached input, output, infra, guardrails and evals). Every chart has a "Show as table" view. Pick USD or GBP at the top right. The theme follows your system's light or dark setting and can be toggled. All currency is shown with 2 decimals; small amounts also show a "per 1k transactions" figure so differences stay visible.

- **Savings by lever:** what routing, compression and caching each save on their own (with their current slider settings) against the baseline, next to the combined saving. A lever that is switched off shows what it would save if switched on.
- **Architecture Advisor:** plain-language recommendations, each with a one-line rationale: topology (single-agent vs supervisor-worker), the model-routing split, whether prompt caching is worth it, a RAG vs long-context note, and how your reasoning pattern compares with the cheapest one.
- **ROI: agent vs human:** enter a human cost per task, the share of tasks the agent fully handles and a one-off build cost. It shows agent vs human cost per task, net saving per month and year, and payback in months. Every task is assumed to go to the agent first; the rest are still handled by people.
- **Sticky results bar on mobile:** on narrow screens the headline cost per transaction stays pinned at the top while you scroll the inputs.
- **Shareable link:** the full input state is kept in the URL hash (for example `#useCase=standard&volume=50000&steps=6&…`). Click **Copy link** to copy it; opening the link restores the scenario. Values from a link are validated and clamped like typed values.

### Input limits

Every numeric field has a range (for example reasoning steps 1 to 60, tool calls 0 to 200, error rate 0 to 50%, max retries 0 to 5). A value outside the range is clamped when you leave the field, with a short note saying what it was set to. The limits are in one `LIMITS` object in the script.

## How to run

No build step, no dependencies, no network calls.

- **Locally:** download or clone the repo and open `index.html` in any modern browser.
- **Hosted:** it's deployed as-is with GitHub Pages from the `main` branch root.

## How to update pricing

All model prices are in one commented `PRICING` object at the top of the `<script>` in `index.html`:

```js
const PRICING = {
  "fx": { "USD": 1, "GBP": 0.79 },          // display FX rate
  "models": {
    "frontier": { "label": "Frontier (sample)", "tier": "frontier",
                  "input": 5.00, "output": 25.00,        // USD per 1M tokens
                  "latency": { "firstTokenSec": 1.1, "tokensPerSec": 65 } },
    ...
  },
  "defaults": { "frontierModel": "frontier", "cheapModel": "economy" }
};
```

- Add, remove or rename models freely. The dropdowns are built from this object.
- `tier` (`small`, `mid` or `frontier`) feeds the accuracy-risk flag.
- `latency` values only feed the relative-latency guardrail.
- Use-case presets live in `USE_CASES`, reasoning patterns in `PATTERNS`, infra defaults in `INFRA_DEFAULTS` and field ranges in `LIMITS`, just below `PRICING`.

## Roadmap

Not built yet. Ideas for later:

- **CLI / npm package:** run the same engine from the command line or CI to budget agent changes.
- **OpenTelemetry trace ingestion:** load real agent traces to replace the synthetic token defaults with measured ones.
- **Live pricing sync:** pull current model prices from a maintained source, with a manual override.
- **Node-based diagram canvas:** draw supervisors, workers and tools as a graph and cost each node.
- **PWA and export:** offline install, plus export of scenarios to CSV or PDF.

## License

[MIT](LICENSE)
