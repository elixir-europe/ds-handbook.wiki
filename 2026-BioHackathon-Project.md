# BioHackathon 2026: DS Handbook & RDM Maturity Model, technical and design working group

The week has three parts. They share people and a daily rhythm, but not their dependencies: nothing in Part B waits for Part A, and Part C waits for nothing.

| Part | Goal by Friday | Who | Priority |
|---|---|---|---|
| **A. Maturity Model 2.0** | Model 2.0.0 release-ready in every format (JSON, DSW knowledge model + report template, PDF) and rendered by the DS Handbook, with a written release procedure tested in a dry run. The official release follows the week | technical people, DSW people, designers for the PDFs | the release |
| **B. Handbook content workflow** | The content group can submit pages **from day 2/3**, and every content PR follows one known path: who submits what, how it is labelled, who picks it up, what is checked, when it is read. By Friday that path is written down in the repo | editorial board, RDMkit people, technical people | as high as A, and the most time-critical: v1 has to work by Monday evening |
| **C. Look and feel** | Small site improvements | designers, front-end people | optional, may not be picked up at all |

Repos: [`rdm-maturity-model`](https://github.com/elixir-europe/rdm-maturity-model) (the model, `_data/maturity_model.json`) · [`ds-handbook`](https://github.com/elixir-europe/ds-handbook) (Jekyll site; pulls the model in as a submodule at `_external/rdm-maturity-model`, read through the `_data/shared` symlink)

## Where the week ended

The event is over. The ✅ and 🔄 marks below show the state on GitHub on Friday 13 November. During the week, 39 handbook PRs from 12 people and 3 model PRs were merged.

- **A. Maturity Model 2.0.** Model 2.0.0 is merged (MM [#23]), and the handbook renders it from the model ([#172]): the submodule is pinned, and all 25 old indicator URLs still work. The DSW mapping is settled on MM [#26] with no change to the model, and the knowledge model generator was tested in DSW 5.0.0 (MM [#29], draft). Still to do before the release (MM [#25](https://github.com/elixir-europe/rdm-maturity-model/issues/25)): review and merge the release procedure and workflow (MM [#28]), tags, release notes, the dry run, and both PDFs, which nobody started.
- **B. Content workflow.** The four waiting content PRs and everything the content group sent during the week are merged; no handbook PR is open. Fork previews ([#200]), the link checker ([#160]), CODEOWNERS, the style-guide links and the tool-list cleanup are merged. Not done: the written workflow ([#175]), the review-status labels, the PR template move (TOOL-1) and the devcontainer (TOOL-10).
- **C. Look and feel.** Not picked up. [#203] collects ideas on headings and accessibility.
- **Follow-up issues opened during the week:** [#214] Dependabot for the workflow actions, [#224] domain pages list their indicators by hand, [#225] contributor credits after the migration, MM [#27] criteria label formatting.

## How to join in

1. Pick a part. **A** if you want to work on the model, DSW or the PDFs. **B** if you are on the editorial board, from RDMkit, or like GitHub tooling. **C** if you are a designer with time left over.
2. Pick a task marked 🟢 (no dependencies, start any time), or one whose dependencies are done. **S** tasks are good first tasks.
3. Assign yourself on the task's issue, or comment "on it" if you don't have rights.
4. Fork, branch, and open a **draft PR early**, with `Part of #<issue>` in the description.
5. Questions go to [channel TBD]. Daily sync at [time TBD]; online participants are welcome.
6. To see your change rendered, use the fork preview (TOOL-2) or the Codespace (TOOL-10). For text-only changes the GitHub web editor is enough.

**Legend.** Priority: **Must** (the part's goal needs it) · **Should** (wanted, can slip) · **Could** (stretch). Size: **S** up to 2 h · **M** half a day to a day · **L** more than a day. 🟢 = no dependencies. ✅ = done · 🔄 = started, not finished (an open PR, or partly done). Checked against GitHub after the event, Fri 13 Nov.

## Already settled

- **The JSON stays the source of truth.** The DSW knowledge model is generated from it (DSW-2). Draft MM [#14] (KM as source) gets closed; its `.km` file and `km_to_json.py` stay useful as a reference for the KM format.
- **MM [#23] and handbook [#172] land together.** [#172] moves the submodule to the 2.0 commit, and the handbook build stops following MM `main`.
- **The content check of [#23] happens first**, Monday morning at the latest (M-0).
- **Releasing gets its own track** (A2). Nothing describes how to release either repo today.
- **The content group starts submitting after day 1 or 2**, so the content workflow v1 is signed off and usable by Monday evening, and improved on real PRs during the week.
- **Part C is optional.** Designers who join get more out of the design tasks inside Part A (PDF-A2, DSW-5).

## Still open (Monday 9:00)

| # | Decision | Recommendation | Blocks |
|---|---|---|---|
| ✅ D-1 | Indicator pages: Jekyll plugin ([#172], already built) or `.md` files generated and committed? | Plugin, as MM [#22] recommends → **plugin**, merged with [#172] | WEB-1 |
| ✅ D-2 | MM contributors: reuse the handbook's `CONTRIBUTORS.yaml`, or the MM keeps its own list (what [#23] does now)? | Needs the editorial board → **the MM keeps its own list**, shown on `/maturity-model`; how `/contributors` credits them is [#225] | M-3, WEB-4 |
| 🔄 D-3 | Zenodo route (REL-4) | Continue the existing record → proposed in MM [#28] | REL-3 |

The content workflow itself is decided Monday morning too, as task CW-1.

## Week at a glance

| Day | A. Maturity Model 2.0 | B. Handbook content workflow |
|---|---|---|
| Mon | Content check of [#23] first thing ✅ · merge [#20], [#15] ✅ · REL-1 procedure draft, REL-2 tags · start DSW-1 ✅, PDF-0, WEB-1 ✅ on the [#23] branch | Workflow v1 signed off by lunch (CW-1) · PR and issue templates, fork preview ✅, labels · reviewer rota · the four waiting content PRs go through v1 ✅ |
| Tue | Content check done + DSW-1 verdict → freeze the 2.0 shape ✅ · REL-3: release 1.2.2 · DSW-2 · PDF-A1 | Onboarding session for the content group, first thing · content PRs start arriving ✅ · triage twice a day · PR-Agent comments on content PRs, if the board agrees |
| Wed | Merge [#23] + [#172] together → handbook on 2.0 ✅ · DSW-3 import test ✅ · PDFs on 2.0 | Triage · frontmatter validator in advisory mode · CODEOWNERS ✅ · fix what Tuesday showed |
| Thu | DSW-4 report template · PDF-B · WEB-3 downloads block · REL-6 release notes | Triage · retro with the content group and the board (CW-5) |
| Fri | REL-8 dry run · demo | Final workflow in the repo, [#175] closed · PR-Agent recommendation · demo |

Every day starts with a merge desk: people with merge rights review and merge the week's PRs in the first hour, so work lands during the week rather than after it. Part C fits in whenever someone picks it up. On Friday, every unfinished task gets an issue with a next step.

---

## Part A: Maturity Model 2.0

Everything the 2.0.0 release needs: the model PRs, the release procedure, DSW, the handbook's model pages, the PDFs.

```mermaid
flowchart LR
  CC["M-0: content check of #23 ✅"] --> M3
  M1["MM #20: drop YAML ✅"] --> M2["MM #15: authoring guide ✅"] --> M3["MM #23: model 2.0.0 ✅"]
  T["REL-2/REL-3: tag v1.2.1, release v1.2.2"] --> M3
  DSW1["DSW-1: KM mapping ✅"] --> M3
  M3 --> WEB["#172: handbook on 2.0, submodule synced ✅"]
  M3 --> DSW2["DSW-2: KM generator 🔄"] --> DSW3["DSW-3: import test ✅"] --> DSW4["DSW-4: report template"]
  WEB --> PDF["PDF-A / PDF-B, built in the handbook"]
  REL1["REL-1: release procedure 🔄"] --> T
  REL1 --> REL["REL-8: 2.0.0 dry run"]
  WEB --> REL
  DSW3 --> REL
  PDF --> REL
```

MM [#23] changes the shape of the model: each maturity level becomes an object with `title`, `briefDescription`, `impact` and `criteria`. That breaks every consumer of the JSON, so it never lands on its own.

### A1: Model PRs

The PRs the rest of Part A builds on. People with merge rights on the MM repo take the first hour of every day for them.

| ID | Task | Pri | Size | Depends on |
|---|---|---|---|---|
| ✅ M-0 🟢 | **Content check of [#23]** by a content-team person. Don't read the JSON diff: `scripts/verify_migration.py` already proves no handbook text was lost. What needs human eyes are the 17 hand-made decisions in the three tables at the top of `scripts/migrate_from_handbook.py` (`INDICATOR_NAMES` 12, `TITLE_DECISIONS` 1, `TYPO_FIXES` 4), plus a read-through of a few generated pages | Must | S | — |
| ✅ M-1 | Review and merge MM [#20] (drop the generated YAML and its workflow) | Must | S | — |
| ✅ M-2 | Rebase MM [#15] after M-1 (its diff shrinks to `CONTRIBUTING.md` + `.gitignore`), review the authoring guide, merge | Must | S | M-1 |
| ✅ M-3 | MM [#23]: rebase (drop the YAML diff), tick its TODOs, bump `timestamp` (still 2025-12-15), merge as 2.0.0 together with [#172]. Check whether it settles handbook [#113] (level naming) | Must | M | M-0, M-2, D-2, DSW-1, REL-3 |
| ✅ M-4 | Close MM [#14] | Must | S | — |

### A2: Releases

**Where things stand.** Neither repo describes how to release. The MM authoring guide ([#15]) says how to choose a version number but not what to do with it; the only written procedure is in [#14], built around the KM as source. Neither repo has a git tag. The model's single Zenodo record is 1.2.1 ([18172336]), uploaded by hand, JSON only. MM `main` has moved on since: the September fixes to two Legal weight arrays and some whitespace are on `main`, still labelled 1.2.1, so `main` is not what Zenodo holds. The handbook has a `CITATION.cff` (`date-released: 2026-05-08`) but no release.

**Outcome:** a written procedure for both repos, tested on a small release (1.2.2) before the big one (2.0.0).

| ID | Task | Pri | Size | Depends on |
|---|---|---|---|---|
| 🔄 REL-1 🟢 | Write the model's release procedure (MM [#3]), starting from the "Releasing a New Version" section of [#14] and rewritten for JSON as source: bump the `version` block → PR → merge → tag `vX.Y.Z` → GitHub release with the JSON and KM → new Zenodo version → DSW registry → handbook PR syncing the submodule (rebuilds the site and PDFs) → check the version matches everywhere. Zenodo files are frozen once published, so if the model's record should include the PDFs, the handbook step comes before the Zenodo step | Must | M | — |
| REL-2 🟢 | Tag the history: `v1.2.1` on [`c03ff4a`] (identical to the Zenodo file). Optionally also `v1.0.0` (`6631fd1`), `v1.1.0` (`0c6e8e1`), `v1.2.0` (`4c2ef08`), the "Add vX" commits | Must | S | — |
| REL-3 | Rehearse on **1.2.2**: bump current `main` to 1.2.2 and release it with REL-1, before [#23] merges. 1.x users get a correct file (the Zenodo 1.2.1 has broken weight arrays in `mm-legal-gdpr` and `mm-legal-ethics`), and the procedure gets tested on a small release. If publishing slips, tag it anyway and publish from the tag later | Should | M | REL-1, REL-2, REL-4 |
| 🔄 REL-4 | Zenodo route: a new version of the existing record (keeps the concept DOI the PDFs print; manual upload or the Zenodo API with a token) or the GitHub–Zenodo integration (automatic, but starts a new concept DOI and needs an `elixir-europe` org owner). Recommendation: continue the existing record | Must | S | — |
| REL-5 | Handbook release strategy ([#145]): what a handbook version means, how often, Zenodo, keeping `CITATION.cff` current | Should | M | — |
| REL-6 | 2.0.0 release notes: the level shape change and what anyone consuming the JSON has to change | Must | S | M-3 |
| 🔄 REL-7 | Release workflow on tag: validate, check the tag equals `versionNumber`, run the KM generator, draft the GitHub release with JSON + KM attached | Could | M | REL-1, DSW-2 |
| REL-8 | Friday: dry run of the whole procedure for 2.0.0 up to "publish", on a release-candidate tag | Must | M | REL-1, WEB-2, DSW-3 |

### A3: Model 2.0 in DSW

**Outcome:** a DSW knowledge model generated from the JSON for every release, published in the DSW registry, plus a document template that turns a filled questionnaire into a useful assessment report.

| ID | Task | Pri | Size | Skills | Depends on |
|---|---|---|---|---|---|
| ✅ DSW-1 🟢 | Map the 2.0 JSON (on the [#23] branch) to KM entities: domain → chapter, indicator → options question, level → answer. Decide where `briefDescription`, `impact` and `criteria` go (advice, annotations?) and how scoring works (answer annotations carrying the weights, or KM metrics). Write it up on MM [#6]; tell M-3 if the schema should change before 2.0 is frozen | Must | M | DSW KM | — |
| 🔄 DSW-2 | KM generator in the MM repo (JSON → `.km`). **Keep UUIDs stable:** reuse those of `datarex:RDM-MM:0.1.2` where the entity is unchanged, derive new ones deterministically (e.g. UUIDv5 of `levelId`). A re-run then gives the same KM, and DSW can migrate existing questionnaires. Use the model version as the KM version (2.0.0; the registry is at 0.1.2 today) | Must | L | Python, DSW | DSW-1 |
| ✅ DSW-3 | Import into a test DSW instance, fill a questionnaire, fix what breaks | Must | M | DSW | DSW-2 |
| DSW-4 🟢 | Document template (DSW TDK, Jinja2): level reached per indicator, domain scores from the weights, the next level up as "what to work on", a link to the handbook page for each indicator. Layout work can start on KM 0.1.2 | Should | L | Jinja2, HTML/CSS | DSW-2 output when ready |
| DSW-5 | Style the template in the DS Handbook look: fonts, colours and a logo lockup with ELIXIR taken from the handbook SCSS, which the PDFs use directly | Could | M | design, CSS | DSW-4 |
| DSW-6 | Registry entry and links: README, MM landing page; restore `dsw_deep_link_prefix` in `_config.yml` so indicator pages can link "assess this in DSW" | Should | S | — | DSW-3 |

### A4: Model 2.0 in the DS Handbook

**Outcome:** the handbook renders 2.0 from the model with no hand-kept copies, every existing URL still works, and the MM pages link to every other format.

[#172] already generates the 25 indicator pages, the MM sidebar and the overview accordion from the model, keeping today's URLs (`/mm-<id>`) and `page_id`s. The work here is mostly review and verification.

| ID | Task | Pri | Size | Skills | Depends on |
|---|---|---|---|---|---|
| ✅ WEB-1 🟢 | Review and finish [#172] against the [#23] branch: page content, overview accordion, generated sidebar, `related_pages` and navigation tiles still resolve. [#151] edits the same page (`pages/maturity-model.md`): merge it first or fold it in | Must | M | Ruby, Liquid | D-1 |
| ✅ WEB-2 | Sync the submodule in [#172] to the [#23] merge commit, and drop `--remote` from `jekyll.yml`, so later model changes reach the site only through such PRs (Dependabot can open them). Merge right after [#23] | Must | S | GitHub Actions | M-3 |
| WEB-3 | MM landing page: downloads (JSON, PDFs, DSW KM), "run the assessment in DSW", version and DOI | Should | S | Liquid | PDF-C, DSW-6 |
| ✅ WEB-4 | Contributors on MM pages according to D-2 ([#172] adds `mm-contributors.html`) | Should | S | Liquid | D-2 |
| WEB-5 🟢 | A place in the navigation for the assessment and implementation guidance ([#171]); the content group writes it | Should | S | Jekyll | — |
| ✅ WEB-6 | After merge: old indicator URLs still resolve, no broken `related_pages` (the link checker from TOOL-8 covers the first) | Must | S | — | WEB-2, TOOL-8 |

### A5: PDF of the model

**Outcome:** (A) a two-page overview and (B) a longer guide. **Both are built in `ds-handbook`**, as part of the site build: the handbook already has the model through the submodule, the long version's text comes from handbook pages, and the styling is the handbook's own CSS. So there is one pipeline and one source for every word and colour, and a PDF always matches the model version the site shows.

Style: DS Handbook, not ELIXIR branding; ELIXIR appears as a logo only. Every PDF carries the model version, licence (CC BY), how to cite, and the model's **concept DOI** ([10.5281/zenodo.18172335]). The concept DOI never changes, so the PDF can print it before a release exists, and the version number says which release it is.

| ID | Task | Pri | Size | Skills | Depends on |
|---|---|---|---|---|---|
| PDF-0 🟢 | Set up the build: print-layout Jekyll pages, rendered to PDF in CI. Suggestion: WeasyPrint (Python, no browser) as a step after `jekyll build`; Paged.js is the alternative | Must | M | CSS, GitHub Actions | — |
| PDF-A1 🟢 | Two-page A4 overview: every domain, indicator and level title in one matrix, plus version, DOI, licence, citation, logos. Build against 1.2.x, switch to 2.0 when [#172] lands. Layout work runs alongside PDF-0 and plugs into its build | Must | M | CSS, design | — |
| PDF-A2 | Design pass with the design group: legible in print and on screen | Should | S | design | PDF-A1 |
| PDF-B1 | Long version: cover · what the model is · how to run an assessment · how to interpret results and set targets · how to implement improvements · the full model (brief description, impact, criteria per level) · handbook guidance per indicator · contributors · how to cite | Should | L | Liquid, CSS | PDF-0, [#172] |
| PDF-B2 | Pull the prose from the handbook pages themselves, no separate copy. Check early that includes such as callouts still render when one page's content is placed in another. The assessment and implementation text is [#171] (the content group writes it, WEB-5 gives it a home) | Should | M | Jekyll | PDF-B1, [#171] |
| PDF-C | Publish both at stable URLs on the site, link them from the MM landing page (WEB-3), attach them to releases (see REL-1) | Should | S | GitHub Actions | PDF-A1 |

---

## Part B: Handbook content workflow

The content group starts sending pages after day 1 or 2. If the path from "I have a draft" to "it is on the site" isn't clear by then, PRs pile up the way [#159], [#173], [#176] and [#177] have (opened between 9 and 29 September, not one review or comment since). So Part B front-loads the work: **v1 of the workflow is decided Monday morning and usable Monday evening**, it runs on real PRs from Tuesday, and Thursday's retro turns what went wrong into v2.

**Who.** Editorial board members decide the policy and review content. RDMkit people have run a GitHub-based contribution process on the same theme for years: they help shape v1, review, and run the onboarding session. Technical people build the tooling around the decisions.

**What exists.** [`how-to-contribute.md`] covers the author's side: fork-and-PR, frontmatter, credits, previews, "two approvals and we merge". There are issue templates, a PR template (in the wrong folder, TOOL-1), team labels (`📝 Content creation team`, `✏️ Editors`, `💻 Design & technical team`) and `area/*` labels per section. Missing: what happens to a PR after it is opened (labels for review status, who picks it up, when it is read, who merges). [#175] asks for exactly that.

**Timeline.** Before Monday: CW-1 draft circulated → Mon 12:00 board sign-off → Mon afternoon: labels, templates, fork preview, rota, waiting PRs through v1 → Tue first thing: onboarding session → content PRs, triage twice a day → Thu retro → Fri: v2 in the repo.

### Starting point for CW-1

Proposals to react to, so Monday morning is a sign-off rather than a blank page. The editorial board decides.

| Question | Starting point |
|---|---|
| Who submits what | New page or case study: a draft PR by the author, from the page template. An issue first only when the topic or scope is unclear. Fixes: a PR straight away. Not comfortable with Git: an issue, and a helper turns it into a PR (the guide already offers this) |
| When | Draft PR as soon as there is an outline; "Ready for review" when the author thinks it is done. Only ready PRs enter review |
| How it is labelled | Existing `area/*` label for the section, plus one review status that moves along: `status/needs-review` → `status/changes-requested` → `status/approved`. Plus `biohackathon-2026` this week |
| Who picks it up | The triage person on duty labels the PR and assigns one content reviewer (editorial board or RDMkit volunteer). Technical PRs go to the technical team through CODEOWNERS (TOOL-9) |
| What is checked | CI: the site builds, frontmatter, links. PR-Agent comments are advice, not a gate. The reviewer: in scope for the handbook (not RDMkit or FAIR Cookbook material), correct, follows the template and style guide, contributors credited |
| When it is read | This week: triage twice a day, first review within one working day. After the week: a response time the board sets |
| Who merges | The guide asks for two approvals. For the week, one content approval plus passing CI may be enough. The person on the PR desk merges |
| Stale PRs | No reply from the author for a few weeks: `status/stale` (exists) and a ping; closed later, can be reopened |

### B1: Content workflow

| ID | Task | Pri | Size | Who | Depends on |
|---|---|---|---|---|---|
| CW-1 🟢 | **Workflow v1 ([#175])**: answer the questions in the table above, signed off by the editorial board members present, Monday by lunch. Write it as a short page the content group can follow. Recommendation: keep it in the repo, not the wiki #175 mentions, so changes to it get reviewed like everything else | Must | M | editorial board, RDMkit | — |
| CW-2 | Reviewer rota for the week: who triages which slot, which content reviewers are available when, covering online time zones | Must | S | editorial board | CW-1 |
| CW-3 | **Onboarding session for the content group**, Tuesday first thing (30–45 min, recorded for online people): one PR end to end on a real example, which template, how to preview, what the labels mean, who to ask | Must | S | RDMkit, editorial board, one technical person | CW-1, TOOL-1, TOOL-2 |
| CW-4 | Reviewer checklist: what a content reviewer reads for, what CI and PR-Agent already check, how to request changes kindly | Should | S | editorial board, RDMkit | CW-1 |
| CW-5 | Retro on Thursday with the content group and the board: where PRs waited, which checks helped or annoyed, what v2 changes | Must | S | everyone in Part B | H-2 running since Tuesday |
| CW-6 | **Final workflow in the repo**: the author's side in [`how-to-contribute.md`] (including its approval rule, and the line that "there's no editorial board approving topics top-down" if the board's role changed), the reviewer's side next to CW-4. Close [#175] | Must | M | editorial board, technical | CW-5 |

### B2: Contribution tooling

**Fork PRs and secrets.** Most contributors open PRs from forks, and a workflow triggered by `pull_request` from a fork gets no repository secrets. That affects anything needing a key (PR-Agent, external preview services). Ways round it: `pull_request_target` (gets secrets; safe as long as the job never checks out or runs the PR's code), or a comment trigger (`issue_comment`). Settle it in the TOOL-5 trial.

| ID | Task | Pri | Size | Skills | Depends on |
|---|---|---|---|---|---|
| TOOL-1 🟢 | PR and issue templates fit for the week. Move the PR template to `.github/PULL_REQUEST_TEMPLATE.md` (in `.github/ISSUE_TEMPLATE/`, GitHub never uses it) and align its checklist with the guide: the frontmatter lists differ (the guide adds `type`), and it only describes the signpost structure, not case studies. `new-page-request.md` still talks about "the RDMkit website" and sets a `new page request` label that doesn't exist. Add CW-1's "ready for review" criteria once decided | Must | S | GitHub | — |
| ✅ TOOL-2 🟢 | Fix fork previews. The guide's option A (Pages → *Deploy from a branch*) uses GitHub's built-in Jekyll, which doesn't run the site's own plugin (`_plugins/inline_svg.rb`, used by `related-pages.html` and the navigation tiles), so a fork preview most likely fails to build. Test on a fork. If so, rewrite option A around *Source: GitHub Actions*; note that `jekyll.yml` deploys only from the default branch or a manual run. [#172] adds a second plugin, so this matters more after Wednesday | Must | S | GitHub Pages, Jekyll | — |
| TOOL-3 | Labels and a board view: create the review-status labels CW-1 decides on, a project view of content PRs by status for the triage person | Must | S | GitHub | CW-1 |
| 🔄 TOOL-4 🟢 | Page templates ([#25]): check `pages/_TEMPLATE_page.md` and `pages/case-studies/_TEMPLATE_case_study.md` against the style guide before the content group uses them, with an editor. Later: align them with the validator (TOOL-7); drop the indicator template once [#172] is merged (those pages are generated) | Should | M | Markdown, editors | — |
| TOOL-5 🟢 | **PR-Agent**: trial the [PR-Agent] GitHub Action on a fork on Monday, tuned with `extra_instructions` to the style guide, templates and frontmatter. If the board agrees, turn it on for the week's content PRs as advisory comments, never approval. Compare with Copilot review, which already ran on [#160]. Friday: keep, tune or drop | Should | M | GitHub Actions | API key |
| TOOL-6 🟢 | [#169] baseline cleanup: contributor-name variants, missing `CONTRIBUTORS.yaml` entries, resource metadata (the list is in the issue) | Should | M | YAML | — |
| TOOL-7 | [#169] frontmatter validator with positive and negative tests. **Advisory first** (comments, not a failing check) so content PRs this week get feedback without being blocked; blocking once the baseline is clean | Should | L | Python, GitHub Actions | TOOL-6, the editorial decisions in [#169] |
| ✅ TOOL-8 🟢 | [#160] link checker (closes [#146]): fix the internal-link base URL problem from the review, merge | Should | M | GitHub Actions | — |
| ✅ TOOL-9 | CODEOWNERS ([#143], picks up [#167]): request reviewers automatically following CW-1. Pages → editors, `_sass`/`assets` → design, `.github`/`_plugins` → technical | Should | S | GitHub | CW-1 |
| TOOL-10 🟢 | Devcontainer / Codespaces config: build and preview the site in the browser, no local Ruby. **Ideally ready before Monday** | Should | M | devcontainer, Jekyll | — |
| TOOL-11 🟢 | Per-PR previews (Netlify or Cloudflare deploy previews), so reviewers see the rendered page without the author's fork. TOOL-2 covers most of the need | Could | M | GitHub Actions | — |

### B3: Handbook PR desk

The workflow in practice. People with merge rights on the handbook take the first hour of the day; the triage person on duty runs the CW-1 slots.

| ID | Task | Pri | Size | Depends on |
|---|---|---|---|---|
| ✅ H-1 | Monday afternoon: put the four waiting content PRs ([#159], [#173], [#176], [#177]) through v1. It tests the workflow before the content group arrives and clears the backlog | Must | S | CW-1 |
| ✅ H-2 | Tuesday to Friday: triage at the CW-1 times. Label, assign a reviewer, chase, merge what is approved. Note where PRs wait, for the retro | Must | M | CW-1, CW-2 |
| ✅ H-3 🟢 | [#163] style-guide link (closes [#142]); fold [#148] into it. The content group needs those links working | Should | S | — |
| ✅ H-4 🟢 | [#164] remove the dead tool-list workflows | Should | S | — |
| ✅ H-5 🟢 | Registry identifiers ([#144]) for `_data/tool_and_resource_list.yml` from bio.tools / FAIRsharing. Decide first whether it has to run again or is a one-off | Could | M | — |

---

## Part C: Look and feel (optional)

Small, self-contained site work for whoever has time. It may not be picked up at all, and nothing else waits for it.

| ID | Task | Pri | Size | Skills | Depends on |
|---|---|---|---|---|---|
| STYLE-1 🟢 | Favicon ([#136]): the files are in `assets/img/` (`favicon*`, `site.webmanifest`) but nothing in `_includes` references them. Wire them up, check dark browser tabs, close | Could | S | HTML | — |
| STYLE-2 🟢 | Accessibility ([#158]): remove the stale RDMkit statement (agreed in the issue), run axe or Lighthouse on the main page types, fix what comes up, write a short new statement | Could | M | HTML/CSS, a11y | — |
| STYLE-3 | Admonitions ([#132]): `!!! tip` rendering to the same callout markup. Agree first that both syntaxes stay supported | Could | M | Ruby, Jekyll | decision on [#132] |

## Out of scope for this working group

Writing content belongs to the content group and editors: [#83], [#40], [#33] ✅, [#34] ✅, [#35], [#38] ✅, [#150] ✅, the text of [#171], MM [#7], MM [#24]. Technical people can help, but don't pick these up as technical tasks. Content PRs go through the Part B workflow.

## Before Monday (organisers)

For Part A:
- [x] Name the content reviewer for [#23] (M-0); if they can start before Monday, even better
- [ ] Discuss D-1 to D-3 in advance; D-2 needs the editorial board
- [ ] A DSW test instance with an admin account (to import KM and templates), and access to the `datarex` organisation in the DSW registry
- [ ] Edit rights on Zenodo record [18172336] for whoever runs REL-3

For Part B:
- [ ] Circulate a CW-1 draft (from the starting-point table) to the editorial board, so Monday is a sign-off
- [ ] Names and hours of the editorial board members and RDMkit people reviewing content during the week
- [ ] Ask the content group when they expect to send the first pages, and how many are new to GitHub
- [ ] An LLM API key or budget for TOOL-5, and a repo admin to add it as a secret (or agree it stays on a fork)
- [ ] TOOL-10 (Codespace) ready, so remote newcomers can build on day 1

For both:
- [ ] Two people with merge rights per repo available every day, covering online time zones
- [ ] Label `biohackathon-2026`, a GitHub project board, one issue per task ID
- [ ] Chat channel and daily sync time filled in at the top of this page

[#3]: https://github.com/elixir-europe/rdm-maturity-model/issues/3
[#6]: https://github.com/elixir-europe/rdm-maturity-model/issues/6
[#7]: https://github.com/elixir-europe/rdm-maturity-model/issues/7
[#14]: https://github.com/elixir-europe/rdm-maturity-model/pull/14
[#15]: https://github.com/elixir-europe/rdm-maturity-model/pull/15
[#20]: https://github.com/elixir-europe/rdm-maturity-model/pull/20
[#22]: https://github.com/elixir-europe/rdm-maturity-model/issues/22
[#23]: https://github.com/elixir-europe/rdm-maturity-model/pull/23
[#24]: https://github.com/elixir-europe/rdm-maturity-model/issues/24
[#26]: https://github.com/elixir-europe/rdm-maturity-model/issues/26
[#27]: https://github.com/elixir-europe/rdm-maturity-model/issues/27
[#28]: https://github.com/elixir-europe/rdm-maturity-model/pull/28
[#29]: https://github.com/elixir-europe/rdm-maturity-model/pull/29
[`c03ff4a`]: https://github.com/elixir-europe/rdm-maturity-model/commit/c03ff4a
[18172336]: https://zenodo.org/records/18172336
[10.5281/zenodo.18172335]: https://doi.org/10.5281/zenodo.18172335
[PR-Agent]: https://github.com/the-pr-agent/pr-agent
[`how-to-contribute.md`]: https://github.com/elixir-europe/ds-handbook/blob/main/pages/about/how-to-contribute.md
[#25]: https://github.com/elixir-europe/ds-handbook/issues/25
[#33]: https://github.com/elixir-europe/ds-handbook/issues/33
[#34]: https://github.com/elixir-europe/ds-handbook/issues/34
[#35]: https://github.com/elixir-europe/ds-handbook/issues/35
[#38]: https://github.com/elixir-europe/ds-handbook/issues/38
[#40]: https://github.com/elixir-europe/ds-handbook/issues/40
[#83]: https://github.com/elixir-europe/ds-handbook/issues/83
[#113]: https://github.com/elixir-europe/ds-handbook/issues/113
[#132]: https://github.com/elixir-europe/ds-handbook/issues/132
[#136]: https://github.com/elixir-europe/ds-handbook/issues/136
[#142]: https://github.com/elixir-europe/ds-handbook/issues/142
[#143]: https://github.com/elixir-europe/ds-handbook/issues/143
[#144]: https://github.com/elixir-europe/ds-handbook/issues/144
[#145]: https://github.com/elixir-europe/ds-handbook/issues/145
[#146]: https://github.com/elixir-europe/ds-handbook/issues/146
[#148]: https://github.com/elixir-europe/ds-handbook/pull/148
[#150]: https://github.com/elixir-europe/ds-handbook/issues/150
[#151]: https://github.com/elixir-europe/ds-handbook/pull/151
[#158]: https://github.com/elixir-europe/ds-handbook/issues/158
[#159]: https://github.com/elixir-europe/ds-handbook/pull/159
[#160]: https://github.com/elixir-europe/ds-handbook/pull/160
[#163]: https://github.com/elixir-europe/ds-handbook/pull/163
[#164]: https://github.com/elixir-europe/ds-handbook/pull/164
[#167]: https://github.com/elixir-europe/ds-handbook/pull/167
[#169]: https://github.com/elixir-europe/ds-handbook/issues/169
[#171]: https://github.com/elixir-europe/ds-handbook/issues/171
[#172]: https://github.com/elixir-europe/ds-handbook/pull/172
[#173]: https://github.com/elixir-europe/ds-handbook/pull/173
[#175]: https://github.com/elixir-europe/ds-handbook/issues/175
[#176]: https://github.com/elixir-europe/ds-handbook/pull/176
[#177]: https://github.com/elixir-europe/ds-handbook/pull/177
[#200]: https://github.com/elixir-europe/ds-handbook/pull/200
[#203]: https://github.com/elixir-europe/ds-handbook/issues/203
[#214]: https://github.com/elixir-europe/ds-handbook/issues/214
[#224]: https://github.com/elixir-europe/ds-handbook/issues/224
[#225]: https://github.com/elixir-europe/ds-handbook/issues/225
