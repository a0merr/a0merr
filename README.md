<div align="center">

<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.svg">
  <img src="assets/hero-light.svg" width="100%" alt="Andrew Merritt. Security tools and AI agents. Computer Science, University of Louisville. Open to Summer 2027 internships." />
</picture>
</p>

[![Resume](https://img.shields.io/badge/Resume-PDF-2ea44f?style=flat&logo=adobeacrobatreader&logoColor=white)](Andrew_Merritt_Resume.pdf)
[![Website](https://img.shields.io/badge/Website-a0merr.github.io-0b7366?style=flat&logo=googlechrome&logoColor=white)](https://a0merr.github.io)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/andrew-merritt-ab425537a)
[![Email](https://img.shields.io/badge/Email-EA4335?style=flat&logo=gmail&logoColor=white)](mailto:a0merr05@louisville.edu)

[Start here](#-start-here) &nbsp;·&nbsp; [Security](#-security) &nbsp;·&nbsp; [AI agents](#-ai-agents) &nbsp;·&nbsp; [More projects](#-more-projects) &nbsp;·&nbsp; [Experience](#-experience) &nbsp;·&nbsp; [Toolkit](#-toolkit) &nbsp;·&nbsp; [Certifications](#-honors--certifications)

</div>

I build tools that **catch what shouldn't be there**, and agents that **do real work without being able to do real damage**.

- **Looking for:** a **Summer 2027** internship in software engineering or security, and full-time work from **January 2028**
- **Studying:** Computer Science (B.A.) at the University of Louisville, **3.62 GPA**, graduating **December 2027**
- **Based in:** the Louisville, Kentucky area

<table>
<tr>
<td align="center" valign="top" width="50%"><h3>99.2%</h3>of SigmaHQ's 3,161 detection rules load in <a href="https://github.com/a0merr/siglint">siglint</a></td>
<td align="center" valign="top" width="50%"><h3>126×</h3>faster backtests in <a href="https://github.com/a0merr/axiom-backtest">axiom-backtest</a>, by vectorizing bar alignment</td>
</tr>
<tr>
<td align="center" valign="top" width="50%"><h3>315</h3>tests behind the <a href="https://github.com/a0merr/University-Food-Pantry-CSE-350-">food pantry app</a> I managed for a team of 4</td>
<td align="center" valign="top" width="50%"><h3>73 miles</h3>of Ohio River access points audited and <a href="https://a0merr.github.io/ohio-river-way-map/">mapped</a></td>
</tr>
</table>

## 🧭 Start here

| If you want to | Go to |
|---|---|
| **Decide whether to interview me** | [Resume](Andrew_Merritt_Resume.pdf) (one page), then [Experience](#-experience) |
| **Click on something that works** | [Agent HQ demo](https://agent-hq-demo.a0merr.workers.dev) or the [Ohio River map](https://a0merr.github.io/ohio-river-way-map/), both in your browser with no sign-up |
| **Run something** | [siglint](#siglint--catch-attacks-in-your-logs-and-fail-the-build-when-you-do), three commands on Windows, macOS or Linux |
| **Read my code** | siglint's [condition parser](https://github.com/a0merr/siglint/blob/main/src/siglint/condition.py), a short recursive-descent parser for Sigma's rule language |
| **See how I think** | [Why a security monitor can't trust its own input](https://github.com/a0merr/secstatus#treating-its-own-input-as-hostile), or a [case study](https://github.com/a0merr/axiom-backtest/blob/main/docs/CASE_STUDY.md) where my own example strategy loses to just holding SPY |

## 🔐 Security

### [siglint](https://github.com/a0merr/siglint) &nbsp;·&nbsp; catch attacks in your logs, and fail the build when you do

`Python` `Detection Engineering` `SARIF` &nbsp;·&nbsp; [**`pip install siglint` →**](https://pypi.org/project/siglint/)

Scans logs against [Sigma](https://github.com/SigmaHQ/sigma) rules, the open standard for threat detection, and sends what it finds to GitHub's **Security tab**. It reads Sigma's real condition syntax, and counts events per source IP to catch brute force.

<a href="https://github.com/a0merr/siglint"><img src="assets/siglint.svg" width="100%" alt="siglint scanning two log files: 13 findings listed by severity, from a reverse shell to an SSH brute force, then exit code 1 to fail the build" /></a>

Try it on the sample log. It comes with 15 rules, so there's nothing to set up:

```bash
pip install siglint
git clone https://github.com/a0merr/siglint
siglint scan siglint/examples/auth.log
```

[Watch the demo →](https://github.com/a0merr/siglint/blob/main/assets/demo.gif)

### [netwatch](https://github.com/a0merr/netwatch) &nbsp;·&nbsp; spot the program that shouldn't be online

<a href="https://github.com/a0merr/netwatch"><img src="assets/netwatch.svg" align="right" width="380" alt="netwatch example alerts: an unsigned chrome.exe in a downloads folder, an inbound connection on port 445, and a curl running from /tmp" /></a>

`Rust` `Windows` `Linux` &nbsp;·&nbsp; [**Install →**](https://github.com/a0merr/netwatch#install-on-windows)

Learns which programs normally use your network, then alerts on new ones. It checks **who signed the program** on Windows and **where its file lives** on Linux, so an impostor stands out.

Python runs everyone's scripts under one name, so it shows **which script** is behind the connection.

<br clear="both">

### [secstatus](https://github.com/a0merr/secstatus) &nbsp;·&nbsp; see every outbound connection on a Linux desktop

<a href="https://github.com/a0merr/secstatus"><img src="assets/secstatus.svg" align="right" width="380" alt="secstatus example panel: threat level yellow, blocked connections, failed sign-ins, and one outbound connection by wget" /></a>

`Python` `eBPF` `Linux` &nbsp;·&nbsp; [**Install →**](https://github.com/a0merr/secstatus#install)

Host intrusion detection. An **eBPF** probe sees every outbound TCP connection with the command behind it.

The panel turns **yellow or red** when something new opens a port or calls out. It [treats its own input as hostile](https://github.com/a0merr/secstatus#treating-its-own-input-as-hostile), down to process names.

<br clear="both">

### [SigmaHQ/sigma #6080](https://github.com/SigmaHQ/sigma/pull/6080) &nbsp;·&nbsp; open source contribution

Pins and caches the CI dependencies, so an unrelated release can't break contributors' pull requests. *Open, with one approval so far.*

## 🤖 AI Agents

### [Agent HQ](https://github.com/a0merr/agent-hq-public) &nbsp;·&nbsp; a live 3D office for your AI agents

`JavaScript` `Cloudflare Workers` `D1` `three.js` &nbsp;·&nbsp; [**Try the live demo →**](https://agent-hq-demo.a0merr.workers.dev) *(no sign-up)*

See who's working, who's stuck and who needs approval, and get a phone alert when a run fails or never happens. A director agent writes briefs and hands out work, but **its tools can't ship code, spend money or send messages**.

<a href="https://agent-hq-demo.a0merr.workers.dev"><img src="assets/agent-hq.png" width="100%" alt="Agent HQ: a neon 3D office seen from above, with agents at desks in each room, and an inbox of the ones that need approval or hit an error" /></a>

### [autolab](https://github.com/a0merr/autolab) &nbsp;·&nbsp; an agent that runs the research loop

`Python` `LLM Agents` `Reproducible ML`

It forms a hypothesis, runs the experiment, reads the result and picks the next one, on any model or task. Every run is versioned and **replays to the exact same metric**.

It grew out of [Auto-Research for SLMs](https://github.com/a0merr/auto-research-slm), where Claude ran **20 experiments overnight** on a small GPT, choosing each one from the last result.

<details>
<summary><b>Watch or run the autolab demo</b></summary>
<br>

No API key or GPU needed: the demo uses a built-in random agent in place of the LLM.

```bash
git clone https://github.com/a0merr/autolab
cd autolab
pip install -e .
python quickstart.py
```

<a href="https://github.com/a0merr/autolab"><img src="https://raw.githubusercontent.com/a0merr/autolab/main/docs/demo.gif" width="100%" alt="autolab demo: 30 runs, a report with the search tree, then the best run replayed to the exact same accuracy" /></a>
</details>

## 📂 More Projects

<table>
<tr>
<td width="50%" valign="top">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/a0merr/axiom-backtest/main/docs/walk-forward-dark.svg">
  <img src="https://raw.githubusercontent.com/a0merr/axiom-backtest/main/docs/walk-forward-light.svg" width="100%" alt="Out-of-sample Sharpe ratio for ten half-year test windows, 2012 to 2016, averaging 0.81" />
</picture>

### [axiom-backtest](https://github.com/a0merr/axiom-backtest)
`Python` `Quant`

Tells you when a trading strategy is **overfit**. Realistic costs, no look-ahead, and walk-forward tests built in. Its own [case study](https://github.com/a0merr/axiom-backtest/blob/main/docs/CASE_STUDY.md) says plainly that the example strategy doesn't beat holding SPY.

</td>
<td width="50%" valign="top">

<a href="https://github.com/a0merr/tradejournal"><img src="assets/tradejournal.png" width="100%" alt="tradejournal dashboard with demo data: PnL and exposure cards above an exposure chart" /></a>

### [tradejournal](https://github.com/a0merr/tradejournal)
`Java 21` `Spring Boot` `PostgreSQL` `React`

Turns a trading bot's fills into positions and performance you can review. On every commit, CI **builds the production image, boots it on real PostgreSQL, and signs in**.

</td>
</tr>
<tr>
<td width="50%" valign="top">

<a href="https://github.com/a0merr/University-Food-Pantry-CSE-350-"><img src="assets/food-pantry.png" width="100%" alt="Food pantry staff desk with demo data: the pickup queue and pickup slots" /></a>

### [Campus Food Pantry](https://github.com/a0merr/University-Food-Pantry-CSE-350-)
`Express` `SQLite` `Team of 4`

Students request food privately and book a pickup. I was **project manager and built the staff side**: pickups, low-stock alerts and reports. We finished every requirement.

</td>
<td width="50%" valign="top">

<a href="https://github.com/a0merr/Arcade"><img src="assets/tetris.png" width="100%" alt="Two moments from a Tetris game in the terminal, with a ghost piece and next-piece preview" /></a>

### [Terminal Arcade](https://github.com/a0merr/Arcade)
`Python` `Zero dependencies`

Snake and Tetris on a rendering engine I wrote for the terminal. Tetris has a ghost piece, hard drop and next-piece preview.

</td>
</tr>
</table>

**Also public:** [python-baseline](https://github.com/a0merr/python-baseline), a Python project template with tests, CI and Docker<br>
**Archived:** [Smart Meeting Summarizer](https://github.com/a0merr/Smart-Meeting-Summarizer) · [IDD Challenge 2026](https://github.com/a0merr/IDD_Programming_Challenge_2026)<br>
**Private, happy to walk through:** a *Hearts of Iron IV* AI that develops itself *(C#)*, an OpenJarvis voice-assistant fork, an LLM sandbox, and prediction-market pricing analysis *(Python)*

## 💼 Experience

**Research Intern, University of Louisville** &nbsp;·&nbsp; May – Aug 2026 &nbsp;·&nbsp; [**Live map →**](https://a0merr.github.io/ohio-river-way-map/)<br>
Aqlan Lab Internship Program, on the Ohio River Way "Paddle the Ohio" water trail

- Audited public river access points in the field across **73 miles of the Ohio River**, and shipped the results as an [interactive map](https://github.com/a0merr/ohio-river-way-map)
- Built the contact database and live dashboard used to coordinate outreach to partner organizations and towns

## 🧰 Toolkit

| | What I use | See it in |
|---|---|---|
| **Security** | Sigma, SARIF, eBPF, systemd | [siglint](https://github.com/a0merr/siglint), [secstatus](https://github.com/a0merr/secstatus) |
| **Systems** | Rust, Windows and Linux networking | [netwatch](https://github.com/a0merr/netwatch) |
| **AI / ML** | Python, PyTorch, Anthropic API | [autolab](https://github.com/a0merr/autolab), [auto-research-slm](https://github.com/a0merr/auto-research-slm) |
| **Backend** | Java 21, Spring Boot, PostgreSQL, Node.js, Express, SQLite | [tradejournal](https://github.com/a0merr/tradejournal), [food pantry](https://github.com/a0merr/University-Food-Pantry-CSE-350-) |
| **Web** | JavaScript, TypeScript, React, three.js, Cloudflare Workers | [Agent HQ](https://github.com/a0merr/agent-hq-public), [tradejournal](https://github.com/a0merr/tradejournal) |
| **Delivery** | Docker, GitHub Actions, Testcontainers | [tradejournal](https://github.com/a0merr/tradejournal), [python-baseline](https://github.com/a0merr/python-baseline) |
| **Data** | NumPy, Pandas | [axiom-backtest](https://github.com/a0merr/axiom-backtest) |

Also: C, C++, C# and SQL.

## 🎓 Honors & Certifications

- 🏅 **Dean's List:** Fall 2024, Fall 2025, Spring 2026
- 👥 **First Year Leadership Program:** Top 10%
- 🤖 **Anthropic:** 17 credentials across Claude, the Claude API, MCP and agents
- ☁️ **Google Cloud:** 3 GenAI/LLM badges &nbsp;·&nbsp; **[Microsoft Learn](https://learn.microsoft.com/en-us/users/andrewmerritt-3862/):** Level 10, with 85 badges and 17 trophies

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

---

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/a0merr/a0merr/output/pacman-contribution-graph-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/a0merr/a0merr/output/pacman-contribution-graph.svg">
  <img alt="Pac-Man animation eating the squares of Andrew Merritt's GitHub contribution graph" src="https://raw.githubusercontent.com/a0merr/a0merr/output/pacman-contribution-graph.svg">
</picture>

**Hiring for Summer 2027?** [Email me](mailto:a0merr05@louisville.edu) or [read my resume](Andrew_Merritt_Resume.pdf).

</div>
