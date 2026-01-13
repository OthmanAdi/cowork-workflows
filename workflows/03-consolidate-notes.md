# Workflow: Consolidate Notes from Multiple Sources

**Use Case:** You have notes scattered across Apple Notes, text files, Notion exports, meeting transcripts. Need them organized by topic in markdown.

**Complexity:** Medium-High
**Estimated Operations:** 100-250 (depends on parsing and categorization)
**Context Risk:** MEDIUM-HIGH

---

## Initial Prompt

```
I need to consolidate all my notes into a organized knowledge base.

Sources:
- Apple Notes export (300+ notes in /Notes/apple-notes/)
- Text files in /Documents/notes/
- Notion export (markdown) in /Notion-export/
- Meeting transcripts (PDF) in /Meetings/

Please:
1. Read all notes from all sources
2. Extract key topics and themes
3. Create topic-based folders (work, personal, research, etc.)
4. Consolidate similar notes together
5. Create an index with links to all topics

Use planning files to track progress:
- task_plan.md
- progress_log.md
- decisions.md
```

---

## Expected Phases

### Phase 1: Discovery & Inventory
- Count notes in each source
- Identify file formats
- Sample content to understand topics
- Log in progress_log.md

### Phase 2: Topic Extraction
- Read first 50 notes
- Identify common themes
- Create topic taxonomy
- Document in decisions.md

### Phase 3: Folder Structure Creation
- Create topic-based folders
- Define naming conventions
- Set up index structure

### Phase 4: Note Processing - Batch 1
- Process first 100 notes
- Categorize by topic
- Merge duplicates
- Log progress

**⚠️ CONTEXT CHECK ⚠️**
At 100 notes, context likely at 65-75%. Update planning files.

### Phase 5: Note Processing - Batch 2 (New Session)
- Resume from progress_log.md
- Continue processing remaining notes
- Handle edge cases (multi-topic notes)

### Phase 6: Index Creation
- Build master index.md
- Link to all topic folders
- Add search tips
- Verify completeness

---

## Planning Files Setup

### task_plan.md

```markdown
# Task Plan: Consolidate Knowledge Base

Goal: Organize 300+ notes from 4 sources into topic-based markdown structure

Current Phase: Phase 2

## Phases

### Phase 1: Discovery & Inventory (Complete)
- [x] Counted 312 notes total
- [x] Formats: Apple Notes (HTML), text, markdown, PDF
- **Status:** complete

### Phase 2: Topic Extraction (In Progress)
- [x] Sampled 50 notes
- [x] Identified 8 main topics
- [ ] Finalize topic taxonomy
- **Status:** in_progress
- **Progress:** 75%

### Phase 3: Folder Structure Creation
- [ ] Create topic folders
- [ ] Set up naming conventions
- **Status:** pending

### Phase 4: Note Processing - Batch 1
- [ ] Process first 100 notes
- [ ] Categorize and consolidate
- **Status:** pending

### Phase 5: Note Processing - Batch 2
- [ ] Process remaining 212 notes
- **Status:** pending

### Phase 6: Index Creation
- [ ] Build master index
- [ ] Add navigation
- **Status:** pending

## Decisions Made
| Decision | Rationale |
|----------|-----------|
| 8 main topics | Covers all content without over-fragmenting |
| Topic-first hierarchy | Easier to browse than source-based |
| Keep original dates in metadata | Important for tracking when ideas were captured |
```

### decisions.md

