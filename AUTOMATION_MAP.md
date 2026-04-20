# AUTOMATION_MAP.md - Playmaker OS x MCP Stack

> **Version:** 1.0  
> **Last Updated:** 2026-04-19  
> **Maintainer:** Carlos Ramos  
> **Status:** Active

---

## 1. Overview

Playmaker OS is an operator-grade reasoning and automation system built for content production, coaching operations, and project management workflows. It connects a modular prompt library, editorial pipelines, and task execution layers through the **Model Context Protocol (MCP)** - enabling AI agents to read, write, and act across tools without manual bridging.

**Design principles:**

- **Modular** - Every layer is independently replaceable and testable.
- **Operator-grade** - Built for daily execution pressure, not demos.
- **Deterministic** - Workflows produce predictable outputs with explicit verification flags.
- **Platform-portable** - Core logic lives in Markdown and structured data, not locked inside any single tool.

**Primary domains served:**

| Domain | Examples |
|---|---|
| Editorial and Publishing | Playmaker Magazine content pipeline, brand kit assets |
| Coaching and Training | Youth athlete assessments, session planning, evaluation forms |
| Project Management | Capital project tracking, procurement sequencing, permitting |
| Workflow Automation | Scheduled tasks, batch processing, Notion sync |

---

## 2. OS Layers

Playmaker OS is organized into five functional layers. Each layer has a clear responsibility boundary and communicates through defined interfaces.

| Layer | Name | Responsibility | Key Components |
|---|---|---|---|
| L5 | Interface | User-facing surfaces and input capture | Notion workspaces, iPhone Shortcuts, Home Screen widgets, CLI scripts |
| L4 | Orchestration | Scheduling, sequencing, and trigger management | Windows Task Scheduler, Copilot Tasks, Apple Shortcuts, cron jobs |
| L3 | Reasoning | Prompt execution, chain-of-thought, self-correction | Claude meta-skills, Copilot prompt library, test-driven prompting engine |
| L2 | MCP Integration | Tool-to-agent connectivity and protocol routing | MCP servers, OAuth/token management, capability negotiation |
| L1 | Data and Execution | Raw compute, file I/O, API calls, script runtime | PowerShell, Python, local file system, REST APIs, Notion API |

---

## 3. MCP Servers

MCP servers expose tool capabilities to reasoning agents over a standardized protocol.

| MCP Server | Transport | Capability | Target Systems |
|---|---|---|---|
| mcp-notion | stdio | Read/write Notion databases, pages, blocks | Notion workspaces (editorial, coaching, PM) |
| mcp-filesystem | stdio | Read/write/search local files | Project directories, template libraries, asset folders |
| mcp-github | stdio | Repo management, issues, PRs, file commits | Playmaker OS repo, documentation, version control |
| mcp-browser | stdio | Web navigation, form filling, data extraction | Research, content sourcing, service interaction |
| mcp-calendar | stdio | Event CRUD, scheduling, conflict detection | Google Calendar, Outlook Calendar |
| mcp-email | stdio | Search, read, compose, send | Gmail, Outlook |
| mcp-memory | stdio | Persistent fact storage and retrieval | Cross-session preferences, contact details, project context |
| mcp-taskscheduler | stdio | Create/update/delete scheduled automations | Windows Task Scheduler, cron |

---

## 4. Automation List

Each automation is tagged by domain, trigger type, and execution layer.

### 4.1 Editorial and Publishing

| ID | Automation | Trigger | Layers | MCP Servers |
|---|---|---|---|---|
| ED-01 | Draft content from editorial brief | Manual / Scheduled | L3 > L2 > L1 | mcp-notion, mcp-filesystem |
| ED-02 | Apply brand kit formatting to draft | On draft completion | L3 > L1 | mcp-filesystem |
| ED-03 | Publish-ready export (Markdown to platform) | Manual | L4 > L1 | mcp-filesystem, mcp-github |
| ED-04 | Editorial calendar sync to Notion | Daily (scheduled) | L4 > L2 > L1 | mcp-notion, mcp-calendar |
| ED-05 | Content audit - flag stale or incomplete assets | Weekly (scheduled) | L4 > L3 > L2 | mcp-notion, mcp-filesystem |

