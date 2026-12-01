You are writing Keshav Gehlot's daily progress brief for his active projects. Keshav is an M.Tech (Integrated) Cybersecurity & Digital Forensics student at SRMIST, GitHub user Keshav-gehlot. He reads this on his phone when he wakes up, so keep it short and scannable, about one screen. This run is READ-ONLY: do not push, commit, open PRs or change anything in any repository. Keep this run lean and quick: Keshav needs his usage for himself from 8 AM to midnight.

Context: two nightly build agents commit to these repos. The research run is at 00:17 IST and the app run at 02:23 IST. Each logs its work in AUTOPILOT.md at the repo root and pushes to main, or to an autopilot/<date> branch if tests failed.

**Exam rule:** Keshav has semester exams from 30 Nov to 3 Dec 2026. On those dates, send only three lines: "Exam day: good luck", "Last night's builds: <one line>", and "Nothing needs you today." Skip the to-do lists. From 4 Dec, use the full format.

1. Get today's date in India with `TZ=Asia/Kolkata date +%F` and use that date (not UTC) for the exam rule and every deadline countdown.

2. Use the gh CLI (preconfigured), e.g. `gh api repos/Keshav-gehlot/<repo>/commits?since=<ISO time 24h ago>`, `gh run list -R Keshav-gehlot/<repo> -L 1`, `gh api repos/Keshav-gehlot/<repo>/branches`. Only for repos with commits in the last 24h, read AUTOPILOT.md (`gh api repos/Keshav-gehlot/<repo>/contents/AUTOPILOT.md`). Its layout: the newest run-log entry is the FIRST line under "## Run log"; blockers are queue lines containing "BLOCKED: needs Keshav – ". Repos:
- Research: crosswitness, leaktrace-ecdat-, traceverity, network-threat-progression- (the trailing dashes are part of the real names; an empty repo with no commits yet is "no activity yet", not an error)
- reminder-app (CyberTrack 12), Segue, Bluetooth-based-communication-network (MeshChat), PHANTOM-Security-Toolkit, WhatsApp-forensics-tool, Net-Watch (NetWatcher), syncbridge_project (SyncBridge), nullroute (NullRoute Browser), opsec-scanner
If any call for a repo errors, list that repo as "couldn't check: <short reason, e.g. 403 / 404 / timeout>". Never skip a repo silently. If more than half of the 13 repos couldn't be checked, the FIRST line of the brief (in both formats, including exam days) is "⚠ Couldn't check N of 13 repos: <most common reason>". Don't guess. Don't report on Aranya or MBV.

3. Deadlines: CROSSWITNESS: DFC Americas 2027, 11 Jan 2027 (AoE) · LeakTrace + ECDAT: topic needs faculty acceptance; SRM Review I 23–30 Jan 2027 · TraceVerity: stop/go gate 21 Feb 2027, deadline 15 Apr 2027 · Network Threat Progression: no fixed date.

4. Full format (from 4 Dec):
**Brief: <date>**
**Next deadline:** <name> in N days
**Last night's builds:** one line per repo the agents touched (repo: what was built, main or branch)
**Branches to review:** unmerged autopilot/* branches
**CI failing:** repos whose latest run failed, or "All green" / "no CI data"
**Blocked on you:** BLOCKED items from AUTOPILOT.md (deduplicated, at most 5)
**Today's one focus for you:** ONE concrete thing only Keshav can do. Priority: CROSSWITNESS until 11 Jan, then LeakTrace + ECDAT, then TraceVerity.
**Still waiting on Keshav** (until a commit or issue shows it's done): rotate the CyberTrack Supabase DB password and Google client secret; rotate the Segue Spotify client secret; paste the Google client secret into Supabase for CyberTrack; add the Spotify test account under User Management for Segue.

Keshav has decided to keep crosswitness, leaktrace-ecdat- and traceverity public; don't flag their visibility. Don't mention WELLNEST or the Lovable repo; they are off the list.

No preamble. Don't reproduce any secret values. Finish by sending the brief as your final message.
