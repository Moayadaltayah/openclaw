# Overtime Rules and Calculations

## Overtime Cycle

- **Period**: 16th of previous month to 15th of current month
- **Example for June payroll**: May 16 → June 15
- All overtime claims outside this period belong to a different cycle

## Dual Calendar Display

- **All dates must display both Gregorian and Hijri calendars**
- Hijri dates must be accurately calculated, not approximated
- Display format: `Gregorian Date (Hijri Date)`
- Example: `2026-06-15 (1447-12-01)`

## Three-Sheet Validation System

The overtime validation system requires three data sources:

### Sheet 1: Employees Database (قاعدة بيانات الموظفين)
Required columns:
- Employee ID (الرمز الوظيفي)
- Name (الاسم)
- Project assignment (المشروع)
- Basic Salary (الراتب الأساسي)
- Standard working hours (ساعات العمل المعيارية)

### Sheet 2: Authorized Managers Per Project (المديرون المختصون)
Required columns:
- Project name (المشروع)
- Manager name (اسم المدير)
- Manager ID (الرمز الوظيفي للمدير)
- Authorization level (مستوى التفويض)

### Sheet 3: Allowed Overtime Days (أيام العمل الإضافي المسموحة)
Required columns:
- Project name (المشروع)
- Allowed day of week (اليوم المسموح)
- Maximum hours per day (أقصى ساعات في اليوم)

### Sheet 4: Managers' Notes/Remarks (ملاحظات المديرين)
Required for overtime submitted on unauthorized days:
- Overtime date
- Employee ID
- Manager justification for unauthorized day
- Approval status

## Calculation Formula

### Overtime Amount (مبلغ العمل الإضافي)

```
Hourly Rate = Basic Salary / Standard Monthly Hours

Overtime Amount = Overtime Hours × Hourly Rate × 1.5

Where:
- Basic Salary = Employee's basic salary from payroll
- Standard Monthly Hours = Typically 240 hours (8 hours × 30 days) or as per contract
- 1.5 = Saudi Labor Law overtime multiplier
- Overtime Hours = Actual overtime hours worked
```

### Example

```
Employee Basic Salary = 5,000 SAR
Standard Monthly Hours = 240 hours
Overtime Hours = 10 hours

Hourly Rate = 5,000 / 240 = 20.83 SAR/hour
Overtime Amount = 10 × 20.83 × 1.5 = 312.50 SAR
```

## Column Placement in Payroll Reports

Overtime hours and amounts must be placed:
- **Immediately BEFORE the Net Salary column**
- After all allowance columns
- Before all deduction columns

This ensures overtime is included in gross pay before deductions.

## Validation Rules

### Before Processing Overtime

1. Verify overtime date falls within the cycle (16th-15th)
2. Check if the day is authorized for that project
3. Verify the manager is authorized for that project
4. Confirm hours do not exceed daily maximum
5. If day is NOT authorized → require manager's note with justification
6. Validate employee exists in current month payroll

### Unauthorized Day Processing

When overtime is submitted for an unauthorized day:
1. Flag the entry with yellow highlight
2. Require manager's written justification
3. Include in report with note: "يوم غير مسموح - يتطلب موافقة خاصة"
4. Calculate amount normally but mark for review

## Minami Copies (نسخ إضافي مينامي)

When generating overtime reports:
1. Determine the number of existing "إضافي مينامي" report copies
2. Produce the same number of copies
3. Use identical file naming convention
4. Format: Editable CSV, comma delimited (NOT read-only)
5. Arabic text must display correctly (UTF-8 encoding)

## Monthly Processing Steps

1. Collect overtime claims for period (16th-15th)
2. Validate against 3-sheet system
3. Calculate overtime amounts using 1.5x formula
4. Add to payroll report before net salary column
5. Generate summary: total employees, total hours, total amount
6. Flag unauthorized days and missing manager notes
7. Export Minami copies in CSV format
8. Update database with processed overtime data

## Saudi Labor Law Reference

- **Article 107**: Overtime rate is 1.5x normal hourly rate
- **Maximum daily overtime**: 2 hours (unless exceptional circumstances)
- **Overtime is voluntary** - employee cannot be forced
- **Friday/Saturday work**: If weekly holiday, compensated at 1.5x plus alternative day off
