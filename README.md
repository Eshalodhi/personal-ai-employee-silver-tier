# AI Employee Vault — Silver Tier

**Personal AI Employee System** | Hackathon Submission | February 2026

---

## Author

- **Name:** Esha Khan
- **Tier:** Silver
- **Date:** February 2026
- **Tools Used:** Claude Code + Python + Node.js + Gmail API + Windows Task Scheduler + Obsidian

---

## Project Overview

AI Employee Vault is a local-first, file-driven personal AI assistant that operates as a **digital employee**. It monitors incoming files and emails, automatically categorises and prioritises them, processes tasks through a structured workflow, enforces human approval for sensitive actions, and maintains a live dashboard with full audit logging.

The system is built around **safety and transparency** — every action is logged, no files are ever deleted (only moved), and human approval is required before any external action (email, payment, etc.) is taken.

---

## Silver Tier Features (What's New)

### 1. Human-in-the-Loop (HITL) Approval Workflow
All sensitive actions require explicit human approval before execution:
- AI creates an approval request file in `Pending_Approval/`
- Human reviews and moves the file to `Approved/` or `Rejected/`
- AI detects the decision and executes (or skips) accordingly
- Full audit trail preserved in `Done/`

### 2. Gmail Integration via MCP Server
- **Gmail Watcher** (`gmail_watcher.py`) — polls inbox every 5 minutes, converts emails to task files in `Needs_Action/`
- **Email MCP Server** (`mcp_servers/email_mcp/`) — Node.js MCP server exposing a `send_email` tool to Claude Code via the Gmail API
- **Verified end-to-end** — two real emails sent and received during testing

### 3. Windows Task Scheduler Automation
Three scheduled tasks automate the AI Employee's daily workflow:
- **8:00 AM** — Morning briefing (pending tasks + recent emails)
- **Every 2 hours** — Process pending emails in `Needs_Action/`
- **8:00 PM** — End-of-day summary + Dashboard update

### 4. Planning Capability
- `PLAN_CREATOR_SKILL` — AI can create and track multi-step plans in `Plans/`
- `PLAN_gmail_integration_2026-02-16.md` — Full 5-step Gmail integration plan, now complete

---

## Architecture

```
┌──────────────────────────────────────────────────────────────┐
│                      USER / HUMAN                            │
│   Drops files · Approves actions · Reviews dashboard        │
└───────────┬──────────────────────┬───────────────────────────┘
            │                      │ approves/rejects
            ▼                      ▼
┌───────────────────┐   ┌──────────────────────────┐
│ FILESYSTEM WATCHER│   │   HITL APPROVAL WORKFLOW  │
│  (Python/watchdog)│   │ Pending_Approval/ → Done/ │
│  DropFolder/ →    │   └──────────────┬────────────┘
│  Needs_Action/    │                  │
└─────────┬─────────┘                  │
          │                            │
          ▼                            ▼
┌─────────────────────────────────────────────────────────────┐
│                  AI EMPLOYEE (Claude Code)                   │
│                                                             │
│  Skills:                     MCP Tools:                     │
│  ├── FILE_PROCESSOR_SKILL    ├── send_email (Gmail API)     │
│  ├── HITL_APPROVAL_SKILL     └── (future: calendar, tasks)  │
│  ├── PLAN_CREATOR_SKILL                                     │
│  ├── DASHBOARD_UPDATER_SKILL                                │
│  └── LOGGER_SKILL                                           │
│                                                             │
│  Reads Company_Handbook.md for all policy decisions         │
└──────────────────┬──────────────────────────────────────────┘
                   │
          ┌────────┴────────┐
          ▼                 ▼
┌──────────────────┐  ┌─────────────────────────────┐
│  GMAIL WATCHER   │  │  EMAIL MCP SERVER (Node.js)  │
│  gmail_watcher.py│  │  mcp_servers/email_mcp/      │
│  Reads inbox →   │  │  send_email tool via Gmail   │
│  Needs_Action/   │  │  API (OAuth 2.0)             │
└──────────────────┘  └─────────────────────────────┘
```

---

## Complete Feature List

