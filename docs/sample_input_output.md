# Sample input and output

Three synthetic candidates and one failure test. The inputs come from [candidates.csv](../data/candidates.csv). The scores and statuses are from the latest run.

- The redacted text was made by running the code from the Prepare and Redact node on the CSV data.
- The AI also gets the job requirements and the candidate ID. See [system_prompt.md](../prompts/system_prompt.md).
- The Airtable records are copied from an export of the tracker.
- Every Evidence quote was checked against the resume. All the quoted words are there. The AI shortened some quotes with "..." or joined two with a semicolon.

| Candidate | Score | Status |
|---|---|---|
| Maria Santos | 100 | `PRIORITY_REVIEW` |
| Daniel Reyes | 53 | `STANDARD_REVIEW` |
| Alex Cruz | 0 | `INFO_NEEDED` |
| Daniel Reyes (failure test) | none | `PROCESSING_FAILED_REVIEW` |

![Airtable table with the three test candidates](images/airtable-results.png)

## 1. Maria Santos

### Form input

| Field | Value |
|---|---|
| Full Name | Maria Santos |
| Email | maria.santos@example.com |
| Phone | 0917 555 0142 |

Resume:

```text
MARIA SANTOS | Quezon City

Automation Developer, Northpoint Outsourcing (Mar 2022 to present)
- Built and maintain around 25 n8n workflows for HR, payroll and client reporting
- Made an applicant screening flow: Google Form to OpenAI API to Google Sheets, cut first pass screening from 2 days to half a day
- Wrote small Python scripts for data cleanup and a few JavaScript functions inside n8n
- Connected our ATS and HubSpot through their REST APIs and webhooks
- Added retry steps and Slack alerts when a workflow fails

Operations Analyst, Brightdesk Inc. (Jun 2020 to Feb 2022)
- Built Zapier and Make automations for onboarding emails and ticket routing
- Kept the team's Airtable base and wrote SQL queries for monthly reports

Skills: n8n, Make, Zapier, Python, JavaScript, OpenAI API, Airtable, Google Sheets, SQL, REST APIs
Education: BS Information Technology
```

### Redacted text sent to the AI

```text
[NAME] [NAME] | Quezon City

Automation Developer, Northpoint Outsourcing (Mar 2022 to present)
- Built and maintain around 25 n8n workflows for HR, payroll and client reporting
- Made an applicant screening flow: Google Form to OpenAI API to Google Sheets, cut first pass screening from 2 days to half a day
- Wrote small Python scripts for data cleanup and a few JavaScript functions inside n8n
- Connected our ATS and HubSpot through their REST APIs and webhooks
- Added retry steps and Slack alerts when a workflow fails

Operations Analyst, Brightdesk Inc. (Jun 2020 to Feb 2022)
- Built Zapier and Make automations for onboarding emails and ticket routing
- Kept the team's Airtable base and wrote SQL queries for monthly reports

Skills: n8n, Make, Zapier, Python, JavaScript, OpenAI API, Airtable, Google Sheets, SQL, REST APIs
Education: BS Information Technology
```

### Airtable record

