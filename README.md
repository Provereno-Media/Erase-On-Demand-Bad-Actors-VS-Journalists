<div align="center">

# Erase on Demand

### How Bad Actors Silence Independent Journalism

An open dataset and report on how copyright, trademark and privacy takedown systems of online platforms are used against independent media, journalists' organizations and civil society.

[![Report: PDF, English](https://img.shields.io/badge/report-PDF%20%C2%B7%20English-fad342?labelColor=141414)](report/Erase_on_Demand_EN_2026.pdf)
[![Report: PDF, Russian](https://img.shields.io/badge/%D0%B4%D0%BE%D0%BA%D0%BB%D0%B0%D0%B4-PDF%20%C2%B7%20%D1%80%D1%83%D1%81%D1%81%D0%BA%D0%B8%D0%B9-fad342?labelColor=141414)](report/Erase_on_Demand_RU_2026.pdf)
[![Dataset: 38 episodes](https://img.shields.io/badge/dataset-38%20episodes%20%C2%B7%2025%20campaigns-fad342?labelColor=141414)](data/cases.csv)
[![License: CC BY 4.0](https://img.shields.io/badge/license-CC%20BY%204.0-fad342?labelColor=141414)](LICENSE.md)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24665383.svg)](https://doi.org/10.5281/zenodo.24665383)
[![validate](https://github.com/Provereno-Media/Erase-On-Demand-Bad-Actors-VS-Journalists/actions/workflows/validate.yml/badge.svg)](https://github.com/Provereno-Media/Erase-On-Demand-Bad-Actors-VS-Journalists/actions/workflows/validate.yml)

**[Read the report](report/Erase_on_Demand_EN_2026.pdf)** ([на русском](report/Erase_on_Demand_RU_2026.pdf)) · **[Explore the interactive dataset](https://provereno-media.github.io/Erase-On-Demand-Bad-Actors-VS-Journalists/)** · **[Get the data](#the-data)** · **[Methodology](docs/methodology.md)** · **[How to cite](#how-to-cite)**

</div>

---

## At a glance

| **Episodes** in the main dataset | 38: 33 `Confirmed`, 5 `Unverified` |
|---|---|
| **Campaigns** | 25 |
| **Countries** | 16, plus one international outlet |
| **Period** | 2013–2026 |
| **Platforms** | Facebook, Instagram, YouTube, Google Search, hosting providers, cloud storage |
| **Context cases** | 10, outside the inclusion rules |
| **Sources** · **actors** | 94 · 29 |
| **DOI** (Zenodo) | [10.5281/zenodo.24665383](https://doi.org/10.5281/zenodo.24665383) (all versions) · release 1.1.0: [10.5281/zenodo.24665385](https://doi.org/10.5281/zenodo.24665385) |

<sub>As of 28 November 2026. The report counts 40 episodes in 26 campaigns: it also includes the 2021 attempt against Maka Angola (two episodes, one campaign), which produced no platform action and is therefore kept here as the context case `CTX-AO-001`.</sub>

## About the project

The central object of analysis is not individual vendors but the structural failure of platform enforcement systems: privileged "trusted" reporting channels, automated takedown pipelines that operate without content verification, and the absence of effective oversight under the EU Digital Services Act (DSA).

The dataset documents observed episodes in which copyright, trademark or privacy/GDPR enforcement mechanisms on Meta, Google Search, YouTube, hosting providers and domain registrars were used to remove or restrict content belonging to media outlets, media projects and civil society organizations.

**The report** — [*Erase on Demand: How Bad Actors Silence Independent Journalism*](report/Erase_on_Demand_EN_2026.pdf) (PDF, English, 53 pages) — analyses these episodes, the points of failure in platform notice-and-takedown systems, the relevant provisions of the DSA and recommendations for platforms, EU institutions and newsrooms. A Russian version is also available: [*Зачистка по запросу: как недобросовестные акторы заставляют замолчать независимую журналистику*](report/Erase_on_Demand_RU_2026.pdf) (PDF, 64 pages). Where the two versions differ, the English version prevails.

Provereno Media develops the project under the EU [Citizens, Equality, Rights and Values (CERV) programme](https://efcsn.com/cerv-2026/) through the European Fact-Checking Standards Network (EFCSN).

<img width="600" alt="Co-funded by the European Union" src="https://github.com/user-attachments/assets/c79d0e4a-2dcf-4546-88a4-68b2b6314a2d" />

Co-funded by the European Union. Views and opinions expressed are however those of the author(s) only and do not necessarily reflect those of the European Union or the European Education and Culture Executive Agency (EACEA). Neither the European Union nor the granting authority can be held responsible for them.

## The data

| File | What it holds |
|---|---|
| [`data/cases.csv`](data/cases.csv) | Main dataset: one row per platform-level episode; episodes of one campaign share a `campaign_id` |
| [`data/comparative_cases.csv`](data/comparative_cases.csv) | Context cases outside the inclusion rules, with the reason for exclusion |
| [`data/sources.csv`](data/sources.csv) | Source registry with verification metadata |
| [`data/actors.csv`](data/actors.csv) | Vendors, intermediaries, targets and platforms referenced in the cases |
| [`data/datapackage.json`](data/datapackage.json) | Frictionless Data Package descriptor |
| [`data/case-notes/`](data/case-notes/) | Narrative case files and supporting materials |
| [`docs/codebook.md`](docs/codebook.md) | Field definitions and controlled vocabularies |

### Quick start

```python
import pandas as pd

base = "https://raw.githubusercontent.com/Provereno-Media/Erase-On-Demand-Bad-Actors-VS-Journalists/main/data/"
cases = pd.read_csv(base + "cases.csv")
sources = pd.read_csv(base + "sources.csv")

cases.groupby(["platform", "confidence"]).size()
```

To check the integrity of a local copy: `python scripts/validate.py`.

### What is included

A case qualifies for the main dataset (`data/cases.csv`) only if all of the following are true:

1. **Target.** The affected account, page, channel or content belongs to a media outlet, a named media project or a civil society/press-freedom organization — not a private, non-institutional personal account.
2. **Mechanism.** The action relies on a platform enforcement mechanism: copyright, trademark, privacy/GDPR notice-and-action, or hosting/registrar takedown.
3. **Platform response.** The platform took an observable action — content removal, account/channel restriction, suspension or deactivation — or a credible primary source (e.g., the Lumen Database) documents a notice whose outcome is not yet known.
4. **Minimum evidence.** The target, platform, approximate date, claimed basis and at least one verifiable source are known.

Each row of `data/cases.csv` is one platform-level episode: a single enforcement action against one account, page, channel or content set.

<details>
<summary><b>What is context only</b> — documented, but not coded in the main dataset</summary>

<br>

This material is documented in prose, in case notes or in `data/comparative_cases.csv`:

- Telegram-related incidents (Telegram publishes no transparency data and is
  treated as narrative context only).
- Attacks on personal, non-institutional accounts of individual journalists.
- Cases with insufficient detail to identify the mechanism, platform, or
  outcome.
- Right-to-be-forgotten / GDPR de-indexing disputes such as PrimaDaNoi, kept
  in a separate comparative table because they are not copyright/IP
  enforcement.
- DDoS attacks, account hacking, and other infrastructure-level attacks.
- SLAPP suits, defamation litigation, and surveillance, unless directly tied
  to a platform takedown.
- Account cloning and deepfakes, unless the clone was itself used as
  "evidence" to justify a takedown.
- False reports of a user's death submitted to a platform.
- Confirmed unsuccessful takedown attempts that produced no platform action.

</details>

## Verification standard

| Confidence | Meaning |
|---|---|
| **Confirmed** | Corroborated by two or more independent sources, or verified independently by a researcher: a preserved Wayback Machine snapshot, a Lumen Database record, or direct contact between a researcher and the affected newsroom |
| **Unverified** | Supported by a single source |
| **Plausible** | Logically consistent with the pattern but not yet proven |

Confidence is assigned per claim, not only per case: a confirmed removal does not imply a confirmed attribution of who filed the notice or why. Full rules: [`docs/verification-protocol.md`](docs/verification-protocol.md).

## Known limitations

<sub>As of 28 November 2026.</sub>

- 38 episodes in 25 campaigns in `cases.csv`: 33 `Confirmed` and 5 `Unverified` (ARES-002, ARES-003, ASIATERRA-002, LAREP-002, FOCUS-001) as of November 28, 2026. The report counts 40 episodes in 26 campaigns: it also includes the 2021 attempt against Maka Angola (two episodes, one campaign), which produced no platform action and is therefore kept in the repository as the context case `CTX-AO-001`.
- Researcher verifications for single-source `Confirmed` episodes are recorded as `researcher_verification` entries in `data/sources.csv`: Lumen Database records and a Wayback Machine snapshot (`SRC-043`–`SRC-048`) and written confirmations from the affected newsrooms obtained in August 2026 (`SRC-049`–`SRC-054`). The newsroom correspondence is held in the closed evidence vault and is not published. `ELIM-008` remains `Confirmed` on the basis of `SRC-009`, without a separate published `researcher_verification` entry. The former `ELIM-007` and `ELIM-009` (2021 Maka Angola attempt) are now the context case `CTX-AO-001`.
- GAYLAN-001 and RESP-001 rely on a limited number of independent sources; see `docs/data-readiness-audit.md`. For GAYLAN-001, three of the four listed sources point to the same public statement by the MP; the fourth, `SRC-035`, is a screenshot of the Meta notice itself (`data/case-notes/Gaylan/Gaylan1.jpeg`).
- `SRC-031` and `SRC-032` (Meta notices naming AiPlex in `RESP-004` and `RESP-005`) are held in the closed evidence vault and are not publicly archived.
- AiPlex attribution for `LMC-002` and `LMC-003` is inferred from timing (`SRC-033`, `SRC-034`); no primary Meta notice was obtained.
- `SRC-038` and `SRC-039` have no archive link or publication date, and many `archive_url` values are Wayback search patterns rather than specific snapshots.
- In episodes involving AiPlex and MarkScan, the sources document removals based on unfounded or unverified notices, but the vendor named in a notice is not conclusive proof of who actually filed it. In the Respublika.kz.media episodes `RESP-004` and `RESP-005`, notices naming AiPlex as claimant also contained a MarkScan domain address; the notices are held in the closed evidence vault and are not publicly archived (`SRC-031`, `SRC-032`). This research does not investigate the activities of these companies: its subject is the platform rules and mechanisms that both named and anonymous bad-faith claimants can exploit.
- Vendor attribution is reported as coded in `vendor_attribution`; it is not a legal finding.
- Names of private individuals are reproduced only as they appear in platform notices or in published reporting (OCCRP/Monitori, Factcheck.kz), in their role as claimants. Inclusion does not establish a person's identity, and names shown in notices may be false or used without the named person's knowledge. Corrections: see SECURITY.md.

## Repository structure

<details>
<summary>Show the file tree</summary>

```
data/
  cases.csv               Main dataset: one row per platform episode;
                          episodes of one campaign share a campaign_id
  comparative_cases.csv   Context/comparative cases outside the main scope
  actors.csv              Vendors and intermediaries referenced in cases
  sources.csv             Source registry with verification metadata
  datapackage.json        Frictionless Data Package descriptor
  case-notes/             Short narrative case files (*.md) and supporting
                          materials
  Aiplex/, Google YT Search etc/,
  [Facebook] and [Instagram] DSA VLOP Transparency Report - 28 August 2026/
                          Source material folders
docs/
  methodology.md           Full research methodology
  codebook.md              Field definitions and controlled vocabularies
  verification-protocol.md Source verification and attribution rules
  evidence-checklist.md    Minimum evidence package per case
  data-readiness-audit.md  Status of each candidate case
report/
  Erase_on_Demand_EN_2026.pdf  Narrative report (English)
  Erase_on_Demand_RU_2026.pdf  Narrative report (Russian)
scripts/
  validate.py              Dataset integrity check
site/
  index.html               Interactive dataset page
CHANGELOG.md · CITATION.cff · CONTRIBUTING.md · SECURITY.md · LICENSE.md
```

</details>

## Contributing

We welcome contributions from investigative journalists, OSINT researchers, media lawyers, platform accountability advocates and affected newsrooms:

- **Submit a new case** — an episode of takedown abuse against a media outlet or civil society organization.
- **Provide verifying evidence** — primary documentation (takedown notices, case IDs, headers, Lumen links, restoration notices) for cases marked `Unverified` or `Plausible`.
- **Report a factual error** — inaccuracies in dates, claimants, URLs or platform actions.
- **Improve the data infrastructure** — validation scripts, visualizations, documentation.

See [`CONTRIBUTING.md`](CONTRIBUTING.md) for how to propose a case, submit evidence or report a correction, and [`SECURITY.md`](SECURITY.md) for corrections concerning named individuals.

## How to cite

Use the **Cite this repository** button on GitHub (generated from [`CITATION.cff`](CITATION.cff)), or:

> Provereno Media (2026). *Erase on Demand: How Bad Actors Silence Independent Journalism.* Zenodo. https://doi.org/10.5281/zenodo.24665383

This DOI covers all versions and always resolves to the latest one; to cite release 1.1.0 specifically, use [10.5281/zenodo.24665385](https://doi.org/10.5281/zenodo.24665385). A BibTeX entry is in [`LICENSE.md`](LICENSE.md#suggested-citation).

## License and data handling

Data, documentation and the report are licensed under [CC BY 4.0](LICENSE.md); see [`LICENSE.md`](LICENSE.md) for terms covering code, data and text. Personal data contained in original takedown notices (private email addresses, phone numbers) is not published in this public repository; a closed evidence vault is maintained separately by the research team.

## Legal and ethical boundaries

This project makes no legal accusations. It documents observed facts and qualifies them by confidence level. It does not conflate legitimate copyright enforcement with abuse; the distinguishing criteria are the absence of a credible legal basis, a pattern of mass or automated filing, and a connection to politically or commercially sensitive content.

## AI use disclosure

The following large language models and AI tools were used in preparing this study:

- Perplexity Deep Research: for the initial region-focused collection of data on takedowns, and for the initial search for links between the companies behind them
- Gemma 4 E4B (locally deployed) and Claude Sonnet 5: for automated analysis of Lumen Database statistics and of Google’s and Meta’s own DSA compliance reports
- Tesari’s First Resort: for collecting data on the companies behind the takedowns and analyzing their connections
- Gemma 4 E4B (locally deployed), Claude Opus 5.5, GPT 6 Sol, and Gemini 3.8 Flash: for normalizing and labeling the collected data before uploading it to the open repository
- Claude Fable 5.2: for proofreading and language review of the study draft

In addition, for this repository only: Claude Opus 5.5 was used to configure the interactive dashboard and to automate the ongoing addition of new cases to the repository structure.

All data were independently verified by the study’s authors and editors.
