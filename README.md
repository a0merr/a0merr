<div align="center">

# Andrew Merritt

**Computer Science Student — University of Louisville**<br>
J.B. Speed School of Engineering

[![Roles Andrew works on: Computer Science Student, Cybersecurity Focus, AI & Agents, seeking a Summer 2027 internship, available full-time from January 2028](https://readme-typing-svg.demolab.com?font=Fira+Code&size=22&duration=3000&pause=1000&center=true&vCenter=true&width=600&lines=Computer+Science+Student;Cybersecurity+Focus;AI+%26+Agents;Seeking+a+Summer+2027+Internship;Full-Time+from+January+2028)](https://github.com/a0merr)

[![Resume](https://img.shields.io/badge/Resume-PDF-2ea44f?style=flat&logo=adobeacrobatreader&logoColor=white)](Andrew_Merritt_Resume.pdf)
[![Website](https://img.shields.io/badge/Website-a0merr.github.io-0b7366?style=flat&logo=googlechrome&logoColor=white)](https://a0merr.github.io)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/andrew-merritt-ab425537a)
[![Email](https://img.shields.io/badge/Email-EA4335?style=flat&logo=gmail&logoColor=white)](mailto:a0merr05@louisville.edu)
[![Microsoft Learn](https://img.shields.io/badge/MS_Learn-258FFA?style=flat&logo=microsoft&logoColor=white)](https://learn.microsoft.com/en-us/users/andrewmerritt-3862/)

[Security](#-security--open-source) &nbsp;·&nbsp; [Projects](#-featured-projects) &nbsp;·&nbsp; [Other work](#-other-work) &nbsp;·&nbsp; [Certifications](#-honors--certifications) &nbsp;·&nbsp; [Stats](#-at-a-glance)

</div>

---

### 👋 About Me

**Cybersecurity**-focused CS student with a deep interest in **AI and autonomous agents** — I build systems that secure, automate, and reason on their own, like a research agent that trains models, reads its own results, and rewrites its next experiment with no human in the loop.

CS student at the University of Louisville (**3.62 GPA**, graduating **December 2027**), shipping clean, secure software across security tooling, AI agents, and quantitative systems.

📍 Louisville, KY area &nbsp;·&nbsp; 🔐 Cybersecurity &nbsp;·&nbsp; 🔭 Building AI agents & security tooling &nbsp;·&nbsp; 💼 Seeking a **Summer 2027** SWE internship &nbsp;·&nbsp; 🎯 Available full-time from **January 2028** — [reach out](mailto:a0merr05@louisville.edu)

---

### 🛠️ Tech Stack

<div align="center">

**Languages**<br>
<img src="https://skillicons.dev/icons?i=py,cpp,c,cs,ts,js,java,mysql" alt="Python, C++, C, C#, TypeScript, JavaScript, Java, SQL" height="48" />

**Frameworks &amp; Runtimes**<br>
<img src="https://skillicons.dev/icons?i=react,nodejs,express,spring" alt="React, Node.js, Express, Spring Boot" height="48" />

**Expanding**<br>
<img src="https://skillicons.dev/icons?i=rust" alt="Rust" height="48" />

**AI / ML**<br>
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat&logo=pytorch&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat&logo=numpy&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat&logo=pandas&logoColor=white)
![Anthropic API](https://img.shields.io/badge/Anthropic_API-191919?style=flat&logo=anthropic&logoColor=white)

</div>

---

### 🔐 Security & Open Source

**[SigmaHQ/sigma](https://github.com/SigmaHQ/sigma)** — [PR #6080](https://github.com/SigmaHQ/sigma/pull/6080) *· open, one approval so far, needs a second*<br>
Contributed to **Sigma**, the open standard for SIEM detection rules used across blue teams and threat-detection pipelines. Pinned CI test/validation deps into dedicated requirements files and added `pip` caching to the test workflow — an unrelated upstream release can't break contributor PRs, and CI stops re-downloading each run. Validated locally (Python 3.14): tests pass, `sigma check` clean, no detection rules touched.

**[siglint](https://github.com/a0merr/siglint)** &nbsp;·&nbsp; `Python` `Detection Engineering` `SARIF` &nbsp;·&nbsp; [**`pip install siglint` ↗**](https://pypi.org/project/siglint/)<br>
Detection-as-code CLI that scans logs against **Sigma rules** and pushes findings into GitHub's **Security tab** via SARIF. Implements Sigma's condition grammar (`and/or/not`, `1 of selection_*`) and modifiers (`windash`, `cidr`, `re`…) — **99.2% of SigmaHQ's 3,161 rules load and validate**. Thresholds catch brute force per source IP; `--fail-on high` gates CI.

<a href="https://github.com/a0merr/siglint"><img src="https://raw.githubusercontent.com/a0merr/siglint/main/assets/demo.gif" width="100%" alt="siglint demo: scanning two log files against Sigma rules, listing findings by severity, and exiting 1 to fail CI" /></a>

**[secstatus](https://github.com/a0merr/secstatus)** &nbsp;·&nbsp; `Python` `eBPF` `Linux`<br>
Host intrusion detection for a Linux desktop: an **eBPF** probe sees every outbound TCP connect with the command that made it, and anything outside the learned baseline raises an alert. Treats its own input as hostile: process names are sanitized, because one could otherwise [run a command through the status panel](https://github.com/a0merr/secstatus#treating-its-own-input-as-hostile).

**[netwatch](https://github.com/a0merr/netwatch)** &nbsp;·&nbsp; `Rust` `Windows` `Linux`<br>
Network monitor that learns which programs normally use the network, then alerts on new ones. It checks **who signed the program** on Windows and where its file lives on Linux, so a fake `chrome.exe` in Downloads or a `curl` in `/tmp` stands out.

---

### 📂 Featured Projects

<table>
<tr>
<td colspan="2" valign="top">

#### 🏢 [Agent HQ](https://github.com/a0merr/agent-hq-public) &nbsp;·&nbsp; `JavaScript` `Cloudflare Workers` `three.js` &nbsp;·&nbsp; [**Live demo ↗**](https://agent-hq-demo.a0merr.workers.dev)
A 3D office that shows what my AI agents and scheduled bots are doing: who's working, who's stuck, and who needs approval. A director agent writes briefs and hands out work, but **its tools can't ship code, spend money or send messages**. Runs on a Worker and D1 behind Cloudflare Access, with phone alerts for failures and missed runs.

<a href="https://agent-hq-demo.a0merr.workers.dev"><img src="https://raw.githubusercontent.com/a0merr/agent-hq-public/main/docs/agent-hq.png" width="100%" alt="Agent HQ: a robot at its desk in the 3D office, its live terminal below, and a side panel listing its subagents and the rest of the team" /></a>

</td>
</tr>
<tr>
<td colspan="2" valign="top">

#### 🧪 [autolab](https://github.com/a0merr/autolab) &nbsp;·&nbsp; `Python` `LLM Agents` `Reproducible ML`
An LLM agent that runs the whole ML research loop: hypothesis → experiment on **any model or task** → read results → next run. Every run is **versioned and replayable to the exact metric**; the demo drives a real search with **no API key, GPU, or training**.

<details>
<summary>Watch the demo</summary>
<br>
<a href="https://github.com/a0merr/autolab"><img src="https://raw.githubusercontent.com/a0merr/autolab/main/docs/demo.gif" width="100%" alt="autolab demo: 30 runs, a report with the search tree, then the best run replayed to the exact same accuracy" /></a>
</details>

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### 📉 [axiom-backtest](https://github.com/a0merr/axiom-backtest) &nbsp;·&nbsp; `Python` `Quant`
Event-driven backtester built to answer one question honestly: *would this survive out-of-sample, after costs?* No-look-ahead flow, 4 slippage models, and **walk-forward validation as a first-class feature** — the same loop runs backtest and live.

</td>
<td width="50%" valign="top">

#### 📓 [tradejournal](https://github.com/a0merr/tradejournal) &nbsp;·&nbsp; `Java 21` `Spring Boot` `React`
Full-stack trade journal: Spring Boot REST API → normalized PostgreSQL → React/TS dashboard. **Flyway migrations, JWT auth, integration tests against real Postgres (Testcontainers)** — built like a team would run it.

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### 🤖 [Auto-Research for SLMs](https://github.com/a0merr/auto-research-slm) &nbsp;·&nbsp; `PyTorch` `Anthropic API`
The loop autolab grew out of — trains a small GPT, lets Claude read each run, rewrite hyperparameters, and re-run. **20+ self-directed iterations overnight**, with a live dashboard streaming loss curves and the agent's reasoning.

</td>
<td width="50%" valign="top">

#### 🕹️ [Terminal Arcade](https://github.com/a0merr/Arcade) &nbsp;·&nbsp; `Python` `Stdlib Only`
Snake and Tetris on a custom ANSI engine with threaded input — Tetris has a 7-bag randomizer, ghost piece, hard drop, and next-piece preview. **Zero dependencies**, persistent high scores, cross-platform.

</td>
</tr>
</table>

**Team project:** [Campus Food Pantry](https://github.com/a0merr/University-Food-Pantry-CSE-350-) — a four-person class project where I was project manager and built the staff side: pickups, low-stock alerts and reports. Express, SQLite, and unit, browser and accessibility tests.

**More:** [Ohio River Way map](https://github.com/a0merr/ohio-river-way-map) · [python-baseline](https://github.com/a0merr/python-baseline) · [Smart Meeting Summarizer](https://github.com/a0merr/Smart-Meeting-Summarizer) · [IDD Challenge 2026](https://github.com/a0merr/IDD_Programming_Challenge_2026)

---

### 🔒 Other Work

Cybersecurity is my academic focus — secure, production-minded engineering runs through everything I build. Most of my building is private:

- **Security-minded engineering** — auth, secrets handling, and hardened CI across my projects (JWT sessions, bcrypt, gitleaks scanning, dependency pinning)
- **AI / agents** — a personal LLM-dev sandbox, an OpenJarvis voice-assistant fork, and a self-developing *Hearts of Iron IV* AI *(C#)*
- **Quant** — sports-betting models, Polymarket/Kalshi odds-mispricing analysis, automated trading bots *(Python)*

Happy to walk through any of these — [reach out](mailto:a0merr05@louisville.edu).

---

### 🎓 Honors & Certifications

🏅 **Dean's List** — Fall 2024, Fall 2025, Spring 2026 &nbsp;·&nbsp; 👥 **First Year Leadership Program** — Top 10%

**Anthropic-certified** across Claude, the Claude API, MCP, and agents — **17 credentials** &nbsp;·&nbsp; **Google Cloud** — 3 GenAI/LLM badges &nbsp;·&nbsp; **Microsoft Learn** — 85 badges, 17 trophies, Level 10 (GitHub Foundations + Copilot paths)

<details>
<summary>Verify the 17 Anthropic credentials ↗</summary>

<br>

| Certificate | Credential ID |
|---|---|
| Building with the Claude API | [f6qkmdnf2zoe ↗](https://verify.skilljar.com/c/f6qkmdnf2zoe) |
| Claude Code in Action | [d6nyav6yuhpy ↗](https://verify.skilljar.com/c/d6nyav6yuhpy) |
| Claude Code 101 | [sprzzd7suibi ↗](https://verify.skilljar.com/c/sprzzd7suibi) |
| Claude 101 | [xcr9837c5gvg ↗](https://verify.skilljar.com/c/xcr9837c5gvg) |
| Claude Platform 101 | [s8dmxzydkezb ↗](https://verify.skilljar.com/c/s8dmxzydkezb) |
| Claude in Amazon Bedrock | [g2ttazip2wv4 ↗](https://verify.skilljar.com/c/g2ttazip2wv4) |
| Claude with Vertex AI | [wbu3cuce7ugp ↗](https://verify.skilljar.com/c/wbu3cuce7ugp) |
| Intro to MCP | [upg394ou3crp ↗](https://verify.skilljar.com/c/upg394ou3crp) |
| MCP: Advanced Topics | [xykm4crh4ay3 ↗](https://verify.skilljar.com/c/xykm4crh4ay3) |
| Intro to Claude Cowork | [grphy65wkbp7 ↗](https://verify.skilljar.com/c/grphy65wkbp7) |
| Intro to Agent Skills | [2phz3y39pwvs ↗](https://verify.skilljar.com/c/2phz3y39pwvs) |
| Introduction to Subagents | [b5xjbyuj9def ↗](https://verify.skilljar.com/c/b5xjbyuj9def) |
| AI Capabilities & Limitations | [69whjxaog862 ↗](https://verify.skilljar.com/c/69whjxaog862) |
| AI Fluency: Framework & Foundations | [csssuyoh9wnf ↗](https://verify.skilljar.com/c/csssuyoh9wnf) |
| AI Fluency for Students | [4cwqsiban77t ↗](https://verify.skilljar.com/c/4cwqsiban77t) |
| AI Fluency for Small Businesses | [y9xbpqn26h99 ↗](https://verify.skilljar.com/c/y9xbpqn26h99) |
| AI Fluency for Nonprofits | [4exfindtw6rn ↗](https://verify.skilljar.com/c/4exfindtw6rn) |

</details>

<details>
<summary><strong>Microsoft Learn training — 85 Badges · 17 Trophies · Level 10</strong> · Jun 2026</summary>

<br>

**Learning Paths** &nbsp;
![GitHub Foundations](https://img.shields.io/badge/GitHub_Foundations-Microsoft_Learn-258FFA?style=flat&logo=github&logoColor=white)
![GitHub Copilot Fundamentals](https://img.shields.io/badge/GitHub_Copilot_Fundamentals-Microsoft_Learn-258FFA?style=flat&logo=githubcopilot&logoColor=white)

**GitHub** &nbsp;
![Manage repository changes with pull requests](https://img.shields.io/badge/Pull_Requests-Microsoft_Learn-258FFA?style=flat&logo=github&logoColor=white)
![Authenticate and authorize user identities](https://img.shields.io/badge/Auth_%26_Identity-Microsoft_Learn-258FFA?style=flat&logo=github&logoColor=white)
![InnerSource](https://img.shields.io/badge/InnerSource-Microsoft_Learn-258FFA?style=flat&logo=github&logoColor=white)
![GitHub Projects](https://img.shields.io/badge/GitHub_Projects-Microsoft_Learn-258FFA?style=flat&logo=github&logoColor=white)
![Codespaces](https://img.shields.io/badge/Codespaces-Microsoft_Learn-258FFA?style=flat&logo=github&logoColor=white)
![Code scanning](https://img.shields.io/badge/Code_Scanning-Microsoft_Learn-258FFA?style=flat&logo=github&logoColor=white)

**GitHub Copilot** &nbsp;
![Copilot with Python](https://img.shields.io/badge/Copilot_with_Python-Microsoft_Learn-258FFA?style=flat&logo=githubcopilot&logoColor=white)
![Copilot with JavaScript](https://img.shields.io/badge/Copilot_with_JavaScript-Microsoft_Learn-258FFA?style=flat&logo=githubcopilot&logoColor=white)
![Code reviews & PRs with Copilot](https://img.shields.io/badge/Copilot_Code_Reviews-Microsoft_Learn-258FFA?style=flat&logo=githubcopilot&logoColor=white)
![Introduction to MCP Server](https://img.shields.io/badge/MCP_Server-Microsoft_Learn-258FFA?style=flat&logo=githubcopilot&logoColor=white)
![Copilot Cloud Agent](https://img.shields.io/badge/Copilot_Cloud_Agent-Microsoft_Learn-258FFA?style=flat&logo=githubcopilot&logoColor=white)

</details>

---

### 📊 At a Glance

<div align="center">

<img height="150" src="https://raw.githubusercontent.com/a0merr/a0merr/main/profile-summary-card-output/tokyonight/3-stats.svg" alt="GitHub stats — stars, commits, PRs, and total contributions" />
<img height="150" src="https://raw.githubusercontent.com/a0merr/a0merr/main/profile-summary-card-output/tokyonight/1-repos-per-language.svg" alt="Repos per language" />
<img height="150" src="https://raw.githubusercontent.com/a0merr/a0merr/main/profile-summary-card-output/tokyonight/2-most-commit-language.svg" alt="Most-used languages by commits" />

</div>

---

### 🟡 Contribution Graph

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/a0merr/a0merr/output/pacman-contribution-graph-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/a0merr/a0merr/output/pacman-contribution-graph.svg">
  <img alt="Pac-Man animation eating the squares of Andrew Merritt's GitHub contribution graph" src="https://raw.githubusercontent.com/a0merr/a0merr/output/pacman-contribution-graph.svg">
</picture>

</div>

---

<div align="center">

*Available for a **Summer 2027** internship, and full-time from **January 2028** — feel free to reach out!*

📧 **a0merr05@louisville.edu**

</div>
