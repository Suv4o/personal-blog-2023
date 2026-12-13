---
title: "Agentic Workflows: Write GitHub Actions in Markdown"
description: GitHub Agentic Workflows is now generally available. Learn how to automate repository tasks with AI agents written in plain Markdown, run them on Claude Code, and configure triggers, permissions, tools, safe outputs and budgets, with six practical workflows from this blog.
image: https://res.cloudinary.com/suv4o/image/upload/q_auto,f_auto,w_1200,e_sharpen:100/v1771503278/blog/github-agentic-workflows-build-github-actions-in-markdown-with-ai-agents/github-agentic-workflows-build-github-actions-in-markdown-with-ai-agents_r153nu
keywords:
    - GitHub Agentic Workflows
    - GitHub Actions
    - AI automation
    - repository automation
    - gh-aw CLI
    - agentic AI
    - workflow automation
    - Claude Code
    - Anthropic API
    - Anthropic Workload Identity Federation
    - GitHub Copilot
    - Codex engine
    - Cursor CLI
    - Grok Build
    - safe outputs
    - threat detection
    - AI credits
    - MCP tools
    - Model Context Protocol
    - CI/CD automation
    - Markdown workflows
    - slash commands
    - issue triage
    - pull request review
    - GitHub CLI
type: page
blog: post
published: 22nd February 2026
updated: 13th December 2026
readTime: 16
author: Aleksandar Trpkovski
articleTags:
    - DevOps
    - AI
    - Productivity
---

# Agentic Workflows: Write GitHub Actions in Markdown

_{{$document.published}} • {{$document.readTime}} min read — by **[{{$document.author}}](/)**_

::tag-pills{:tags="articleTags"}
::

::audio-player{:audioSrc="https://cdn.jsdelivr.net/gh/Suv4o/personal-blog-2023/audio-summary/2026/02/22/agentic-workflows-write-github-actions-in-markdown/summary.mp3" :transcriptSrc="https://cdn.jsdelivr.net/gh/Suv4o/personal-blog-2023/audio-summary/2026/02/22/agentic-workflows-write-github-actions-in-markdown/summary.json"}
::

