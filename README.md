# HR AI Agent — Automated CV Screening (n8n)

![n8n](https://img.shields.io/badge/n8n-EA4B71?logo=n8n&logoColor=white) ![OpenRouter](https://img.shields.io/badge/OpenRouter-6a4ce2) ![Google Sheets](https://img.shields.io/badge/Google%20Sheets-34A853?logo=googlesheets&logoColor=white) ![MIT License](https://img.shields.io/badge/MIT%20License-green)

An n8n workflow that watches an inbox, detects incoming job applications, extracts the candidate's CV, scores them against a job description using an LLM, and logs a structured result to Google Sheets — fully unattended.

![Workflow diagram](workflow-diagram.png)

## What it does

The moment a candidate emails their CV, this agent:

1. **Reads the email** — a Gmail trigger polls for new messages with attachments.
2. **Decides if it's an application** — a text classifier (LLM) labels the email `Apply` or `Doesn't apply`. Non-applications are dropped.
3. **Archives the CV** — the PDF is uploaded to Google Drive and given a shareable read-only link.
4. **Extracts the CV text** — the PDF is parsed into plain text.
5. **Scores the candidate** — an AI Agent evaluates the CV against a job description and returns a 0–10 fit score with a per-dimension breakdown and reasoning.
6. **Logs the result** — a structured JSON record is appended as a row in Google Sheets for the hiring team to review.

## Pipeline

| Stage | Nodes | Purpose |
|-------|-------|---------|
| Trigger | `Gmail Trigger`, `Text Classifier` | Detect and qualify incoming applications |
| Extract | `Switch`, `Upload to Drive`, `Share file`, `Extract PDF`, `Merge` | Store the CV and pull its text |
| Qualify | `AI Agent`, `Structured Output Parser`, `Append row in sheet` | Score the candidate and record the result |

## Scoring output

<details>
<summary><b>Show the format</b></summary>

The AI Agent is constrained to a structured schema, so every candidate is logged in the same shape:

```json
{
  "candidate": { "first_name": "", "last_name": "", "email": "", "location": "", "phone": "" },
  "summary":   { "years_experience": 0, "current_role": "", "key_achievements": [], "technical_skills": [] },
  "fit_score": {
    "overall": 0,
    "breakdown": { "experience": 0, "technical_skills": 0, "achievements": 0, "education": 0 },
    "reasoning": []
  }
}
```

</details>

## Tech stack

- **[n8n](https://n8n.io/)** — workflow orchestration
- **OpenRouter** (`gpt-oss-120b`) — classification and candidate scoring
- **Google Drive** — CV storage + shareable links
- **Google Sheets** — results log
- **Gmail** — application intake

## Setup

1. **Import the workflow**
   In n8n: *Workflows → Import from File →* select `HR_AI_Agent.json`.

2. **Reconnect credentials**
   The exported file has all credentials and personal resource IDs replaced with `REPLACE_WITH_YOUR_...` placeholders. In each node, select or create your own:
   - Gmail (OAuth2)
   - OpenRouter API
   - Google Drive (OAuth2)
   - Google Sheets (OAuth2)

3. **Point at your own resources**
   - `Upload to Drive` / `Share file` → set your Drive folder.
   - `Append row in sheet` → set your Google Sheet and tab.

4. **Set up the target sheet**
   Create a sheet with these columns: `First Name`, `Last Name`, `Email`, `Email Content`, `Summary`, `CV`, `Scoring `, `Quick Read`.

5. **Customize the job description**
   The scoring criteria live in the `AI Agent` node's prompt. Replace the sample Business Development Representative description with your own role.

6. **Activate** the workflow.

## Before you use it on real candidates

- A person should always make the final decision. The score is a starting point, and an AI model can be wrong or unfair.
- CVs are personal data. Tell candidates how you use them, and delete them when you no longer need them.

## Notes

- The workflow ships **inactive** (`"active": false`) so it won't run until you switch it on.
- No API keys or tokens are included in this repo — the n8n credential references are placeholders you replace with your own.
- The Gmail trigger polls every minute; adjust the poll interval to fit your volume and rate limits.

## License

MIT — see [LICENSE](LICENSE).

---

<p align="center">
  👨‍💻 <b>Created by Deepak Prajapati</b><br>
  <a href="https://deepak420-grandmaster.github.io/Deepak_Prajapati_portfolio.github.io/">Portfolio</a> · <a href="https://www.linkedin.com/in/deepak-prajapati-695963204">LinkedIn</a> · <a href="https://github.com/Deepak420-GrandMaster">GitHub</a>
</p>
