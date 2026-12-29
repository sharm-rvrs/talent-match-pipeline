# Workflow

Each form submission goes through 10 nodes and ends up as a row in Airtable for a person to review. The export is in [talent-match-pipeline.json](../workflow/talent-match-pipeline.json).

## Diagram

Solid lines are the normal path. Red dashed lines are the error and failure paths.

```mermaid
flowchart TD
    A["On form submission<br/>n8n form"]
    B["Job Description<br/>Edit Fields"]
    C["Prepare and Redact<br/>Code"]
    D["Build Prompt<br/>Code"]
    E["Groq AI<br/>HTTP Request"]
    F["Validate and Flag<br/>Code"]
    G["Save to Tracker<br/>Airtable"]
    H{"Failed?<br/>If"}
    I["Handle AI Failure<br/>Code"]
    J["Send Alert<br/>Code stub"]
    K(["Done: waiting for human review"])

    A --> B
    B --> C
    C --> D
    D --> E
    E -->|success| F
    F --> G
    G -->|success| H
    H -->|false| K
    E -.->|"error after 2 tries"| I
    I -.-> G
    G -.->|"error after 2 tries"| J
    H -.->|"true: PROCESSING_FAILED_REVIEW"| J

    classDef errorNode fill:#fde8e8,stroke:#c0392b,color:#7b1e14
    class I,J errorNode
    linkStyle 8,9,10,11 stroke:#c0392b,stroke-width:2px
```

The rounded "Done" box isn't a node. It just shows where the workflow ends.

This is the same workflow in n8n after a successful run:

![The workflow in n8n after a successful run](images/n8n-canvas.png)

## Node by node

| # | Node | What it does | Input | Output |
|---|---|---|---|---|
| 1 | On form submission | Shows the application form and starts the workflow | Full Name, Email, Phone (optional), Resume (pasted text) | The form answers |
| 2 | Job Description | Adds the job requirements used for scoring | The form answers | The form answers plus `job_description` |
| 3 | Prepare and Redact | Creates a candidate ID, replaces personal details in the resume, and flags resumes under 40 words | Form answers and `job_description` | `candidate_id`, `name`, `email`, `phone`, `job_description`, `resume_redacted`, `resume_is_short` |
| 4 | Build Prompt | Builds the AI request: system prompt, user message and settings | Output of node 3 | The same fields plus `groq_body` |
| 5 | Groq AI | Sends `groq_body` to Groq. 30 second timeout, 2 tries, 2 seconds apart | `groq_body` | Success: the AI response. Error: goes to Handle AI Failure |
| 6 | Validate and Flag | Parses and checks the AI answer, repairs small format issues, calculates the score, and sets the status | The AI response, plus candidate details from node 4 | One record with the tracker fields |
| 7 | Handle AI Failure | Builds a record for a candidate whose AI call failed | The error, plus candidate details from node 4 | Candidate ID, Name, Email, Status `PROCESSING_FAILED_REVIEW` and Error |
| 8 | Save to Tracker | Creates one row in the Airtable `Applicants` table. 2 tries, 2 seconds apart | The record from node 6 or 7 | Success: the saved row. Error: goes to Send Alert |
| 9 | Failed? | Checks if the saved Status is `PROCESSING_FAILED_REVIEW` | The saved row | True: Send Alert. False: the workflow ends |
| 10 | Send Alert | Builds an alert message and writes it to the n8n log. This is a stub for a real email or Slack message | The failed row, or the Airtable error | `alert_sent` and `alert_message` |

A few things that aren't obvious from the table:

- The Job Description node holds only the requirements used for scoring. The full posting is in [job_description.txt](../data/job_description.txt).
- The phone number is only used to find and remove that number from the resume. It isn't saved to Airtable or sent to the AI.
- Candidate IDs are `C` plus 6 digits from the timestamp. The IDs in [candidates.csv](../data/candidates.csv) are just labels for the sample data.

## What gets redacted

| Detail | How it is found | Replaced with |
|---|---|---|
| Email | Anything that looks like an email address | `[EMAIL]` |
| Phone | Common mobile formats, plus the number typed in the form with any spacing, dots, dashes or brackets | `[PHONE]` |
| Name | Each part of the name typed in the form, if it is longer than one letter | `[NAME]` |

Everything else stays in, including the city. Phone numbers in less common formats can also get through.

## How the score is calculated

The AI judges each requirement. The code does the math.

| AI judgment | What it means | Effect on the score | Where it shows up |
|---|---|---|---|
| Met, with an evidence quote | The resume directly shows it | Earns the points | Evidence |
| Met, with no quote | A claim with nothing to back it up | Counts as not met | Missing Qualifications |
| Not met | The resume does not show it | Earns 0 points | Missing Qualifications |
| Null | A resume cannot prove it, such as written English | Left out | Missing Information, as "Human check needed" |

A must-have is worth 3 points and a nice-to-have is worth 1 point.

```text
Score = points earned / points possible x 100, rounded to a whole number
```

Example with the current job, which has 6 must-haves and 4 nice-to-haves: if only written English is null, the points possible are 5 x 3 + 4 x 1 = 19. A candidate who meets 3 must-haves and 2 nice-to-haves earns 11 points. The score is 11 / 19 x 100 = 58.

The same judgments always give the same score, and each point can be traced to a requirement. But the judgments come from the AI, so they can be wrong or change between runs.

## How the status is set

The code sets the status, not the AI. It checks the rules in this order and stops at the first match.

| Order | Status | Rule |
|---|---|---|
| 1 | `PROCESSING_FAILED_REVIEW` | The AI call failed after the retry, or the AI answer failed a check |
| 2 | `INFO_NEEDED` | Resume under 40 words, or no requirement could be judged (all null), or 3 or more missing basic facts and fewer than 2 met requirements |
| 3 | `PRIORITY_REVIEW` | Score 75 to 100 |
| 4 | `STANDARD_REVIEW` | Score 45 to 74 |
| 5 | `LOW_MATCH_REVIEW` | Score below 45 |

There is no reject status. A person looks at every candidate, whatever the status is.

## Test results

| Candidate | Score | Status |
|---|---|---|
| Maria Santos | 100 | `PRIORITY_REVIEW` |
| Daniel Reyes | 53 | `STANDARD_REVIEW` |
| Alex Cruz | 0 | `INFO_NEEDED` |

With an earlier version of the prompt, Daniel got 63 in one run and 68 in the next. The math didn't change, but the AI's judgments did. The full inputs and records are in [sample_input_output.md](sample_input_output.md).

## Example: Maria Santos

Maria is one of the made-up candidates.

1. Maria's details and resume go in through the form, and the workflow adds the job requirements.
2. "MARIA SANTOS | Quezon City" becomes "[NAME] [NAME] | Quezon City". The email and phone are removed too if they appear in the resume. Maria gets a candidate ID.
3. The AI gets the redacted resume and the requirements. It judges each one and quotes the resume for the ones that are met. An earlier run took about 1.9 seconds.
4. Every requirement that counts toward the score is met, so the code gives Maria 100 and sets `PRIORITY_REVIEW`.
5. The row is saved in Airtable. The name and email are added back here so the recruiter knows who it is.
6. Nothing failed, so there's no alert. A recruiter reads the row and decides what happens next.
