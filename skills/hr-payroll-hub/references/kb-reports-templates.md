# Report Templates and Structures

## Section 1: Payroll Comparison Report (مقارنة الرواتب)

### Purpose
Compare current month vs previous month payroll for all employees.

### Required Sheets
1. **Comparison Summary** - Overview with totals
2. **Per-Employee Detail** - Row per employee with both months side by side
3. **New Hires** - Employees only in current month
4. **Terminations** - Employees only in previous month
5. **Variances** - Only employees with salary changes

### Column Structure (Per-Employee Detail)

| Order | Column Name (AR) | Column Name (EN) | Source |
|-------|------------------|------------------|--------|
| 1 | الرمز الوظيفي | Employee ID | Payroll file |
| 2 | اسم الموظف | Employee Name | Payroll file |
| 3 | الحالة | Status | Calculated |
| 4 | الجنسية | Gender | Total Payroll Register |
| 5 | المسمى الوظيفي | Job Title | Total Payroll Register |
| 6 | الراتب الأساسي الشهر السابق | Prev Month Basic | Previous month |
| 7 | الراتب الأساسي الشهر الحالي | Current Month Basic | Current month |
| 8 | فرق الراتب الأساسي | Basic Salary Diff | Calculated |
| 9 | البدلات الشهر السابق | Prev Allowances | Previous month |
| 10 | البدلات الشهر الحالي | Current Allowances | Current month |
| 11 | فرق البدلات | Allowances Diff | Calculated |
| 12 | الإجمالي الشهر السابق | Prev Total | Calculated |
| 13 | الإجمالي الشهر الحالي | Current Total | Calculated |
| 14 | صافي الفرق | Net Difference | Calculated |

### Conditional Formatting
- Increases: Green background
- Decreases: Red background
- No change: No highlight
- New hires: Blue highlight entire row
- Terminations: Gray highlight entire row

### Summary Statistics
- Total employees previous month: 4,088 (fixed reference)
- Total employees current month: [calculated]
- New hires count and total value
- Terminations count and total value
- Net payroll change amount
- Average salary change per employee

---

## Section 2: Detailed Comprehensive Comparison (مقارنة تفصيلية شامل)

### Purpose
Detailed per-employee comparison showing every allowance category.

### Column Structure

| Order | Column Name (AR) | Description |
|-------|------------------|-------------|
| 1 | الرمز الوظيفي | Employee ID (from Total Payroll Register) |
| 2 | اسم الموظف | Employee Name |
| 3 | الجنسية | Gender (from Total Payroll Register) |
| 4 | المسمى الوظيفي | Job Title (from Total Payroll Register) |
| 5 | الحالة | Status: New Hire / Continuing / Terminated / Not Returned |
| 6 | الراتب الأساسي | Basic Salary |
| 7 | بدل السكن | Housing Allowance |
| 8 | بدل المواصلات | Transportation Allowance |
| 9 | بدل طبيعة عمل | Nature of Work Allowance |
| 10 | بدل إضافي | Additional Allowance |
| 11 | بدل تميز | Distinction Allowance |
| 12 | بدل غلاء معيشة | Cost of Living Allowance |
| 13 | البدلات الأخرى | Other Allowances (specify each) |
| 14 | إجمالي البدلات | Total Allowances |
| 15 | إجمالي الاستقطاعات | Total Deductions |
| 16 | صافي الراتب | Net Salary |
| 17 | فرق الشهر السابق | Difference from Previous Month |
| 18 | ملاحظات | Notes/Remarks |

### Excluded Columns (DO NOT INCLUDE)
- بدل التذاكر (Ticket Allowance)
- بدل التأشيرة (Visa Allowance)

### Zero-Sum Column Removal
After populating all data, delete any column where the sum of all rows = 0. These are unused allowance types.

### Columns from Total Payroll Register
The following must be extracted from the Total Payroll Register:
- Columns 1-2-6-8-9 and their exact values as recorded in the register
- Do not recalculate these independently

### Status Display
Status must appear immediately after employee name at the beginning of the report line.

---

## Section 3: Site Audit Report (تقرير تدقيق موقع)

### Purpose
Compare a site-provided employee list against current and previous month payroll data.

### Required Sheets

#### Sheet 1: موظفون مستمرون (Continuing Employees)
Employees present in both site list and current payroll with matching data.

Columns: Employee ID, Name, Department, Section, Job Title, Status

#### Sheet 2: موظفون جدد (New Hires)
Employees in site list as "on duty" but not in previous month payroll.

Columns: Employee ID, Name, Department, Section, Job Title, Hire Date, Status = "تعيين جديد"
- Must include field: "موظف جديد" indicator

#### Sheet 3: عائدون من إجازة (Returned from Leave)
Employees who were on leave last month but now on site and in payroll.

Columns: Employee ID, Name, Department, Leave Type, Return Date, Status

#### Sheet 4: مفقودون من المسير (Missing from Payroll)
Employees in site list as "on duty" but NOT in current month payroll.

Columns: Employee ID, Name, Department, Site Status, Payroll Status, Flag

#### Sheet 5: مخالفات (Mismatches)
Employees in both lists but with differing data.

Mismatch Types:
- Department mismatch (الإدارة)
- Section mismatch (القسم)
- ID Number discrepancy (رقم الهوية)
- Employment status mismatch

#### Sheet 6: يحتاجون مراجعة (Needs Review)
Any anomalies not fitting above categories.

### Conditional Formatting
- Missing from payroll: Red highlight
- Mismatches: Yellow highlight
- New hires: Green highlight
- Needs review: Orange highlight

---

## Section 4: Employee Audit Report (تقرير تدقيق موظفين)

