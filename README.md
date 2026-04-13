# 🏫 ClassPulse — Student Attendance Tracker

> Automatically process daily student attendance from CSV, score risk levels, email parents, and generate an interactive 5-tab HTML dashboard. Runs every weekday at 17:30 with no manual input.

**Published on the [n8n Creator Hub](https://n8n.io/workflows/14068-track-student-attendance-from-csv-email-parents-and-build-an-html-dashboard/) by Tejasv Makkar.**

---

## What It Does

1. Reads `student_attendance.csv` and filters to today's records
2. Splits students into Absent / Present branches
3. Merges absent students with parent contacts
4. Scores each student: risk level, attendance %, streak, trend
5. Sends a colour-coded HTML email to each absent student's parent
6. Builds an interactive `dashboard.html` (5 tabs, filters, charts)
7. Updates `attendance_report.csv` with the latest records

---

## Architecture

![ClassPulse Architecture](./Architecture.png)

---

## Risk Scoring Logic

Evaluated per student from the last 30 days of data:

| Level | Condition |
|---|---|
| 🔴 HIGH | 5+ absences in 30 days, OR 3+ consecutive absences |
| 🟡 MEDIUM | 3–4 absences in 30 days |
| 🟢 LOW | 1–2 absences in 30 days |

Additional metrics computed per student:
- **Attendance %** — days present / total school days
- **Consecutive streak** — current run of absences
- **Trend** — `WORSENING` or `IMPROVING` based on recent pattern

---

## Node Reference

| Node | Purpose |
|---|---|
| `Recurring Time Trigger` | Cron: `30 17 * * 1-5` — Mon–Fri at 17:30 |
| `Student Attendance Data` | Reads `student_attendance.csv` from n8n files folder |
| `Extract Attendance CSV` | Parses CSV with header row |
| `Date Filter` | Keeps only rows where `Date = today (dd-MM-yyyy)` |
| `IF: Is Absent?` | Routes on `Status = "Absent"` |
| `Students Contacts` | Reads `student_contacts.csv` (once per run) |
| `Extract Contacts CSV` | Parses contacts CSV |
| `Merge Absent + Contacts` | Joins on `StudentID` |
| `Alert Logic Block` | Computes risk, %, streak, trend |
| `Generate Absence Email` | Builds colour-coded HTML email per student |
| `Send Email` | Sends via SMTP to parent |
| `No Absences Today` | False branch — skips email, passes to report |
| `Build Dashboard and Report` | Packages today's data for dashboard |
| `Existing Report History` | Reads current `attendance_report.csv` |
| `Extract History CSV` | Parses history CSV |
| `Combine History + Build Dashboard` | Merges all-time history with today |
| `Convert Data` | Prepares data structure for HTML template |
| `Build Visual Report and Update Attendance File` | Generates `dashboard.html` + updates CSV |

---

## Dashboard Tabs

| Tab | Contents |
|---|---|
| **Today** | Today's absences by class and subject |
| **Weekly** | This week's totals and daily breakdown |
| **Monthly** | Month-by-month trend chart, subject-wise bar chart |
| **Full History** | Filterable table of all records |
| **At-Risk** | HIGH/MEDIUM risk students, worsening trend list, top 10 most absent |

**Filters available:** Class · Alert level · Trend direction

**KPI cards:** Total absences · High risk count · Worsening trend · Avg attendance % · School days recorded

---

## Input File Schemas

### student_attendance.csv

| Column | Example |
|---|---|
| `Date` | `16-03-2026` |
| `StudentID` | `ST221` |
| `Name` | `Student566` |
| `Class` | `10-B` |
| `Subject` | `English` |
| `Teacher` | `Mr. Smith` |
| `Status` | `Absent` or `Present` |

### student_contacts.csv

| Column | Example |
|---|---|
| `StudentID` | `ST221` |
| `ParentName` | `Jane Doe` |
| `ParentEmail` | `jane.doe@example.com` |

---

## Setup

1. Upload `student_attendance.csv` to the n8n files folder
2. Upload `student_contacts.csv` to the n8n files folder
3. Create an empty `attendance_report.csv` in the n8n files folder
4. Add `smtp_user` in n8n → Settings → Variables
5. Configure SMTP credentials in the `Send Email` node
6. Update recipient email in the email node if needed
7. Activate the workflow (cron fires Mon–Fri 17:30)

---

## Notes

- The date filter ensures only today's rows are processed — running the workflow twice on the same day is safe
- The dashboard updates every day whether or not there are absences
- The HTML dashboard is a single self-contained file — no server required, works in any browser
- Adjust the cron expression if your school day ends at a different time

---

## Template

Use directly from n8n Creator Hub:
👉 [View on n8n Creator Hub](https://n8n.io/workflows/14068-track-student-attendance-from-csv-email-parents-and-build-an-html-dashboard/)

---

## Tech Stack

- **n8n** — workflow automation engine
- **CSV files** — attendance and contacts data source
- **JavaScript** — risk scoring logic
- **SMTP** — parent email notifications
- **HTML/JS** — self-contained interactive dashboard
