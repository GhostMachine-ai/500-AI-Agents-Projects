# Daily Workflow — 500 AI Agents Projects

> Copy this template each day. Replace the date and fill in every section as you work.

---

## Date: <!-- YYYY-MM-DD -->

---

## 1. Morning Standup (5 min)

### What did I ship yesterday?
- [ ] <!-- e.g., Added AutoGen multi-agent example for healthcare -->

### What am I building today?
- [ ] <!-- Primary task -->
- [ ] <!-- Secondary task (if any) -->

### Any blockers?
- <!-- None / describe blocker -->

---

## 2. Today's Focus Area

Mark the primary framework or domain you are working in today.

| Category          | Frameworks / Tools                  | Active today? |
|-------------------|--------------------------------------|:-------------:|
| Multi-Agent       | CrewAI, AutoGen, Agno               | [ ]           |
| Graph / State     | LangGraph, LangChain                | [ ]           |
| MCP / Tooling     | FastMCP, MCP Servers                | [ ]           |
| Research / Docs   | README, CONTRIBUTION.md, notes      | [ ]           |
| Course Content    | crewai_mcp_course lessons           | [ ]           |
| Other             | <!-- describe -->                   | [ ]           |

---

## 3. Task Tracker

### High Priority
- [ ] <!-- task -->
- [ ] <!-- task -->

### Medium Priority
- [ ] <!-- task -->
- [ ] <!-- task -->

### Low Priority / Nice-to-have
- [ ] <!-- task -->

---

## 4. AI Agent Development Log

Use one entry per agent or feature you work on.

```
Agent / Feature :
Framework       : CrewAI | AutoGen | Agno | LangGraph | Other
Industry        : Healthcare | Finance | Education | Other
Status          : Draft | In Progress | Review | Done
Repo / PR link  :
Notes           :
```

---

## 5. Contribution Checklist

Before opening a PR, verify each item below. See [CONTRIBUTION.md](./CONTRIBUTION.md) for full guidelines.

- [ ] Folder named correctly (`<framework>_<use_case>_agent/`)
- [ ] `README.md` present inside the project folder
- [ ] `requirements.txt` or `pyproject.toml` included
- [ ] No hard-coded API keys or secrets
- [ ] Code runs end-to-end without errors
- [ ] Docstrings / inline comments added where non-obvious
- [ ] Large models / datasets excluded from the commit
- [ ] License header or `LICENSE` file present

---

## 6. Git Workflow

```bash
# Start work on a new feature
git checkout -b feature/<short-name>

# Stage and commit
git add <files>
git commit -m "feat: <what it does and why>"

# Push
git push -u origin feature/<short-name>

# Keep branch up to date with main
git fetch origin main
git rebase origin/main
```

### Today's commits
| Hash (short) | Message |
|---|---|
| <!-- abc1234 --> | <!-- feat: added ... --> |

---

## 7. Research & Learning Notes

### Articles / Papers read
- <!-- Title — key takeaway -->

### New frameworks / libraries explored
- <!-- Name — one-line summary -->

### Prompting / Agent design insights
- <!-- Observation -->

---

## 8. Quick-Reference Links

| Resource | Path / URL |
|---|---|
| Main catalog | [README.md](./README.md) |
| Contribution guide | [CONTRIBUTION.md](./CONTRIBUTION.md) |
| CrewAI MCP course | [crewai_mcp_course/](./crewai_mcp_course/) |
| GitHub repo | https://github.com/GhostMachine-ai/500-AI-Agents-Projects |
| CrewAI docs | https://docs.crewai.com |
| AutoGen docs | https://microsoft.github.io/autogen |
| LangGraph docs | https://langchain-ai.github.io/langgraph |
| Agno docs | https://docs.agno.com |

---

## 9. End-of-Day Review (5 min)

### What got done?
- [ ] <!-- completed item -->

### What carries over to tomorrow?
- [ ] <!-- item -->

### One thing I learned today
> <!-- Write it here — even a single sentence counts -->

### Energy / focus level today (1-5): ___

---

## 10. Tomorrow's Top 3

1. <!-- Most important task -->
2. <!-- Second most important -->
3. <!-- Third -->

---

*Template lives at `DAILY_WORKFLOW.md` in the repo root. Duplicate it, rename the copy with today's date, and commit it to keep a running log.*