```markdown
# Decisions Log

## Decision 1: Topic Taxonomy

**Topics Identified:**
1. Work / Projects
2. Personal / Life
3. Technical Notes / Learning
4. Ideas / Brainstorming
5. Research / Articles
6. Meeting Notes
7. Finances / Planning
8. Health / Wellness

**Why 8 topics:** Balance between specificity and manageability. Fewer topics = harder to find things. More topics = too fragmented.

**Alternatives Considered:**
- By date (loses topical context)
- By source (keeps silos, defeats purpose)
- Flat structure (too many files in one place)

## Decision 2: Handling Multi-Topic Notes

**Problem:** Some notes cover multiple topics (e.g., work meeting about personal finance app idea)

**Solution:**
- Primary topic determines folder
- Add tags in frontmatter for secondary topics
- Link from secondary topic indexes

**Example:**
File: `work-projects/2025-01-12-finance-app-meeting.md`
Frontmatter:
```yaml
tags: [work, ideas, personal-finance]
```

Index entries in both Work and Ideas sections.

## Decision 3: Note Format

**Format:** Markdown with YAML frontmatter

```yaml
---
title: [Original title or generated]
source: [apple-notes | notion | text-file | meeting-transcript]
original_date: [When note was created]
consolidated_date: [When it was processed]
tags: [topic1, topic2]
---

[Note content here]
```

**Why:** Portable, searchable, works with Obsidian/Notion/any markdown tool

## Decision 4: Duplicate Handling

**If same note exists in multiple sources:**
1. Keep most complete version
2. Add "Merged from [sources]" in frontmatter
3. Preserve all unique information
4. Log merge in progress_log.md

## Decision 5: Meeting Transcripts

**Problem:** PDF transcripts aren't text-searchable

**Solution:**
1. Extract text from PDF
2. Create markdown version
3. Link to original PDF
4. Add meeting date, attendees in frontmatter

## Decision 6: File Naming

**Format:** `YYYY-MM-DD-descriptive-title.md`

**Examples:**
- `2025-01-12-budget-planning.md`
- `2024-11-03-react-hooks-notes.md`
- `2025-01-10-kickoff-meeting.md`

**Why:** Sortable by date, descriptive at a glance
```

### progress_log.md

```markdown
# Progress Log

## Session 1: Jan 13, 2026 3:00 PM

### Discovery Phase

**3:00 PM - Scanned all sources**
- Apple Notes: 187 notes (HTML format)
- Text files: 63 notes
- Notion export: 48 markdown files
- Meeting transcripts: 14 PDFs

**Total:** 312 notes

### Topic Extraction

**3:15 PM - Sampled 50 notes**

Sample notes by topic:
- Work/Projects: 12 notes
- Technical/Learning: 15 notes
- Ideas: 8 notes
- Meeting Notes: 7 notes
- Personal: 5 notes
- Research: 3 notes

**3:30 PM - Created topic taxonomy**
Finalized 8 main topics (see decisions.md)

### Structure Creation

**3:45 PM - Created folder structure**
```
/knowledge-base/
├── /work-projects/
├── /personal-life/
├── /technical-learning/
├── /ideas-brainstorming/
├── /research-articles/
├── /meeting-notes/
├── /finances-planning/
├── /health-wellness/
└── index.md
```

### Note Processing - Batch 1

**4:00 PM - Started processing**

1. ✓ apple-notes/project-alpha-notes.html
   - Topic: Work/Projects
   - Converted to markdown
   - Extracted: 2025-01-05

2. ✓ text-files/react-state-management.txt
   - Topic: Technical/Learning
   - Added frontmatter
   - Tagged: react, javascript, state

3. ✓ notion/budget-2025.md
   - Topic: Finances/Planning
   - Preserved tables
   - Date: 2024-12-28

[... continues for each note ...]

**Statistics after 50 notes:**
- Processed: 50/312 (16%)
- Multi-topic notes: 7
- Duplicates found: 2
- PDF transcripts converted: 3

**Context Check:** 60% - Continue

---

**4:30 PM - Processed 50 more notes**

[... continuing ...]

**Context Check:** 85% - STOP HERE

### Summary
- Processed: 100/312 notes (32%)
- Remaining: 212 notes
- Next: Continue processing in new session

---

## Session 2: Jan 13, 2026 5:00 PM

**Resumed from Phase 5**

Read task_plan.md, progress_log.md, decisions.md

Continuing from note #101...

[New session work continues here...]
```

