# Site Audit Rules and Classification Logic

## Audit Purpose

Compare a site-provided employee list (كشف الموقع) against payroll data to identify discrepancies, missing employees, and data mismatches.

## Data Sources Required

1. **Site Employee List** (كشف الموقع) - provided by site management
2. **Current Month Payroll** (مسير الشهر الحالي)
3. **Previous Month Payroll** (مسير الشهر السابق)
4. **Total Payroll Register** (كشف الرواتب الإجمالية)
5. **Company Structure** (الهيكل التنظيمي) - from `kb-company-structure.md`

## Classification Categories

### Category 1: Continuing (مستمر)
**Condition:** Employee is in both site list AND current month payroll, with matching data.

**Validation checks:**
- Employee ID matches
- Name matches (or close match)
- Department/Section match company structure
- Status is "on duty" in site list

**Output:** Listed in "موظفون مستمرون" sheet

---

### Category 2: New Hire (تعيين جديد)
**Condition:** Employee is in site list as "on duty" but NOT in previous month payroll.

**Additional check:**
- Appointment date >= 26th of previous month
- If appointment date < 26th of previous month → flag as "تعيين قديم مفقود من المسير"

**Required fields:**
- "موظف جديد" indicator (must be explicitly marked)
- Hire date
- Project assignment
- Department/Section

**Output:** Listed in "موظفون جدد" sheet with "موظف جديد" flag

---

### Category 3: Returned from Leave (عائد من إجازة)
**Condition:** Employee was on leave in previous month, now on site list as "on duty" AND in current payroll.

**Validation:**
- Previous month status was leave
- Current month status is active
- Site list shows "on duty"

**Output:** Listed in "عائدون من إجازة" sheet

---

### Category 4: Missing from Payroll (مفقود من المسير)
**Condition:** Employee is in site list as "on duty" but NOT in current month payroll.

**This is a CRITICAL finding.** Possible reasons:
1. Employee was terminated but site not updated
2. Payroll processing error
3. Employee transferred to different project
4. New hire not yet added to payroll

**Required action:**
- Red highlight
- Flag: "موظف موجود في الموقع غير موجود في المسير"
- Include in exceptions report
- Recommend immediate verification

**Output:** Listed in "مفقودون من المسير" sheet

---

### Category 5: Mismatch (مخالفة)
**Condition:** Employee is in both site list and payroll, but data does not match.

**Mismatch types to check:**

| Mismatch Type | Check | Severity |
|--------------|-------|----------|
| Department Mismatch | الإدارة in site ≠ الإدارة in payroll | High |
| Section Mismatch | القسم in site ≠ القسم in payroll | High |
| ID Number Discrepancy | رقم الهوية mismatch | Critical |
| Status Mismatch | Site says "on duty" but payroll says "on leave" | Critical |
| Job Title Mismatch | المسمى الوظيفي differs | Medium |

**Output:** Listed in "مخالفات" sheet with specific mismatch type

---

### Category 6: Needs Review (يحتاج مراجعة)
**Condition:** Any anomaly not fitting above categories.

Examples:
- Employee in payroll but not in site list
- Duplicate employee IDs
- Missing ID numbers
- Inconsistent employment status
- Employee in multiple sites simultaneously

**Output:** Listed in "يحتاجون مراجعة" sheet

## Audit Report Structure

### Sheet Order
1. **موظفون مستمرون** - Continuing employees
2. **موظفون جدد** - New hires (with "موظف جديد" field)
3. **عائدون من إجازة** - Returned from leave
4. **مفقودون من المسير** - Missing from payroll
5. **مخالفات** - Data mismatches
6. **يحتاجون مراجعة** - Needs review
7. **ملخص** - Summary statistics

### Summary Statistics
- Total employees in site list
- Total employees in current payroll
- Continuing count
- New hires count
- Returned from leave count
- Missing from payroll count (CRITICAL)
- Mismatch count
- Needs review count
- Department breakdown
- Section breakdown

## Conditional Formatting

| Category | Color Code |
|----------|-----------|
| Continuing | White background, green border |
| New Hire | Light blue background |
| Returned from leave | Light green background |
| Missing from payroll | Red background, bold |
| Mismatch | Yellow background |
| Needs review | Orange background |

## Reconciliation Workflow

1. Load site employee list
2. Load current and previous month payroll
3. Match by Employee ID
4. Classify each employee into one of 6 categories
5. For mismatches, identify specific mismatch type
6. Generate all 6 sheets + summary
7. Highlight critical findings (missing from payroll, ID mismatches)
8. Add summary with counts and percentages
9. Recommend actions for each critical finding

## Project Name Verification

When site list contains project names, verify against company structure:
- Compare project names in site list with official project names
- Flag any spelling variations or unofficial names
- Map to standard project codes from `kb-company-structure.md`

Known projects to verify (from user history):
- الحرس الوطني جدة
- الحرس الوطني الإحساء
- الحرس الوطني (and other locations)

All project names must be audited for accuracy.
