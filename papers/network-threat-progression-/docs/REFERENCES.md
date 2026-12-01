# Network Threat Progression — references, base papers and research gap

## How these references were checked
Every paper below was looked up on 2 Dec 2026 in OpenAlex (by DOI or title) or arXiv, and its title, first author and year matched; DOIs were corrected where the lookup showed a different one. Standards and web pages are listed separately and were not checked that way. This list comes from targeted searches, **not a systematic literature review**: the gap statement is a working position to be confirmed, not a novelty claim. Never cite a paper in the manuscript without reading it.

## Base paper(s)
- **[shen2018tiresias]** Yun Shen et al. "Tiresias: Predicting Security Events Through Deep Learning". *ACM CCS*, 2018. https://doi.org/10.1145/3243734.3243811
  - *Why it is the base:* Predicts the next security event from sequences of past events in a large real dataset. NTP keeps the "what comes next" question but predicts an ATT&CK *technique*, a *time horizon* and a *calibrated* confidence from correlated multi-source telemetry.
- **[mozaffari2026dib]** Maryam Mozaffari et al. "Windows-APT 2025: A dataset for APT-inspired attack scenarios on windows systems". *Data in Brief*, 2026. https://doi.org/10.1016/j.dib.2026.112569
  - *Why it is the base:* Data paper for the Windows-APT 2025 dataset NTP uses (Data in Brief 2026; dataset DOI 10.17632/b8fmtzvpy8).

## The gap we are trying to fill
Attack-prediction work (surveyed by Husák et al.) mostly predicts the next *alert or event type* (Tiresias, ATTACK2VEC, HMM-based multistep prediction). ATT&CK-specific predictors (Al-Shaer et al. 2020, BAN 2023, OPTIMA-DEM 2023, LiteATNet 2024, APTStop 2025, DeepOP 2025, Youssef et al. 2026) predict technique sequences or paths, and **recent work already adds a time dimension or calibration on its own**: Othman et al. (2026) estimate residual time-to-compromise from ATT&CK sequences, and Sudyn (2026) aggregates calibrated probabilities over a prediction horizon. In the literature checked for this file, the *combination* NTP targets was not found together:
1. forecasting the next ATT&CK technique **with a horizon and measured calibration, from correlated host, process, user, flow and session telemetry** (not CTI/campaign reports or a single network-flow source), with explicit **missingness and timestamp uncertainty**;
2. **campaign-level splits** (no leakage across a campaign, per Arp et al. and TESSERACT) and **behaviour under event loss**;
3. on the **public Windows-APT 2025** dataset, with simple baselines (frequency, Markov, sequence, temporal graph) reported side by side.

Read Othman et al. 2026, Sudyn 2026, Youssef et al. 2026 and DeepOP 2025 in full and state the difference precisely; the novelty margin here is narrower than first thought.

## Related work by theme

### Attack prediction and forecasting
- **[husak2019]** Martin Husak et al. "Survey of Attack Projection, Prediction, and Forecasting in Cyber Security". *IEEE Communications Surveys & Tutorials*, 2019. https://doi.org/10.1109/COMST.2018.2871866
- **[navarro2018]** Julio Navarro et al. "A systematic survey on multi-step attack detection". *Computers & Security*, 2018. https://doi.org/10.1016/j.cose.2018.03.001
- **[shen2018tiresias]** Yun Shen et al. "Tiresias: Predicting Security Events Through Deep Learning". *ACM CCS*, 2018. https://doi.org/10.1145/3243734.3243811
- **[shen2019attack2vec]** Yun Shen and Gianluca Stringhini. "ATTACK2VEC: Leveraging Temporal Word Embeddings to Understand the Evolution of Cyberattacks". *USENIX Security Symposium*, 2019. https://arxiv.org/abs/1905.12590
- **[holgado2020]** Pilar Holgado et al. "Real-Time Multistep Attack Prediction Based on Hidden Markov Models". *IEEE Transactions on Dependable and Secure Computing*, 2020. https://doi.org/10.1109/TDSC.2017.2751478
- **[kim2023ban]** Youngjoon Kim et al. "BAN: Predicting APT Attack Based on Bayesian Network With MITRE ATT&CK Framework". *IEEE Access*, 2023. https://doi.org/10.1109/ACCESS.2023.3306593
- **[zhang2025deepop]** Shuqin Zhang et al. "DeepOP: A Hybrid Framework for MITRE ATT&CK Sequence Prediction via Deep Learning and Ontology". *Electronics*, 2025. https://doi.org/10.3390/electronics14020257
- **[youssef2026]** Mahmoud Youssef et al. "A cascaded probabilistic framework for stealth-aware MITRE ATT&CK path prediction in active directory adversary emulation". *Scientific Reports*, 2026. https://doi.org/10.1038/s41598-026-71934-z

