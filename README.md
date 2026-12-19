# AI Agent Cost Simulator

[![Try it live](https://img.shields.io/badge/Try%20it-live-2ea44f?style=for-the-badge)](https://vijeta-kavthekar.github.io/ai-agent-cost-simulator/)

**What does one task done by an AI agent really cost, and how much can you cut it?**

A free, single-page calculator that estimates the **Cost Per Transaction (CPT)** of a small AI agent system, compares a naive baseline with an optimised design, and gives plain-language architecture advice. Nothing to install, nothing to sign up for.

**Try it live:** https://vijeta-kavthekar.github.io/ai-agent-cost-simulator/

> **Estimates only, not financial advice.** Model prices are **indicative, updated Dec 2026**, taken from each provider's public price page; every other default is an assumption. Edit them to match your provider before you budget.

## Why this exists

Most AI cost calculators do one sum: *tokens × price*. That works for a single chat reply, but agents don't work like that. An agent loops: it thinks, calls a tool, reads the result and thinks again, and **every step re-reads everything before it**. Add retries, guardrails, vector-database reads, tracing and a fixed monthly platform bill, and the real cost per task can be many times what a token calculator suggests.

This simulator models those **unit economics of agentic systems** call by call, so you can see:

- what one transaction really costs, and what that means per month and per year;
- why cost grows faster than the number of steps (context compounding);
- how much **model routing**, **context compression** and **prompt caching** would save, each on its own and combined;
- whether a **single agent** or a **supervisor with workers** is cheaper for your task;
- whether the agent pays for itself compared with a person doing the same task.

## Who it's for

Individuals, consultants and small teams who run, or are planning, **a handful of agents for one specific job** (support triage, drafting, research, data lookups) and want a credible number before they build or budget. It is not a capacity planner for large multi-tenant platforms.

## What you get

- **Headline Cost Per Transaction**, plus monthly and annual run-rate.
- **Baseline vs Optimised**, side by side: frontier model only with no levers, against your chosen routing, compression and caching, with the amount and percentage saved.
- **Cost breakdown** per transaction: LLM input, cached input, output, infrastructure, guardrails and evals.
- **Savings by lever**, showing what each optimisation is worth on its own.
- **Architecture Advisor:** recommendations on topology, model-routing split, caching, RAG vs long context and reasoning pattern, each with a one-line reason.
- **ROI: agent vs human:** cost per task, monthly and annual saving, and payback period.
- **Guardrail flags:** rough latency and an accuracy-risk warning when cost-cutting is likely to hurt quality, or when your "cheap" model actually costs more.
- **Shareable link** that restores the whole scenario, USD / GBP / EUR display, light and dark theme, and a "Show as table" view for every chart.

## How to run

It's one HTML file with no build step, no dependencies and no network calls. Pick whichever is easiest:

1. **Use it online (zero install):** open https://vijeta-kavthekar.github.io/ai-agent-cost-simulator/.
2. **Open the file directly:** click **Code → Download ZIP** on this page, unzip it, and double-click `index.html`. It opens in your browser and works offline.
3. **Run it from a local web server** (useful if you want to edit the code):

   ```bash
   git clone https://github.com/vijeta-kavthekar/ai-agent-cost-simulator.git
   cd ai-agent-cost-simulator
   python -m http.server 8000      # or: python3 -m http.server 8000
   ```

   Then open http://localhost:8000 in your browser. Any static server works too, for example `npx serve`.

To host your own copy, fork the repo and turn on **GitHub Pages** (Settings → Pages → deploy from the `main` branch, root folder).

## How to use it

1. **Describe the job.** Pick a use case (Simple FAQ, Standard task or Deep research) and enter your monthly transaction volume. The use case fills in realistic technical defaults.
2. **Design the agent.** Choose a topology (single-agent loop or supervisor + workers), a reasoning pattern (ReAct, Reflection, Plan-and-execute or RAG), and a frontier and a cheap model.
3. **Pull the levers.** Switch routing, compression and caching on or off and move their sliders. Results update instantly.
4. **Read the verdict.** Check the headline CPT, the baseline vs optimised comparison, the Architecture Advisor and the risk flags. Optionally enter a human cost per task to see ROI.
5. **Share it.** Click **Copy link** to send the exact scenario to someone else.

### Main inputs and levers

| Input | What it means |
|---|---|
| Use case | Sets typical steps, tool calls and prompt sizes. Open **Advanced** to override any of them. |
| Monthly volume | Transactions per month. Spreads fixed costs and scales the monthly totals. |
| Topology | Single-agent loop, or a frontier supervisor that delegates short sub-tasks to workers with fresh contexts. |
| Reasoning pattern | Adds calls or context on top of the base loop. The assumptions are editable. |
| Frontier / cheap model | The two models used for routing, from Anthropic, OpenAI and Google. |
| Model routing | Share of calls (or worker calls) sent to the cheap model. |
| Context compression | Share of earlier history kept at each step. |
| Prompt caching | Cache hit rate and discount on the static part of the prompt (system prompt and tool schemas). |
| Infra | Vector DB reads, sandbox seconds, tracing per call and a fixed monthly cost. |
| Reliability (optional) | Error rate and retries, guardrail layers (moderation, PII, validation) and evals. All off by default. |
| ROI (optional) | Human cost per task, share of tasks the agent fully handles, and one-off build cost. |

## How it works (in detail)

The page is organised in layers, plus optional reliability settings and decision panels.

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
5. **Reliability, guardrails and evals** (optional, **all off by default** so the headline stays simple; each adds its cost only when switched on). These describe the scenario, so they apply to baseline and optimised alike.
   - **Retries and failures:** an error rate per LLM call and a max retry count. Each call costs `1 + e + e² + … + eᴿ` expected attempts (tokens, latency and tracing included).
   - **Guardrail layers:** moderation, PII detection and output validation, each with its own cost per 1,000 LLM calls (defaults $0.20, $0.50, $1.00) and a small latency add.
   - **Evals and observability:** share of transactions sampled for an eval, cost per eval, and a monthly eval platform fee (added to the fixed monthly cost).

### Models and prices

The model dropdowns are grouped by tier. Prices are standard per-token API rates in USD per 1M tokens, from the providers' public price pages in December 2026 (short-prompt rates; some models cost more for very long prompts).

| Tier | Model | Input | Output |
|---|---|---|---|
| Frontier | Claude Opus 5.5 (Anthropic) | $4.00 | $20.00 |
| Frontier | GPT-6.3 Astra (OpenAI) | $8.00 | $40.00 |
| Frontier | Gemini 4 Carbon (Google) | $4.00 | $20.00 |
| Mid | Claude Sonnet 5.5 (Anthropic) | $2.00 | $10.00 |
| Mid | GPT-6.2 Sol (OpenAI) | $2.00 | $10.00 |
| Mid | Gemini 4 Hydrogen (Google) | $1.50 | $7.50 |
| Cheap | Claude Haiku 5.5 (Anthropic) | $0.10 | $0.50 |
| Cheap | GPT-6 Luna (OpenAI) | $0.10 | $0.50 |
| Cheap | Gemini 3.5 Flash-Lite (Google) | $0.30 | $2.50 |

The defaults are Claude Opus 5.5 as the frontier model and Claude Haiku 5.5 as the cheap model. Latency figures are rough per-tier assumptions, not measurements.

### Reasoning pattern

A selector in the agent design panel adds calls or context on top of the base loop (one LLM call per reasoning step). The amounts are **editable assumptions**: open **Pattern assumptions (editable)** under the selector to change them.

| Pattern | Default assumption | Field |
|---|---|---|
| ReAct (default) | +1 LLM call per tool invocation | `reactPerTool` |
| Reflection | +1 full reasoning loop (the steps run again and re-read the history) | `reflectLoops` |
| Plan-and-execute | +1 planning call up front on the frontier model; the plan is then part of every step's input | `planCalls` |
| RAG | +1 retrieval (vector DB read, no extra LLM call) plus 500 added input tokens of retrieved context per call | `ragReads`, `ragExtraTokens` |

### Results

**Output:** headline CPT, monthly and annual run-rate, Baseline (frontier model only, no levers) against Optimised side by side, the amount and percentage saved, and a stacked cost breakdown (LLM input, cached input, output, infra, guardrails and evals). Every chart has a "Show as table" view. Pick USD, GBP or EUR at the top right (it opens in USD; GBP and EUR use approximate FX rates from `PRICING.fx`). The theme follows your system's light or dark setting and can be toggled. All currency is shown with 2 decimals; small amounts also show a "per 1k transactions" figure so differences stay visible.

- **Savings by lever:** what routing, compression and caching each save on their own (with their current slider settings) against the baseline, next to the combined saving. A lever that is switched off shows what it would save if switched on.
- **Architecture Advisor:** plain-language recommendations, each with a one-line rationale: topology (single-agent vs supervisor-worker), the model-routing split, whether prompt caching is worth it, a RAG vs long-context note, and how your reasoning pattern compares with the cheapest one.
- **ROI: agent vs human:** the human cost per task starts **blank** (placeholder "£5"), so nothing is assumed. Enter it, plus the share of tasks the agent fully handles and a one-off build cost, all in the display currency. It then shows agent vs human cost per task, net saving per month and year, and payback in months. Every task is assumed to go to the agent first; the rest are still handled by people.
- **Sticky results bar on mobile:** on narrow screens the headline cost per transaction stays pinned at the top while you scroll the inputs.
- **Shareable link:** the full input state is kept in the URL **hash** (for example `#useCase=standard&volume=50000&steps=6&…`), not a query string, so it works on GitHub Pages with no server config and never reaches a server. Click **Copy link** to copy it; opening the link restores the scenario. Values from a link are validated and clamped like typed values.

### Input limits

Every numeric field has a range (for example reasoning steps 1 to 60, tool calls 0 to 200, error rate 0 to 50%, max retries 0 to 5). A value outside the range is clamped when you leave the field, with a short note saying what it was set to. The limits are in one `LIMITS` object in the script.

## How to update pricing

All model prices are in one commented `PRICING` object at the top of the `<script>` in `index.html`. The page shows "Indicative prices, updated Dec 2026 — edit to match your provider." next to the model pickers; update that line and `updated` when you refresh prices.

```js
const PRICING = {
  "updated": "Dec 2026",
  "fx": { "USD": 1, "GBP": 0.79, "EUR": 0.85 }, // display FX rates
  "models": {
    "claude-opus-5-5": { "label": "Claude Opus 5.5", "provider": "Anthropic", "tier": "frontier",
                         "input": 4.00, "output": 20.00,      // USD per 1M tokens
                         "latency": { "firstTokenSec": 1.2, "tokensPerSec": 60 } },
    ...
  },
  "defaults": { "frontierModel": "claude-opus-5-5", "cheapModel": "claude-haiku-5-5" }
};
```

- Add, remove or rename models freely. The dropdowns are built from this object.
- `tier` (`small`, `mid` or `frontier`) feeds the accuracy-risk flag.
- `latency` values only feed the relative-latency guardrail.
- Use-case presets live in `USE_CASES`, reasoning patterns in `PATTERNS` (default assumptions in `PATTERN_DEFAULTS`), infra defaults in `INFRA_DEFAULTS` and field ranges in `LIMITS`, just below `PRICING`.

## Roadmap

Not built yet. Ideas for later:

- **CLI / npm package:** run the same engine from the command line or CI to budget agent changes.
- **OpenTelemetry trace ingestion:** load real agent traces to replace the synthetic token defaults with measured ones.
- **Live pricing sync:** pull current model prices from a maintained source, with a manual override.
- **Node-based diagram canvas:** draw supervisors, workers and tools as a graph and cost each node.
- **PWA and export:** offline install, plus export of scenarios to CSV or PDF.

## Credits

Built by [Vijeta Kavthekar](https://www.linkedin.com/in/vijeta-k/).

## License

[MIT](LICENSE)
