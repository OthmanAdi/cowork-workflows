# Workflow: Organize Downloads Folder

**Use Case:** You have months of downloads — receipts, screenshots, PDFs, random files. You want them organized by type and date.

**Complexity:** Medium
**Estimated Operations:** 100-300 file operations
**Context Risk:** HIGH (will likely need session handoff)

---

## Initial Prompt

```
I need help organizing my Downloads folder. I have about 6 months of files:
- Receipts (PDFs and images)
- Screenshots
- Work documents
- Personal documents
- Random downloads

Please:
1. Create a logical folder structure
2. Move files to appropriate folders
3. Rename files with standardized names including dates
4. Keep me updated on progress

Use these planning files to track progress:
- task_plan.md
- progress_log.md
- decisions.md
```

---

## Expected Phases

### Phase 1: Discovery & Planning
- Scan the Downloads folder
- Categorize file types
- Identify patterns (dates, vendors, topics)
- Propose folder structure
- Log decisions in decisions.md

### Phase 2: Structure Creation
- Create top-level folders (/Receipts, /Screenshots, /Documents, /Work, /Personal)
- Create date-based subfolders where needed
- Document structure in decisions.md

### Phase 3: File Processing - Batch 1
- Process first 100 files
- Rename with standardized format
- Move to appropriate folders
- Log progress in progress_log.md

**⚠️ CONTEXT CHECK ⚠️**
At this point, context likely at 60-70%. Update all planning files.

### Phase 4: File Processing - Batch 2 (New Session)
- Resume from progress_log.md
- Continue processing remaining files
- Update progress_log.md with each batch

### Phase 5: Verification & Cleanup
- Verify no files left behind
- Check for duplicates
- Confirm with user
- Mark complete in task_plan.md

---

## Planning Files Setup

### task_plan.md

```markdown
# Task Plan: Organize Downloads Folder

Goal: Organize 6 months of downloads into logical folders by type and date

Current Phase: Phase 1

## Phases

### Phase 1: Discovery & Planning
- [ ] Scan Downloads folder
- [ ] Categorize file types
- [ ] Propose folder structure
- **Status:** in_progress

### Phase 2: Structure Creation
- [ ] Create folder hierarchy
- [ ] Document structure
- **Status:** pending

### Phase 3: File Processing - Batch 1
- [ ] Process first 100 files
- [ ] Rename and move
- **Status:** pending

### Phase 4: File Processing - Batch 2
- [ ] Process remaining files
- **Status:** pending

### Phase 5: Verification
- [ ] Check for stragglers
- [ ] Verify organization
- **Status:** pending

## Decisions Made
| Decision | Rationale |
|----------|-----------|
| Receipts by year/month | Tax season convenience |
| Screenshots flat folder | User preference |
```

### decisions.md

```markdown
# Decisions Log

## Decision 1: Folder Structure

**Decision:** Three top-level categories: Receipts, Screenshots, Documents
**Rationale:**
- User has clear use cases for each type
- Receipts need date hierarchy (tax filing)
- Screenshots less critical, can be flat
- Documents split by Work/Personal

**Alternatives Considered:**
- All by date (loses type clarity)
- All by content (too many folders)

## Decision 2: Naming Convention

**Format:** `[type]_YYYYMMDD_[description].[ext]`

**Examples:**
- `receipt_20250113_amazon.pdf`
- `screenshot_20250110_dashboard.png`
- `doc_work_20250112_proposal.pdf`

**Why:** Sortable, searchable, clear at a glance
```

### progress_log.md

```markdown
# Progress Log

## Session 1: Jan 13, 2026 10:00 AM

### Actions Taken

**10:00 AM - Scanned Downloads**
- Total files: 247
- Receipts: 89
- Screenshots: 65
- PDFs: 48
- Other: 45

**10:15 AM - Created Structure**
- /Downloads-Organized/
  - /Receipts/2025/January/
  - /Receipts/2024/December/
  - /Screenshots/2025/
  - /Documents/Work/
  - /Documents/Personal/

**10:30 AM - Processed Batch 1**
- Moved 50 receipts
- Renamed with standard format
- All to correct year/month folders

**Context Check:** 65% - Continue

**10:45 AM - Processed Batch 2**
- Moved 39 more receipts
- Completed all receipt processing

**Context Check:** 85% - STOP HERE

### Files Processed: 89 receipts
### Next: Process screenshots (65 files remain)
```

---

## Session Handoff

When context reaches 80%, create RESUME.md:

```markdown
# Resume Prompt for New Session

Current state: Completed all receipt organization (89 files).

Next: Process screenshots (65 files) and documents (93 files).

To continue:
1. Read task_plan.md (shows phases 1-2 complete)
2. Read progress_log.md (shows 89 receipts done)
3. Read decisions.md (shows naming conventions and structure)
4. Continue with Phase 4: Process screenshots using same patterns
5. Do NOT re-process receipts (already done)

Folder structure is ready. Just move and rename remaining files.
```

---

## Expected Outcome

```
/Downloads-Organized/
├── /Receipts/
│   ├── /2025/
│   │   ├── /January/
│   │   │   ├── receipt_20250113_amazon.pdf
│   │   │   ├── receipt_20250115_target.pdf
│   │   │   └── ...
│   │   └── /February/
│   └── /2024/
│       └── /December/
│           └── receipt_20241220_gas.pdf
├── /Screenshots/
│   └── /2025/
│       ├── screenshot_20250110_dashboard.png
│       ├── screenshot_20250112_error.png
│       └── ...
└── /Documents/
    ├── /Work/
    │   ├── doc_work_20250112_proposal.pdf
    │   └── ...
    └── /Personal/
        └── doc_personal_20250105_taxes.pdf
```

**Total Time:** 2 sessions (first hits context limit)
**Success Criteria:**
- All files categorized
- Consistent naming
- Easy to find anything
- Planning files document the entire process

---

## Tips

1. **Start with planning files** — Tell Cowork to create them first
2. **Check context every 50 operations** — Use `/context` command
3. **Don't rush through** — Better to split into sessions than lose progress
4. **Save decisions** — Future you will thank you
5. **Batch similar operations** — Group file moves together for efficiency

---

## Common Issues

### Issue: Cowork hits context limit mid-batch
**Solution:** Planning files let you resume exactly where you left off

### Issue: User changes mind about structure
**Solution:** decisions.md shows why original choices were made

### Issue: Duplicate file names
**Solution:** Naming convention includes dates, prevents conflicts

### Issue: Can't find a file later
**Solution:** progress_log.md shows every file movement

---

## Variations

**For Photos:** Same pattern, but organize by event/trip instead of month

**For Work Files:** Organize by project instead of date

**For Research:** Organize by topic with nested subtopics

The planning files adapt to any organization scheme.
