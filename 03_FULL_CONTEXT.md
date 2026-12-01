# Full context — everything needed to continue this work (2 Dec 2026)

## 1. Who and what
- Keshav Gehlot, M.Tech (Integrated) Cybersecurity & Digital Forensics, SRMIST. GitHub: **Keshav-gehlot**. Time zone: Asia/Kolkata (IST).
- Your usage window is 8 AM–midnight IST; agents run only between 00:00 and 08:00 IST.
- Semester exams: 30 Nov–3 Dec 2026 (the brief sends a 3-line message on those days).
- Rules for every agent:
  - never print or commit secrets;
  - never write the old competition code of LeakTrace anywhere (call it LeakTrace);
  - ignore the Aranya and MBV repos;
  - security tools are for authorised lab use only;
  - never invent results or citations.

## 2. Repositories (13 in scope)
| Role | Repo | Visibility | Notes |
|---|---|---|---|
| Research | https://github.com/Keshav-gehlot/crosswitness | public | CROSSWITNESS; bootstrapped 2 Dec |
| Research | https://github.com/Keshav-gehlot/leaktrace-ecdat- | public | LeakTrace + ECDAT (name ends with "-") |
| Research | https://github.com/Keshav-gehlot/traceverity | public | TraceVerity |
| Research | https://github.com/Keshav-gehlot/network-threat-progression- | private | Network Threat Progression (name ends with "-") |
| App + paper | https://github.com/Keshav-gehlot/Segue | public | Segue app; paper in `paper/segue.tex` |
| App + paper | https://github.com/Keshav-gehlot/WhatsApp-forensics-tool | public | WhatsApp Forensicator |
| App | https://github.com/Keshav-gehlot/reminder-app | public | CyberTrack 12 |
| App | https://github.com/Keshav-gehlot/Bluetooth-based-communication-network | public | MeshChat |
| App | https://github.com/Keshav-gehlot/PHANTOM-Security-Toolkit | public | PHANTOM |
| App | https://github.com/Keshav-gehlot/Net-Watch | public | NetWatcher |
| App | https://github.com/Keshav-gehlot/syncbridge_project | public | SyncBridge |
| App | https://github.com/Keshav-gehlot/nullroute | public | NullRoute Browser |
| App | https://github.com/Keshav-gehlot/opsec-scanner | public | OPSEC Scanner (legacy repos OPSEC_leak_scanner, opsec-scan, opsec-scanning are read-only) |

Also attached to the setup chat but unused: web-pentesring-and-netwatcher-mix.
No branch protection or rulesets on any repo, checked 1 Dec 2026.

## 3. Scheduled tasks (claude.ai, all running inside the setup chat)
| Name | ID | Cron |
|---|---|---|
| Research build run (00:17 IST) – in setup chat | trig_01XXFi3PdnkfbgohwU3i8Hiy | `CRON_TZ=Asia/Kolkata 17 0 * * *` |
| App build run (02:23 IST) – in setup chat | trig_01Xz82vZHdg84NgPqsrTKj82 | `CRON_TZ=Asia/Kolkata 23 2 * * *` |
| Daily progress brief (04:37 IST, read-only) – in setup chat | trig_01HYNMszVBSE7knHibwqu1oJ | `CRON_TZ=Asia/Kolkata 37 4 * * *` |

- Setup chat (the tasks run here; do not archive it): https://claude.ai/code/session_01Q1MhEGT1HUCGSdRJLLSrML
- Prompts: see `scheduled-tasks/NEW_*_prompt.md`. Each live prompt has a one-paragraph "[Scheduled run: …]" header in front.
- Slot rotation:
  - research run: day-of-year mod 6 → 0 crosswitness, 1 leaktrace-ecdat-, 2 traceverity, 3 network-threat-progression-, 4 Segue (paper), 5 WhatsApp-forensics-tool (paper).
  - app run: day-of-year mod 9 → 0 NullRoute, 1 CyberTrack, 2 Segue, 3 MeshChat, 4 PHANTOM, 5 WhatsApp Forensicator, 6 NetWatcher, 7 SyncBridge, 8 OPSEC.
- Deleted on 2 Dec at your request:
  - originals: trig_016ACS5iw9EgWg2t91ZS4Y9c (research 23:00), trig_01JESGY7KrrrrVWyYF6LiJWx (app), trig_01Sa4St6SfkTgRBmAgbBavK7 (brief)
  - copies without repos: trig_01HS4DaqBhBHQJjg5DmhQXeS, trig_01HCr61DzxcCWR5F5iFFgnMo, trig_01LdPZp7QAfAvvfDNHbpkEfe

