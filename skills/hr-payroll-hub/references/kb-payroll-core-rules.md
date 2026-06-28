# Core Payroll Rules

## Key Identifiers

- **Primary Key**: Employee ID (الرمز الوظيفي) - used for all cross-referencing
- **Secondary Key**: ID Number (رقم الهوية) - used for verification when Employee ID may have duplicates or issues
- **Never** use name alone for matching - always use Employee ID first, ID Number as verification

## Data Integration Rules

### Total Payroll Register (كشف الرواتب الإجمالية)

When processing payroll data:

1. **Gender (الجنسية)** and **Job Title (المسمى الوظيفي)** must be added from the Total Payroll Register to all reports
2. **Total Salary (الراتب الإجمالي)** is the sum of all allowance columns, NOT a separate column to be imported
3. When comparing current vs previous month, pull gender and job title from the most recent total payroll register available

### New Hire Classification

An employee is classified as **New Hire (تعيين جديد)** if:
- Appointment date is **NOT before the 26th of the previous month**
- Example: For June payroll, appointment date must be >= May 26
- New hires must be flagged separately in all reports

### Terminated Employee Classification

An employee is classified as **Terminated (مغادر)** if:
- Present in previous month payroll but absent from current month payroll
- Must be listed in the separations/terminations report

### Continuing Employee Classification

An employee is **Continuing (مستمر)** if:
- Present in both current and previous month payroll with same Employee ID
- Status unchanged

## Comparison Column Rules

### Excluded Columns from Detailed Comparison

The following columns **must be excluded** from the detailed comprehensive comparison (مقارنة تفصيلية شامل):

| Column Name | Reason |
|-------------|--------|
| بدل التذاكر (Ticket Allowance) | Non-comparable benefit |
| بدل التأشيرة (Visa Allowance) | Non-comparable benefit |

### Columns that Sum to Zero

Any column in the detailed comparison where **the sum of all values equals zero** across all employees must be **deleted/removed** from the report. These represent unused allowance types.

### Required Column Presence

The following columns **must** be present in the detailed comparison report (columns 1-2-6-8-9 referenced by user):
1. Employee basic salary
2. Housing allowance
6. Transportation allowance
8. Other applicable allowances
9. Total deductions

These are extracted from the Total Payroll Register, NOT invented.

## Eligibility Rules

### "لم تتم العودة" (Not Returned from Leave) Eligibility

An employee marked as "لم تتم العودة" is eligible for salary IF:

**Rule A (All Leave Types except Annual):**
- Leave start date is **after the 1st of the current month**
- Example: For June payroll, leave started after June 1

**Rule B (Annual Leave specifically):**
- Eligible only if **NOT paid in advance before the leave**
- If paid in advance before leave → NOT eligible for current month

**Warning Flag:**
- Every employee with "لم تتم العودة" status **must** carry the warning: **"يرجى مراجعة إجازة الموظف"**
- This flag must appear in all reports where such employees are listed

### Recruitment-Only Employees (الإيجار)

- Annual leave for recruitment-only employees is treated as **unpaid leave**
- Reason: They are rented workers belonging to the recruitment company, not permanent staff

## Status Display Rules

### Report Header Status

In **all** reports, the employee status must appear **immediately after the employee name** at the beginning of the report. Format:

```
[Employee Name] - [Status]
```

Where status is one of:
- تعيين جديد (New Hire)
- مغادر (Terminated)
- مستمر (Continuing)
- عائد من إجازة (Returned from Leave)
- لم تتم العودة (Not Returned)
- يحتاج مراجعة (Needs Review)

## Calculation Rules

### Overtime Hours Calculation

- **Multiplier**: 1.5x per Saudi Labor Law
- **Formula**: Overtime Pay = (Basic Salary / Standard Hours) × Overtime Hours × 1.5
- Overtime hours must be added before the net salary column in all payroll reports

### Total Salary Calculation

- Total Salary = Sum of all positive allowance columns
- Net Salary = Total Salary - Total Deductions
- Both must be explicitly shown in reports

### Previous Month Payroll Count Reference

- Previous month employee count: **4,088 employees** (as established in June 2026 session)
- Current month count may differ due to new hires and terminations
- Always report the delta with explanation

## Classification Logic for Site Audit

When auditing a site employee list against payroll data, classify each employee as:

| Classification | Condition |
|----------------|-----------|
| Continuing (مستمر) | In both site list and current payroll, data matches |
| New Hire (تعيين جديد) | In site list as "on duty" but NOT in previous month payroll |
| Returned from Leave (عائد من إجازة) | Was on leave last month, now on site and in payroll |
| Missing from Payroll (مفقود من المسير) | In site list as "on duty" but NOT in current payroll |
| Mismatch (مخالفة) | In both lists but department/section/ID differs |
| Needs Review (يحتاج مراجعة) | Any anomaly that doesn't fit above categories |

**Special Flag for New Hires in Site Audit:**
When employee is classified as "New Hire" in the site audit page, add a field indicating **"موظف جديد"** with the ability to mark them clearly.

## Data Quality Rules

### Before Generating Any Report

1. Verify Employee ID uniqueness (no duplicates)
2. Verify ID Number format consistency
3. Check for empty/null values in critical columns
4. Validate that all required columns from Total Payroll Register are present
5. Confirm month/year context is correctly identified
6. Apply all stored rules before proceeding

### Cross-Reference Validation

When multiple data sources are provided:
- Match by Employee ID first
- Verify with ID Number
- Flag any mismatches between sources
- Never silently override data - always flag discrepancies
