# Next steps

This is a working pilot, but I've only tested it with three made-up candidates and one job. Here's what it can't do yet and what I'd build before using it with real applicants.

## Known limitations

| Limitation | Possible fix |
|---|---|
| Some phone numbers can reach the AI. The form number and common mobile formats are removed, but something like a reference's landline may get through | Broader phone detection, tested on more formats |
| If Airtable is down, no row is saved and the alert may not name the candidate | Pass the candidate's details to the alert and keep a backup of each submission |
| Scores can change between runs. Daniel got 63, then 68 with the same prompt. Someone near a cutoff could change status | Measure it on a larger sample |
| Alerts only go to the n8n log | Connect email or Slack |
| The AI can misjudge a requirement. It used to count ChatGPT use as AI API experience. A stricter prompt rule fixed that in the latest run, but other judgments can still be wrong | Test prompt changes against recruiter feedback |
| Quotes aren't checked against the resume | Search for each quote in the resume text and flag it if it's missing |
| If the AI skips one requirement and repeats another, the count check misses it | Give each requirement an ID |
| Candidate IDs can repeat. They use the last 6 digits of a timestamp, which start over about every 17 minutes | Use a longer ID or a running number |
| Applicants can only paste text | PDF and DOCX parsing |

## What I'd build next

The first three need to happen before any real applicant data goes in.

1. **Access control.** Limit who can open n8n, Airtable and the run history, and decide how long candidate data is kept.
2. **Real alerts.** Send failures to email or Slack with the candidate ID and the error, including when Airtable is down.
3. **Bias audit.** Run a larger sample and compare results across groups. Try the same resume with the name, school or gaps changed. Get legal advice on local hiring rules, and repeat the audit after any prompt or model change.
4. **PDF and DOCX parsing.** Turn uploads into text before redaction, and send unreadable files to a person.
5. **Email or ATS intake.** Pull applications from a shared inbox or the ATS, and check for duplicates.
6. **Recruiter feedback.** Let recruiters record their decision and mark judgments they disagree with, then use that to improve the prompt.

## What should stay the same

A person reviews every candidate, and there is no reject status. Personal details come out before the AI call. The code calculates the score, not the AI.