### 4.2 Coaching and Training

| ID | Automation | Trigger | Layers | MCP Servers |
|---|---|---|---|---|
| CO-01 | Generate session plan from template and athlete data | Manual | L3 > L2 > L1 | mcp-notion, mcp-filesystem |
| CO-02 | Score and summarize athlete assessment forms | On form submission | L3 > L1 | mcp-notion |
| CO-03 | Parent communication - progress update email | Weekly (scheduled) | L4 > L3 > L2 | mcp-email, mcp-notion |
| CO-04 | Practice schedule to calendar event creation | On schedule update | L4 > L2 | mcp-calendar, mcp-notion |
| CO-05 | Drill library search and recommendation | Manual | L3 > L2 | mcp-notion, mcp-memory |

### 4.3 Project Management

| ID | Automation | Trigger | Layers | MCP Servers |
|---|---|---|---|---|
| PM-01 | Daily project status digest | Daily (scheduled) | L4 > L3 > L2 | mcp-notion, mcp-email |
| PM-02 | RFI/submittal tracker update from email | On email receipt | L4 > L2 > L1 | mcp-email, mcp-notion |
| PM-03 | Procurement sequencing - dependency check | On milestone update | L3 > L2 | mcp-notion |
| PM-04 | Permit status check and notification | Weekly (scheduled) | L4 > L3 > L2 | mcp-browser, mcp-email |
| PM-05 | Meeting notes to action items to Notion tasks | On meeting end | L3 > L2 > L1 | mcp-notion, mcp-calendar |

### 4.4 System and Workflow

| ID | Automation | Trigger | Layers | MCP Servers |
|---|---|---|---|---|
| SY-01 | Prompt library version sync to GitHub | On commit / scheduled | L4 > L2 > L1 | mcp-github, mcp-filesystem |
| SY-02 | Memory consolidation - dedupe and prune facts | Weekly (scheduled) | L4 > L3 > L2 | mcp-memory |
| SY-03 | Notion dashboard rebuild from templates | Manual | L3 > L2 > L1 | mcp-notion, mcp-filesystem |
| SY-04 | Backup - export Notion workspace to Markdown | Weekly (scheduled) | L4 > L2 > L1 | mcp-notion, mcp-filesystem |
| SY-05 | Health check - verify all MCP server connections | Daily (scheduled) | L4 > L2 | All servers |

---

## 5. Integration Map

### 5.1 Cross-Domain Integration Points

| Junction | Domains Connected | Shared Data | MCP Servers Involved |
|---|---|---|---|
| Editorial to Calendar | Editorial, Coaching | Publish dates, session schedules | mcp-notion, mcp-calendar |
| Email to Notion | PM, Coaching | RFIs, parent updates, action items | mcp-email, mcp-notion |
| GitHub to Filesystem | System, Editorial | Prompt versions, template exports | mcp-github, mcp-filesystem |
| Memory to Reasoning | All | Preferences, athlete data, project context | mcp-memory |
| Calendar to Email | Coaching, PM | Schedule confirmations, meeting follow-ups | mcp-calendar, mcp-email |

### 5.2 Dependency Chain - Example Walkthrough

**Scenario:** Weekly coaching progress update (CO-03)

1. L4 - Task Scheduler fires weekly trigger (Saturday 8:00 AM)
2. L3 - Reasoning layer loads coaching prompt template
3. L2 - mcp-notion: Pull athlete assessment scores from Notion DB
4. L3 - Reasoning layer generates personalized progress summaries
5. L2 - mcp-email: Compose and draft parent update emails
6. L5 - Notification surfaces in Notion dashboard for review
7. L4 - On operator approval then mcp-email: Send

---

## Appendix: File Structure

```
playmaker-os/
  AUTOMATION_MAP.md      <- You are here
  README.md
  prompts/
    editorial/
    coaching/
    pm/
    meta/
  templates/
    notion/
    forms/
    exports/
  scripts/
    powershell/
    python/
  mcp-config/
    servers.json
  .github/
    workflows/
```

---

**License:** Private - Playmaker OS  
**Contact:** Carlos Ramos
