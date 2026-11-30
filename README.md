# Growth Ops Lab

A personal portfolio of growth and marketing-ops systems, built on free tiers: lead routing, monitoring alerts, conversion feedback loops, funnel analytics, quizzes, calculators and audits. Brand-neutral, and adaptable to any kind of organisation.

Everything runs in **demo mode** by default: synthetic or public data only, test events only, and nothing touches a real ad account.

**Live site:** https://vishnuujm.github.io/growth-ops-lab/

## Start here

| Open this | What you get |
|---|---|
| **[Lead Router walkthrough](p01-lead-router/README.md)** | The working system, step by step, with a link to every screen |
| [Live website](https://growth-ops-lab.webflow.io) | The portfolio site and enquiry form |
| [Build plans](plans/) | What each project is meant to do |
| [Checks and surprises](CHECKS.md) | What was tested, what failed and what is left |

## Projects

| # | Project | What it does | Status |
|---|---|---|---|
| 00 | Foundation | Repo, accounts, keys, shared code | Core parts done |
| P01 | [Lead Router](p01-lead-router/README.md) | Scores and routes inbound leads to CRM + Slack | Working (demo), extras left |
| P02 | Feedback Loop | Sends qualified leads back to Meta CAPI + Google | Planned |
| P03 | Funnel Command Center | BigQuery + GA4 sample + Looker Studio | Planned |
| P04 | Bike Quiz | "Which bike should I buy?" quiz | Planned |
| P05 | Lead-Gen Calculator | Paid-ads budget & break-even calculator | Planned |
| P06 | AEO Tracker | AI-answer visibility tracker | Planned |
| P07 | Creative Pattern Lab | Competitor creative tagging with vision AI | Planned |
| P08 | Ad Account Auditor | CSV-based Google/Meta account audit | Planned |
| P09 | PlanFair | Finish, instrument and launch PlanFair | Planned |
| P10 | Organic Drop Monitor | Daily Slack alert when organic traffic or leads fall | Next, not built yet |

## Layout

- `p01-lead-router/`: the lead router's rules, build guide and walkthrough
- `webflow/`: page text and form settings
- `tests/`: automated checks
- `common/`: shared Python helpers (config, Supabase, Slack, HubSpot, hashing, logging)
- `supabase/`: database migrations and edge functions
- `site/`: GitHub Pages site, one subfolder per project
- `scripts/`: setup and connectivity checks
- `plans/`: the build plan for each project

## Running locally

```bash
cp .env.example .env   # then fill in values
uv run pytest
```
