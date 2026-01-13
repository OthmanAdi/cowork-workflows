# Workflow: Generate Monthly Business Report

**Use Case:** You need a monthly executive report pulling data from multiple sources — analytics, sales sheets, customer feedback, financial data.

**Complexity:** High
**Estimated Operations:** 150-300 (data extraction, analysis, formatting)
**Context Risk:** HIGH

---

## Initial Prompt

```
I need a comprehensive monthly business report for January 2025.

Data sources:
- Google Analytics export (CSV) in /Analytics/jan-2025.csv
- Sales spreadsheet (Excel) in /Sales/january-sales.xlsx
- Customer feedback (text files) in /Feedback/January/
- Financial data (PDF) from accounting in /Finance/jan-2025-financials.pdf
- Team notes (markdown) in /Team-Updates/january/

Please:
1. Extract key metrics from each source
2. Identify trends (compare to December 2024)
3. Analyze customer sentiment from feedback
4. Create executive summary
5. Generate detailed report with visualizations
6. Provide recommendations

Use planning files to track progress:
- task_plan.md
- progress_log.md
- decisions.md
```

---

## Expected Phases

### Phase 1: Data Inventory & Extraction Plan
- Identify what metrics exist in each source
- Define report structure
- Document in decisions.md

### Phase 2: Data Extraction - Analytics
- Parse Google Analytics CSV
- Extract: traffic, conversions, bounce rate, top pages
- Calculate month-over-month changes
- Log in progress_log.md

### Phase 3: Data Extraction - Sales & Finance
- Parse Excel sales data
- Extract PDF financial data
- Calculate revenue, costs, profit margins
- Identify trends

### Phase 4: Qualitative Analysis - Feedback & Notes
- Read customer feedback files
- Sentiment analysis
- Extract common themes, complaints, praise
- Summarize team updates

**⚠️ CONTEXT CHECK ⚠️**
After qualitative analysis, context likely at 70-80%. Update all planning files.

### Phase 5: Report Generation (New Session)
- Create executive summary
- Build detailed sections
- Add data tables
- Format for readability

### Phase 6: Insights & Recommendations
- Identify patterns across data sources
- Generate actionable recommendations
- Add priority ranking
- Final review

---

## Planning Files Setup

### task_plan.md

```markdown
# Task Plan: January 2025 Executive Report

Goal: Generate comprehensive monthly report from 5 data sources with analysis and recommendations

Current Phase: Phase 3

## Phases

### Phase 1: Data Inventory (Complete)
- [x] Identified metrics in each source
- [x] Defined report structure
- **Status:** complete

### Phase 2: Analytics Extraction (Complete)
- [x] Parsed GA CSV (12,847 rows)
- [x] Calculated traffic trends (+15% MoM)
- [x] Top 10 pages identified
- **Status:** complete

### Phase 3: Sales & Finance Extraction (In Progress)
- [x] Parsed sales Excel (234 transactions)
- [ ] Extract financial data from PDF
- [ ] Calculate margins and trends
- **Status:** in_progress
- **Progress:** 50%

### Phase 4: Qualitative Analysis
- [ ] Analyze 47 feedback files
- [ ] Sentiment scoring
- [ ] Theme extraction
- **Status:** pending

### Phase 5: Report Generation
- [ ] Executive summary
- [ ] Detailed sections
- **Status:** pending

### Phase 6: Insights & Recommendations
- [ ] Cross-source pattern analysis
- [ ] Prioritized recommendations
- **Status:** pending

## Decisions Made
| Decision | Rationale |
|----------|-----------|
| Compare to Dec 2024 | Most recent, relevant comparison |
| 3-tier priority for recommendations | High/Medium/Low, actionable |
| Sentiment scale: Positive/Neutral/Negative | Simple, clear categories |
```

### decisions.md