### MITRE ATT&CK
- **[alsada2024]** Bader Al-Sada et al. "MITRE ATT&CK: State of the Art and Way Forward". *ACM Computing Surveys*, 2024. https://doi.org/10.1145/3687300
- **[jiang2025]** Yuning Jiang et al. "MITRE ATT&CK Applications in Cybersecurity and The Way Forward". *arXiv*, 2025. https://arxiv.org/abs/2502.10825
- **[erfan2026]** Md Erfan et al. "Investigating co-occurrences of MITRE ATT&CK techniques". *Computers & Security*, 2026. https://doi.org/10.1016/j.cose.2026.105042

### Dataset
- **[mozaffari2025data]** Maryam Mozaffari et al. "Windows-APT 2025: A Dataset for APT-Inspired Attack Scenarios on Windows Systems". *Mendeley Data, v4*, 2025. https://doi.org/10.17632/b8fmtzvpy8.4
- **[mozaffari2026dib]** Maryam Mozaffari et al. "Windows-APT 2025: A dataset for APT-inspired attack scenarios on windows systems". *Data in Brief*, 2026. https://doi.org/10.1016/j.dib.2026.112569

### Sequence and temporal-graph models (baselines)
- **[hochreiter1997]** Sepp Hochreiter and Jurgen Schmidhuber. "Long Short-Term Memory". *Neural Computation*, 1997. https://doi.org/10.1162/neco.1997.9.8.1735
- **[rossi2020tgn]** Emanuele Rossi et al. "Temporal Graph Networks for Deep Learning on Dynamic Graphs". *arXiv*, 2020. https://arxiv.org/abs/2006.10637

### Evaluation pitfalls and calibration
- **[sommer2010]** Robin Sommer and Vern Paxson. "Outside the Closed World: On Using Machine Learning for Network Intrusion Detection". *IEEE Symposium on Security and Privacy*, 2010. https://doi.org/10.1109/SP.2010.25
- **[pendlebury2019tesseract]** Feargus Pendlebury et al. "TESSERACT: Eliminating Experimental Bias in Malware Classification across Space and Time". *USENIX Security Symposium*, 2019. https://arxiv.org/abs/1807.07838
- **[arp2022]** Daniel Arp et al. "Dos and Don'ts of Machine Learning in Computer Security". *USENIX Security Symposium*, 2022. https://arxiv.org/abs/2010.09470
- **[guo2017calibration]** Chuan Guo et al. "On Calibration of Modern Neural Networks". *ICML*, 2017. https://arxiv.org/abs/1706.04599

### Found on IEEE Xplore (2 Dec 2026)
- **[alshaer2020]** Rawan Al-Shaer et al. "Learning the Associations of MITRE ATT&CK Adversarial Techniques". *IEEE Conference on Communications and Network Security (CNS)*, 2020. https://doi.org/10.1109/CNS48642.2020.9162207
- **[sachidananda2023apter]** Vinay Sachidananda et al. "APTer: Towards the Investigation of APT Attribution". *IEEE Conference on Dependable and Secure Computing (DSC)*, 2023. https://doi.org/10.1109/DSC61021.2023.10354155
- **[jiang2023optima]** Yunxin Jiang et al. "OPTIMA-DEM: An Optimized Threat Behavior Prediction Method using DEMATEL-ISM". *IEEE International Conference on Cloud Networking (CloudNet)*, 2023. https://doi.org/10.1109/CloudNet59005.2023.10490058
- **[zhang2024liteatnet]** Shuqin Zhang and Xiaohang Xue. "LiteATNet: Predicting APT Attack Using Transformer Model With MITRE ATT&CK Framework". *IEEE Smart World Congress (SWC)*, 2024. https://doi.org/10.1109/SWC62898.2024.00065
- **[cue2025]** Hayat Abdulla Asad Cue et al. "Proactive Cyber Resilience: A Unified Assessment Methodology for Incident Forecasting With Cyber Threat Intelligence Integration". *IEEE Access*, 2025. https://doi.org/10.1109/ACCESS.2025.3596252
- **[lee2025aptstop]** Sungho Lee et al. "APTStop: A Real-Time Framework for APT Defense via Strategic Threat Observation and Prediction". *IEEE Access*, 2025. https://doi.org/10.1109/ACCESS.2025.3624035

