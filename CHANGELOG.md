# Changelog

All notable changes to the **Erase on Demand** dataset, codebooks, and repository documentation will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

## [Unreleased]

## [1.1.1] - 2026-11-30

Report-only release; the dataset is unchanged from 1.1.0.

**Summary**
- Russian version of the report added (`report/Erase_on_Demand_RU_2026.pdf`, 64 pages); the English version prevails where the two differ.
- Both report PDFs carry the concept DOI on the imprint page.
- The GitHub Page shows the DOI and links to both PDFs; README updated accordingly.
- `CITATION.cff`, `datapackage.json` and `.zenodo.json` set to 1.1.1; the Zenodo description lists both report files.

### Added (2026-11-30): Russian report
- `report/Erase_on_Demand_RU_2026.pdf`: Russian version of the report, *Зачистка по запросу: как недобросовестные акторы заставляют замолчать независимую журналистику* (64 pages, imprint with the DOI). Where the two versions differ, the English version prevails.
- README (badge, quick links, "About the project", repository tree) and the GitHub Page (report block button, footer) link to both PDFs.

### Changed (2026-11-30): DOI in the report PDF
- `report/Erase_on_Demand_EN_2026.pdf`: imprint page now lists the concept DOI [10.5281/zenodo.24665383](https://doi.org/10.5281/zenodo.24665383) and includes it in the "Cite as" line. Text and pagination are otherwise unchanged (53 pages).

### Added (2026-11-30): DOI on the GitHub Page
- `site/index.html`: concept DOI [10.5281/zenodo.24665383](https://doi.org/10.5281/zenodo.24665383) shown in the report block and as a "Cite as" line in the footer.

### Added (2026-11-30): Zenodo DOI
- Release 1.1.0 archived on Zenodo. Concept DOI (all versions, resolves to the latest): [10.5281/zenodo.24665383](https://doi.org/10.5281/zenodo.24665383); release 1.1.0: [10.5281/zenodo.24665385](https://doi.org/10.5281/zenodo.24665385). The concept DOI is used in `CITATION.cff` (top level and `preferred-citation`; both DOIs listed under `identifiers`), the README (badge, "At a glance", "How to cite") and the BibTeX entry in `LICENSE.md`.

## [1.1.0] - 2026-11-30

First release archived on Zenodo.

**Summary**
- English narrative report added (`report/Erase_on_Demand_EN_2026.pdf`) and linked from the README and the GitHub Page.
- Main dataset: 38 episodes in 25 campaigns (33 `Confirmed`, 5 `Unverified`), 94 sources, 29 actors, 10 context cases. The report counts 40 episodes in 26 campaigns, including the 2021 Maka Angola attempt, kept here as the context case `CTX-AO-001`.
- New episodes since 1.0.6: Le Monde (`LEMONDE-001`), AsiaTerra (`ASIATERRA-002`), LaRepública (`LAREP-001`, `LAREP-002`), Focus Ecuador (`FOCUS-001`); Plan V (`ARES-003`) recoded.
- Respublika: primary-source links and the removal sequence 21 → 61 → 358 restored.
- Campaign IDs `CAMP-ELIMINIALIA-…` corrected to `CAMP-ELIMINALIA-…`.
- README restructured; AI use disclosure aligned with the report; `CITATION.cff` aligned with the report credits; `.zenodo.json` added for the Zenodo record.

### Changed (2026-11-29): README restructured
- `README.md`: centred header with badges and quick links (report, interactive dataset, data, methodology, citation); "At a glance" table with headline figures; data files table and a Python quick start; verification levels as a table; context-only scope and the repository tree in collapsible sections; "How to cite" section. Content is otherwise unchanged; the Known Limitations heading no longer carries the outdated "v1.0.4" label.

### Changed (2026-11-29): report block moved to the top of the GitHub Page
- `site/index.html`: the "Narrative report" block moved from the bottom of "About the data" to directly below the headline figures, with a download button and a "Report" item in the navigation. The block notes that the report counts 40 episodes in 26 campaigns, including the 2021 Maka Angola attempt listed as a context case.

### Added (2026-11-29): English report
- `report/Erase_on_Demand_EN_2026.pdf`: the narrative report "Erase on Demand: How Bad Actors Silence Independent Journalism" in English (53 pages). The Russian version will be added later.
- README "Narrative report" section and the GitHub Page ("Narrative report" and footer) link to the PDF.
- `.github/workflows/pages.yml`: the Pages build copies `report/*.pdf` to the site and runs on changes to `report/`.

### Changed (data, 2026-11-28): Maka Angola 2021 moved to context; Spider-Man restored to CTX-REC-001
- `ELIM-007` (domain registrar) and `ELIM-009` (Google Search), the 2021 Maka Angola attempt, moved from `cases.csv` to `comparative_cases.csv` as `CTX-AO-001` (`threat_type = no_platform_action`). Per Qurium (SRC-008), the registrar asked its client for an explanation instead of acting and Google stated it had not processed the complaints; confirmed unsuccessful attempts are excluded from the main dataset (methodology §3, §4). IDs `ELIM-007` and `ELIM-009` are retired and will not be reused. Campaign `CAMP-ELIMINALIA-MAKA-2021` no longer exists in `cases.csv`.
- Counts in `cases.csv`: 38 episodes in 25 campaigns (33 `Confirmed`, 5 `Unverified`); countries and targets unchanged (Maka Angola remains through `ELIM-005`). The report keeps 40 episodes, 26 campaigns and eight Eliminalia campaigns, counting the 2021 Maka Angola attempt, and notes that the repository lists it as a context case.
- `actors.csv` (ACT-003, ACT-011), README Known Limitations, the Maka Angola 2021 case note and `docs/data-readiness-audit.md` updated accordingly.
- `CTX-REC-001`: removal of Spider-Man-related content after claims associated with the AiPlex name restored to the summary (r/youtube thread, SRC-093; checked by a Provereno researcher, SRC-094). This reverses the 2026-11-25 change that dropped the Spider-Man incident as not attributed to AiPlex.

### Fixed (2026-11-28): campaign IDs, README, AI use disclosure
- `campaign_id` typo corrected in eight Eliminalia campaigns (nine rows of `cases.csv`, ELIM-001…ELIM-009): `CAMP-ELIMINIALIA-…` → `CAMP-ELIMINALIA-…`. No other file referenced these IDs.
- `README.md`: first paragraph read "Provereno develops the project / Media under…"; now "Provereno Media develops the project under…".
- AI use disclosure aligned with the report (the English report prevails) in `README.md` and `docs/methodology.md`: Claude Opus 5.5 and GPT 6 Sol added to, and Perplexity and Perplexity Computer removed from, the tools used for normalizing and labeling data; Claude Fable 5.2 described as used for proofreading and language review of the study draft (README previously said "draft English translation"; methodology.md did not list it); "Gemini 3.8. Flash" typo fixed. The README keeps Claude Opus 5.5 for the dashboard and case-addition automation, marked as repository-only.

### Changed (data, 2026-11-28): Respublika sources and removal counts; research queue
- `SRC-022` pointed to post 14258 (8 March 2026, 'Giorgio Armani' removals); it now points to post [14554](https://t.me/respublikaKZmediaNEWS/14554) (17 April 2026), which gives 358 removals from the Facebook page, including the profile logo, and the newsroom's "sad statistics" for December 2025–April 2026 (used by `RESP-005` and `RESP-006`).
- `SRC-033` and `SRC-034` (inferred AiPlex attribution for `LMC-002`, `LMC-003`) pointed to March posts (14258, 14263); both now point to post [14544](https://t.me/respublikaKZmediaNEWS/14544), the April post naming AIPLEX SOFTWARE PVT LTD.
- New sources `SRC-091` (post 14544, 21 removals) and `SRC-092` (post 14546, 16 April 2026, 61 removals), added to `RESP-005`.
- Respublika case note: the removal sequence is **21 → 61 → 358**, as given in the newsroom's posts and in `Respublika_attack_waves_dataset.xlsx`; the 25 September 2026 decision in favour of 21 → 165 → 358 (from the AiPlex/MarkScan investigation summary) is reversed, as no primary source for 165 was found. The `RESP-005` start date (13 vs 15 April) is flagged for confirmation.
- Webamooz case note: the header and the Bytescare section now record `WEB-001` as `Confirmed` (SRC-050), as in `cases.csv`; the MarkScan episode of 16 April 2026 stays outside the dataset.
- `docs/data-readiness-audit.md`: Priority Research Queue lists open items only (status as of 2026-11-28); resolved items (MON-001, AIPLEX-001, ACT-004, SRC-022/033/034) moved to a "Resolved" list; new items for the `RESP-005` and `WEB-001` start dates.

### Changed (data, 2026-11-26): CPJ (2016) follow-up on Ares Rights
- `ARES-003` (Plan V, December 2015): sender recoded from Ares Rights (`claimed_affiliation`) to `Unknown` / `unattributed_proxy`, since neither CPJ nor other sources name the sender of this complaint; moved to campaign `CAMP-PLANV-2015`. Case ID kept for continuity.
- New context cases: `CTX-EC-001` ("Acoso a Intag" removed from the director's personal YouTube account, 9 October 2013) and `CTX-EC-002` (Ares Rights complaints on behalf of SECOM to CloudFlare and AWS against Fundamedios, December 2015; no platform action documented).
- New `threat_type` value `no_platform_action` (codebook §2.1); sources SRC-077–SRC-080.
- New Ares Rights episodes: `LAREP-001` (LaRepública's YouTube channel terminated, 13 January 2014; `Confirmed`), `LAREP-002` (LaRepública's website blocked for about 3.5 hours, 29 May 2014; `Unverified`), campaign `CAMP-ARES-LAREPUBLICA-2014`; `FOCUS-001` (Focus Ecuador taken offline by its host from 27 August 2015; `Unverified`), campaign `CAMP-ARES-FOCUS-2015`.
- New context case `CTX-EC-003` (Santiago Villa's documentary removed from YouTube and Vimeo, December 2012).
- Sources SRC-081–SRC-090. README counts: 40 episodes, 26 campaigns.

### Added (site, 2026-11-25): context cases
- New "Context cases" section on the site, loaded from `comparative_cases.csv`: cards with type, country, period, the reason for exclusion, and expandable summary and sources; type filter; pointer below the cases table; "Context" item in the navigation; `comparative_cases.csv` linked in the footer. Context cases are not counted in the site's figures, filters or charts.
- `CTX-TG-001` recoded from `personal_journalist_attack` to the new `threat_type` value `excluded_platform` (Telegram is out of scope; the target is a newsroom, not a personal account).

### Changed (data, 2026-11-25): context-case sources; AsiaTerra
- `comparative_cases.csv`: free-text `source_urls` replaced by `source_ids` referencing `sources.csv` (schema, codebook §2.1 and `validate.py` updated; the validator now checks context-case sources).
- Context cases re-checked against sources (SRC-065–SRC-076):
  - `CTX-RTBF-001`: demands were addressed to PrimaDaNoi, not Google (~240 demands, ~40 in court); period corrected to 2008–2018, ECtHR ruling 2021.
  - `CTX-UZ-001`: grounds corrected (mostly copyright complaints, some from impersonating profiles); AsiaTerra moved to the main dataset.
  - `CTX-TG-001`: dates and topic of the removed posts added from the newsroom's Telegram post.
  - `CTX-REC-001`: limited to the January 2019 K-pop removals; the 2018 Spider-Man Content ID error was not attributed to AiPlex and is dropped.
  - `CTX-PERS-001`: claims about clone channels and login attempts removed (not supported by the cited source).
- New episodes `ASIATERRA-001` (Facebook page removed early April 2026, later restored; `Confirmed`) and `ASIATERRA-002` (removed again on 9 May 2026; `Unverified`), campaign `CAMP-ASIATERRA-2026`.
- README dataset counts updated (37 episodes, 24 campaigns).

### Added (data, 2026-11-25): European targets
- `LEMONDE-001` (new campaign `CAMP-LEMONDE-STORYKILLERS-2024`): DMCA complaint signed "Jonesburg Law & Co." delisted Le Monde's Story Killers investigation into Team Jorge from Google Search, 28 March 2024; restored after a counter-notice. Coded `Confirmed`: La Marea (SRC-063) and the Lumen record checked by a researcher (SRC-064, `researcher_verification`). The sender is unattributed; `motive_category` is coded `commercial_reputation_scrubbing` as the closest available value.
- `CTX-MT-001` in `comparative_cases.csv`: copyright complaints to Google against Maltese websites covering the state hospitals privatisation deal, from March 2024 (Times of Malta, May 2024; EDMO/MedDMO, January 2025). Kept as context until target outlets and notices are identified in Lumen.
- New sources SRC-063 (La Marea, 18 June 2024) and SRC-064 (Lumen notice 40471185, researcher-checked).
- New `threat_type` value `unattributed_takedown` (`codebook.md` §2.1).
- README dataset counts updated (35 episodes, 23 campaigns, 33 `Confirmed`); Lumen checks for LEMONDE-001 and Malta added to the Priority Research Queue.

### Changed (CI, 2026-11-25): Pages workflow
- `pages.yml` split into `build` and `deploy` jobs (`deploy` needs `build`), so the deploy step no longer queries the `github-pages` artifact in the same job that uploaded it — the cause of the failed run 45219250948 ("No artifacts named github-pages were found").
- The site is now also built (not deployed) on pull requests that touch `site/`, `data/` or the workflow.
- Actions updated to Node 24 majors: `checkout@v7`, `configure-pages@v6`, `upload-pages-artifact@v5`, `deploy-pages@v5`. Deploys to the `github-pages` environment are no longer cancelled mid-run by a newer push.

### Changed (data, 2026-11-24): restoration status, Kazakhstan cluster
- `RESP-001`: `appeal_outcome` `permanent_loss` → `restored_editorial_appeal` (page restored after an RSF intervention, confirmed by a Provereno researcher; SRC-062).
- `LMC-002`: `appeal_outcome` `unknown` → `restored_editorial_appeal`; `date_start` set to 2026-04-16; summary records that Meta's notice reportedly cited fraud and deception (SRC-057). `failure_points` gains `FP6`, and `dsa_articles_implicated` is updated accordingly (§1.2.10).
- `SHISH-001`: `appeal_outcome` `unknown` → `permanent_loss`, as in the case note; `failure_points` gains `FP6`, and `dsa_articles_implicated` gains Article 20.
- `RESP-006`: `appeal_outcome` `unknown` → `partially_restored` (SRC-060, SRC-061).
- `RESP-002`, `RESP-003`: `appeal_outcome` unchanged (`not_appealed`); summaries record the restoration claimed by the newsroom and by Authentix (SRC-058, SRC-059), pending confirmation with the newsroom.
- New sources SRC-057 to SRC-062.
- New `appeal_outcome` value `partially_restored` (`codebook.md` §1.2.8, `datapackage.json`).
- Case notes (Respublika, Legal Media Centre), `Respublika_attack_waves_dataset.xlsx` (W02, W03, W04, W09) and `docs/data-readiness-audit.md` updated to match.

### Repository
- `SECURITY.md` and `CONTRIBUTING.md`: single contact address `info@provereno.media`; PGP line removed; response time "as soon as possible, normally within 5 working days".
- `SECURITY.md`: new section 4, "Corrections and Right of Reply" (referenced from README Known Limitations); names of private individuals added to "What is Published Publicly", as in README.
- Added the issue templates `Case Proposal` and `Evidence / Correction` (`.github/ISSUE_TEMPLATE/`), which `CONTRIBUTING.md` already referred to but which did not exist.

---

## [1.0.6] - 2026-11-18

### Changed
- Names of private individuals reworded to state only what the sources show:
  - `ACT-029`: renamed `Ripu Singh (name in YouTube notice)`; "Aditya Singh" is recorded only as the name under which the WhatsApp number is listed in a phone directory, per OCCRP/Monitori; the unsourced `parent_company` value "AiPlex (inferred sub-contractor)" removed.
  - `MON-001`: `claimant_name_as_reported` and `summary` reworded accordingly.
  - `LMC-001`: claimant recorded as the account name quoted by the foundation (Factcheck.kz, 23 Feb 2026); `claimant_identity_verified` set to `no`.
  - Case notes for Monitori, Legal Media Centre and Webamooz reworded to match; the Webamooz note no longer names an individual from closed-vault material.
- `codebook.md`: `self_admitted_sub_contractor` covers acknowledged work for a third party, named or not (as in MON-001).
- README Known Limitations: new item on names of private individuals.
- `docs/data-readiness-audit.md`: actor and claimant labels aligned with the above.

## [1.0.5] - 2026-11-18

### Fixed
- `SHISH-002`: `claimant_name_as_reported` now gives the claimant exactly as shown in the Instagram notice (`MR. ABHISHEK DHORELIYA SOLE PROPRIETOR OF MA…`, truncated by the platform); the surname was previously misspelled "Dhorelia".
- MarkScan domain corrected from `marcscan.in` to `markscan.in` (the notice gives `internet.enforcement@markscan.in`) in `SHISH-002`, `ACT-002`, `SRC-014` and `docs/data-readiness-audit.md`.
- `ACT-001`: the note no longer links AiPlex to the SHISH-002 notice, which does not name AiPlex; it now refers to the MarkScan domain address in the AiPlex notices of `RESP-004`/`RESP-005` (closed vault), as stated in README Known Limitations.
- `codebook.md`: the `claimant_name_as_reported` example no longer uses a private individual's name; truncated platform text is kept as displayed and marked as truncated.

### Site
- Page title set to the study title; links to methodology, codebook and repository now point to `Provereno-Media/Erase-On-Demand-Bad-Actors-VS-Journalists`.
- Funding block added above the footer: logos of the EU (co-funding), EFCSN and Provereno, in that order. Logo files are in `site/assets/`.
- "About this research": funding programme renamed to the EU Citizens, Equality, Rights and Values (CERV) programme (via EFCSN, https://efcsn.com/cerv-2026/), replacing "Tech Accountability Grants"; the EACEA disclaimer (as in `README.md`) moved into this block.
- "Narrative report" note added to "About the data"; the link will be added on publication.
- Case details: duplicate "DSA articles coded" line removed; `failed_control` values separated with ", ".

### Repository
- 1.0.0 marked as released (the "planned" label removed). Git tags `v1.0.0`–`v1.0.6` mark the repository state of each data release.
- Planned: the GitHub Release and Zenodo DOI will be made once the full-text Russian and English reports are added to the repository.
- README, LICENSE, SECURITY: funding programme named as CERV (via EFCSN) instead of "Tech Accountability Grants".
- Removed `data/Gaylan/` (byte-identical duplicate of `data/case-notes/Gaylan/`, which SRC-035 links to).
- Removed `data/Aiplex/`: a saved Google Transparency Report page whose data tables load by script, so the copy held no AiPlex figures; it also bundled Google's analytics.js. The AiPlex figures are cited from the live report.
- Renamed `data/case-notes/shishkin-like/shisnkin_like_*.jpg` to `shishkin_like_*.jpg`.
- Removed `docs/roadmap-v1.0.md` (internal Russian-language plan for the 1.0.0 release, now complete; kept in git history).

---

## [1.0.4] - 2026-11-18

### Added
- `cases.csv`: new field `failure_points` (`FP1`–`FP6`), using the numbering of the six failure points in Part 2 of the report. Values are derived from existing fields by the rules in `codebook.md` §1.2.10; `failed_control` is unchanged.
- `codebook.md` §1.2.10: failure point definitions, assignment rules, DSA article mapping and a correspondence table between `failed_control` and the failure points.
- `validate.py` checks `failure_points` values; the site shows failure points and DSA articles in case details.

### Changed
- `dsa_articles_implicated` recoded for all episodes from the failure point mapping (previously `17,20,34,35` for 32 of 33 episodes). Article 23 now appears in 6 episodes and Article 22 in 5.

---

## [1.0.3] - 2026-11-18

### Changed
- `claimant_identity_verified` set to `no` for `RESP-004`, `RESP-005`, `LMC-002`, `LMC-003`, `GAYLAN-001` and `SHISH-002`: a claimant named in a notice is not an independently verified identity (see Known Limitations).
- `ELIM-001`: `SRC-004` removed (it does not cover this case); supported by `SRC-005`.
- `ELIM-003`: `SRC-004` replaced with `SRC-005`; `target_country` corrected from `ES` to `MX`. `ACT-022` (Página 66) corrected to `MX`, Mexican local outlet (Campeche).
- `ELIM-005`, `ELIM-006`: `SRC-004` and `SRC-007` (neither covers these cases) replaced with Qurium, "Dark Ops Undercovered: Episode I" (`SRC-055`); `ELIM-006` also cites The Elephant's own account (`SRC-056`); `date_start` set to 2020-11.
- `SRC-004` and `SRC-007` are no longer cited by any case.
- `SRC-035` now points to the screenshot of the Meta notice in `data/case-notes/Gaylan/Gaylan1.jpeg`; `retrieved_at` set.
- Project title unified across `datapackage.json`, `LICENSE.md`, `CITATION.cff` and README: "Erase on Demand: How Bad Actors Silence Independent Journalism".
- README: EU disclaimer names the European Education and Culture Executive Agency (EACEA), which manages the CERV programme; outdated report date removed.
- `methodology.md` §2: episodes are separate rows linked by `campaign_id`, as in the data.
- `CITATION.cff`: individual authors added.
- `docs/data-readiness-audit.md` marked as a historical snapshot.

### Added
- Sources `SRC-055` (Qurium, 2021-04-12) and `SRC-056` (The Elephant, 2021-04-13).

---

## [1.0.2] - 2026-11-18

### Added
- `ELIM-009`: Google Search episode of the 2021 Maka Angola campaign (DMCA notices sent to Google in the names of Esquerda.net and Global News); `ELIM-007` remains the domain registrar episode.
- Researcher verification records `SRC-043`–`SRC-048` (Lumen Database notices 19738319, 19997993, 38942439, 24360852, 24529477 and a Wayback Machine snapshot of the copied article in the Mogul Press case).
- Researcher verification records `SRC-049`–`SRC-054`: written confirmations from the affected newsrooms obtained in August 2026 (correspondence held in the closed evidence vault, not published).

### Changed
- `ELIM-002`, `ELIM-004`: source corrected from `SRC-004` (Qurium, November 2021, which does not cover these cases) to `SRC-002` (Qurium, "Dark Ops Undercovered: Episode II", April 2021); Lumen records added.
- `MOGUL-001`: `claimant_name_as_reported` set to LMG Media Group, as named in the DMCA notice; Lumen record and Wayback snapshot added.
- `SHISH-001`, `WEB-001`, `PJ-002`, `RESP-001`, `RESP-003`, `RESP-006`, `LMC-001`, `MON-001`, `MON-002`: researcher verification records linked.
- `SRC-002`, `SRC-008`: Wayback search patterns replaced with specific snapshots; `SRC-008` title corrected (the article does not cover The Elephant).
- README Known Limitations updated (34 episodes, 32 `Confirmed`).

---

## [1.0.1] - 2026-10-14

### Changed
- `Confirmed` now also covers independent verification by a researcher (a preserved Wayback Machine snapshot, a Lumen Database record, or direct contact with the affected newsroom); README, `methodology.md` and `verification-protocol.md` aligned.
- ARES-001: replaced SRC-002 with CPJ (SRC-040); summary now records the Scribd and Dropbox removals.
- ARES-002: `Confirmed` → `Unverified`; SRC-002 replaced with Free Beacon (SRC-041) and Techdirt (SRC-042); `appeal_outcome` and `date_end` set to `unknown` (no source documents restoration); `date_start` set to 2013-11.
- ARES-003: `Confirmed` → `Unverified`; SRC-001 (published before the episode and not mentioning Plan V) replaced with CPJ (SRC-040); `platform` set to `unknown`.
- SRC-002: publication date corrected to 2021-04-20; no longer cited by any case.
- ACT-004: corrected note — Chevron was a target of Ares Rights notices, not a client.

### Added
- Sources SRC-040 (CPJ, 2016), SRC-041 (Free Beacon, 2013), SRC-042 (Techdirt, 2013).
- `platform = unknown` and the `source_type` values in use, including `researcher_verification`, documented in `codebook.md` and `datapackage.json`.

---

## [1.0.0] - 2026-10-03

### Added
- **Core Dataset (`data/cases.csv`)**: Initial standardized release featuring 33 platform enforcement episodes (all coded `Confirmed`; see README Known Limitations) targeting independent media across Kazakhstan, Angola, Peru, Georgia, Spain, Iran, and Latin America.
- **Sources Registry (`data/sources.csv`)**: 39 cross-referenced primary and secondary sources (SRC-031 and SRC-032 held in the closed evidence vault; SRC-035 links to the MP's public statement), including Lumen Database notices, media statements, and Qurium digital forensics reports.
- **Comparative Registry (`data/comparative_cases.csv`)**: 5 contextual cases documenting Telegram incidents, RTBF/defamation campaigns (PrimaDaNoi), and vendor repeat-offender signals (AiPlex K-pop/Spider-Man).
- **Frictionless Data Package (`datapackage.json`)**: Machine-readable schema specification covering all CSV tables, types, primary keys, and foreign-key relationships.
- **Documentation Suite (`docs/`)**:
  - `codebook.md`: Controlled vocabularies, field definitions, and the 6-point Platform Failure Framework (`FC-1` to `FC-6`).
  - `methodology.md`: Research scope, legal boundaries under the EU Digital Services Act (DSA), and verification criteria.
- **Repository Health & Governance**:
  - `LICENSE.md`: Dual CC-BY 4.0 (data & text) and MIT (scripts/tooling).
  - `CONTRIBUTING.md`: Submission workflows and guidelines for new cases and evidence.
  - `SECURITY.md`: Responsible disclosure policy and Evidence Vault data protection rules.

### Also added
- **Actors Registry (`data/actors.csv`)**: 29 actors (vendors, targets, platforms).
- `docs/roadmap-v1.0.md`, `scripts/validate.py`, CI workflow, `CITATION.cff`.

### Changed
- Corrected record counts in `docs/data-readiness-audit.md` (33 cases, not 35).
- Aligned `datapackage.json` version with release (1.0.0).
- Added public source links to `data/sources.csv` and registered SRC-037 to SRC-039; replaced placeholder `sender_volume_evidence` text in AIPLEX-001, RESP-004, RESP-005, LMC-002 and LMC-003 with source links; linked SRC-037 to GAYLAN-001.
- Reclassified AIPLEX-001 as `Confirmed`; target recorded as TVwithThinus and other uploaders of ANN7 clips (`independent_journalist_project`), motive `commercial_reputation_scrubbing`, summary rewritten.
- Updated README: episode definition (one row per platform episode, grouped by `campaign_id`), repository structure, and Known Limitations (closed-vault notices, inferred attribution for LMC-002/LMC-003, vendor name in a notice is not conclusive proof of who filed it).
- Clarified Google Transparency Report metrics for vendor AiPlex: standardized on **37%** of flagged URLs not present in Google Search index, correcting earlier preliminary estimates.
- Refactored granularity model: unified long-running cross-platform attacks via `campaign_id` while maintaining discrete platform episodes as individual `case_id` rows.
