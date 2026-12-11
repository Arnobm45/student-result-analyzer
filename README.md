# Student Academic Result Analysis & Report Card Generator

An Excel project that cleans student data, calculates results, prints individual grade cards and analyses class performance.

## Features

- Automatic total, percentage, SGPA, grade, rank and pass/fail
- Printable report card selected by admission number
- Individual student analysis compared with the class and section
- Class dashboard with subject, branch and SGPA statistics
- Data cleaning sheet and validation rules to catch bad entries

## Files

| File | Description |
|---|---|
| `Student_Academic_Result_Analysis_and_Report_Card_Generator.xlsx` | Main project workbook |
| `Student_Result_Analysis_Presentation.pptx` | Project presentation |
| `README.md` | Project documentation |

## Workbook structure

| Sheet | Purpose |
|---|---|
| Data Cleaning | Cleans raw entries and marks each row READY or FIX |
| Data Validation | Lists entry rules and audits the Database |
| Database | Student details, attendance and marks |
| Rating | Grade scale, subjects, programmes and report settings |
| ReportCard | Printable grade card |
| Micro View | Analysis of one student |
| Macro View | Analysis of the whole class |
| Record | Calculated results for every student |

## How to use

1. **Add students:** paste raw data into columns B:O of `Data Cleaning`.
2. **Fix errors:** correct the rows marked `FIX`.
3. **Save records:** copy the `READY` rows and use Paste Values in the next empty row of `Database`.
4. **Check data:** confirm that the audit on `Data Validation` shows no issues.
5. **Print a report card:** on `ReportCard`, choose the admission number in cell K3 and the behaviour rating (1–5) in K4, then print.
6. **View a student:** choose the admission number in cell C5 of `Micro View`.
7. **View the class:** open `Macro View`.

After adding students, check that they appear in `Record` and in the class totals.

## Calculation rules

- **SGPA** = sum of (credits × grade points) ÷ total credits (19)
- **Pass** requires at least 40 marks in every subject
- **Minimum attendance** is 75%

| Marks | Grade | Grade points |
|---|---|---|
| 90 and above | O | 10 |
| 80–89 | E | 9 |
| 70–79 | A | 8 |
| 60–69 | B | 7 |
| 50–59 | C | 6 |
| 40–49 | D | 5 |
| Below 40 | F | 0 |

The overall grade on percentage (A1 to E) uses a separate scale on the `Rating` sheet.

## Result summary (current data)

| Measure | Value |
|---|---|
| Students | 150 |
| Passed / Failed | 129 / 21 |
| Pass percentage | 86% |
| Average SGPA | 7.24 |
| Highest SGPA | 9.21 |
| Average percentage | 68.2% |
| Students below 75% attendance | 48 |

## Subjects

DSA, JAVA OOPS, Computer Architecture, Mobile Computing, Software Design, and Design & Analysis.

## Notes

- Mark bands, some subject codes and some credits are placeholders. Update them on the `Rating` sheet to match your university rules.
- The institute name, exam title and issue date are also set on the `Rating` sheet.

## Requirements

Microsoft Excel (a recent version is recommended).

## Team

| Name | Course | 
|---|---|
| Arnob Mondal | B.Tech |
| Subhojit Karar | B.Tech |
| Kumar Shourya | B.Tech |

**Mentor:** Sayan Sau
