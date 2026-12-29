# Error handling

I didn't want an AI problem to make a candidate disappear. If the AI step fails, the candidate still gets a row in Airtable with the status `PROCESSING_FAILED_REVIEW`, the reason goes in the Error field, and the alert step runs.

The one case this doesn't cover is Airtable itself being down. More on that [below](#if-airtable-is-down).

## What can go wrong

| Problem | What the workflow does |
|---|---|
| Groq times out (30 seconds), hits a rate limit or returns a server error | Tries once more after 2 seconds, then saves the candidate as `PROCESSING_FAILED_REVIEW` |
| Wrong API key | Same as above. The retry won't help, since the key is still wrong |
| The AI returns broken JSON, an empty result or missing fields | `PROCESSING_FAILED_REVIEW`, with no score |
| The AI skips a requirement | `PROCESSING_FAILED_REVIEW`, with an error like "AI judged 8 of 10 requirements" |
| Some requirements come back as JSON strings | Turned back into objects. Any that can't be fixed are left out, so the count check catches them |
| A requirement is marked met but has no quote | Counts as not met |
| Every requirement is null | `INFO_NEEDED`, since nothing could be judged |
| Resume under 40 words | The AI still reads it, but the status is `INFO_NEEDED` whatever the score is |
| Airtable is down | Tries once more after 2 seconds, then goes to Send Alert. No row is saved |

If a short resume also hits an AI failure, `PROCESSING_FAILED_REVIEW` wins.

A failed candidate has an empty score, not a 0. It means the system couldn't score them, not that they're a weak match. The recruiter should go back to the original application. The tracker doesn't store the resume, but the form answers are in the n8n run, if n8n is set to keep it.

Only failed calls are retried. If Groq answers but the answer is bad, the candidate goes straight to review.

## Checks on the AI answer

Validate and Flag runs these in order. The first one that fails is written to Error.

1. The answer is valid JSON and not empty.
2. `requirements`, `skills_found` and `missing_information` are all lists.
3. `years_experience_estimate` is a number.
4. `recruiter_summary` has text.
5. The number of requirements judged matches the job description.

The last check counts the lines starting with "- " in the Job Description node. Each requirement needs its own "- " line, and nothing else should start that way.

I found two scoring problems by feeding the code made-up AI answers. A skipped requirement used to drop out of the score without an error, which could push the score up. And if every requirement was null, the candidate got a 0 and `LOW_MATCH_REVIEW` even though nothing was judged. Both are fixed.

Two things still get through:

- The code checks that a quote is there. It doesn't check that the quote is real or proves the requirement.
- It compares the count, not the wording. If the AI skips one requirement and repeats another, the count still matches.

A person has to catch those for now.

## If Airtable is down

No row is saved, and the alert may say "unknown" instead of the candidate ID, because Send Alert only gets the Airtable error.

For now, the fix is manual: open the failed run in n8n, copy the form answers from the first node, and submit them again when Airtable is back. Later, the alert should carry the candidate's details, and each submission should have a backup copy somewhere else.

## Alerts

Send Alert is only a stub. **It doesn't notify anyone yet.** It writes this to the n8n log:

```text
ALERT: candidate <Candidate ID> needs manual review. <Error>
```

It also returns `alert_sent: true`, which only means the message was built. In production it would send an email or Slack message.

## Testing a failure

I broke the Groq URL on purpose and submitted Daniel Reyes, one of the synthetic candidates. The call failed twice, the row was saved with `PROCESSING_FAILED_REVIEW` and the error, and the alert stub ran.

I ran this before changing how scoring works, but the nodes on this path are the same. It's the only failure I've recorded in a full run. The rest of the table is what the workflow is built to do.

## What I learned about scoring

At first the AI gave the overall score. Nothing failed, but Daniel's resume got 55, then 45, then 80, and I couldn't trace where the numbers came from.

Now the AI only judges one requirement at a time, and the code adds up the points. That helped, but it didn't fix everything:

- Daniel still got 63 in one run and 68 in the next with the same prompt, because the AI's judgments can change. The status was `STANDARD_REVIEW` both times.
- The AI counted "used ChatGPT to draft email templates" as AI API experience, even though the prompt said not to. I made that rule stricter, and in the latest run it was correctly listed as missing. Daniel now scores 53.

The quote is saved with each judgment, so a recruiter can spot a mistake like that. The full record is in [sample_input_output.md](sample_input_output.md).
