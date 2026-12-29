# Talent Match Pipeline

I built this n8n workflow to help with the first pass of resume screening. An applicant fills in a form, the workflow removes personal details, and an AI model checks the resume against each job requirement. Code then works out a score, and everything goes to Airtable: score, evidence, gaps and a short summary.

It's a pilot, tested only with made-up candidates. Every candidate goes to a person for review. Nobody is rejected automatically.

## How it works

```mermaid
flowchart LR
    A["Application form"] --> B["Remove<br/>personal details"]
    B --> C["AI judges each<br/>requirement"]
    C --> D["Code checks the answer<br/>and calculates the score"]
    D --> E["Save to<br/>Airtable"]
    E --> F["Human review"]
```

If the AI step fails, the candidate is still saved and marked for review. The full diagram, with the error paths, is in [docs/workflow.md](docs/workflow.md).

![The workflow in n8n after a successful run](docs/images/n8n-canvas.png)

**Scoring:** must-haves are worth 3 points and nice-to-haves 1 point. The score is points earned out of points possible, times 100. Some things can't be proven by a resume, like written English. Those are left out of the score and marked for a human check.

## Stack

| Part | Tool |
|---|---|
| Workflow engine | n8n, self-hosted locally in Docker |
| Intake | n8n form (name, email, phone, resume text) |
| AI model | `openai/gpt-oss-120b` on Groq, called over HTTP |
| Tracker | Airtable |
| Code | JavaScript in n8n Code nodes |
| Build help | Claude and Claude Code |

## Results

| Candidate (synthetic) | Score | Status |
|---|---|---|
| Maria Santos | 100 | `PRIORITY_REVIEW` |
| Daniel Reyes | 53 | `STANDARD_REVIEW` |
| Alex Cruz | 0 | `INFO_NEEDED` |

![Airtable table with the three test candidates](docs/images/airtable-results.png)

The scores aren't exact, because the AI's judgments can change between runs. Each one is saved with its quote, so a reviewer can check it. See [the full records](docs/sample_input_output.md).

## Setup

You need Docker, a Groq account and an Airtable account.

**1. Start n8n**

```bash
docker volume create n8n_data
docker run -it --rm --name n8n -p 5678:5678 -v n8n_data:/home/node/.n8n docker.n8n.io/n8nio/n8n
```

Open `http://localhost:5678` and create the owner account.

**2. Import the workflow**

Create a new workflow, choose **Import from File** in the menu, and pick [workflow/talent-match-pipeline.json](workflow/talent-match-pipeline.json).

**3. Create the Airtable table**

Create a base called `Talent Match` with a table called `Applicants`. Add the fields below. The names must match exactly.

| Field | Type |
|---|---|
| Name, Candidate ID | Single line text |
| Email | Email |
| Match Score | Number (whole) |
| Status | Single select: `PRIORITY_REVIEW`, `STANDARD_REVIEW`, `LOW_MATCH_REVIEW`, `INFO_NEEDED`, `PROCESSING_FAILED_REVIEW` |
| Skills Found, Evidence, Missing Qualifications, Missing Information, Recruiter Summary, Error | Long text |
| Processed At | Created time |

**4. Create the two credentials in n8n**

| Credential | n8n type | What to enter | Select it in |
|---|---|---|---|
| Groq | Header Auth | Name: `Authorization`. Value: `Bearer <your Groq API key>` | Groq AI |
| Airtable | Personal Access Token | A token with `data.records:read`, `data.records:write` and `schema.bases:read`, limited to the `Talent Match` base | Save to Tracker |

In **Save to Tracker**, also pick your own base and table. The export points to the original ones. Keys stay in n8n and never go in this repo.

**5. Run it**

Click **Execute workflow**, fill in the form that opens, and submit it. Sample candidates are in [data/candidates.csv](data/candidates.csv). A new row should appear in Airtable.

To screen for another job, edit the Job Description node. Put each requirement on its own line starting with `- `, and do not start any other line that way. The code uses those lines to check that the AI judged every requirement.

## Docs

| File | What it covers |
|---|---|
| [docs/workflow.md](docs/workflow.md) | Full diagram, every node, scoring and status rules |
| [docs/tools_and_integrations.md](docs/tools_and_integrations.md) | Tools, connections, credentials and Airtable fields |
| [docs/error_handling.md](docs/error_handling.md) | What can fail and what happens then |
| [docs/sample_input_output.md](docs/sample_input_output.md) | Inputs, redacted text and saved records |
| [docs/costs.md](docs/costs.md) | AI cost, running costs and build estimate |
| [docs/next_steps.md](docs/next_steps.md) | Known limitations and production roadmap |
| [prompts/system_prompt.md](prompts/system_prompt.md) | The AI prompt and the reason for each rule |
| [data/job_description.txt](data/job_description.txt) | The full sample job posting |

## AI help

I used Claude and Claude Code to plan the build, write the code in the Code nodes and draft these docs. They aren't part of the running workflow. The only model that reads resumes is `openai/gpt-oss-120b` on Groq.
