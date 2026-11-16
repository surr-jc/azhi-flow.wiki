<p align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/logo-dark.svg">
  <img src="images/logo-light.svg" alt="Azhi Flow" height="64">
</picture>
</p>

<h1 align="center">Azhi Flow</h1>

<p align="center">Governed, durable agent workflows that say plainly what they can and cannot guarantee.</p>

<p align="center"><a href="overview"><b>What is Azhi Flow?</b></a> · <a href="install"><b>Install it</b></a> · <a href="unique"><b>What is different</b></a></p>

## The idea in one paragraph

Most agent tools start from an agent and hand it tools. Azhi starts from a **workflow**, and an agent is only
one kind of node in it. Fetching data, parsing, filtering and posting run as ordinary code. A model is called
only where judgment is needed. The whole thing runs durably on Temporal, behind a tool gateway that records
every write, and it tells you **before** the run what is enforced and what is not.

## What you get

| | |
|---|---|
| **Durable runs**<br>Crash, restart or timeout and the run resumes. Retries by error class, cancellation, schedules in IANA timezones, and waits for offline workers. Built on Temporal. | **A plan before anything executes**<br>`azhi plan` marks every requirement native, bridged, unsupported or unverified, and every policy enforced, harness-enforced or unobservable. A run with blockers is refused. |
| **Exactly-once writes**<br>The tool gateway keeps an action ledger. Kill the process mid-Slack-post and exactly one message exists, and `azhi inspect` shows why. | **Prompt-injection guard**<br>An ungated write after an agent that read untrusted data fails to **compile**. It is caught at authoring time, not in production. |
| **Honest cost accounting**<br>Usage per turn, cost from declared pricing or "unavailable". Never guessed. Per-step budgets and daily/monthly spend limits. | **Bring your own harness**<br>Built-in model agent, OpenCode, Claude Agent SDK. Each declares what it can enforce and the plan checks it. Anthropic, OpenAI and GitHub Copilot models. |

## Where to go next

| | |
|---|---|
| [**Install on your OS**](install)<br>A desktop installer for Windows and macOS (beta), Linux, macOS and Windows guides, plus a no-Docker local mode. | [**How it compares**](compare)<br>Against OpenCode, VS Code agent mode, Claude Code, n8n-style tools and LangGraph-style frameworks. |
| [**What is different**](unique)<br>The features that are hard to find elsewhere, and the honest caveats. | [**Example workflows**](examples)<br>Weekly quality report, PR review, issue investigation, issue splitter and issue-to-PR delivery. |

## Platform support at a glance

| Platform | Supported as |
|---|---|
| Linux | Server and workers. The reference platform. |
| Windows 10/11 | Everything inside **WSL2**, the experimental no-Docker local mode natively, or the unsigned [desktop app](install-desktop-app) (beta). |
| macOS | Server in Docker plus a development worker. Tested and working; workers not certified. A [desktop app](install-desktop-app) beta is built but not yet launched on a Mac. |

> [!NOTE]
> This site describes what is on the `dev` branch. Anything not yet built is labelled **Vision** or
> **Partly built** on the [status page](status), not presented as shipping.

---
_Generated from `site/src/content/docs/index.mdx`. Edit the source in the repository; changes made in the wiki are overwritten._
