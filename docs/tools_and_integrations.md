# Tools and integrations

## Tools

| Tool | What I use it for | Why |
|---|---|---|
| n8n | Runs the workflow and hosts the form | Visual, with retries and error outputs built in, and I can add code where I need it |
| Docker | Runs n8n on my computer | Simple way to run it locally |
| Groq with `openai/gpt-oss-120b` | Reads the redacted resume and judges each requirement | Fast (about 1.9 seconds in one earlier run), has JSON mode, and uses an OpenAI-compatible API |
| Airtable | One row per candidate | Easy to read, sort and filter, even if you're not technical |
| JavaScript in Code nodes | Redaction, prompt, checks, scoring, status and the alert stub | These need exact rules, not AI |

n8n is free to self-host, and Groq and Airtable both have free tiers. That's enough for a pilot, but not for production volume. See [costs.md](costs.md).

I also used Claude and Claude Code to plan the build, write the Code nodes and draft these docs. They don't run as part of the workflow.

## How each integration connects

```mermaid
flowchart LR
    U["Applicant"] -->|"fills in form"| N["n8n<br/>local Docker"]
    N -->|"redacted resume<br/>header auth"| Q["Groq API"]
    Q -->|"JSON answer"| N
    N -->|"candidate row<br/>personal access token"| T["Airtable"]
    R["Recruiter"] -->|"reviews"| T
```

### n8n form

n8n hosts the form, so there's no separate form tool. It has four fields: Full Name, Email, Phone (optional) and Resume (pasted text). There's no login on it.

### Groq API

| Setting | Value |
|---|---|
| Node | Groq AI (HTTP Request) |
| Method and URL | `POST https://api.groq.com/openai/v1/chat/completions` |
| Authentication | Header Auth |
| Header name | `Authorization` |
| Header value | `Bearer <your Groq API key>` |
| Body | JSON from the Build Prompt node (`groq_body`) |
| Timeout | 30 seconds |
| Retry | 2 tries, 2 seconds apart |

The prompt and model settings are in [system_prompt.md](../prompts/system_prompt.md).

### Airtable

| Setting | Value |
|---|---|
| Node | Save to Tracker (Airtable) |
| Authentication | Personal access token |
| Base and table | `Talent Match`, `Applicants` |
| Operation | Create record |
| Field mapping | Automatic. The names sent by the workflow must match the Airtable field names exactly |
| Typecast | On, so Airtable converts values to the field type where it can |
| Retry | 2 tries, 2 seconds apart |

Token scopes:

| Scope | Why |
|---|---|
| `data.records:write` | Create the candidate row |
| `data.records:read` | Read records. The workflow only creates rows, but n8n's Airtable setup asks for this scope |
| `schema.bases:read` | Lets n8n list the base, table and fields when you set up the node |

Give the token access to the `Talent Match` base only.

## Credentials

| Credential | n8n type | Name in the workflow | Used by |
|---|---|---|---|
| Groq API key | Header Auth | `Groq API` | Groq AI |
| Airtable personal access token | Airtable Personal Access Token | `Airtable Personal Access Token account` | Save to Tracker |

Both keys are stored in n8n, never in this repo. The exported workflow only has the name and ID of each credential.

After importing the workflow, create both credentials in your own n8n, select them in the two nodes, and pick your own Airtable base and table.

## Airtable fields

| Field | Type | What it holds |
|---|---|---|
| Name | Single line text | From the form |
| Status | Single select | One of the five review statuses, listed below |
| Candidate ID | Single line text | `C` plus 6 digits, made by the workflow |
| Email | Email | From the form |
| Match Score | Number (whole) | 0 to 100. Empty if the AI step failed |
| Skills Found | Long text | Comma-separated list |
| Evidence | Long text | One line per match: requirement, then the quote |
| Missing Qualifications | Long text | One gap per line |
| Missing Information | Long text | One item per line: missing basic facts, then "Human check needed" for each requirement a resume cannot prove |
| Recruiter Summary | Long text | 2 to 3 sentences |
| Error | Long text | Why processing failed. Empty when it worked |
| Processed At | Created time | Filled in by Airtable when the row is created. The workflow does not send it |

Status options: `PRIORITY_REVIEW`, `STANDARD_REVIEW`, `LOW_MATCH_REVIEW`, `INFO_NEEDED`, `PROCESSING_FAILED_REVIEW`.

The phone number isn't saved, because screening doesn't need it. The AI also estimates years of experience, but that has no field in the tracker yet.
