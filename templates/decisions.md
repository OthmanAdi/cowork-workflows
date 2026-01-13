# Decisions Log

**Task:** [Brief description]
**Date:** [Date]

---

## Purpose

This file tracks **why** choices were made, not just **what** was done.

When context resets or sessions resume, this prevents re-deciding the same things.

---

## Decision Record

### Decision 1: [Decision Name]

**Date:** [When]
**Context:** [What situation prompted this decision]
**Decision:** [What was decided]
**Rationale:** [Why this choice over alternatives]
**Alternatives Considered:** [What else was considered]
**Trade-offs:** [What we gained/lost with this choice]

**Example:**
**Decision:** Use YYYY/Month folder structure for receipts
**Date:** Jan 13, 2026
**Context:** User has 6 months of receipts, needs to file taxes soon
**Decision:** Create /Receipts/YYYY/Month/ structure
**Rationale:**
- Easy to find receipts by tax year
- Monthly breakdown helps with expense categorization
- User explicitly asked for "by date"
**Alternatives Considered:**
- Flat structure with date in filename (too many files in one folder)
- By vendor (harder to track chronologically)
**Trade-offs:**
- More folders to navigate
- But easier to locate specific month's receipts

---

### Decision 2: [Decision Name]

**Date:** [When]
**Context:** [Why this came up]
**Decision:** [What was decided]
**Rationale:** [Why]

---

## Naming Conventions

| Item | Format | Reason |
|------|--------|--------|
| Receipts | `receipt_YYYYMMDD_vendor.pdf` | Sortable by date, identifiable by vendor |
| Screenshots | `screenshot_YYYYMMDD_description.png` | Clear what it is, when it was taken |
| Documents | `doc_category_YYYYMMDD_title.pdf` | Category first for grouping |

---

## Folder Structure

```
/Downloads-Organized/
├── /Receipts/
│   ├── /2025/
│   │   ├── /January/
│   │   └── /February/
│   └── /2024/
│       └── /December/
├── /Screenshots/
│   └── /2025/
└── /Documents/
    ├── /Work/
    └── /Personal/
```

**Why this structure:**
- Top-level by file type (easy to navigate)
- Date hierarchy for time-based organization
- Receipts by year/month (tax season friendly)

---

## User Preferences

| Preference | Notes |
|------------|-------|
| [What user wants] | [Context or reason] |

**Example:**
| Keep screenshots in one folder | User: "I want to see all screenshots together, date in filename is enough" |
| Don't delete anything | User is cautious, wants to review before deleting |
| PDFs by content, not date | User: "I want to find work docs vs personal docs easily" |

---

## Rules & Constraints

1. **Rule:** [What must always be true]
   **Why:** [Reason]

**Example:**
1. **Rule:** Never delete files without explicit confirmation
   **Why:** User might need something we think is duplicate

2. **Rule:** Preserve original filenames in new names
   **Why:** User might remember original name, helps with searching

3. **Rule:** Create dated backup before major reorganization
   **Why:** Easy rollback if something goes wrong

---

## Changes to Original Plan

### Change: [What changed]
**Date:** [When]
**Original Plan:** [What we planned initially]
**New Plan:** [What we're doing instead]
**Reason:** [Why we changed course]

**Example:**
### Change: Stopped organizing by vendor
**Date:** Jan 13, 2026
**Original Plan:** Create folders for each vendor (Amazon, Target, etc.)
**New Plan:** Use date hierarchy instead, vendor in filename
**Reason:** Too many vendors (30+), folders would be overwhelming. Date structure more useful for taxes.

---

## Questions & Answers

| Question | Answer | Date |
|----------|--------|------|
| [Question that came up] | [How it was resolved] | [When] |

**Example:**
| What to do with files that fit multiple categories? | Primary category in folder, cross-reference in filename | Jan 13 |
| Should PDFs be split by year too? | No, by content type only. Less time-sensitive than receipts | Jan 13 |

---

## Impact Analysis

**If we change X, what breaks?**

| If We Change | Impact | Mitigation |
|--------------|--------|------------|
| Folder structure | Need to move all files again | Document structure well before changing |
| Naming convention | Old names won't match new pattern | Use batch rename if needed |

---

## Review & Reflection

**What worked well:**
- [Decisions that proved good]

**What we'd do differently:**
- [Decisions we might reconsider]

**Lessons learned:**
- [Insights for next time]

---

## Notes

- Update this file **immediately** when making significant choices
- Be specific about rationale — "user preference" isn't enough
- Log alternatives considered — shows thought process
- This file prevents re-deciding the same things in new sessions