### Purpose
Per-employee validation against multiple data sources.

### Validation Checks
1. Employee exists in payroll
2. Department/Section matches company structure
3. ID Number is valid and matches
4. Employment status is consistent
5. Leave status is valid
6. Overtime hours are authorized

### For New Hires Section
- Add field: "موظف جديد" (New Employee indicator)
- If new hire detected, clearly mark with visual flag
- Include hire date and project assignment

### Output Format
Table with columns:
- Employee ID
- Name
- Current Status
- Validation Result (✓ / ✗)
- Issues Found
- Recommended Action

---

## Section 5: Overtime Report (تقرير العمل الإضافي)

### Purpose
Calculate and validate overtime hours per employee.

### Report Cycle
- Period: 16th of previous month to 15th of current month
- Example: May 16 - June 15 for June payroll

### Required Data
1. Employees database sheet
2. Authorized managers per project sheet
3. Allowed overtime days sheet
4. Managers' notes/remarks sheet (for unauthorized day submissions)

### Column Structure

| Order | Column Name (AR) | Description |
|-------|------------------|-------------|
| 1 | الرمز الوظيفي | Employee ID |
| 2 | اسم الموظف | Employee Name |
| 3 | المشروع | Project |
| 4 | المدير المختص | Authorized Manager |
| 5 | تاريخ العمل الإضافي | Overtime Date |
| 6 | يوم مسموح؟ | Is Day Allowed? |
| 7 | عدد الساعات | Hours |
| 8 | مبلغ العمل الإضافي | Overtime Amount (Hours × 1.5x) |
| 9 | ملاحظات المدير | Manager Notes |
| 10 | التاريخ الهجري | Hijri Date |

### Calculation Formula
```
Overtime Amount = Hours × (Basic Salary / Standard Monthly Hours) × 1.5
```

### Dual Calendar Display
- All dates must show both Gregorian and Hijri
- Hijri date is calculated, not approximate

### Minami Copies
When generating overtime reports, produce the same number of copies as "إضافي مينامي" (overtime Minami) reports exist, with the same file naming convention. Files must be editable CSV format, comma delimited, not read-only.

---

## Section 6: Leave Analysis Report (تحليل الإجازات)

### Purpose
Analyze all leave types and their impact on payroll.

### Leave Types
1. **Annual Leave (إجازة سنوية)** - Paid, except recruitment-only (unpaid)
2. **Sick Leave (إجازة مرضية)** - Per Saudi Labor Law
3. **Emergency Leave (إجازة طارئة)** - Unpaid typically
4. **Unpaid Leave (إجازة بدون راتب)** - No salary
5. **Hajj Leave (إجازة حج)** - Per company policy
6. **Umrah Leave (إجازة عمرة)** - Per company policy
7. **Maternity Leave (إجازة وضع)** - Per Saudi Labor Law
8. **Education Leave (إجازة دراسية)** - Per company policy

### Special Rules
- Recruitment-only employees: Annual leave = **unpaid**
- "لم تتم العودة": See `kb-leaves.md` for eligibility
- Compound leave: Merge consecutive leave periods of same type
- Absence aggregation: Sum all absence days per employee

### Warning Flags
- "لم تتم العودة" employees: **"يرجى مراجعة إجازة الموظف"**
- Extended leave beyond policy: **"تجاوز مدة الإجازة المسموحة"**
- Recruitment-only on annual leave: **"إجازة غير مدفوعة - موظف إيجار"**

---

## Section 7: Employment Status Report (تقرير الحالات الوظيفية)

### Purpose
Summary of all employee status changes between months.

### Categories

| Status | Definition | Color Code |
|--------|-----------|------------|
| مستمر | Continuing - in both months | White/Green |
| تعيين جديد | New hire - only in current month | Blue |
| مغادر | Terminated - only in previous month | Gray |
| عائد من إجازة | Returned from leave | Light Green |
| لم تتم العودة | Not returned from leave | Yellow |
| منقول | Transferred to another site | Purple |
| يحتاج مراجعة | Needs review | Red |

### Output Format
Summary table + detail sheets per category.

---

## Section 8: Total Payroll Register Integration (كشف الرواتب الإجمالية)

### Purpose
Use the Total Payroll Register as the master data source.

### Integration Rules
1. Extract gender and job title from the register for all reports
2. Total salary in register = sum of all allowance columns
3. Use register values as authoritative source, not recalculated values
4. Map register columns to report columns precisely
5. Any discrepancy between register and other sources → flag for review

### Required Columns from Register
- Employee ID (الرمز الوظيفي)
- Name (الاسم)
- Gender (الجنسية)
- Job Title (المسمى الوظيفي)
- Basic Salary (الراتب الأساسي)
- Housing Allowance (بدل السكن)
- Transportation Allowance (بدل المواصلات)
- All other allowance columns
- Total Deductions (إجمالي الاستقطاعات)

---

## Section 9: Incentive Analysis Report (تحليل الحوافز)

### Purpose
Analyze and validate incentive allocations with department/position limits.

### Rules
- Upper limit controls per department and position
- Requires department manager approval for exceptions
- All incentive amounts must be justified

### Output
- Per-employee incentive summary
- Department totals
- Position category analysis
- Exception report (amounts exceeding limits)
- Approval tracking

---

## General Report Rules

1. All reports must be in **Arabic with RTL layout**
2. Headers must be bold with colored background
3. Summary statistics at top of each sheet
4. Conditional formatting for exceptions and flags
5. Password-protected if contains sensitive salary data (inform user)
6. Before generating: verify all stored rules in `kb-payroll-core-rules.md` are applied
7. After generating: validate with quality assurance rules
