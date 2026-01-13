# Cowork dropped yesterday. Here's what we need to build.

Anthropic just released Cowork — Claude Code's capabilities, but for everyone.

Not just developers. Your manager. Your mom. Anyone with a Mac and $200/month.

This is huge. And nobody knows how to use it yet.

## What Makes This Different

Cowork isn't a chatbot. It's an **agent** with real file access and autonomy.

You point it at a folder and say "organize my finances from 6 months of receipts."

It doesn't just write code. It executes. Reads files. Creates spreadsheets. Renames things. Makes decisions.

For the first time, consumers have access to the same agentic power developers got with Claude Code.

But built on the Claude Agent SDK that powers Claude Code, Cowork brings autonomous file manipulation to non-technical users through a research preview for Claude Max subscribers.

## The Problem We're Not Talking About

Here's what's going to happen in 2 weeks:

Someone asks Cowork to "organize 500 files by project and date."

After 100 operations, Cowork's context fills up. It forgets the original goal.

Half the files are in `/organized/`, half aren't. Duplicates exist. The user doesn't know why.

Reddit thread: "Cowork is broken, it stopped working."

**It's not broken. It hit a context limit.**

But non-technical users don't know that. They just know it failed.

### The Scenario

Imagine this workflow:

1. User: "Organize my Downloads folder — 6 months of receipts, screenshots, and PDFs"
2. Cowork starts: reads files, categorizes, creates folders
3. Operation 50: Creates `/Receipts/2025/January/`
4. Operation 100: Still processing, context at 70%
5. Operation 150: Context at 95%, starting to forget the original structure
6. Operation 200: **Auto-compact triggered** — loses some organizational decisions
7. Result: Half-organized folder, inconsistent naming, missing files

User thinks: "AI isn't ready yet."

Reality: Just needed better memory management.

## Why This Is Worse Than Claude Code

Developers know to:
- Check context usage with `/context`
- Break work into smaller tasks
- Save state to files
- Debug when things break

Normal users don't. They'll hit the limit, get confused, and abandon it.

**We need to solve this before it becomes "Cowork doesn't work for complex tasks."**

## What I Think We Need

### 1. Planning Templates

Auto-generate files that track state:

**`task_plan.md`** — What's the goal? What phases? Where are we?
```markdown
Goal: Organize Downloads by type and date
Phase 1: Scan and categorize (complete)
Phase 2: Create folder structure (in progress)
Phase 3: Move files (pending)
```

**`progress_log.md`** — What's been done?
```markdown
- Created 15 folders
- Moved 89 receipts to /Receipts/2025/
- Renamed 23 files with proper dates
```

**`decisions.md`** — Why did we make choices?
```markdown
- Receipts → /Receipts/YYYY/Month/ structure
- Screenshots → Keep in /Screenshots/ flat (user preference)
- PDFs → Categorize by detected content
```

Make context persistent **without the user thinking about it.**

### 2. Session Handoff Mechanisms

When context hits 80%, auto-create a resume prompt:

```
Read task_plan.md and progress_log.md to understand current state.
Continue from Phase 2: moving remaining files.
Do not re-organize already processed folders.
```

Users start fresh session. No memory loss.

### 3. Skills for Common Workflows

Not code skills. **Workflow skills**:

- "Organize downloads by type and date"
- "Create expense report from receipt images"
- "Consolidate notes from 10 docs into one report"
- "Sort photos by date and event"
- "Clean up desktop into logical folders"

Each skill includes planning patterns so it doesn't lose track.

### 4. Early Warning System

Notify users **before** hitting the wall:

> "Context at 70%. I've made good progress — should I save state and continue in a new session for better results?"

Give them the choice. Explain why.

## The Skills Question

Cowork mentions "skills" in the announcement but **no documentation exists yet.**

Questions I have:
- Same SKILL.md format as Claude Code?
- Can we install from claude-plugins.dev or skillsmp.com?
- Is there a `~/.claude/cowork/` directory?
- How do skills get invoked for non-technical users?
- Are skills auto-triggered like in Claude Code?

**If you have Mac + Claude Max, let's test this.**

## What I'm Building