---

## Resume Prompt (If Needed)

```markdown
# Resume Prompt

Read task_plan.md, progress_log.md, and decisions.md

Current state:
- Processed 100/312 notes
- Topic taxonomy established (8 topics)
- Folder structure created
- Naming conventions and frontmatter format defined

Next actions:
1. Continue processing remaining 212 notes
2. Follow categorization rules in decisions.md
3. Update progress_log.md with each batch (25-50 notes)
4. When all done, create master index.md with links

Do NOT re-process the 100 already done (listed in progress_log.md)
```

---

## Expected Output

### Folder Structure

```
/knowledge-base/
├── index.md (master index with links)
├── /work-projects/
│   ├── 2025-01-12-project-alpha-kickoff.md
│   ├── 2025-01-10-client-feedback.md
│   └── ...
├── /technical-learning/
│   ├── 2024-11-15-react-hooks-deep-dive.md
│   ├── 2024-12-03-typescript-generics.md
│   └── ...
├── /ideas-brainstorming/
│   ├── 2025-01-08-app-concept-finance-tracker.md
│   └── ...
└── [other topic folders...]
```

### Sample Note Format

```markdown
---
title: React Hooks Deep Dive
source: notion
original_date: 2024-11-15
consolidated_date: 2026-01-13
tags: [technical-learning, react, javascript]
---

# React Hooks Deep Dive

Notes from React docs and experimentation with useState, useEffect, and custom hooks.

## useState

- Manages local component state
- Returns [value, setter] tuple
- Setter can take new value or function

[... rest of content ...]
```

### Master Index (index.md)

```markdown
# Knowledge Base Index

Last updated: Jan 13, 2026
Total notes: 312

## Topics

### 💼 Work & Projects (87 notes)
Recent notes:
- [Project Alpha Kickoff](work-projects/2025-01-12-project-alpha-kickoff.md)
- [Client Feedback Session](work-projects/2025-01-10-client-feedback.md)

[View all →](work-projects/)

### 💻 Technical Learning (92 notes)
Recent notes:
- [React Hooks Deep Dive](technical-learning/2024-11-15-react-hooks-deep-dive.md)
- [TypeScript Generics](technical-learning/2024-12-03-typescript-generics.md)

[View all →](technical-learning/)

[... other topics ...]

## Search Tips

- **By date:** Notes use YYYY-MM-DD format
- **By tag:** Check frontmatter `tags: [tag1, tag2]`
- **By topic:** Browse topic folders
- **Full-text:** Use your editor's search (Cmd+Shift+F in VS Code)
```

---

## Tips

1. **Preserve original metadata** — Keep creation dates, sources
2. **Tag generously** — Helps with multi-topic content
3. **Link between notes** — Create connections as you consolidate
4. **Sample before bulk processing** — Verify taxonomy fits content
5. **Use frontmatter consistently** — Makes automation possible later

---

## Common Issues

### Issue: Topic taxonomy doesn't fit all notes
**Solution:** Create "Uncategorized" folder, refine taxonomy after first pass

### Issue: Notes reference attachments/images
**Solution:** Create `/attachments/` folder, update image links in markdown

### Issue: Some notes are just a title with no content
**Solution:** Flag as "stub", consider deleting after review

### Issue: Handwritten notes in images
**Solution:** OCR extract text, keep image linked, note "transcribed from image"

---

## Variations

**For Research Papers:** Add citations, DOI, author in frontmatter

**For Code Snippets:** Use language-specific tags, link to repos

**For Book Notes:** Add book metadata, chapter references

**For Journal Entries:** Add mood/energy tags for reflection patterns

The planning files adapt to any note consolidation need.

---

## Time Estimate

- **Without planning files:** 1 session, likely lose progress on complex notes
- **With planning files:** 2-3 sessions, guaranteed complete
- **Benefit:** Can stop anytime, resume exactly where you left off
