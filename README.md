<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.png">
  <img src="assets/banner-light.png" alt="Zak Rademacher, software engineer. I build data tools, web apps and AI features that check their own work." width="100%">
</picture>

<br>

I build data tools, web apps and AI features. I test whether joins preserve the totals, keep figures traceable to their source, and score AI answers with evals before I trust them.

My day job is running operations at a grocery store, where reconciling the numbers is part of every shift. I build for the people who do that work. I'm also completing a B.S. in Computer Science at Southern New Hampshire University.

<!-- portfolio:begin featured -->
**Featured:** [Download Data Workbench 3.0 for Windows](https://github.com/ZakJRademacher/data-workbench/releases/latest) · [False Edges case study, live ↗](https://zakjrademacher.github.io/false-edges/) · [Workers Docs Q&A, live ↗](https://workers-docs-qa.zakjrademacher.workers.dev/) · [Agent Orchestrator run viewer, live ↗](https://zakjrademacher.github.io/agent-orchestrator/) · [Grid Weather timeline, live ↗](https://zakjrademacher.github.io/grid-weather/)
<!-- portfolio:end featured -->

**Open to** remote data, analytics and support engineer roles. [Message me on LinkedIn](https://www.linkedin.com/in/zak-rademacher-b74023441).

<br>

## Software

<!-- portfolio:begin software -->
<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/ZakJRademacher/data-workbench"><img src="assets/card-workbench-3.0.0.webp" width="100%" alt="Data Workbench screenshot"></a>
<h3><a href="https://github.com/ZakJRademacher/data-workbench">Data Workbench</a></h3>
<p>A Windows app that cleans and joins CSV and Excel exports and sends questionable rows to a review queue. Version 3.0 reconciles Stripe payouts against QuickBooks deposits.</p>
<p><b>Zero incorrect automatic matches across 9,895 synthetic payouts.</b></p>
<p><sub><code>Python</code> <code>FastAPI</code> <code>DuckDB</code></sub></p>
<p><a href="https://github.com/ZakJRademacher/data-workbench/releases/latest"><b>Download for Windows</b></a> · <a href="https://github.com/ZakJRademacher/data-workbench#open-the-app">Setup and demo</a></p>
<p><a href="https://github.com/ZakJRademacher/data-workbench">Code</a> · <a href="https://github.com/ZakJRademacher/data-workbench/blob/main/docs/TECHNICAL.md">Architecture</a> · <a href="https://github.com/ZakJRademacher/data-workbench/tree/main/realdata">Regression tests</a> · <a href="https://github.com/ZakJRademacher/data-workbench/blob/main/docs/RECONCILIATION_DESIGN.md#phase-1-status">Reconciliation evidence</a></p>
</td>
<td width="50%" valign="top">
<a href="https://zakjrademacher.github.io/false-edges/"><img src="assets/card-false-edges-2.0.0.webp" width="100%" alt="False Edges screenshot"></a>
<h3><a href="https://zakjrademacher.github.io/false-edges/">False Edges</a></h3>
<p>I built a bot to trade QQQ options, then tried to prove it worked before putting money in. That grew into 118 trading rules, each written down before it ran and judged at one bar that rises with every try.</p>
<p><b>0 of 118 rules cleared the bar</b>: 10 were reliably worse and 99 can't be told from luck, so the bot stays unfunded.</p>
<p><sub><code>Python</code> <code>Statistics</code> <code>Options pricing</code> <code>Backtesting</code></sub></p>
<p><a href="https://zakjrademacher.github.io/false-edges/"><b>Live case study ↗</b></a> · <a href="https://zakjrademacher.github.io/false-edges/paper.html">Paper</a> · <a href="https://zakjrademacher.github.io/false-edges/engineering.html">Engineering</a> · <a href="https://github.com/ZakJRademacher/false-edges">Code</a></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://workers-docs-qa.zakjrademacher.workers.dev/"><img src="assets/card-workers-docs-qa-1.0.0.webp" width="100%" alt="Workers Docs Q&amp;A screenshot"></a>
<h3><a href="https://workers-docs-qa.zakjrademacher.workers.dev/">Workers Docs Q&amp;A</a></h3>
<p>Ask a question about Cloudflare Workers and get an answer with numbered links to the docs passages behind it. Each question reserves its worst-case cost first, so a burst of visitors can't push the app past its $2 daily budget.</p>
<p><b>87% of answers fully correct</b> on 30 test questions, each asked twice (95% range 70 to 95%).</p>
<p><sub><code>TypeScript</code> <code>Cloudflare Workers</code> <code>RAG</code> <code>Claude API</code> <code>LLM evals</code></sub></p>
<p><a href="https://workers-docs-qa.zakjrademacher.workers.dev/"><b>Live ↗</b></a> · <a href="https://github.com/ZakJRademacher/workers-docs-qa#eval-results">Evals and scores</a> · <a href="https://github.com/ZakJRademacher/workers-docs-qa">Code</a></p>
<p><a href="https://github.com/ZakJRademacher/workers-docs-qa/blob/main/evals/results/PHASE3.md">What changed after failures</a> · <a href="https://github.com/ZakJRademacher/workers-docs-qa#choices-and-trade-offs">Trade-offs</a></p>
</td>
<td width="50%" valign="top">
<a href="https://zakjrademacher.github.io/agent-orchestrator/"><img src="assets/card-agent-orchestrator-1.1.0.webp" width="100%" alt="Agent Orchestrator screenshot"></a>
<h3><a href="https://zakjrademacher.github.io/agent-orchestrator/">Agent Orchestrator</a></h3>
<p>An agent built on LangGraph that plans with Claude, saves its state to Redis after every step, and stops for a person before anything risky. The live viewer replays recorded runs one step at a time, like a debugger.</p>
<p>Code-graded evals pass <b>22 of 22 cases, and 66 of 66 over three repeats</b>.</p>
<p><sub><code>Python</code> <code>LangGraph</code> <code>Redis</code> <code>Claude API</code> <code>LLM evals</code></sub></p>
<p><a href="https://zakjrademacher.github.io/agent-orchestrator/"><b>Live viewer ↗</b></a> · <a href="https://github.com/ZakJRademacher/agent-orchestrator/blob/main/evals/README.md">Evals and scores</a> · <a href="https://github.com/ZakJRademacher/agent-orchestrator">Code</a></p>
<p><a href="https://github.com/ZakJRademacher/agent-orchestrator/blob/main/docs/decisions.md">Design decisions</a></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://zakjrademacher.github.io/grid-weather/"><img src="assets/card-grid-weather-1.0.0.webp" width="100%" alt="Grid Weather screenshot"></a>
<h3><a href="https://zakjrademacher.github.io/grid-weather/">Grid Weather</a></h3>
<p>A year of hourly electricity demand from every grid operator in the lower 48 states, joined to NOAA temperatures. It measures how much each operator's demand rises per degree of cold and per degree of heat.</p>
<p><b>Weather beat the calendar on held-back days for all 52 operators it could measure</b> (of 53), cutting the typical error by 48%.</p>
<p><sub><code>Python</code> <code>Data pipeline</code> <code>Statistics</code> <code>EIA and NOAA data</code></sub></p>
<p><a href="https://zakjrademacher.github.io/grid-weather/"><b>Live timeline ↗</b></a> · <a href="https://github.com/ZakJRademacher/grid-weather/blob/main/docs/RESULTS.md">Results</a> · <a href="https://github.com/ZakJRademacher/grid-weather/blob/main/docs/METHOD.md">Method</a> · <a href="https://github.com/ZakJRademacher/grid-weather">Code</a></p>
</td>
</tr>
</table>
<!-- portfolio:end software -->

## How I work

**Check the data before trusting it.** Inputs are validated, joins are tested for double counting, and totals reconcile to the source.<br>
**Make it repeatable.** Pipelines, tests and releases run on GitHub Actions, using checks shared across repositories in [Portfolio CI](https://github.com/ZakJRademacher/portfolio-ci).<br>
**Say what it can't show.** Each project states its limits next to its results.<br>
**Use AI, own the result.** AI coding assistants write much of the code here. I choose what gets built, write down how each piece will be checked before it exists, and publish only when the checks pass.

<br>

<p align="center"><sub><a href="https://github.com/ZakJRademacher?tab=repositories">All repositories</a></sub></p>