```markdown
# Decisions Log

## Decision 1: Report Structure

**Sections:**
1. Executive Summary (1 page)
2. Key Metrics Dashboard
3. Analytics Deep Dive
4. Sales Performance
5. Financial Overview
6. Customer Feedback Analysis
7. Team Updates Summary
8. Trends & Patterns
9. Recommendations

**Why this structure:** Starts with high-level (exec summary), progressively more detailed, ends with actionable next steps.

**Alternatives Considered:**
- By data source (disconnected, harder to see big picture)
- Chronological (less useful for decision-making)

## Decision 2: Metrics to Track

### Analytics Metrics
- Total traffic (sessions)
- Unique visitors
- Conversion rate
- Bounce rate
- Top 10 pages by traffic
- Traffic sources breakdown

### Sales Metrics
- Total revenue
- Number of transactions
- Average transaction value
- Top products/services
- Sales by channel

### Financial Metrics
- Revenue
- Costs (breakdown by category)
- Profit margin
- Cash flow
- Budget variance

### Customer Sentiment
- Positive/Neutral/Negative distribution
- Top 5 themes (praise)
- Top 5 themes (complaints)
- Net Promoter Score (if available)

**Why these metrics:** Cover business health from multiple angles, enable data-driven decisions.

## Decision 3: Comparison Baseline

**Baseline:** December 2024

**Why:** Most recent month, accounts for seasonality better than year-ago comparison

**Format:** `[Metric]: X (±Y% vs Dec)`

**Example:** `Traffic: 45,231 sessions (+15% vs Dec)`

## Decision 4: Sentiment Analysis Approach

**Method:** Keyword-based scoring + manual verification

**Positive indicators:** love, great, excellent, happy, solved, fast, helpful
**Negative indicators:** terrible, slow, broken, frustrated, disappointed, bad
**Neutral:** Everything else

**Scoring:**
- More positive keywords than negative = Positive
- More negative than positive = Negative
- Equal or no strong keywords = Neutral

**Why simple approach:** Feedback files are text, no need for ML. Fast and accurate enough.

## Decision 5: Visualization Style

**Format:** Text-based tables and charts (markdown)

**Example:**
```
Revenue by Channel:
━━━━━━━━━━━━━━━━━━━━━━━━
Online:  ████████████████ 65% ($32,450)
In-store: ██████████ 30% ($14,900)
Phone:    ██ 5% ($2,350)
```

**Why:** Works in any markdown reader, no external image dependencies, version control friendly.

## Decision 6: Recommendation Priority

**High Priority:** Urgent, high impact, blocking issues
**Medium Priority:** Important, positive ROI, not urgent
**Low Priority:** Nice-to-have, long-term improvements

**Each recommendation includes:**
- Priority level
- Expected impact
- Effort estimate (High/Medium/Low)
- Responsible party suggestion
```

### progress_log.md

