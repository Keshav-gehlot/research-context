# Setup chat summary — 1–2 Dec 2026

## Problem
The three scheduled tasks (research run, app run, daily brief) returned HTTP 403 on the repos: a scheduled run only reaches repos saved on the task, and the original tasks had none (the app run only had nullroute).

## What was found
- Research repos exist but two names end in a dash: `leaktrace-ecdat-`, `network-threat-progression-` (private). crosswitness, leaktrace-ecdat-, traceverity are public — you chose to keep them public.
- The research run was scheduled at 23:00 IST (inside your usage window); moved to 00:17 IST.
- Old prompts called `add_repo`, which scheduled runs don't have.
- No branch protection or rulesets on any of the 13 repos.

## What was changed (with your approval)
1. Prompts: real repo names; no add_repo step; hard stops (research 02:00, app 04:00 IST); brief shows "couldn't check: reason" and a top warning if >half fail; dates computed in Asia/Kolkata; one shared AUTOPILOT.md format (newest run-log entry first; blockers as "BLOCKED: needs Keshav – …").
2. Tasks recreated inside the setup chat (tasks created from a chat do not inherit its repos otherwise). Test brief: all 13 repos OK.
3. Old and duplicate tasks deleted.
4. Brief to-do list: removed "make repos private" and the WELLNEST / Lovable item.
5. Research prompt: added a Q1/Q2 publication standard (target venue line, readiness line, submission checklist, strict review, never invent results).

## Research work done
- CROSSWITNESS bootstrapped (first research run, 2 Dec 00:18 IST): event schema, scenario catalogue S1–S8 + benign look-alikes B1–B5, 21 tests, CI green, AUTOPILOT.md, submission checklist.
- All six papers: PROJECT_BRIEF.md and REFERENCES.md (base paper, gap, related work) pushed to their repos.
- References checked in OpenAlex/arXiv, plus searches of IEEE Xplore, Google Scholar and ACM DL. Gap statements were narrowed for:
  - WhatsApp: crypt14 decryption already published (Prabowo et al. 2025).
  - Network Threat Progression: horizon/calibration already appear (Othman 2026, Sudyn 2026).
  - TraceVerity: forensic validity of audit logs already studied (Michael et al., ACSAC 2020).
  - LeakTrace: PQ-signed transparency-log receipts exist (ArchivioMD 2026 preprint; Fugkeaw 2026).

## Still waiting on you
- IEEE Xplore key: wait for activation, then add it yourself as environment variable `IEEE_XPLORE_API_KEY` on "Keshav research and apps" (it was shown in a screenshot in chat; consider regenerating).
- Add the Spotify test account under User Management for Segue (developer.spotify.com/dashboard).
- Rotate the CyberTrack Supabase DB password and Google client secret, and the Segue Spotify client secret; paste the Google client secret into Supabase for CyberTrack.
- Real experiments the agents cannot run (cloud accounts, devices, datasets) — listed as BLOCKED in each AUTOPILOT.md.
- Confirm target venues when the brief asks.
- Read the closest papers named in each REFERENCES.md before claiming novelty.