### Bronze Tier (Foundation)
- [x] **Structured Vault** — 9 organised folders for task lifecycle management
- [x] **Company Handbook** — Rules, approval thresholds, safety guidelines
- [x] **Dashboard** — Live status with pending/completed counts, recent activity, system health
- [x] **Filesystem Watcher** — Python script monitoring DropFolder with watchdog
- [x] **File Processing Workflow** — Detect → Read → Analyse → Act → Update → Move → Log
- [x] **Priority Detection** — Emergency keyword scanning (urgent, asap, critical, etc.)
- [x] **Agent Skills** — Modular skill definitions for core operations
- [x] **Audit Logging** — Structured daily logs with timestamps and action details
- [x] **Safety Rules** — Never delete, always log, human-in-the-loop for sensitive actions

### Silver Tier (This Submission)
- [x] **HITL Approval Workflow** — Full approval lifecycle (request → review → execute/reject → archive)
- [x] **Gmail Watcher** — Python script polling inbox, creating task files in Needs_Action/
- [x] **Email MCP Server** — Node.js MCP server with `send_email` tool via Gmail API
- [x] **Email Send Verified** — Two real emails sent to esha7392@gmail.com (msg IDs: 19c6e84d3e1e419d, 19c6e9c0ac712f6b)
- [x] **Task Scheduler Automation** — 3 scheduled .bat scripts with logging and error handling
- [x] **Planning Skill** — PLAN_CREATOR_SKILL with full Gmail integration plan tracked to completion
- [x] **OAuth 2.0 Integration** — Token auto-refresh, shared credentials between python and Node.js

---

## File Structure

```
AI_Employee_Vault/
│
├── Dashboard.md                    # Live system status and activity feed
├── Company_Handbook.md             # All rules and policies for the AI
├── README.md                       # This file
│
├── filesystem_watcher.py           # Bronze: watches DropFolder/ for new files
├── gmail_watcher.py                # Silver: watches Gmail inbox every 5 min
├── credentials.json                # Google OAuth 2.0 credentials (gitignored)
├── token.json                      # OAuth token with auto-refresh (gitignored)
├── requirements.txt                # Python deps: watchdog, google-auth, etc.
│
├── mcp_servers/
│   └── email_mcp/                  # Silver: Node.js MCP server
│       ├── index.js                # MCP server — exposes send_email tool
│       ├── package.json
│       └── README.md
│
├── scheduled_tasks/                # Silver: Windows Task Scheduler scripts
│   ├── morning_briefing.bat        # 8:00 AM daily briefing
│   ├── process_emails.bat          # Every 2 hours — process Needs_Action/
│   ├── daily_summary.bat           # 8:00 PM — end-of-day summary
│   ├── CREATE_TASKS.md             # Step-by-step Task Scheduler setup guide
│   └── logs/                       # Auto-created, timestamped run logs
│
├── Skills/                         # Agent skill definitions (markdown)
│   ├── FILE_PROCESSOR_SKILL.md
│   ├── DASHBOARD_UPDATER_SKILL.md
│   ├── LOGGER_SKILL.md
│   ├── HITL_APPROVAL_SKILL.md      # Silver: full approval lifecycle
│   └── PLAN_CREATOR_SKILL.md       # Silver: planning capability
│
├── Plans/
│   └── PLAN_gmail_integration_2026-02-16.md   # 5-step Gmail plan (complete)
│
├── Needs_Action/                   # Pending tasks awaiting processing
├── Done/                           # Completed tasks and resolved approvals
├── Logs/                           # Daily audit logs (YYYY-MM-DD.md)
├── Pending_Approval/               # HITL: items awaiting human decision
├── Approved/                       # HITL: human-approved items (transient)
└── Rejected/                       # HITL: rejected items (transient)
```

---

## Setup Instructions

### Prerequisites

- Python 3.8+
- Node.js 18+
- Claude Code CLI (`npm install -g @anthropic-ai/claude-code`)
- Google Cloud project with Gmail API enabled + OAuth 2.0 credentials
- (Optional) Obsidian for vault visualisation

### 1. Python Setup (File Watcher + Gmail Watcher)

```bash
pip install -r requirements.txt
```

Start the filesystem watcher:
```bash
python filesystem_watcher.py
```

Start the Gmail watcher (requires credentials.json + first-run OAuth):
```bash
python gmail_watcher.py
```

### 2. Email MCP Server Setup