| Field | Value |
|---|---|
| Candidate ID | C327589 |
| Name | Maria Santos |
| Email | maria.santos@example.com |
| Match Score | 100 |
| Status | `PRIORITY_REVIEW` |
| Skills Found | n8n, Make, Zapier, Python, JavaScript, OpenAI API, Airtable, Google Sheets, SQL, REST APIs, HubSpot, ATS |
| Evidence | At least 2 years of experience building automations for a business (must have): Built and maintain around 25 n8n workflows for HR, payroll and client reporting<br>Hands on experience with n8n, Make or Zapier (must have): Built and maintain around 25 n8n workflows... Built Zapier and Make automations<br>Has called an AI API (OpenAI, Claude or Gemini) from a workflow or code (must have): Made an applicant screening flow: Google Form to OpenAI API to Google Sheets<br>Can write basic Python or JavaScript (must have): Wrote small Python scripts for data cleanup and a few JavaScript functions inside n8n<br>Has worked with REST APIs and webhooks (must have): Connected our ATS and HubSpot through their REST APIs and webhooks<br>Airtable or Google Sheets as a database (nice to have): Kept the team's Airtable base and wrote SQL queries for monthly reports<br>Recruitment or HR experience (nice to have): Built and maintain ... for HR, payroll and client reporting; applicant screening flow<br>Logging and error alerts for automations (nice to have): Added retry steps and Slack alerts when a workflow fails<br>Some SQL (nice to have): wrote SQL queries for monthly reports |
| Missing Qualifications | (empty) |
| Missing Information | Human check needed: Good written English |
| Recruiter Summary | The candidate has over six years of hands‑on automation experience, primarily with n8n, Zapier and Make, and has integrated AI APIs, REST services, and error‑handling alerts. They also demonstrate solid Python/JavaScript scripting, SQL reporting, and HR/recruitment workflow expertise, making them a strong fit for the role. |
| Error | (empty) |
| Processed At | 12/29/2026 5:42pm |

Every requirement that counts toward the score is met with evidence.

## 2. Daniel Reyes

### Form input

| Field | Value |
|---|---|
| Full Name | Daniel Reyes |
| Email | daniel.reyes@example.com |
| Phone | 0928 555 0187 |

Resume:

```text
DANIEL REYES | Cebu City

Automation Associate, Lumen Realty Group (Jan 2025 to present)
- Set up Zapier zaps for lead intake from Facebook forms to Google Sheets
- Automated follow up emails for new leads
- Wrote some Google Apps Script (JavaScript) to clean up sheet data

Sales Operations Assistant, Lumen Realty Group (Jun 2024 to Dec 2024)
- Updated the sales tracker in Google Sheets every day
- Used ChatGPT to draft email templates for the sales team
- Trained 3 new hires on our CRM

Skills: Zapier, Google Sheets, Google Apps Script, ChatGPT, basic HTML
Currently taking an online Python course
```

### Redacted text sent to the AI

```text
[NAME] [NAME] | Cebu City

Automation Associate, Lumen Realty Group (Jan 2025 to present)
- Set up Zapier zaps for lead intake from Facebook forms to Google Sheets
- Automated follow up emails for new leads
- Wrote some Google Apps Script (JavaScript) to clean up sheet data

Sales Operations Assistant, Lumen Realty Group (Jun 2024 to Dec 2024)
- Updated the sales tracker in Google Sheets every day
- Used ChatGPT to draft email templates for the sales team
- Trained 3 new hires on our CRM

Skills: Zapier, Google Sheets, Google Apps Script, ChatGPT, basic HTML
Currently taking an online Python course
```

### Airtable record