### Found on Google Scholar and ACM DL (2 Dec 2026)
- **[othman2026]** Fatima M. Othman et al. "Temporal MITRE ATT&CK Modelling for Residual Time-to-Compromise Estimation in Multi-Stage Attacks". *Symmetry*, 2026. https://doi.org/10.3390/sym18091439
- **[sudyn2026]** Andrii Sudyn. "Neural-network-based method for early cyberattack warning with interpretable risk and reliability assessment". *Information and Communication Technologies, Electronic Engineering*, 2026. https://doi.org/10.23939/ictee2026.02.095
- **[tas2026]** O. Tas. "Early Prediction of Tactical Transitions in Cyber Attack Processes Through Network Flows". *The Eurasia Proceedings of Science, Technology, Engineering and Mathematics*, 2026. https://doi.org/10.55549/epstem.1503
- **[kaiser2021]** Florian Klaus Kaiser and others. "Attack Forecast and Prediction". *C&ESAR*, 2021. https://doi.org/10.5445/IR/1000142504
- **[afrifah2026]** W. Afrifah et al. "Multi-stage attack detection in IIoT supply chains using graph neural networks". *International Journal of Information Security*, 2026. https://doi.org/10.1007/s10207-026-01340-z
- **[liu2024clap2]** Y. Liu and others. "CL-AP2: A composite learning approach to attack prediction via attack portraying". *Journal of Network and Computer Applications*, 2024. https://doi.org/10.1016/j.jnca.2024.103963
- **[khan2026hor]** Mohammed Rauf Ali Khan et al. "Sequence Learning over Behavioral Attack Patterns for Early Detection of Human-Operated Ransomware". *Digital Threats: Research and Practice*, 2026. https://doi.org/10.1145/3786772

## Standards, datasets and web sources (not checked against OpenAlex)
- B. E. Strom et al., *MITRE ATT&CK: Design and Philosophy*, MITRE technical report, 2018 (not indexed in OpenAlex; cite from https://attack.mitre.org/resources/)
- MITRE Caldera adversary-emulation platform — https://caldera.mitre.org (software)

## IEEE Xplore search (2 Dec 2026)
IEEE Xplore was searched through a web search restricted to ieeexplore.ieee.org (the site and its API are not reachable directly from the build environment); every hit kept above was then confirmed in OpenAlex by its DOI.
- Query: "predicting MITRE ATT&CK technique attack prediction APT"
- Finding: IEEE Xplore has several ATT&CK next-technique predictors (LiteATNet, APTStop, OPTIMA-DEM, BAN, APTer). From their abstracts they learn from campaign/CTI technique sequences; read each to check whether any reports a time horizon, calibration, campaign-level splits or event-loss robustness on host telemetry.

## Google Scholar and ACM Digital Library search (2 Dec 2026)
Google Scholar result pages were read through a web scraper; ACM DL was searched with a web search restricted to dl.acm.org. Every paper kept was confirmed in OpenAlex (title, first author, year) and its DOI recorded.
- Query: [Google Scholar, since 2020] forecast next MITRE ATT&CK technique prediction calibrated horizon
- Query: [ACM DL] predicting attacker next step MITRE ATT&CK technique forecasting
- Finding: This changes the gap. Othman et al. (2026) estimate residual time-to-compromise from ATT&CK sequences (a time horizon); Sudyn (2026) aggregates calibrated probabilities over a prediction horizon while predicting subsequent techniques; Tas (2026) predicts ATT&CK tactic transitions from network flows with calibration as a baseline concern; Afrifah et al. (2026) use leakage-controlled forecasting. So 'horizon' and 'calibration' are no longer new on their own — see the revised gap.

## Still to do before submission
- [ ] Read Youssef et al. 2026, DeepOP 2025 and BAN 2023 in full and write a comparison table (task, input, horizon, calibration, split, dataset).
- [ ] Check whether any work already reports calibrated, horizon-aware technique forecasting on Windows-APT 2025.

BibTeX for every paper above: `docs/references.bib`.
