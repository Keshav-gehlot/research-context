# Network Threat Progression — project brief

## In one line
Forecast an attacker's **next MITRE ATT&CK technique**, with a time horizon and calibrated confidence, from correlated host, process, user, flow and session telemetry. This is **forecasting, not detection**.

## Dataset
- **Windows-APT 2025 v4**, Mendeley Data, DOI **10.17632/b8fmtzvpy8.4**.
- Published 3 Jul 2026, CC BY 4.0, University of Guelph / Cyber Science Lab.
- 36 Caldera-emulated APT scenarios; Wazuh + Sysmon logs mapped to ATT&CK; about 102k records in 19 CSVs (per the authors' page).
- No official checksums published.

## Data handling
- Mendeley Data is not reachable from the build agents' network.
- If a GitHub Release asset or a data/MANIFEST.sha256 exists in this repo, download it with `gh release download`, verify SHA-256 against the manifest, and use it.
- Never commit raw data to git.
- Otherwise develop on synthetic fixtures that match the documented schema and mark dataset tasks as blocked.

## What to build
- A common event schema with stable IDs that records missingness and timestamp uncertainty.
- Campaign-level train/test splits (no leakage across a campaign).
- Baselines: frequency, Markov, sequence model, temporal graph.
- Metrics: top-k accuracy, time-to-warning, calibration, and behaviour under event loss.

## Dates
- No fixed deadline.

## Status (2 Dec 2026)
- Repository (private) is empty; the nightly research run will create the AUTOPILOT.md queue on its first visit.
- Target publication venue not chosen yet: the agent will propose a Q1/Q2 venue and ask Keshav to confirm.

## Blocked on Keshav
- Getting the dataset into the repo as a GitHub Release asset with a SHA-256 manifest (the agents can't reach Mendeley).

## Publication standard
Written to the standard of a Q1/Q2 venue reviewer. Acceptance can never be guaranteed; the aim is that nothing a careful reviewer could reject it for is left unfixed.
- Keep a submission checklist for the target venue: template and page limit; anonymisation if double-blind; novelty against the closest prior work; complete related work; threat model and assumptions; reproducible methodology; baselines; statistics (95% CIs, effect sizes, repeated runs); threats to validity and limitations; ethics and legal statement; data and code availability; publication-quality figures; verified references.
- Never invent or embellish results, numbers, citations or novelty. Unmeasured results stay as marked placeholders; unverified citations become [CITATION NEEDED].
- A paper is not "submission-ready" while any placeholder, unverified citation, unrun experiment or synthetic-only result presented as final remains.
- Never commit secrets, credentials or raw/private datasets.

## Source of this brief
Compiled on 2 Dec 2026 (IST) from the project briefs Keshav gave the nightly build agents and from the repository state checked that night. Update this file when the plan changes.

## References, base paper and gap
See [REFERENCES.md](REFERENCES.md): checked references, the base paper(s), and the research gap this work targets.