## 4. Cloud environment
- **Keshav research and apps** (personal), env_01GnYRhwRZAb6g6bXnW8UUHx. The setup chat runs on it.
- Extra allowed hosts: api.openalex.org, export.arxiv.org, api.crossref.org, ieeexploreapi.ieee.org. Package registries are allowed.
- Planned variable `IEEE_XPLORE_API_KEY`: you add it yourself in the environment settings once IEEE activates the key. IEEE only accepts the key in the query string (`apikey=`), so it can't be a header-based network secret.

## 5. AUTOPILOT.md format (shared by build runs and brief)
```
# AUTOPILOT — <project>
## Queue
Target venue: <venue> (...)          # research repos only
Readiness: draft | internal-review | submission-ready-pending-results | submission-ready
- [ ] 3. <task>
- [x] 2. <done task>
- [ ] 4. BLOCKED: needs Keshav – <why> — <task>
## Run log
- YYYY-MM-DD (IST) · research|app · <what> · <commit or autopilot/<date>> · tests: pass|fail · skills: … · next: … · blockers: …
```
Newest run-log entry first. The build runs push to main only if tests pass; otherwise they push to `autopilot/<YYYY-MM-DD>` and open a PR.

## 6. Research papers — status, base papers, gaps
Full details and every reference with DOI are in `papers/<repo>/.../REFERENCES.md` and `references.bib`.

| Paper | Deadline | Base paper(s) | Gap (short; see REFERENCES.md) |
|---|---|---|---|
| CROSSWITNESS | DFRWS DFC Americas 2027, **11 Jan 2027 AoE** | Dykstra & Sherman 2012; Zawoad et al. 2013 (SecLaaS) | Measured evidence impact of AWS/Azure control-plane operations → evidence graph → evidence-impact-aware detection (TEDD) + budgeted read-only preservation (VEPA) + survival metric (ECAL) |
| LeakTrace + ECDAT | SRM Review I **23–30 Jan 2027** (demo: receipt→log→proof→key-release + one CBOM scan); topic needs faculty acceptance | Crosby & Wallach 2009; Tardos 2008; Hess 2026 (CBOM) | Watermark bound to logged receipt + proof-gated key release on PQ primitives; ECDAT discovery measured vs seeded ground truth with signed CBOM. Close: ArchivioMD 2026 preprint, Fugkeaw 2026 |
| TraceVerity | stop/go **21 Feb 2027**, deadline **15 Apr 2027** | ProvMark (Middleware 2019) | Paired-outcome / 2-safety testing of Audit+eBPF with independent oracle, event-loss gating, minimised counterexamples. Close: Michael et al. ACSAC 2020; Houssel et al. 2026; Mohammed et al. 2026 |
| Network Threat Progression | none | Tiresias (CCS 2018); dataset paper Mozaffari et al. 2026 (Data in Brief) | Combination: horizon + calibrated technique forecast from correlated multi-source host telemetry, missingness, campaign splits, event-loss robustness on Windows-APT 2025. Close: Othman 2026, Sudyn 2026, Youssef 2026, DeepOP 2025 |
| Segue (paper) | none | Stute et al. 2021 (USENIX Sec); Antonioli et al. 2019 (NDSS) | Third-party exclusive-ownership playback handoff without clock sync, under faults, on multipoint earbuds with no shared vendor account |
| WhatsApp Forensicator (paper) | none | Anglano 2014 | crypt15 support + measured recovery accuracy on synthetic ground truth + chain of custody + "inconclusive". Close: Prabowo et al. 2025 (crypt14) |

Dataset for NTP: Windows-APT 2025 v4, Mendeley Data, https://doi.org/10.17632/b8fmtzvpy8.4 (Mendeley is not reachable from the cloud agents; supply it as a GitHub Release asset with a SHA-256 manifest).

## 7. Searches done (2 Dec 2026)
- OpenAlex / arXiv lookups for every reference (title, first author and year must match).
- IEEE Xplore, ACM DL: web search restricted to the site.
- Google Scholar: result pages scraped.
- Exact queries are recorded in each REFERENCES.md. These were targeted searches, not a systematic review.

## 8. What the agents did so far
- App run, 1 Dec: NullRoute Electron browser shell — https://github.com/Keshav-gehlot/nullroute/commit/4b97413 (only nullroute was reachable then).
- Research run, 2 Dec 00:18 IST: CROSSWITNESS bootstrap — https://github.com/Keshav-gehlot/crosswitness/commit/8e0b665 (21 tests, CI green).
- Briefs and references pushed to all six paper repos (commits listed in 04_ALL_LINKS.md).

## 9. Waiting on you
See 01_CHAT_SUMMARY.md, "Still waiting on you".