```markdown
# Progress Log

## Session 1: Jan 13, 2026 6:00 PM

### Phase 1: Data Inventory

**6:00 PM - Scanned all data sources**
- Analytics CSV: 12,847 rows, 15 columns
- Sales Excel: 234 transactions across 8 sheets
- Customer feedback: 47 text files
- Financial PDF: 12 pages
- Team notes: 23 markdown files

### Phase 2: Analytics Extraction

**6:15 PM - Parsed Google Analytics CSV**

Key Metrics Extracted:
- Total sessions: 45,231
- Unique visitors: 32,107
- Conversion rate: 3.2%
- Bounce rate: 42%

Month-over-Month Comparison:
- Sessions: +15% (Dec: 39,327)
- Visitors: +12% (Dec: 28,665)
- Conversion rate: +0.3pp (Dec: 2.9%)
- Bounce rate: -3pp (Dec: 45%)

Top 10 Pages by Traffic:
1. /home - 12,334 sessions
2. /products - 8,221 sessions
3. /pricing - 5,443 sessions
4. /about - 3,112 sessions
5. /blog/new-features - 2,998 sessions
[... remaining pages ...]

Traffic Sources:
- Organic: 55% (24,877)
- Direct: 20% (9,046)
- Social: 15% (6,785)
- Referral: 7% (3,166)
- Email: 3% (1,357)

**Context Check:** 35% - Continue

### Phase 3: Sales & Finance Extraction

**6:45 PM - Parsed sales Excel**

Sales Metrics:
- Total revenue: $49,700
- Transactions: 234
- Average transaction: $212.39
- MoM change: +8% (Dec: $46,018)

Top Products:
1. Premium Plan (annual): $18,900 (38%)
2. Standard Plan (annual): $12,450 (25%)
3. Pro Services: $8,890 (18%)
4. Premium Plan (monthly): $5,670 (11%)
5. Standard Plan (monthly): $3,790 (8%)

Sales by Channel:
- Online: $32,450 (65%)
- In-store: $14,900 (30%)
- Phone: $2,350 (5%)

**7:15 PM - Extracting financial data from PDF**

[In progress - text extraction from PDF...]

**Context Check:** 68% - Continue but nearing threshold

---

**7:30 PM - Financial data extracted**

Financial Overview:
- Revenue: $49,700 (sales) + $3,200 (other) = $52,900
- Costs: $38,450
  - Salaries: $25,000
  - Marketing: $7,800
  - Operations: $4,200
  - Other: $1,450
- Profit: $14,450
- Margin: 27.3% (vs 24.1% in Dec)

**Context Check:** 85% - STOP HERE, update planning files

### Summary
- Completed Phases 1, 2
- Phase 3: 90% complete (financial data extracted)
- Phase 4: Not started (47 feedback files)
- Phase 5-6: Pending

**Next:** Analyze customer feedback, generate report

---

## Session 2: Jan 13, 2026 8:00 PM

**Resumed from Phase 4**

Read task_plan.md, progress_log.md, decisions.md

Continuing with customer feedback analysis...

[Session 2 work continues here...]
```

---

## Resume Prompt (If Needed)

```markdown
# Resume Prompt

Read task_plan.md, progress_log.md, and decisions.md

Current state:
- Analytics extracted: 45K sessions, +15% MoM
- Sales extracted: $49.7K revenue, +8% MoM
- Financials extracted: 27.3% margin, up from 24.1%
- Customer feedback: NOT YET ANALYZED (47 files)
- Report: NOT YET GENERATED

Next actions:
1. Analyze 47 customer feedback files using sentiment rules in decisions.md
2. Summarize team notes (23 markdown files)
3. Generate report following structure in decisions.md
4. Create recommendations based on all data

Do NOT re-extract analytics, sales, or financial data (already in progress_log.md)
```

---

## Expected Output

### January 2025 Executive Report