I built [`planning-with-files`](https://github.com/OthmanAdi/planning-with-files) for Claude Code — file-based memory for complex tasks.

It uses 3 files (task_plan.md, findings.md, progress.md) to persist state across sessions.

**I'm adapting it for Cowork** because I think this problem hits Day 2.

But I can't do this alone. I need:

- **Beta testers** with Cowork access (Mac + Claude Max)
- **Workflow ideas** from different domains
- **Feedback** on what planning patterns make sense for non-coders
- **Collaborators** who want to build Cowork skills

## Open Questions for You

### 1. Visibility
Should planning files be **visible** (users see them in their folder) or **hidden** (background persistence, like .DS_Store)?

**Visible pros:** Transparency, users can edit them
**Visible cons:** Clutter, confusion

**Hidden pros:** Clean UX, just works
**Hidden cons:** Magic, less user control

### 2. What Workflows Need This Most?

I'm thinking:
- File organization projects (downloads, photos)
- Multi-document research (consolidate PDFs)
- Expense tracking (receipt → spreadsheet)
- Report generation (notes → formatted doc)
- Email cleanup and categorization

**What am I missing?**

### 3. How Do We Explain Context Limits?

Do non-technical users understand "context limits"?

Or do we need a different metaphor:
- "Working memory" (like human RAM)
- "Active focus" (can only juggle so much)
- "Session length" (like a meeting that needs a break)

**What resonates?**

### 4. Marketplace Strategy

Should there be:
- **Cowork-specific marketplace** (dedicated, curated)
- **Extend existing ones** (claude-plugins.dev, skillsmp.com)
- **Built into Claude app** (official only)

What's the right approach?

## Predictions

Here's what I think happens:

**Week 1:** Honeymoon phase, simple tasks work great
**Week 2:** "Cowork forgot my task" Reddit posts start
**Week 3:** Someone builds a Cowork → Notion connector
**Month 1:** First Cowork skills marketplace launches
**Month 2:** Anthropic releases official skills documentation

**We're in Week 1. The window to shape best practices is NOW.**

## Controversial Takes

Let me throw some ideas out for discussion:

1. **Cowork without memory management is like giving someone a Ferrari without brakes.**
   Powerful, but dangerous without guardrails.

2. **Non-technical users will blame AI when it's actually context limits.**
   This could hurt Cowork adoption if we don't solve it.

3. **We have 2 weeks before bad habits solidify.**
   After that, changing user expectations is 10x harder.

4. **The best Cowork skills won't feel like "coding."**
   They'll feel like hiring a really good assistant.

5. **Planning files should be invisible by default.**
   Power users can enable them, but most users shouldn't see them.

**Agree? Disagree? Let's argue about it.**

## The Opportunity

Cowork launched **YESTERDAY** (January 12, 2026).

- No established patterns
- No dominant tools
- No "best practices" documentation
- No skills marketplace

**We're writing the playbook in real-time.**

In 2 weeks, the first wave of Cowork content will define how people think about it.

In 2 months, whatever tools exist will become the standard.

We have a unique window to shape how people use agentic AI.

## Let's Build Together

I'm working on this:
- **GitHub:** [OthmanAdi/planning-with-files](https://github.com/OthmanAdi/planning-with-files)
- **New repo:** OthmanAdi/cowork-workflows (templates and examples)
- **Twitter/X:** Drop your handle in comments, let's connect

**Looking for:**
- Beta testers with Cowork access
- Feedback on template designs
- Workflow ideas from your domain
- Skill developers
- People who just want to figure this out together

**If you have Cowork access, DM me.** Let's test the skills compatibility question.

**If you're building something Cowork-related,** drop a link. I'll include it in the repo.

## Next Steps

I'm publishing a GitHub repo this week with:
- Cowork-specific planning templates
- Example workflows (file organization, report generation, etc.)
- Session handoff mechanisms
- Skills (if we figure out the format)

Watch this space.

---

## Discussion Questions

**Drop your thoughts in the comments:**

1. What's the first complex task you'd try with Cowork?
2. Have you hit context limits with Claude? What happened?
3. Should planning files be visible or hidden?
4. What workflows need Cowork skills most?
5. Are you building something Cowork-related?

Let's figure this out together.

---

**Resources:**
- [Anthropic's Cowork announcement](https://claude.com/blog/cowork-research-preview)
- [planning-with-files for Claude Code](https://github.com/OthmanAdi/planning-with-files)
- [Context Engineering for AI Agents (Manus)](https://manus.im/blog/Context-Engineering-for-AI-Agents-Lessons-from-Building-Manus)
- [Effective Harnesses for Long-Running Agents](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents)

---

*Written Jan 13, 2026 — 24 hours after Cowork launch*