![Landing Image](https://res.cloudinary.com/suv4o/image/upload/q_auto,f_auto,w_750,e_sharpen:100/v1771503278/blog/github-agentic-workflows-build-github-actions-in-markdown-with-ai-agents/github-agentic-workflows-build-github-actions-in-markdown-with-ai-agents_r153nu)

::article-updated{:date="updated"}
GitHub Agentic Workflows has moved on a lot since I first wrote this. It left technical preview and has been generally available since 28 October 2026, Claude Code and Codex are no longer marked experimental, Claude can now authenticate without a stored key through Anthropic Workload Identity Federation, organisation repositories no longer need a Copilot personal access token, and every run now has a built-in AI-credit budget. I've rewritten the setup around Claude - which is what this blog's six workflows run on now - corrected what `group: true` actually does, dropped the `merge=ours` advice, and moved the CI Doctor to the new `/fix` slash-command trigger. In December I re-checked everything against v1.4.8. Cursor is now called Grok Build, and its engine can't reach Cursor's servers unless you add `cursor-vendor` to `network.allowed`. The daily AI-credit cap is on by default, which I'd said it wasn't. And the gh-aw MCP server only validates workflows unless you allow its write tools.
::

What if your GitHub repository could triage its own issues, review pull requests for quality, generate weekly health reports, and investigate CI failures - all without you writing a single line of YAML?

In February, GitHub launched the technical preview of <a href="https://github.blog/ai-and-ml/automate-repository-tasks-with-github-agentic-workflows/" target="_blank" rel="noopener noreferrer">**GitHub Agentic Workflows**</a>. It moved to public preview in June and has been <a href="https://github.blog/changelog/2026-10-28-github-agentic-workflows-generally-available" target="_blank" rel="noopener noreferrer">generally available</a> since 28 October 2026, on GitHub Free, Team and Enterprise. It's a way to automate repository tasks using AI agents that run directly inside GitHub Actions. Instead of writing complex YAML configuration files, you describe what you want to happen in **plain Markdown**, and an AI agent figures out how to do it.

I've been using it on this blog's repository since February, with workflows that review my articles, triage issues, and generate content reports - and since this update, all of them run on Claude. In this article, I'll walk you through everything: what agentic workflows are, how they work, how to run them with Claude, and how to build your own step by step.

## What Are GitHub Agentic Workflows?

GitHub Agentic Workflows is a collaboration between <a href="https://githubnext.com/projects/agentic-workflows/" target="_blank" rel="noopener noreferrer">**GitHub Next**</a>, **Microsoft Research**, and **Azure Core Upstream**. The idea is simple: instead of scripting every step of an automation in YAML, you define the **outcome** and **guardrails**, and an AI agent executes the work.

Each workflow is a Markdown file (`.md`) placed in `.github/workflows/`. It has two parts:

1. **YAML frontmatter** - Defines triggers, permissions, the AI engine, tools, and constraints
2. **Markdown body** - Natural language instructions telling the AI what to do

The `gh aw` CLI compiles these `.md` files into standard GitHub Actions `.lock.yml` workflows. When triggered, an AI coding agent reads your Markdown instructions, uses declared tools to interact with your repository, and produces results through controlled output channels. The agent can be GitHub Copilot (the default), Claude Code, OpenAI Codex, or one of a growing list of others.

The project is open source at <a href="https://github.com/github/gh-aw" target="_blank" rel="noopener noreferrer">github.com/github/gh-aw</a>.

## How They Work Behind the Scenes

Here's what happens when an agentic workflow runs:

1. A **trigger fires** - a push event, an issue being opened, a schedule, a slash command, or a manual dispatch
2. The compiled `.lock.yml` workflow starts on **GitHub Actions** infrastructure
3. A **sandbox** is created with strict security boundaries - a container behind the **Agent Workflow Firewall (AWF)** by default, or, in preview, a lightweight virtual machine
4. The AI **engine** reads your Markdown instructions
5. The agent interacts with the repository through **tools** exposed via the <a href="https://modelcontextprotocol.io/" target="_blank" rel="noopener noreferrer">Model Context Protocol (MCP)</a>
6. Any write operations are requested as **safe outputs** - pre-approved, reviewable GitHub operations
7. A **threat-detection** job reviews the proposed outputs and any code patch for anything suspicious before they are applied
8. A separate, permission-scoped job executes the actual writes (creating issues, PRs, comments, labels)

The key principle is **read-only by default**. The AI agent itself never gets direct write access to your repository. Every write operation must pass through the safe-outputs pipeline. Even if the agent were fully compromised, it couldn't directly modify your repository.

## Prerequisites

Before we start, you'll need a few things installed.

### Installing the GitHub CLI

The GitHub CLI (`gh`) is required. If you don't have it, install it with Homebrew:

```bash
brew install gh
```

Then authenticate, making sure the token can manage workflows:

```bash
gh auth login --scopes repo,workflow
```

This opens your browser and prompts you to log in with GitHub.

### Installing the gh-aw Extension

The `gh-aw` extension adds the agentic workflow commands to the CLI. Install it with:

```bash
gh extension install github/gh-aw
```

This installs the extension **locally on your machine** as a plugin for `gh`. It adds `gh aw` subcommands like `compile`, `run`, `logs`, `audit`, and `secrets set`.

If you installed it earlier in the year, upgrade it. I was still on v0.45.0 from February; the current release at the time of writing is v1.4.8, and a lot of what follows doesn't exist in the old versions:

```bash
gh extension upgrade gh-aw
gh aw version
```

### The Quickest Way to Start

If you'd rather see a workflow running before reading the rest, the interactive wizard adds a ready-made one from GitHub's <a href="https://github.com/githubnext/agentics" target="_blank" rel="noopener noreferrer">agentics</a> sample repository:

```bash
gh aw add-wizard githubnext/agentics/repo-status
```

It checks your permissions, asks which engine you want, sets up the secret for it, adds the workflow and its compiled lock file, and can trigger a first run. A couple of minutes later, a daily status report appears as an issue.

## Setting Up Authentication

Agentic workflows need an AI engine to run, and each engine needs credentials. The default is still **GitHub Copilot**, but this blog now runs everything on **Claude**, so let's start there.

> **Why this blog moved off Copilot.** When I first published this article, all six of my workflows ran on Copilot with a fine-grained personal access token. That token expired in May, and from 20 May every single run failed at the Copilot step with "No authentication information found". I didn't notice for six months, by which point GitHub had also switched three of the scheduled workflows off for inactivity. If you go the token route, write down its expiry date and set a reminder to rotate it.

### Using Claude

Claude runs as **Claude Code** inside the workflow's sandbox. You select it with `engine: claude`, and there are three ways to pay for it.

#### Option A - An Anthropic API Key

This is the simplest route, and the one I use:

1. Create an API key in the <a href="https://platform.claude.com/settings/keys" target="_blank" rel="noopener noreferrer">Claude Console</a>. I'd put it in a dedicated workspace with a monthly spend limit, so automation can never surprise you.
2. Store it as a repository secret:

```bash
gh aw secrets set ANTHROPIC_API_KEY --value "sk-ant-xxxxxxxxxxxx..."
```

3. Select the engine in your workflow's frontmatter:

```yaml
engine: claude
```

One thing that catches people out: **a Claude Pro or Max subscription can't pay for agentic workflows.** The subscription token you get from `claude login` (`CLAUDE_CODE_OAUTH_TOKEN`) is ignored. Inference is billed to your Anthropic API account.

#### Option B - No Stored Key, With Workload Identity Federation

Since June, Claude can also authenticate with **Anthropic Workload Identity Federation (WIF)**. Instead of a long-lived API key sitting in your repository secrets, each run exchanges GitHub's short-lived OIDC token for a short-lived Anthropic token. There's nothing to leak and nothing to rotate.

1. In the Claude Console, create a federation rule for GitHub Actions. Anthropic's <a href="https://platform.claude.com/docs/en/manage-claude/wif-providers/github-actions" target="_blank" rel="noopener noreferrer">GitHub Actions guide</a> walks through it. Scope the rule to your repository.
2. Copy the four identifiers it gives you into the workflow's `engine.auth` block, and grant `id-token: write`:

```yaml
permissions:
    contents: read
    id-token: write

engine:
    id: claude
    auth:
        type: github-oidc
        provider: anthropic
        federation-rule-id: fdrl_xxxxxxxxxxxx
        organization-id: org_xxxxxxxxxxxx
        service-account-id: svac_xxxxxxxxxxxx
        workspace-id: ws_xxxxxxxxxxxx
```

These are identifiers rather than credentials: Anthropic only issues a token to a run whose GitHub OIDC claims match the federation rule. When `engine.auth` is present, the compiler stops asking for `ANTHROPIC_API_KEY` altogether.

#### Option C - Claude Through Your Copilot Plan

If you already pay for Copilot, you can run Claude Code on Copilot-hosted Claude models and have the usage billed to Copilot instead:

```yaml
permissions:
    contents: read
    copilot-requests: write

engine: claude
model: copilot/sonnet
```

The `copilot/` prefix selects the provider. One limitation: on this route Claude loses its built-in **web search**, so you'd need an MCP search server for that. Web fetch now works, though - gh-aw runs a built-in fetch server inside the firewall for it.

#### Choosing a Claude Model

If you don't set a model, Claude Code picks its own default. You can also choose one yourself:

```yaml
engine: claude
model: sonnet # newest Sonnet available - also opus or haiku
```

The `sonnet`, `opus` and `haiku` aliases resolve to the newest matching model at run time, which means your workflow doesn't go stale every time a model is released. If you need an exact model, use its Anthropic ID, such as `claude-sonnet-5-5`.

### Using GitHub Copilot

Copilot is still the default engine, and how you authenticate it now depends on who owns the repository.

**In an organisation's repository**, you no longer need a personal access token. Since June, you can add one permission and gh-aw uses the workflow's own short-lived token, billing the usage to the organisation's Copilot plan:

```yaml
permissions:
    contents: read
    copilot-requests: write
```

**In a personal repository** - like this blog - you still need a fine-grained Personal Access Token:

1. Go to **GitHub.com** > click your **profile picture** > **Settings**
2. Scroll to **Developer settings** (at the very bottom of the left sidebar)
3. Click **Personal access tokens** > **Fine-grained tokens**
4. Click **Generate new token**
5. Give it a name (e.g., "Agentic Workflows") and make sure the **Resource owner** is your user account
6. Set an expiration date - and write it down
7. Under **Repository access**, select the repos you want it to work with

Now here's something important that's easy to miss: the permission you need - **Copilot Requests** - is under **Account permissions**, not Repository permissions. Most people look only at the Repository permissions section and can't find it. Scroll down past Repository permissions to the **Account permissions** section, and you'll see "Copilot Requests" there.

> **Note:** This permission only appears if you have an **active GitHub Copilot subscription**. If you don't see it, you'll need to use a different engine.

8. Under **Account permissions**, set **Copilot Requests** to **Read**
9. Click **Generate token**
10. Copy the token immediately - you won't see it again

One more Copilot change: if you don't set a `model`, gh-aw now picks one for each run itself, with cost as the goal. Pin a model, or add `model-routing: false`, if you want the same model every time.

### Storing the Secret

You can store any of these secrets either through the CLI or the GitHub dashboard.

**Option A - CLI:**

```bash
gh aw secrets set COPILOT_GITHUB_TOKEN --value "github_pat_xxxxxxxxxxxx..."
```

**Option B - GitHub Dashboard:**

1. Go to your repo > **Settings** > **Secrets and variables** > **Actions**
2. Click **New repository secret**
3. Name: `COPILOT_GITHUB_TOKEN` (or `ANTHROPIC_API_KEY`, and so on), Value: paste your token
4. Click **Add secret**

### All the Built-in Engines

The engine list has grown since February. Here's what's built in today:

| Engine                      | Frontmatter                             | Credentials                                            | Keyless option                    |
| --------------------------- | --------------------------------------- | ------------------------------------------------------ | --------------------------------- |
| **Copilot** (default)       | Omit `engine:` or use `engine: copilot` | `copilot-requests: write` or `COPILOT_GITHUB_TOKEN`    | Yes, in organisation repositories |
| **Claude Code**             | `engine: claude`                        | `ANTHROPIC_API_KEY`                                    | Anthropic WIF                     |
| **OpenAI Codex**            | `engine: codex`                         | `OPENAI_API_KEY` or `CODEX_API_KEY`                    | OpenAI WIF or Azure Entra OIDC    |
| **Pi**                      | `engine: pi`                            | Copilot, Anthropic or OpenAI, chosen by model prefix   | Through Copilot                   |
| **Gemini CLI** (deprecated) | `engine: gemini`                        | `GEMINI_API_KEY`                                       | Google WIF                        |
| **Agy** (experimental)      | `engine: agy`                           | `GEMINI_API_KEY`                                       | No                                |

Every engine's setup is covered in the <a href="https://github.github.com/gh-aw/reference/engines/" target="_blank" rel="noopener noreferrer">AI engines reference</a>. Claude keys come from the <a href="https://platform.claude.com/settings/keys" target="_blank" rel="noopener noreferrer">Claude Console</a>, OpenAI keys from <a href="https://platform.openai.com/api-keys" target="_blank" rel="noopener noreferrer">platform.openai.com/api-keys</a>.

### What About Cursor and Other Agents?

There's no built-in Cursor engine, but there is a way in. Third-party agents plug into gh-aw through an **imported engine definition** - a Markdown file whose frontmatter describes how to install the agent, configure it, and run it headlessly. GitHub publishes sample definitions for Cursor, OpenCode, Aider, Goose, Kiro, Factory Droid, Crush and a few others.

Cursor has changed its name since I first wrote this section. SpaceX, which bought Cursor in August, renamed it **Grok Build** on 30 November 2026. The Cursor editor is now the Grok Build desktop app, and Cursor's CLI docs now redirect to <a href="https://docs.grok.com/build/overview" target="_blank" rel="noopener noreferrer">Grok Build's</a>, which describe a new `grok` terminal command that authenticates with an `XAI_API_KEY`. gh-aw hasn't caught up with the rename yet. Its sample is still the `cursor` engine, and it still installs the Cursor Agent CLI and authenticates with `CURSOR_API_KEY`. That's fine for now: the <a href="https://grok.com/news/cursor-is-now-grok-build" target="_blank" rel="noopener noreferrer">rename announcement</a> says command-line automations calling `agent` keep working as written, and Cursor's installer still ships that CLI.

Using it looks like this, with a `CURSOR_API_KEY` secret from your Cursor dashboard:

```yaml
engine:
    id: cursor

imports:
    - github/gh-aw/.github/workflows/shared/cursor.md@v1.4.8

network:
    allowed: [defaults, cursor-vendor]

safe-outputs:
    create-issue: {}
    threat-detection:
        engine: claude
```

**If you copied this example before December, look at the `network:` block.** My earlier version pinned the import to `@v1.2.2` and had no `network:` section. From gh-aw v1.4.4, the Cursor definition no longer opens Cursor's API, sign-in and download hosts by default, so when you bump the pin to a newer release, add `cursor-vendor` to `network.allowed` or the agent can't reach Cursor at all. Keep `defaults` in the same list - setting `network.allowed` without it drops the baseline hosts.

Before you reach for it, three caveats:

- **These samples are explicitly unsupported.** GitHub calls them examples for integration authors, with no compatibility or maintenance commitment, and the compiler flags Cursor as experimental. GitHub's own scheduled smoke test for the Cursor sample hasn't passed since 3 November - the latest run failed on an invalid API key in GitHub's repository rather than a bug in the definition, but it means nobody upstream has run it end to end since the rename. Pin the import to a release tag or commit, and read <a href="https://github.com/github/gh-aw/blob/v1.4.8/.github/workflows/shared/cursor.md" target="_blank" rel="noopener noreferrer">the definition</a> before you use it - it's executable configuration.
- **Threat detection doesn't run on Cursor.** An imported engine can only run detection itself if its definition opts in, and Cursor's doesn't - it hands detection to Copilot by default. That's why the example sets `threat-detection.engine: claude` - otherwise you'd need Copilot credentials as well.
- **Some definitions come from the agent's own publisher**, which is the better option for production. Pydantic AI is one; Cursor - or Grok Build - isn't, as of December.

The full list is on the <a href="https://github.github.com/gh-aw/reference/third-party-agent/" target="_blank" rel="noopener noreferrer">custom AI engines</a> page.

## Anatomy of a Workflow File

Now let's look at how to actually write a workflow. Here's a complete example:

```markdown
---
on:
    issues:
        types: [opened, reopened]

permissions:
    contents: read
    issues: read
    pull-requests: read

engine: claude

safe-outputs:
    add-comment: {}
    add-labels:
        allowed: [bug, feature, enhancement, question]

tools:
    github:
---

# Issue Triage

When a new issue is opened, analyze its content.

## What to do

1. Read the issue title and body
2. Research the codebase for context
3. Add the most appropriate label
4. Leave a friendly comment explaining your choice
```

Let's break down each frontmatter property.

### The `on:` Property - Triggers

The `on:` property defines **when** your workflow runs. It uses the same trigger syntax as regular GitHub Actions, plus a few conveniences of its own:

```yaml
# Run when an issue is opened or reopened
on:
  issues:
    types: [opened, reopened]

# Run on push to main
on:
  push:
    branches: [main]
    paths:
      - "content/**"

# Run on a schedule
on:
  schedule: daily
  # or with a plain-English window, in your own time zone
  schedule: weekly on monday around 9am utc+11
  # or with cron syntax, optionally in a named time zone
  schedule:
    - cron: "0 9 1 * *"
      timezone: "Australia/Melbourne"

# Run when someone comments /fix on an issue or PR
on:
  slash_command:
    name: fix

# Run on PR events
on:
  pull_request:
    types: [opened, synchronize]

# Allow manual triggering
on:
  workflow_dispatch:
```

Two of these are worth a closer look.

**Plain-English schedules** like `daily`, `weekly on monday`, or `daily around 14:00` are "fuzzy" - the compiler picks a fixed time inside the window, scattered per workflow so they don't all fire at the same minute. Add `utc+N` to write the time in your own time zone.

**`slash_command`** replaces the hand-rolled approach I originally used for the CI Doctor below, where I listened to every comment and told the agent to ignore anything that didn't start with `/fix`. The compiler now wires up the issue, pull request and comment triggers for you, and only starts the workflow when the command is the first word. The shortest form is just `on: /fix`.

You can combine multiple triggers. For example, a workflow that runs weekly but can also be triggered manually:

```yaml
on:
    schedule: weekly
    workflow_dispatch:
```

### The `permissions:` Property

The `permissions:` property defines what the AI agent can **read**. Agentic workflows are read-only by default - ordinary write permissions are not allowed (the compiler will reject them). All write operations go through safe outputs instead.

```yaml
permissions:
    contents: read
    issues: read
    pull-requests: read
    actions: read
```

Available permissions include `contents`, `issues`, `pull-requests`, `actions`, `discussions`, `checks`, `deployments`, `packages`, `pages`, `statuses` and `attestations` - all read-only. The compiler also adds `actions: read` on its own, for a freshness check in the generated workflow.

There are two special write permissions you may see, and neither lets the agent change your repository:

- **`id-token: write`** - lets the run request a GitHub OIDC token, which is what Anthropic WIF uses
- **`copilot-requests: write`** - lets the run use Copilot inference with the workflow's own token

> When you use `tools: github:` without specifying toolsets, the compiler expects at minimum `contents: read`, `issues: read`, and `pull-requests: read`, since the default GitHub toolsets include `repos`, `issues`, and `pull_requests`.

### The `engine:` Property

The `engine:` property selects which AI agent interprets your workflow. If omitted, it defaults to **GitHub Copilot**.

```yaml
# Default - GitHub Copilot
engine: copilot

# Claude Code - what this blog uses
engine: claude
model: sonnet

# Claude Code with an exact model
engine:
  id: claude
  model: claude-sonnet-5-5

# OpenAI Codex
engine: codex
```

`model` can live inside the `engine:` block or at the top level of the frontmatter. When I first wrote this, Claude and Codex were marked **experimental** and Copilot was the stable choice. That's no longer the case - Copilot, Claude Code and Codex are all full engines, and Pi has joined them. The ones to treat with care now are Gemini, which is deprecated, and Agy, which is experimental.

### The `tools:` Property

The `tools:` property declares which **MCP tools** the AI agent can use. Each tool must be explicitly declared - the agent can't access anything you don't allow.

```yaml
tools:
    github:
```

This gives the agent access to the GitHub API. Without specifying toolsets, it enables the defaults: `context`, `repos`, `issues`, `pull_requests`, and `users`. You can restrict it:

```yaml
tools:
    github:
        toolsets: [issues, repos]
```

Here are the main tools:

**Core tools:**

| Tool      | Description                                                                                                                       |
| --------- | --------------------------------------------------------------------------------------------------------------------------------- |
| `github:` | GitHub API access (repos, issues, PRs, actions, labels, search, etc.)                                                             |
| `bash:`   | Shell command execution. By default only safe commands (`echo`, `ls`, `cat`, `grep`, `wc` and similar); pass a list to allow more |
| `edit:`   | File editing in the workspace                                                                                                     |

**Web tools:**

| Tool          | Description                                         |
| ------------- | --------------------------------------------------- |
| `web-fetch:`  | HTTP requests to fetch web content                  |
| `web-search:` | Web search capabilities                             |
| `playwright:` | Browser automation with domain-based access control |

The web tools depend on the engine. Claude has native web search and fetch on the Anthropic API - declare `web-search:` and `web-fetch:` to use them. Copilot runs without native web tools at all - the compiler rejects `web-search:`, so you'd add an MCP search server instead - but `web-fetch:` now works on Copilot through a fetch server that gh-aw runs inside the firewall.

**Built-in MCP tools:**

| Tool                 | Description                                                                        |
| -------------------- | ---------------------------------------------------------------------------------- |
| `agentic-workflows:` | Workflow introspection, log analysis, and debugging (requires `actions: read`)     |
| `cache-memory:`      | Persistent memory storage across workflow runs                                     |
| `repo-memory:`       | Repository-specific memory across executions, stored on a branch in your repo      |

You can also integrate custom MCP servers using the `mcp-servers:` top-level frontmatter field:

```yaml
mcp-servers:
    slack:
        command: "npx"
        args: ["-y", "@slack/mcp-server"]
        env:
            SLACK_BOT_TOKEN: "${{ secrets.SLACK_BOT_TOKEN }}"
        allowed: ["send_message", "get_channel_history"]
```

Always set `allowed:` on a custom server. It's enforced by the MCP gateway itself, independently of the engine.

### The `safe-outputs:` Property

This is the most important security concept in agentic workflows. Since the agent is read-only, every write operation must go through a **safe output** - a pre-approved, reviewable GitHub operation.

```yaml
safe-outputs:
    create-issue:
        title-prefix: "[Weekly Report] "
        labels: [report]
        close-older-issues: true
        expires: 14d
    create-pull-request:
        title-prefix: "[docs] "
        labels: [documentation]
    add-comment: {}
    add-labels:
        allowed: [bug, feature, enhancement, question]
```

The most common safe-output types:

| Type                  | Description                                          | Configuration Options                                                       |
| --------------------- | ---------------------------------------------------- | --------------------------------------------------------------------------- |
| `create-issue`        | Create a new GitHub issue                            | `title-prefix`, `labels`, `max`, `expires`, `close-older-issues`, `group`   |
| `create-pull-request` | Create a new pull request (a draft by default)       | `title-prefix`, `labels`, `reviewers`, `draft`, `allowed-files`             |
| `add-comment`         | Add a comment to an issue, PR or discussion          | `{}` (no configuration needed)                                              |
| `add-labels`          | Add labels to an issue or PR                         | `allowed` (list of permitted labels)                                        |
| `report-missing-data` | Report when the agent lacks data to complete a task  | Always on - encourages honest AI behaviour                                  |

`close-older-issues: true` closes the previous open issue from the same workflow once a new one is created, so only the latest report stays open. `expires: 14d` auto-closes the issue after 14 days. The older integer form (`expires: 14`) still works, and `gh aw fix --write` converts it for you.

> **Correction:** the original version of this article said `group: true` keeps a single open issue and updates it on each run. It doesn't - `group: true` files a run's issues as **sub-issues under a parent issue**, which is useful when a workflow creates several related issues at once. For "only the latest report stays open", use `close-older-issues: true`. My own report workflows had this wrong, too.

A few other things have changed here since February:

- **The catalogue has grown a lot.** Beyond issues and comments, there are safe outputs for pull request reviews and line comments, adding reviewers, closing and updating issues, discussions, dispatching other workflows, GitHub Projects, releases, and connectors for Jira and Linear.
- **Pull requests are guarded.** They open as drafts by default, and changes to protected files - anything under `.github/`, package manifests like `package.json`, and agent instruction files like `CLAUDE.md` - get a "changes requested" review automatically, so a human has to look. `allowed-files` goes further and refuses any file outside the list.
- **`noop`, `report-missing-tool` and `report-missing-data` are always on**, so the agent can say "nothing to do" or "I couldn't do this" instead of making something up.
- **Staged mode** lets you try a workflow without it writing anything. Add `staged: true` under `safe-outputs:` and the run summary shows a preview of every issue, comment or PR it would have created. I'd use it for every new workflow's first run.

### The `network:` Property

The `network:` property controls outbound network access for the agent:

```yaml
network: defaults
```

The **Agent Workflow Firewall (AWF)** wraps execution, enforces domain-based allowlists, and logs all network activity for audit purposes. `defaults` (also what you get if you omit `network:`) allows only basic infrastructure - certificate checks, JSON schemas and Ubuntu package hosts. Everything else has to be listed:

```yaml
network:
    allowed:
        - defaults
        - github
        - node
        - "api.example.com"
    blocked:
        - "cdn.example.com"
```

There's one gap the firewall can't cover on its own. Claude's built-in web search and fetch run on Anthropic's infrastructure, not inside your sandbox, so `network.allowed` doesn't apply to them. They have their own list:

```yaml
engine: claude

tools:
    web-search:

network:
    allowed:
        - defaults
    hosted-web:
        allowed:
            - docs.github.com
        max-uses: 5
```

If you configure `network:` for Claude without `hosted-web`, the hosted web tools are switched off - safe, but surprising if you were expecting them to work.

### The Budget Properties

The biggest new addition since February is cost control, and it's on by default. Inference is measured in **AI credits**, where one credit is one US cent:

```yaml
max-ai-credits: 300 # this run may spend up to US$3
max-daily-ai-credits: 1000 # this workflow may spend up to US$10 a day
max-turns: 60
timeout-minutes: 15
```

- **`max-ai-credits`** caps a single run. It defaults to `1000` (US$10) when omitted, and the agent is warned as it approaches the limit.
- **`max-daily-ai-credits`** caps a workflow across the last 24 hours. It defaults to `5000` (US$50) when omitted, and `-1` turns it off. When the limit is reached, the next run skips the agent and opens an issue instead.
- **`max-turns`** caps the number of model calls and tool calls in a run (default `500`).
- **`timeout-minutes`** caps the step where the agent runs (default `20`). The job around it has its own 60-minute limit.

These are top-level fields, and they apply to Claude on the Anthropic API just as they do to Copilot.

> **Correction:** the November version of this article said the daily cap is off unless you set it. One page of the gh-aw docs still says that, but the compiler disagrees: every lock file carries a default of 5,000 credits per workflow per day, which you can change with a `GH_AW_DEFAULT_MAX_DAILY_AI_CREDITS` Actions variable. If a busy workflow suddenly starts skipping its agent, that's the likely reason.

### The Markdown Body

After the frontmatter, the rest of the file is plain Markdown. This is where you write natural language instructions for the AI agent:

```markdown
# Issue Triage

When a new issue is opened, analyze its content.

## What to do

1. Read the issue title and body
2. Research the codebase for context
3. Add the most appropriate label
4. Leave a friendly comment explaining your choice

## Tone

Be friendly and professional. Thank the person for opening the issue.
```

The agent interprets these instructions flexibly. You don't need to be overly prescriptive - the agent understands context and makes judgement calls. But the more specific your instructions, the more consistent the results.

## Compiling and Running Workflows

### What Is `gh aw compile`?

Once you've written your `.md` workflow file, you need to **compile** it:

```bash
gh aw compile
```

This takes your `.md` file and generates a corresponding `.lock.yml` file - a standard GitHub Actions YAML workflow with security hardening.

Think of it like a build step:

- **Input:** `.github/workflows/my-workflow.md` (your Markdown source)
- **Output:** `.github/workflows/my-workflow.lock.yml` (compiled Actions YAML)

The compiled file includes SHA-pinned action dependencies, sandbox configuration, safe-output job separation, and security hardening. GitHub Actions executes the `.lock.yml`, but reads the Markdown instructions from the `.md` at runtime.

**You only need to recompile when you change the frontmatter** (triggers, permissions, engine, tools, safe-outputs). If you only edit the Markdown body, no recompilation is needed.

When you recompile a workflow that already has a lock file, the compiler also runs in **safe update mode**: if the change adds a secret or action that wasn't there before - `ANTHROPIC_API_KEY` when you switch to Claude, for example - it can stop and ask you to review it. Rerun with `gh aw compile --approve` once you have.

### The `.lock.yml` Files

The `.lock.yml` files are the compiled output. They're around 150 KB each these days, generated YAML that you don't need to read or edit. Both the `.md` and `.lock.yml` files must be committed and pushed for the workflow to run.

Each lock file also records the gh-aw version that produced it - which matters more than it sounds (see [Keeping Workflows Up to Date](#keeping-workflows-up-to-date)).

### The `actions-lock.json` File

When you compile, you'll also notice a `.github/aw/actions-lock.json` file gets created. This pins every GitHub Action used in your compiled workflows to a **specific commit SHA**:

```json
{
    "entries": {
        "actions/github-script@v8": {
            "repo": "actions/github-script",
            "version": "v8",
            "sha": "ed597411d8f924073f98dfc5c65a23a2325f34cd"
        }
    }
}
```

Instead of referencing `actions/github-script@v8` (a mutable tag), the compiled workflows use the exact SHA. This prevents supply chain attacks - even if someone compromises the `v8` tag, your workflows use the verified version. It's the same concept as `yarn.lock` or `package-lock.json`, but for GitHub Actions.

Commit this file alongside everything else. To refresh the pins on purpose, run `gh aw update-actions`.

### The `agentics-maintenance.yml` File

If any of your workflows use the `expires:` field in safe-outputs, `gh aw compile` will also generate an `agentics-maintenance.yml` file. This is an auto-generated housekeeping workflow that **auto-closes expired issues, discussions, and pull requests** created by your agentic workflows. How often it runs depends on your shortest expiry - daily for anything of five days or more, and up to every two hours for very short ones.

For example, if your weekly report workflow has `expires: 14d`, old report issues will be automatically closed after 14 days so they don't pile up. Commit this file too.

### The `.gitattributes` File

The compiler also creates a `.gitattributes` entry:

```
.github/workflows/*.lock.yml linguist-generated=true
```

This tells GitHub to treat `.lock.yml` files as generated, so they're collapsed in PR diffs.

> **Correction:** the original version of this article showed this entry with `merge=ours` on the end, and said it resolved merge conflicts by keeping your branch's version. gh-aw now describes that attribute as ineffective - Git has no built-in `ours` merge driver for it to use - and the current compiler removes it from entries it wrote. If you hit a conflict in a lock file, resolve the `.md` and run `gh aw compile` again.

### Keeping Workflows Up to Date

gh-aw ships a new release every week or two, and compiled workflows can't fall too far behind. At the start of each run, the workflow checks the version recorded in its lock file against a compatibility list the project publishes. A revoked or too-old version **fails the run** until you recompile.

So upgrading is now a regular chore, and it's three commands:

```bash
gh extension upgrade gh-aw
gh aw fix --write
gh aw compile
```

`gh aw fix --write` rewrites frontmatter that newer versions have renamed or deprecated, and `gh aw compile` regenerates the lock files. Review the diff, then commit the `.md` and `.lock.yml` files together.

### Running Workflows

For workflows with `workflow_dispatch:` in their triggers, you can run them manually:

```bash
gh aw run weekly-content-report
```

This is equivalent to clicking "Run workflow" in the GitHub Actions UI. The agent spins up on GitHub's infrastructure, reads your instructions, and produces results in about 2-3 minutes.

You can also trigger this from the **GitHub Actions tab** in your browser, and check on every workflow with `gh aw status`.

For event-triggered workflows (like `push` or `issues`), you trigger them by creating the actual event - pushing code, opening an issue, or commenting `/fix` on a PR.

### Checking What Your Workflows Cost

Once workflows are running on an API key, you'll want to know what they cost. Three commands cover it:

```bash
gh aw logs                  # recent runs, with tokens, turns and AI credits
gh aw audit <run-id>        # one run in detail, including its cost
gh aw forecast              # projected monthly spend per workflow
```

My advice: run each new workflow a few times, look at `gh aw audit`, then set `max-ai-credits` a little above what a normal run costs.

### Authoring and Debugging With Claude Code

You don't have to write workflows by hand. `gh aw init` prepares a repository and adds an instructions file at `.github/skills/agentic-workflows/SKILL.md` that any coding agent can follow. Pass `--engine claude` to skip the Copilot-specific extras:

```bash
gh aw init --engine claude
```

The CLI can also run as an MCP server, which gives Claude Code tools to check workflows, read their logs and audit runs:

```bash
claude mcp add github-agentic-workflows -- gh aw mcp-server
```

By default its `compile` tool only validates - it doesn't write lock files - and the tools that add, update or fix workflows are switched off. Start the server with `gh aw mcp-server --allow-write-tools` if you want Claude Code to do those too.

With both in place, "write me an agentic workflow that labels new issues" is a reasonable thing to ask.

## Building Practical Workflows for My Blog

Now let's put everything together. I built six agentic workflows for this blog's repository. Each one solves a real problem I've encountered while maintaining a technical blog, and all six now run on Claude.

### Workflow 1: Article Quality Reviewer

**Problem:** When I push a new article, I sometimes miss a frontmatter field, forget to add exactly 3 tags, or write a description that's too short for good SEO.

**Solution:** This workflow automatically reviews every new article pushed to `content/**` and creates an issue with findings.

```markdown
---
on:
    push:
        branches: [main]
        paths:
            - "content/**"

permissions:
    contents: read
    issues: read
    pull-requests: read

engine: claude
model: sonnet

safe-outputs:
    create-issue:
        title-prefix: "[Article Review] "
        labels: [content-review]

tools:
    github:
---

# Article Quality Reviewer

When new or modified blog articles are pushed to the `main` branch,
review them for quality and consistency.

## Required Frontmatter Fields

Every blog article must have ALL of these fields:

- `title` (string)
- `description` (string) - should be 120-160 characters for optimal SEO
- `image` (string, valid URL)
- `keywords` (array of strings) - at least 3
- `type` (string) - usually `page`
- `blog` (string) - usually `post`
- `published` (string) - human-readable format like "2nd March 2025"
- `readTime` (number) - typically between 3 and 20
- `author` (string) - should be "Aleksandar Trpkovski"
- `articleTags` (array of strings) - exactly 3 tags

## What to Review

1. Identify changed files in `content/` from the most recent push
2. Validate frontmatter completeness and types
3. Check SEO quality (description length, keyword count, title length)
4. Check tag consistency (exactly 3 from established list)
5. Check external links include `target="_blank"` and `rel="noopener noreferrer"`
6. Flag very short articles (under 500 words) or very long ones (over 5000 words)

## Output Format

Create a single issue with findings for each article, including
a quality score: Excellent / Good / Needs Attention.
```

### Workflow 2: Weekly Content Health Report

**Problem:** With over 44 articles spanning 5 years, it's hard to keep track of publishing trends, which topics are underrepresented, or which articles are missing audio summaries.

**Solution:** A weekly report generated as a GitHub issue.

```markdown
---
on:
    schedule: weekly on monday around 9am utc+11
    workflow_dispatch:

permissions:
    contents: read
    issues: read
    pull-requests: read

engine: claude
model: sonnet

safe-outputs:
    create-issue:
        title-prefix: "[Weekly Report] "
        labels: [report]
        close-older-issues: true
        expires: 14d

tools:
    github:
---

# Weekly Content Health Report

Generate a comprehensive weekly health report for the blog.

## What to Analyze

1. **Publishing Cadence** - Articles per year, current month vs previous,
   longest gap between publications
2. **Tag Distribution** - Most/least covered topics, underrepresented areas
3. **Audio Summary Coverage** - Cross-reference articles in `content/`
   with audio summaries in `audio-summary/`
4. **SEO Health Check** - Short descriptions, missing keywords,
   overly long titles
5. **Recent Activity** - Latest commits, open issues, merged PRs

## Report Format

Structure as a well-formatted issue with an Executive Summary,
each section as a separate heading, tables where appropriate,
and 3-5 actionable Recommendations at the end.
```

### Workflow 3: Issue Triage

**Problem:** When someone opens an issue on my blog's repository - a bug report, a content request, a typo fix - I want them to get a quick, helpful response even when I'm not available.

**Solution:** Automatic triage with labels and a first-response comment.

```markdown
---
on:
    issues:
        types: [opened, reopened]

permissions:
    contents: read
    issues: read
    pull-requests: read

engine: claude
model: sonnet

safe-outputs:
    add-comment: {}
    add-labels:
        allowed: [bug, content-request, enhancement, typo, question]

tools:
    github:
---

# Blog Issue Triage

When a new issue is opened or reopened, analyze it and
provide an initial response with appropriate categorization.

## What to Do

1. Read the issue carefully
2. Research the codebase for context
3. Apply exactly ONE label from the allowed list
4. Leave a helpful comment that includes:
    - Acknowledgment of the issue
    - Your analysis (what you found in the codebase)
    - A friendly note that Aleksandar will review it soon

## Tone

Be friendly, helpful, and professional. Thank the person
for opening the issue.
```

### Workflow 4: PR Content Reviewer

**Problem:** When a pull request modifies blog articles, I want automated feedback on frontmatter validity, formatting consistency, and link safety.

```markdown
---
on:
    pull_request:
        types: [opened, synchronize]

permissions:
    contents: read
    issues: read
    pull-requests: read

engine: claude
model: sonnet

safe-outputs:
    add-comment: {}

tools:
    github:
---

# Pull Request Content Reviewer

When a pull request is opened or updated, review the changes
for quality and consistency.

## Review Checklist for Content Changes

1. All required frontmatter fields present with correct types
2. `articleTags` has exactly 3 entries
3. `description` is 120-160 characters
4. Code blocks specify a language for syntax highlighting
5. External links include `target="_blank"` and `rel="noopener noreferrer"`

## Review Checklist for Code Changes

1. TypeScript type safety and Vue 3 Composition API patterns
2. Consistent use of Tailwind CSS utility classes
3. Proper ARIA attributes and semantic HTML

## Comment Format

Post a single review comment with categorized findings
and an overall assessment: Looks Good / Minor Issues / Needs Attention.
```

### Workflow 5: CI Doctor (ChatOps)

**Problem:** When a build fails in CI, debugging means opening the Actions tab, finding the failed run, expanding the logs, and reading through them. It's tedious.

**Solution:** Comment `/fix` on a PR and the agent investigates for you.

```markdown
---
on:
    slash_command:
        name: fix

permissions:
    contents: read
    actions: read
    pull-requests: read
    issues: read

engine: claude
model: sonnet

safe-outputs:
    add-comment: {}
    create-pull-request:
        title-prefix: "[CI Fix] "
        labels: [ci-fix]

tools:
    github:
---

# CI Doctor

When someone comments `/fix` on a pull request or issue,
investigate failing CI checks and propose fixes.

## What to Do

1. Find failing workflow runs associated with the PR
2. Analyze failure logs to identify the specific error
3. Research the codebase for context
4. Post a comment with:
    - **Diagnosis** - what failed and why
    - **Root Cause** - the underlying issue
    - **Suggested Fix** - specific code changes needed
    - **Prevention** - how to avoid this in the future
```

Originally this workflow listened to every `issue_comment` and its first instruction was "only act when the first line of the comment is `/fix`". With `slash_command`, the compiler handles that check, so the workflow doesn't even start for other comments - and doesn't spend any AI credits on them.

### Workflow 6: Stale Content Detector

**Problem:** Technical blog content goes stale quickly. Articles about Vue 2, Node 16, or old API patterns might mislead readers if left without a disclaimer.

**Solution:** A monthly audit that identifies potentially outdated content.

```markdown
---
on:
    schedule:
        - cron: "0 9 1 * *"
          timezone: "Australia/Melbourne"
    workflow_dispatch:

permissions:
    contents: read
    issues: read
    pull-requests: read

engine: claude
model: sonnet

safe-outputs:
    create-issue:
        title-prefix: "[Content Freshness] "
        labels: [maintenance]
        close-older-issues: true
        expires: 30d

tools:
    github:
---

# Stale Content Detector

Perform a monthly audit of all blog articles to identify
content that may be outdated.

## What to Analyze

1. **Age-Based Staleness** - Articles about fast-moving technologies
   (Vue.js, Node.js, AI) older than 18 months are high risk
2. **Version References** - Scan for specific version numbers,
   deprecated APIs, pinned package versions
3. **Technology Lifecycle** - Flag Vue 2 content, end-of-life
   Node.js versions, rapidly evolving AI libraries

## Report Format

Create a single issue organized by priority:
High (misleading if left as-is), Medium (would benefit from refresh),
and Low (keep on radar). End with summary statistics.
```

## Looking Ahead

GitHub Agentic Workflows is generally available now, but it hasn't slowed down. New releases land every week or two, older compiled workflows can be blocked until you recompile, and in the ten months since I first wrote this article the engine list, the authentication options and the safe-output catalogue have all changed. Budget time for a regular upgrade - and check your workflow runs every so often, because, as I found out, a broken agentic workflow fails quietly.

What I find most interesting is still the security architecture. The read-only-by-default model with safe outputs as controlled write channels is a thoughtful approach, and it has only got stronger: a threat-detection job now reviews what the agent wants to do before it happens, the firewall covers the model provider's own web tools, and spending is capped by default. The agent can analyse your entire repository, reason about what needs to happen, and propose changes - but it can never directly modify anything without going through the approved channels.

For my blog, these six workflows handle tasks that I used to do manually (or more often, forgot to do entirely). The article quality reviewer catches mistakes before they go live. The weekly report gives me a bird's-eye view I'd never take the time to generate myself. The issue triage provides immediate responses to anyone who opens an issue, even when I'm not at my desk. And moving them from Copilot to Claude took two lines of frontmatter per workflow, a recompile, and one secret.

If you want to explore further, the official documentation is at <a href="https://github.github.com/gh-aw/" target="_blank" rel="noopener noreferrer">github.github.com/gh-aw</a>, and there's a sample pack of ready-to-use workflows at <a href="https://github.com/githubnext/agentics" target="_blank" rel="noopener noreferrer">github.com/githubnext/agentics</a>. The six workflows I built for this blog are in the <a href="https://github.com/Suv4o/personal-blog-2023" target="_blank" rel="noopener noreferrer">repository</a> under `.github/workflows/`.

Happy automating!