![Daniel's record in Airtable](images/daniel-record.png)

| Field | Value |
|---|---|
| Candidate ID | C354515 |
| Name | Daniel Reyes |
| Email | daniel.reyes@example.com |
| Match Score | 53 |
| Status | `STANDARD_REVIEW` |
| Skills Found | Zapier, Google Sheets, Google Apps Script, ChatGPT, basic HTML, Python (learning), JavaScript |
| Evidence | At least 2 years of experience building automations for a business (must have): Automation Associate, Lumen Realty Group (Jan 2025 to present) - Set up Zapier zaps for lead intake from Facebook forms to Google Sheets<br>Hands on experience with n8n, Make or Zapier (must have): Set up Zapier zaps for lead intake from Facebook forms to Google Sheets<br>Can write basic Python or JavaScript (must have): Wrote some Google Apps Script (JavaScript) to clean up sheet data<br>Airtable or Google Sheets as a database (nice to have): lead intake from Facebook forms to Google Sheets |
| Missing Qualifications | Has called an AI API (OpenAI, Claude or Gemini) from a workflow or code (must have)<br>Has worked with REST APIs and webhooks (must have)<br>Recruitment or HR experience (nice to have)<br>Logging and error alerts for automations (nice to have)<br>Some SQL (nice to have) |
| Missing Information | Human check needed: Good written English |
| Recruiter Summary | The candidate has solid automation experience using Zapier and JavaScript, meeting the core must‑haves except for AI‑API calls and REST/webhook work. They demonstrate good written English and relevant spreadsheet/database usage, but lack the nice‑to‑have HR background and SQL skills. |
| Error | (empty) |
| Processed At | 12/29/2026 5:42pm |

The points add up like this: 3 must-haves (9) plus 1 nice-to-have (1) is 10 out of 19, which gives 53.

In earlier runs the AI counted "Used ChatGPT to draft email templates" as AI API experience. After I made the prompt rule stricter, it's now listed under Missing Qualifications.

Two things here still need a person to check:

- **Years of experience.** The automation job started in January 2025, so on the day of this run it was just under 2 years. The AI still marked the 2-year requirement as met. Without it, the score would be 7 out of 19, or 37, which is `LOW_MATCH_REVIEW`.
- **Written English.** The summary says Daniel shows good written English, but the AI also marked that as something a resume can't prove.

## 3. Alex Cruz

### Form input

| Field | Value |
|---|---|
| Full Name | Alex Cruz |
| Email | alex.cruz@example.com |
| Phone | (left blank) |

Resume:

```text
Alex Cruz

IT support for a few years. Interested in getting into automation and AI.
Hardworking, fast learner, good with computers and people.

References available on request.
```

### Redacted text sent to the AI

```text
[NAME] [NAME]

IT support for a few years. Interested in getting into automation and AI.
Hardworking, fast learner, good with computers and people.

References available on request.
```

### Airtable record

| Field | Value |
|---|---|
| Candidate ID | C380675 |
| Name | Alex Cruz |
| Email | alex.cruz@example.com |
| Match Score | 0 |
| Status | `INFO_NEEDED` |
| Skills Found | IT support |
| Evidence | (empty) |
| Missing Qualifications | At least 2 years of experience building automations for a business (must have)<br>Hands on experience with n8n, Make or Zapier (must have)<br>Has called an AI API (OpenAI, Claude or Gemini) from a workflow or code (must have)<br>Can write basic Python or JavaScript (must have)<br>Has worked with REST APIs and webhooks (must have)<br>Airtable or Google Sheets as a database (nice to have)<br>Recruitment or HR experience (nice to have)<br>Logging and error alerts for automations (nice to have)<br>Some SQL (nice to have) |
| Missing Information | Job titles<br>Employers<br>Employment dates<br>Automation tools used<br>Programming languages<br>API experience<br>Human check needed: Good written English |
| Recruiter Summary | The candidate has an IT support background but provides no concrete evidence of automation, programming, or API experience required for the role. Key details such as job titles, employers, dates, and specific tools are missing, making it difficult to assess fit. Further clarification would be needed to determine suitability. |
| Error | (empty) |
| Processed At | 12/29/2026 5:43pm |

The resume has 27 words, which is under the 40-word limit. That alone sets the status to `INFO_NEEDED`, whatever the score is. The AI also listed programming languages and API experience under Missing Information, although the prompt asks for basic facts only.

## 4. Failure test: Daniel Reyes

The Groq URL was broken on purpose. The form input and redacted text are the same as in section 2, but the AI never answered. The call was retried, failed again, and the candidate was still saved. This test was run before the scoring change. The nodes on the error path did not change.

### Airtable record

| Field | Value |
|---|---|
| Candidate ID | (record not kept; test run before the final version) |
| Name | Daniel Reyes |
| Email | daniel.reyes@example.com |
| Match Score | (empty) |
| Status | `PROCESSING_FAILED_REVIEW` |
| Skills Found | (empty) |
| Evidence | (empty) |
| Missing Qualifications | (empty) |
| Missing Information | (empty) |
| Recruiter Summary | (empty) |
| Error | AI step failed after retry: (record not kept; test run before the final version) |
| Processed At | (record not kept; test run before the final version) |

The alert stub also ran. It builds a message in this format:

```text
ALERT: candidate <Candidate ID> needs manual review. <Error>
```
