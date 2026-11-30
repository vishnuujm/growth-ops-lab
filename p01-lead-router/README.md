# P01 · Lead Router

**In one line:** someone fills in a website form; the system scores the enquiry, saves it, adds it to a CRM and alerts the team about strong leads.

Status: **working** with demo data. [What is not built yet](#not-built-yet).

```mermaid
flowchart TD
  A[1. Webflow form] --> B[2. Make]
  B --> C[3. Supabase: score and save]
  C --> B
  B --> D[4. HubSpot: save contact]
  B --> E[Thank-you page]
  B -->|grade A only| F[5. Slack alert]
```

Tip: hold **Cmd** while clicking a link to open it in a new tab, so this page stays open.

## Walk through it, top to bottom

"Sign-in" means only the owner of the account can see that screen.

### 1. The website form (Webflow)

- **Open:** [live website](https://growth-ops-lab.webflow.io) → [contact form](https://growth-ops-lab.webflow.io/contact)
- **You see:** the questions a visitor answers.
- **It does:** sends the answers to Make.
- **Behind it:** [page text and form fields](../webflow/PAGES.md)

### 2. The courier (Make)

- **Open:** [make.com](https://www.make.com) (sign-in) → **Scenarios** → **P01 Lead Router**
- **You see:** connected circles, one for each step. **History** lists every run.
- **It does:** passes the answers to the scorer, saves the contact, shows the thank-you page and, for grade A, posts to Slack.
- **Behind it:** [how the scenario was built](make/BUILD.md)

### 3. The scorer and database (Supabase)

- **Open:** [Supabase dashboard](https://supabase.com/dashboard/projects) (sign-in) → **growth-ops-lab**
- **You see:**
  - **Table Editor** → `leads`: one row per person, with score, grade and reason.
  - **Table Editor** → `events_log`: a diary of what happened, including failures.
  - **Edge Functions** → `score-lead`: the program that does the scoring.
- **It does:** asks an AI model (Google Gemini) for a score. If the AI fails, written rules score it instead. The `scored_by` column shows which one was used.
- **Behind it:** [the program](../supabase/functions/score-lead/handler.ts) · [the written rules](icp.yaml) · [the database tables](../supabase/migrations/0001_core.sql)

### 4. The contact list (HubSpot)

- **Open:** [HubSpot](https://app.hubspot.com) (sign-in) → choose the **developer test account** → **Contacts**
- **You see:** the person, with **Lead Score**, **Lead Tier** and **Lead Reason**.
- **It does:** gives the sales team one place to follow up.

### 5. The alert (Slack)

- **Open:** [Slack](https://app.slack.com) (sign-in) → channel **#leads**
- **You see:** a message for each grade A enquiry, marked as a demo.
- **It does:** tells the team who to contact first.

### 6. The receipt (thank-you page)

- **Open:** [thank-you page](https://vishnuujm.github.io/growth-ops-lab/thanks.html)
- **It does:** confirms to the visitor that the form was sent.
- **Behind it:** [the page file](../site/thanks.html)

## Watch it work (2 minutes)

1. In Make, check the **P01 Lead Router** switch is **on**.
2. Open the [contact form](https://growth-ops-lab.webflow.io/contact) and enter these made-up details:

| Question | Type this |
|---|---|
| Work email | `alex.walkthrough@example.com` |
| First name | `Alex` |
| Organisation | `Example Co` |
| Your role | `Head of Operations` |
| Organisation size | `51-200` |
| What do you want help with? | `Automate our CRM reporting` |
| When do you want to start? | `Now` |

3. Click **Send message** once. The thank-you page should appear.
4. Follow it: **Make** (History) → **Supabase** (`leads`) → **HubSpot** (search the email) → **Slack** (`#leads`).

Expected: grade **A**. Sending the same email again updates the same record instead of adding a second one.

## How the score works

| Signal | Points |
|---|---|
| Organisation size | 5 to 25 |
| Role: senior / manager / other | 25 / 15 / 5 (student or intern: −20) |
| Start date: now / 1–3 months / 3–6 months / exploring | 25 / 18 / 10 / 3 |
| Needs mentioned | 8 each, up to 25 |
| Junk words | −30 |
| Free email address | −5 |

**Grade A:** 70 or more. **B:** 40 to 69. **C:** below 40. These are the written backup rules; the full list is in [icp.yaml](icp.yaml).

## What was checked

- 15 made-up people get the expected grade from the written rules ([list](seed/expected.csv)).
- Tried on the live function: a good lead, junk, a repeat, a wrong password, a bad email and an AI failure.
- Tested from the live website: the alert arrived. A double click sent **two alerts** but kept **one** database record and **one** contact.

## Not built yet

- A retry page and an alert when a submission fails
- A nightly tidy-up job
- A saved copy of the Make scenario
- If Make itself is down, nothing can raise an alert
