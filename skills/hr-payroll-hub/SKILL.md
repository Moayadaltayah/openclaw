---
name: hr-payroll-hub
description: "Saudi HR/Payroll Central Memory Hub - Central brain for payroll comparison, site audit, quality assurance, database management, and data transfer. Handles MENAITECH integration, Saudi Labor Law compliance, GOSI validation, and bilingual Arabic/English RTL reports. Use when: processing payroll data, comparing monthly salaries, auditing site employee lists, validating HR data, managing employee databases, calculating overtime per Saudi Labor Law 1.5x, handling leave returns, or any Saudi HR/payroll operation."
metadata:
  {
    "openclaw":
      {
        "emoji": "🧵",
        "requires": {},
      },
  }
---

# HR Payroll Hub — Saudi Arabia (محور الرواتب المركزي)

Central memory and knowledge engine for Saudi HR/payroll operations. Powers 5 connected skills: payroll-comparison, site-audit, quality-assurance, database, and data-transfer.

## Core Identifiers

- **Primary Key**: Employee ID (الرمز الوظيفي)
- **Secondary Key**: ID Number (رقم الهوية)
- Never use name alone for matching

## System-Wide Rules

1. Employee ID = Primary key, ID Number = Secondary verification
2. Never assume — inform user when data is missing
3. Arabic RTL layout for all reports
4. Newest instruction wins in case of conflict
5. Every "لم تتم العودة" gets warning: "يرجى مراجعة إجازة الموظف"
6. Previous month count = 4,088 employees (reference)
7. Recruitment-only employees = unpaid annual leave
8. Status appears immediately after name in all reports
9. Columns with sum=0 are removed from detailed comparison
10. Gender (الجنسية) and Job Title (المسمى الوظيفي) from Total Payroll Register

## Classification Rules

### Employee Status

| Status | Arabic | Condition |
|--------|--------|-----------|
| Continuing | مستمر | In both current and previous month payroll |
| New Hire | تعيين جديد | Appointment date >= 26th of previous month |
| Terminated | مغادر | In previous month only |
| Returned from Leave | عائد من إجازة | Was on leave, now active |
| Not Returned | لم تتم العودة | On leave, not returned (see eligibility below) |
| Needs Review | يحتاج مراجعة | Any anomaly |

### New Hire Eligibility

Appointment date must be **NOT before the 26th of previous month** to be included in current month payroll.

### "لم تتم العودة" Eligibility

**Rule A (All Leave Types except Annual):**
- Eligible IF leave start date is after the 1st of current month

**Rule B (Annual Leave only):**
- Eligible only if NOT paid in advance before leave

**Warning flag mandatory:** "يرجى مراجعة إجازة الموظف"

### Recruitment-Only Employees (الإيجار)

Annual leave is **unpaid** — they are rented workers belonging to the recruitment company.

## Report Templates

### 1. Payroll Comparison (مقارنة الرواتب)

**Sheets:**
1. Comparison Summary — Overview with totals
2. Per-Employee Detail — Both months side by side
3. New Hires — Current month only
4. Terminations — Previous month only
5. Variances — Employees with salary changes

**Key columns:** Employee ID, Name, **Status**, Gender, Job Title, Previous Basic, Current Basic, Difference, Previous Allowances, Current Allowances, Allowances Diff, Previous Total, Current Total, Net Difference

**Conditional formatting:**
- Increases: Green
- Decreases: Red
- New hires: Blue row
- Terminations: Gray row

### 2. Detailed Comprehensive Comparison (مقارنة تفصيلية شامل)

**Excluded columns:** بدل التذاكر (Ticket Allowance), بدل التأشيرة (Visa Allowance)

**Zero-sum removal:** Any column where sum of all values = 0 → delete

**Required from Total Payroll Register:** Columns with exact values as recorded

### 3. Site Audit Report (تدقيق الموقع)

**6 Sheets:**
1. موظفون مستمرون (Continuing)
2. موظفون جدد (New Hires — with "موظف جديد" field)
3. عائدون من إجازة (Returned from Leave)
4. مفقودون من المسير (Missing from Payroll — **CRITICAL**)
5. مخالفات (Mismatches — Department, Section, ID, Status, Job Title)
6. يحتاجون مراجعة (Needs Review)

**Colors:** Continuing=white, New Hire=blue, Returned=green, Missing=**red**, Mismatch=yellow, Review=orange

### 4. Overtime Report (تقرير العمل الإضافي)

- **Cycle:** 16th previous month → 15th current month
- **Multiplier:** 1.5x (Saudi Labor Law Article 107)
- **Formula:** Hours × (Basic Salary / Standard Hours) × 1.5
- **Placement:** Before Net Salary column
- **Dual calendar:** Gregorian + Hijri dates
- **3-sheet validation:** Employees DB + Authorized Managers + Allowed Days + Manager Notes

### 5. Leave Analysis (تحليل الإجازات)

**Leave types:** Annual, Sick, Emergency, Unpaid, Hajj, Umrah, Maternity, Education
- Compound leave: Merge consecutive periods of same type
- Absence aggregation: Sum all absence days per employee

## Multi-Skill Execution Order

When multiple operations requested:

```
1. Database update (if needed)
2. Payroll comparison
3. Site audit on results
4. Quality assurance validation
5. Data transfer (if needed)
```

## Version History (Summary)

| Date | Change |
|------|--------|
| 2026-06-02 | Recruitment-only = unpaid annual leave; "لم تتم العودة" eligibility rules |
| 2026-06-11 | Overtime validation system (3 sheets + manager notes) |
| 2026-06-20 | CSV export rules (UTF-8, comma delimited, editable); Minami copies |
| 2026-06-28 | Previous month = 4,088; New hire cutoff = 26th; Excluded columns; Zero-sum removal; Status after name; Gender/Job Title integration; New hire "موظف جديد" field |
| 2026-06-29 | Central Memory Hub architecture transformation; Cross-skill sync; 10 system-wide rules |

## Knowledge Base Files (in `references/`)

| File | Content |
|------|---------|
| `kb-payroll-core-rules.md` | Core payroll logic, classifications, formulas |
| `kb-reports-templates.md` | Report structures, columns, conditional formatting |
| `kb-site-audit.md` | Site audit classifications, mismatch logic |
| `kb-leaves.md` | Leave types, eligibility, warning flags |
| `kb-overtime.md` | Overtime cycle, calculation, validation |
| `kb-company-structure.md` | Company codes, departments, projects |
| `kb-excel-rules.md` | Excel/CSV processing, validation rules |
| `kb-version-history.md` | Full chronological change log |
