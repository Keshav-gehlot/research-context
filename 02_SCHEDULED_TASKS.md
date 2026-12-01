# Live scheduled tasks (as of 2 Dec 2026)

All three run **inside the "GitHub scheduled tasks repair" chat** on claude.ai (that is how they reach all 13 repos). Do not archive or delete that chat.

| Task | Schedule | Notes |
|---|---|---|
| Research build run (00:17 IST) – in setup chat | `CRON_TZ=Asia/Kolkata 17 0 * * *` | One research repo per night (day-of-year mod 6). Must finish by 02:00 IST. Publication-standard section (Q1/Q2) included. |
| App build run (02:23 IST) – in setup chat | `CRON_TZ=Asia/Kolkata 23 2 * * *` | One app repo per night (day-of-year mod 9). Must finish by 04:00 IST. |
| Daily progress brief (04:37 IST, read-only) – in setup chat | `CRON_TZ=Asia/Kolkata 37 4 * * *` | Read-only by prompt. Exam-day 3-line format 30 Nov–3 Dec 2026. |

- Approval: the chat runs on automatic approval.
- Notifications: each prompt sends its summary to your phone with a push notification.
- Each live prompt starts with a short header ("[Scheduled run: …] Treat this as a standalone task…") followed by the text in `scheduled-tasks/NEW_*_prompt.md`.
- Cloud environment: "Keshav research and apps" (personal). Extra allowed hosts: api.openalex.org, export.arxiv.org, api.crossref.org, ieeexploreapi.ieee.org.
- The six older tasks (3 originals + 3 copies without repos) were deleted on 2 Dec 2026 at your request.
