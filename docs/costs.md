# Costs

The AI is the cheap part, at about a tenth of a cent per candidate. Hosting and Airtable seats cost much more.

Prices are from December 2026, so check the vendor pages at the end before you budget.

## AI cost

This is an estimate based on one earlier run for Maria: 645 prompt tokens and 1,593 completion tokens, 2,238 in total. I didn't note the token counts for later versions. Longer resumes will cost more.

I found two different prices for `openai/gpt-oss-120b`. Older listings show the lower one, and a December 2026 report says it went up. Check [groq.com/pricing](https://groq.com/pricing) for the current price.

| | Older listed price | Reported December 2026 price |
|---|---|---|
| Input, per 1M tokens | $0.15 | $0.33 |
| Output, per 1M tokens | $0.60 | $0.71 |
| **Per candidate** | **$0.00105** | **$0.00134** |
| **Per 100 candidates** | **$0.11** | **$0.13** |
| **Per 1,000 candidates** | **$1.05** | **$1.34** |

The math:

```text
Older price:    (645 x 0.15 + 1,593 x 0.60) / 1,000,000 = $0.00105
Reported price: (645 x 0.33 + 1,593 x 0.71) / 1,000,000 = $0.00134
```

A failed AI call may be tried twice, so a run with a retry can cost up to about double.

### Groq free tier

One source lists the limits as 8K tokens per minute and 200K per day. At 2,238 tokens each, that is about 3 candidates per minute and 89 per day. This is fine for a pilot, not for production volume.

## Monthly running costs

| Part | Option | Price per month | Limits that matter here |
|---|---|---|---|
| n8n | Self-hosted | $0 for the software | You run the server, updates and backups |
| n8n | Cloud Starter | €20, billed yearly | 2,500 workflow runs per month |
| n8n | Cloud Pro | €50, billed yearly | 10,000 workflow runs per month |
| Hosting for self-hosted n8n | Your own computer | $0 | Fine for a demo. The form only works while the computer is on |
| Hosting for self-hosted n8n | Small cloud server, 2 GB memory (DigitalOcean) | $12 | Not needed with n8n Cloud |
| Airtable | Free | $0 | 1,000 records per base, 1,000 API calls per month, 5 editors |
| Airtable | Team | $24 per seat, or $20 billed yearly | 50,000 records per base, 100,000 API calls per month |

One candidate uses one workflow run, one Airtable row and usually one Airtable API call. The Airtable Free plan is full at 1,000 candidates in total, unless old rows are removed.

### Example totals

These use the higher Groq price, one Airtable seat and monthly Airtable billing.

| Setup | Candidates per month | n8n and hosting | Airtable | AI | Total per month |
|---|---|---|---|---|---|
| Pilot on your own computer | 100 | $0 | $0 | $0.13, or $0 on the free tier | About $0 |
| Self-hosted on a small server | 1,000 | $12 | $24 | $1.34 | About $37 |
| n8n Cloud Starter | 1,000 | €20 | $24 | $1.34 | About €20 plus $25 |

Each extra Airtable editor adds a seat. Tax, backups and the time to maintain the server are not included.

## One-time implementation estimate

This is my rough estimate for one person who already knows n8n. I didn't track the hours on this project.

| Task | Hours |
|---|---|
| Agree on requirements, statuses and review process | 2 to 4 |
| Set up n8n and credentials | 1 to 2 |
| Build the form and the Airtable table | 2 to 3 |
| Redaction code and tests | 2 to 3 |
| Prompt and JSON shape | 4 to 6 |
| Validation, scoring and status rules | 4 to 6 |
| Retry, error branches and alert stub | 2 to 4 |
| Test with sample candidates and fix issues | 4 to 6 |
| Documentation and handover | 4 to 6 |
| **Total** | **25 to 40** |

This covers the pilot only. The production work in [next_steps.md](next_steps.md) is extra.

## Ways to cut cost

| Idea | Why it helps | Watch out for |
|---|---|---|
| Lower the reasoning effort | 1,077 of the 1,593 completion tokens were reasoning, about two thirds | Judgments may get worse. Rerun the sample candidates and compare |
| Use a smaller model | Smaller models usually cost less per token | Same risk. Test it before switching |
| Send work in batches | Some providers charge less for requests that can wait | Results are not instant. Check that the provider offers it for this model |
| Skip the AI for very short resumes | They get `INFO_NEEDED` anyway | The recruiter gets no summary for them |
| Self-host n8n | No subscription | You take care of the server |
| Archive old Airtable rows | Can keep you on the Free plan for longer | Follow your data retention rules |

At this volume, cutting AI tokens barely changes the total. I'd look at seats and hosting first.

## Price sources

Checked in December 2026.

| Vendor | Page |
|---|---|
| Groq | [groq.com/pricing](https://groq.com/pricing). The two prices above came from other listings and still need to be checked here |
| n8n | [n8n.io/pricing](https://n8n.io/pricing/) |
| Airtable | [Airtable plans](https://support.airtable.com/docs/airtable-plans) |
| DigitalOcean | [Droplet pricing](https://www.digitalocean.com/pricing/droplets) |
