# Workflow: Create Expense Report from Receipts

**Use Case:** You have receipt images/PDFs scattered across folders. Need to create an expense report spreadsheet.

**Complexity:** Medium-High
**Estimated Operations:** 50-150 (depends on OCR and data extraction)
**Context Risk:** MEDIUM-HIGH

---

## Initial Prompt

```
I need an expense report for January 2025.

I have receipt images and PDFs in my /Receipts/2025/January/ folder.

Please:
1. Scan all receipts
2. Extract: date, vendor, amount, category
3. Create a spreadsheet with totals
4. Categorize expenses (meals, travel, supplies, etc.)
5. Calculate totals by category

Use planning files to track progress:
- task_plan.md
- progress_log.md
- decisions.md
```

---

## Expected Phases

### Phase 1: Discovery
- Count receipts in folder
- Check file formats (PDF, JPG, PNG)
- Identify what data can be extracted
- Document in findings

### Phase 2: Data Extraction
- Read each receipt
- Extract text (OCR if needed)
- Parse: date, vendor, amount
- Log each extraction in progress_log.md

### Phase 3: Categorization
- Assign category to each expense
- Ask user for ambiguous cases
- Document categorization rules in decisions.md

### Phase 4: Spreadsheet Creation
- Create Excel/CSV file
- One row per receipt
- Columns: Date, Vendor, Amount, Category, Receipt File
- Add summary section with totals

### Phase 5: Verification
- Check all receipts processed
- Verify totals match
- User review

---

## Planning Files Setup

### task_plan.md

```markdown
# Task Plan: January 2025 Expense Report

Goal: Create expense spreadsheet from 23 receipts

Current Phase: Phase 2

## Phases

### Phase 1: Discovery (Complete)
- [x] Found 23 receipts
- [x] Mix of PDF (15) and images (8)
- **Status:** complete

### Phase 2: Data Extraction (In Progress)
- [x] Extracted 10 receipts
- [ ] Extract remaining 13 receipts
- **Status:** in_progress
- **Progress:** 43%

### Phase 3: Categorization
- [ ] Assign categories
- [ ] Handle ambiguous cases
- **Status:** pending

### Phase 4: Spreadsheet Creation
- [ ] Create Excel file
- [ ] Format with totals
- **Status:** pending

### Phase 5: Verification
- [ ] Check all data
- [ ] User review
- **Status:** pending

## Decisions Made
| Decision | Rationale |
|----------|-----------|
| Use standard expense categories | Matches company policy |
| Round amounts to 2 decimals | Standard accounting practice |
```

### decisions.md

```markdown
# Decisions Log

## Decision 1: Expense Categories

**Categories Used:**
- Meals & Entertainment
- Travel (gas, parking, tolls)
- Supplies (office, materials)
- Professional Services
- Other

**Why:** Standard business categories that match most company policies

**Categorization Rules:**
- Restaurants → Meals
- Gas stations → Travel
- Amazon → Check description, default to Supplies
- Coffee shops → Meals (under $20), Other (if with client)

## Decision 2: Missing Data Handling

**If amount missing:** Mark as "[VERIFY]", user must check receipt
**If date missing:** Use file creation date, flag for review
**If vendor unclear:** Use filename or "[UNKNOWN]"

## Decision 3: Spreadsheet Format

**Columns:**
1. Date (YYYY-MM-DD for sorting)
2. Vendor
3. Amount ($)
4. Category
5. Receipt File (link to original)
6. Notes (optional)

**Summary Section:**
- Total by category
- Grand total
- Number of receipts

**Why:** Clean, sortable, matches typical expense report format
```

### progress_log.md

```markdown
# Progress Log

## Session 1: Jan 13, 2026 2:00 PM

### Receipts Processed

**2:00 PM - Started extraction**

1. ✓ receipt_20250103_starbucks.jpg
   - Amount: $5.47
   - Category: Meals
   - Extracted: Date, vendor, amount clear

2. ✓ receipt_20250105_amazon.pdf
   - Amount: $67.23
   - Category: Supplies (office chair mat)
   - Note: Read PDF, found item description

3. ✓ receipt_20250107_shell.jpg
   - Amount: $45.00
   - Category: Travel (gas)
   - Extracted: Standard format

[... continues for each receipt ...]

### Statistics
- Total processed: 10/23
- Clear data: 8
- Needed clarification: 2
- Total amount so far: $234.67

### Issues
- Amazon receipt #2: No item description in PDF
  → Asked user: "Office supplies"
  → Categorized as Supplies

**Context Check:** 55% - Continue

---

## Next Steps
- Extract 13 remaining receipts
- Complete categorization
- Build spreadsheet
```

---

## Resume Prompt (If Needed)

```markdown
# Resume Prompt

Read task_plan.md, progress_log.md, and decisions.md

Current state:
- Extracted 10/23 receipts
- Data in progress_log.md

Next actions:
1. Continue extracting remaining 13 receipts
2. Follow categorization rules in decisions.md
3. Update progress_log.md with each extraction
4. When all done, create spreadsheet per format in decisions.md

Do NOT re-process the 10 already done (listed in progress_log.md)
```

---

## Expected Output

### expenses_january_2025.xlsx

| Date | Vendor | Amount | Category | Receipt File | Notes |
|------|--------|--------|----------|--------------|-------|
| 2025-01-03 | Starbucks | $5.47 | Meals | receipt_20250103_starbucks.jpg | |
| 2025-01-05 | Amazon | $67.23 | Supplies | receipt_20250105_amazon.pdf | Office chair mat |
| 2025-01-07 | Shell | $45.00 | Travel | receipt_20250107_shell.jpg | Gas |
| ... | ... | ... | ... | ... | ... |

**Summary:**

| Category | Total | Count |
|----------|-------|-------|
| Meals & Entertainment | $127.45 | 8 |
| Travel | $180.00 | 6 |
| Supplies | $245.67 | 5 |
| Professional Services | $150.00 | 2 |
| Other | $45.23 | 2 |
| **GRAND TOTAL** | **$748.35** | **23** |

---

## Tips

1. **Clear categorization rules upfront** — Saves re-categorizing later
2. **Log each receipt as processed** — Easy to resume
3. **Flag unclear items** — Don't guess, ask user
4. **Link to original files** — Easy to verify later
5. **Calculate totals** — Catch data entry errors

---

## Common Issues

### Issue: OCR misreads amount
**Solution:** Flag as [VERIFY], user checks original receipt

### Issue: Context limit before spreadsheet creation
**Solution:** All extracted data in progress_log.md, easy to rebuild spreadsheet in new session

### Issue: Missing receipt
**Solution:** Progress log shows which receipts were processed, easy to spot gap

### Issue: Category changes mid-process
**Solution:** decisions.md documents rules, easy to batch re-categorize

---

## Variations

**Monthly Recurring:** Save decisions.md, reuse categorization rules next month

**Per-Client Expenses:** Add "Client" column, group by client in summary

**Mileage Tracking:** Add "Miles" column, calculate reimbursement

**Tax Deductions:** Add "Deductible?" column, filter for tax prep

The planning files adapt to any expense tracking need.

---

## Time Estimate

- **Without planning files:** 1 session, might lose data if context fills
- **With planning files:** 1-2 sessions, guaranteed complete and accurate
- **Benefit:** Can stop anytime and resume perfectly
