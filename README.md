<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.png">
  <img src="assets/banner-light.png" alt="Zak Rademacher, software developer. I build data tools and web apps that check their own work." width="100%">
</picture>

<br>

I build data tools, live web apps and automated pipelines. I check whether joins preserve the totals, keep figures traceable to their source, and block a publish when the checks fail.

My day job is running operations at a grocery store, where reconciling the numbers is part of every shift. I build for the people who do that work. I'm also completing a B.S. in Computer Science at Southern New Hampshire University.

<!-- portfolio:begin featured -->
**Featured:** [Download Data Workbench 3.0 for Windows](https://github.com/ZakJRademacher/data-workbench/releases/latest) · [Magnificent Seven Dashboard, live ↗](https://zakjrademacher.github.io/magnificent-seven-dashboard/) · [Agent Orchestrator run viewer, live ↗](https://zakjrademacher.github.io/agent-orchestrator/) · [Glass Box neural network, live ↗](https://zakjrademacher.github.io/glass-box/) · [False Edges case study, live ↗](https://zakjrademacher.github.io/false-edges/) · [Workers Docs Q&A, live ↗](https://workers-docs-qa.zakjrademacher.workers.dev/)
<!-- portfolio:end featured -->

**Open to** software engineering and developer roles.

<br>

## Software

<!-- portfolio:begin software -->
<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/ZakJRademacher/data-workbench"><img src="assets/card-workbench-3.0.0.webp" width="100%" alt="Data Workbench screenshot"></a>
<h3><a href="https://github.com/ZakJRademacher/data-workbench">Data Workbench</a></h3>
<p>A Windows app, with its own window and installer, that cleans and joins CSV and Excel exports, sends questionable rows to a review queue, and records output hashes. Version 3.0 adds screens for reconciling Stripe payouts against QuickBooks deposits and Shopify or WooCommerce orders against their payments. A separate reference implementation checks counts, totals, and joins against four public datasets.</p>
<p>The payout reconciliation made <b>zero incorrect automatic matches across 9,895 synthetic payouts</b>. QuickBooks exports are checked against Intuit's sample company; Stripe exports and a check against real bank records are still open.</p>
<p><sub><code>Python</code> <code>FastAPI</code> <code>DuckDB</code></sub></p>
<p><a href="https://github.com/ZakJRademacher/data-workbench/releases/latest"><b>Download for Windows</b></a> · <a href="https://github.com/ZakJRademacher/data-workbench#open-the-app">Setup and demo</a></p>
<p><a href="https://github.com/ZakJRademacher/data-workbench">Code</a> · <a href="https://github.com/ZakJRademacher/data-workbench/blob/main/docs/TECHNICAL.md">Architecture</a> · <a href="https://github.com/ZakJRademacher/data-workbench/tree/main/realdata">Regression tests</a> · <a href="https://github.com/ZakJRademacher/data-workbench/blob/main/docs/RECONCILIATION_DESIGN.md#phase-1-status">Reconciliation evidence</a></p>
</td>
<td width="50%" valign="top">
<a href="https://zakjrademacher.github.io/magnificent-seven-dashboard/"><img src="assets/card-mag7-1.1.0.webp" width="100%" alt="Magnificent Seven Dashboard screenshot"></a>
<h3><a href="https://zakjrademacher.github.io/magnificent-seven-dashboard/">Magnificent Seven Dashboard</a></h3>
<p>A risk and return dashboard comparing the Magnificent Seven with an S&amp;P 500 ETF. The scheduled refresh validates prices against the trading calendar and keeps the last good data when checks block publication. The public status page shows what happened on each run.</p>
<p>An AI-written daily note is published only after code checks every number and claim in it. Its eval set passes <b>30 of 30 notes and 133 of 133 claims</b>. A parity test checks that Python and browser metrics agree to within 1e-9.</p>
<p><sub><code>Python</code> <code>pandas</code> <code>GitHub Actions</code> <code>LLM evals</code></sub></p>
<p><a href="https://zakjrademacher.github.io/magnificent-seven-dashboard/"><b>Live ↗</b></a> · <a href="https://zakjrademacher.github.io/magnificent-seven-dashboard/status.html">Pipeline status</a> · <a href="https://github.com/ZakJRademacher/magnificent-seven-dashboard">Code</a></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://zakjrademacher.github.io/agent-orchestrator/"><img src="assets/card-agent-orchestrator-1.1.0.webp" width="100%" alt="Agent Orchestrator screenshot"></a>
<h3><a href="https://zakjrademacher.github.io/agent-orchestrator/">Agent Orchestrator</a></h3>
<p>An agent built on LangGraph that plans with Claude, runs tools with typed inputs, saves its state to Redis after every step, and stops for a person before anything risky. Every step is logged, and the live viewer replays recorded runs one step at a time, like a debugger.</p>
<p>Claude's planner and reflector are scored by code-graded evals, four of them prompt-injection checks. They pass <b>22 of 22 cases, and 66 of 66 over three repeats</b>. An approval is tied to one exact call and can run it at most once.</p>
<p><sub><code>Python</code> <code>LangGraph</code> <code>Redis</code> <code>Claude API</code> <code>LLM evals</code></sub></p>
<p><a href="https://zakjrademacher.github.io/agent-orchestrator/"><b>Live viewer ↗</b></a> · <a href="https://github.com/ZakJRademacher/agent-orchestrator/blob/main/evals/README.md">Evals and scores</a> · <a href="https://github.com/ZakJRademacher/agent-orchestrator">Code</a></p>
<p><a href="https://github.com/ZakJRademacher/agent-orchestrator/blob/main/docs/decisions.md">Design decisions</a></p>
</td>
<td width="50%" valign="top">
<a href="https://zakjrademacher.github.io/glass-box/"><img src="assets/card-glass-box-1.0.0.webp" width="100%" alt="Glass Box screenshot"></a>
<h3><a href="https://zakjrademacher.github.io/glass-box/">Glass Box</a></h3>
<p>A small PyTorch network (784 to 128 to 64 to 10) that reads handwritten digits, and a page where you draw one and watch every neuron in every layer light up as it decides. Trained with outlier exposure, it says "I'm not sure" when the drawing isn't a digit. The browser runs the network itself, and a parity test checks it against PyTorch to within 1e-5.</p>
<p>It reads <b>97.5% of test digits</b> correctly and turns away <b>93.9% of held-out letters and 87.6% of new scribbles</b>. An early version learned to spot how images were prepared instead of what they showed, and rejected about 4 in 10 real drawings; the fix, and every result before and after it, are written up in the repo.</p>
<p><sub><code>Python</code> <code>PyTorch</code> <code>TypeScript</code> <code>Canvas</code></sub></p>
<p><a href="https://zakjrademacher.github.io/glass-box/"><b>Live ↗</b></a> · <a href="https://github.com/ZakJRademacher/glass-box#results">Results</a> · <a href="https://github.com/ZakJRademacher/glass-box">Code</a></p>
<p><a href="https://github.com/ZakJRademacher/glass-box/blob/main/docs/decisions.md">Design decisions</a></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://zakjrademacher.github.io/false-edges/"><img src="assets/card-false-edges-1.0.0.webp" width="100%" alt="False Edges screenshot"></a>
<h3><a href="https://zakjrademacher.github.io/false-edges/">False Edges</a></h3>
<p>I built a bot to trade QQQ options, then tried to prove it worked before putting money in. Over six rounds I tested <b>17 trading rules</b>, each written down and committed before it ran and scored once, with the option-pricing models checked against real market prices first.</p>
<p>Across <b>11,182 simulated trades from 2001 to 2024</b>, no rule had a 95% range above zero, even with the bid-ask spread set to zero, so the bot stays unfunded. The data is pinned by checksum: a clean clone downloads all 880 files again and reproduces every published number exactly.</p>
<p><sub><code>Python</code> <code>Statistics</code> <code>Options pricing</code> <code>Backtesting</code></sub></p>
<p><a href="https://zakjrademacher.github.io/false-edges/"><b>Live case study ↗</b></a> · <a href="https://github.com/ZakJRademacher/false-edges/blob/main/results/scorecard.json">Scorecard</a> · <a href="https://github.com/ZakJRademacher/false-edges">Code</a></p>
<p><a href="https://github.com/ZakJRademacher/false-edges/blob/main/docs/METHOD.md">Method</a> · <a href="https://github.com/ZakJRademacher/false-edges/blob/main/docs/DECISION_MEMO.md">Decision memo</a></p>
</td>
<td width="50%" valign="top">
<a href="https://workers-docs-qa.zakjrademacher.workers.dev/"><img src="assets/card-workers-docs-qa-1.0.0.webp" width="100%" alt="Workers Docs Q&amp;A screenshot"></a>
<h3><a href="https://workers-docs-qa.zakjrademacher.workers.dev/">Workers Docs Q&amp;A</a></h3>
<p>Ask a question about Cloudflare Workers and get an answer with numbered links to the docs passages behind it. Keyword and vector search find the passages, and Claude Haiku writes the answer from them. Each question reserves its worst-case cost before any search runs, so a burst of visitors can't push the app past its $2 daily budget.</p>
<p>On 30 test questions, each asked twice, <b>87% of answers were fully correct</b> (95% range 70 to 95%) and <b>98% of 235 cited claims</b> were backed by their quotes. A second model does the grading, and it matched my own grades on all 30 answers I checked by hand. The page lists the questions it still gets only partly right.</p>
<p><sub><code>TypeScript</code> <code>Cloudflare Workers</code> <code>RAG</code> <code>Claude API</code> <code>LLM evals</code></sub></p>
<p><a href="https://workers-docs-qa.zakjrademacher.workers.dev/"><b>Live ↗</b></a> · <a href="https://github.com/ZakJRademacher/workers-docs-qa#eval-results">Evals and scores</a> · <a href="https://github.com/ZakJRademacher/workers-docs-qa">Code</a></p>
<p><a href="https://github.com/ZakJRademacher/workers-docs-qa/blob/main/evals/results/PHASE3.md">What changed after failures</a> · <a href="https://github.com/ZakJRademacher/workers-docs-qa#choices-and-trade-offs">Trade-offs</a></p>
</td>
</tr>
</table>
<!-- portfolio:end software -->

## How I work

**Check the data before trusting it.** Inputs are validated, joins are tested for double counting, and totals reconcile to the source.<br>
**Make it repeatable.** Pipelines, tests and releases run on GitHub Actions, using checks shared across repositories in [Portfolio CI](https://github.com/ZakJRademacher/portfolio-ci).<br>
**Say what it can't show.** Each project states its limits next to its results.

<br>

<p align="center"><sub><a href="https://github.com/ZakJRademacher?tab=repositories">All repositories</a></sub></p>