```bash
cd mcp_servers/email_mcp
npm install
```

The MCP server is configured in `.claude/mcp_config.json` and starts automatically when Claude Code runs.

### 3. Windows Task Scheduler

Follow the step-by-step guide in `scheduled_tasks/CREATE_TASKS.md` to register the three automation tasks:

| Task | Time | Purpose |
|------|------|---------|
| Morning Briefing | 8:00 AM daily | Pending tasks + recent emails summary |
| Process Emails | Every 2 hours | Triage Needs_Action/ inbox |
| Daily Summary | 8:00 PM daily | End-of-day stats + Dashboard update |

### 4. Process Tasks with Claude Code

```bash
# Process pending files
claude "Process all pending files in Needs_Action using FILE_PROCESSOR_SKILL"

# Check and execute approved actions
claude "Check Approved folder and execute"

# Morning briefing
claude "Generate morning briefing with pending tasks and recent emails"
```

---

## HITL Approval Workflow — How It Works

```
1. AI wants to send email / take sensitive action
        ↓
2. Creates APPROVAL_*.md in Pending_Approval/
        ↓
3. Human reviews the request
        ↓
   ┌────────────┬────────────┐
   ▼            ▼            ▼
Approved/   Rejected/    (wait — expires 24h)
   ↓            ↓            ↓
AI executes  AI skips    AI logs timeout
   ↓            ↓
 Done/        Done/
(audit trail preserved)
```

All resolved approvals are archived in `Done/` for a complete audit trail.

---

## Live Test Results

### Email Sends (Silver Tier — Verified)

| # | Subject | Recipient | Status | Gmail Msg ID |
|---|---------|-----------|--------|-------------|
| 1 | Test MCP Server | esha7392@gmail.com | Sent | `19c6e84d3e1e419d` |
| 2 | Silver Demo Test | esha7392@gmail.com | Sent | `19c6e9c0ac712f6b` |

### File Processing (Bronze Tier — Verified)

| # | File | Priority | Status |
|---|------|----------|--------|
| 1 | `FILE_test_doc_2026-02-15.md` | normal | Done |
| 2 | `FILE_urgent_client_request_2026-02-15.md` | **high** | Done |
| 3 | `FILE_final_test_2026-02-15.md` | normal | Done |

---

## Agent Skills Reference

| Skill | Purpose |
|-------|---------|
| `FILE_PROCESSOR_SKILL` | Detect → Analyse → Categorise → Move → Log |
| `HITL_APPROVAL_SKILL` | Approval request lifecycle with expiry and audit trail |
| `PLAN_CREATOR_SKILL` | Multi-step planning with dependency tracking |
| `DASHBOARD_UPDATER_SKILL` | Keep Dashboard.md current with all activity |
| `LOGGER_SKILL` | Structured ISO 8601 audit logs in Logs/ |

---

## Key Design Decisions

1. **File-based communication** — Every component talks via markdown files. No databases, no APIs between internal components. Fully transparent and human-readable.

2. **Skills as markdown** — Agent behaviours are defined as structured `.md` files the AI reads as instructions, making them easy to update, version, and audit.

3. **Safety-first** — "Never delete, always log, always approve external actions." These rules are in `Company_Handbook.md` and enforced by `HITL_APPROVAL_SKILL`.

4. **MCP for capabilities** — The Email MCP Server gives Claude Code a real `send_email` tool, extending its capabilities without modifying core system files.

5. **Shared OAuth credentials** — `gmail_watcher.py` and `mcp_servers/email_mcp/index.js` share the same `credentials.json` and `token.json` with automatic token refresh.

---

## Future Improvements (Gold Tier)

- **Attachment handling** — Process email attachments as vault files
- **Reply drafting** — AI drafts email replies, routes through HITL for approval
- **Calendar integration** — Read/write Google Calendar events
- **Multi-inbox support** — Monitor multiple Gmail accounts
- **Webhook triggers** — Real-time email processing instead of polling
- **Obsidian plugin** — Custom plugin for in-app dashboard and approval management
- **Notification system** — Desktop/mobile push notifications for high-priority items
- **Cross-platform scheduling** — cron support for Linux/macOS

---

*Built with Claude Code | Silver Tier v0.1 | February 2026*