```markdown
# January 2025 Executive Report

**Prepared:** January 13, 2026
**Period:** January 1-31, 2025

---

## Executive Summary

January showed strong performance across all key metrics:

**Highlights:**
- Revenue up 8% to $49.7K (target: $48K) ✓
- Traffic up 15% to 45K sessions
- Conversion rate improved to 3.2% (+0.3pp)
- Profit margin increased to 27.3% (+3.2pp)
- Customer sentiment: 68% positive, 24% neutral, 8% negative

**Key Insights:**
1. Organic traffic growth accelerating (new SEO strategy working)
2. Annual plans driving revenue increase (vs monthly)
3. Marketing efficiency improved (lower cost per acquisition)
4. Customer complaints centered on mobile app performance

**Top Priorities:**
1. [HIGH] Fix mobile app performance issues (impacts 8% of customers)
2. [HIGH] Double down on SEO (organic traffic = highest ROI)
3. [MEDIUM] Promote annual plans more aggressively

---

## Key Metrics Dashboard

| Metric | January | December | Change |
|--------|---------|----------|--------|
| **Revenue** | $49,700 | $46,018 | +8.0% ✓ |
| **Transactions** | 234 | 221 | +5.9% |
| **Traffic** | 45,231 | 39,327 | +15.0% ✓ |
| **Conversion Rate** | 3.2% | 2.9% | +0.3pp ✓ |
| **Profit Margin** | 27.3% | 24.1% | +3.2pp ✓ |
| **Customer Satisfaction** | 68% pos | 64% pos | +4pp ✓ |

✓ = Met or exceeded target

---

## Analytics Deep Dive

### Traffic Overview
- **Total Sessions:** 45,231 (+15% MoM)
- **Unique Visitors:** 32,107 (+12% MoM)
- **Pages/Session:** 3.2 (stable)
- **Avg Session Duration:** 4:23 (+12s)

### Traffic Sources
```
Organic:   ████████████████████████ 55% (24,877)
Direct:    ████████ 20% (9,046)
Social:    ██████ 15% (6,785)
Referral:  ███ 7% (3,166)
Email:     █ 3% (1,357)
```

**Key Insight:** Organic traffic growing fastest (+22% MoM), driven by blog content and SEO improvements.

### Top Performing Pages
1. /home - 12,334 sessions (27%)
2. /products - 8,221 sessions (18%)
3. /pricing - 5,443 sessions (12%)

**Insight:** Pricing page traffic up 31% MoM — strong buying intent signals.

[... more detailed sections ...]

---

## Recommendations

### High Priority

**1. Fix Mobile App Performance**
- **Issue:** 8% of negative feedback mentions slow load times, crashes
- **Impact:** Potential 5-10% revenue loss, churn risk
- **Effort:** High (2-3 weeks dev time)
- **Owner:** Engineering team
- **Action:** Prioritize mobile optimization sprint

**2. Scale SEO Content Strategy**
- **Rationale:** Organic traffic = highest ROI, growing 22% MoM
- **Impact:** Could drive 20-30% additional traffic by Q2
- **Effort:** Medium (dedicated content writer)
- **Owner:** Marketing team
- **Action:** Hire freelance writer, publish 2-3 posts/week

### Medium Priority

**3. Promote Annual Plans**
- **Rationale:** Annual plan customers = 63% of revenue, higher LTV
- **Impact:** Could increase revenue by 15-20%
- **Effort:** Low (messaging changes, email campaigns)
- **Owner:** Marketing team
- **Action:** A/B test pricing page with annual plan emphasis

[... more recommendations ...]

---

## Appendix: Data Sources

- Analytics: `/Analytics/jan-2025.csv`
- Sales: `/Sales/january-sales.xlsx`
- Financials: `/Finance/jan-2025-financials.pdf`
- Feedback: `/Feedback/January/` (47 files)
- Team Notes: `/Team-Updates/january/` (23 files)

**Report Generation:** File-based planning with task_plan.md, progress_log.md, decisions.md
```

---

## Tips

1. **Define metrics upfront** — Prevents scope creep during analysis
2. **Log data as extracted** — Easy to regenerate report if formatting changes
3. **Use consistent comparisons** — Pick baseline (MoM, YoY) and stick to it
4. **Flag data quality issues** — Note missing/inconsistent data immediately
5. **Prioritize recommendations** — Not everything is equally urgent

---

## Common Issues

### Issue: PDF extraction fails or gives garbled text
**Solution:** Use OCR tool first, or manually transcribe key metrics, flag in decisions.md

### Issue: Excel has complex formulas that don't export cleanly
**Solution:** Copy values-only to new sheet, extract from clean sheet

### Issue: Sentiment analysis too simplistic
**Solution:** Do first pass with keywords, then manually review flagged items

### Issue: Context fills before report generation
**Solution:** All extracted data is in progress_log.md, easy to regenerate report in new session

---

## Variations

**For Quarterly Reports:** Compare to previous quarter and year-ago quarter

**For Product Reports:** Focus on feature usage, bugs, user feedback by feature

**For Team Reports:** Emphasize accomplishments, blockers, velocity metrics

**For Investor Reports:** Financial focus, growth metrics, burn rate, runway

The planning files adapt to any report generation workflow.

---

## Time Estimate

- **Without planning files:** 1 session, likely incomplete or lose data mid-analysis
- **With planning files:** 2-3 sessions, comprehensive and recoverable
- **Benefit:** Can extract data once, regenerate report multiple times with different formats/focuses
