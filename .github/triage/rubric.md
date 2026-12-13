# Submission rubric

Applies identically to issues (Add entry form) and pull requests. Public criteria live in `contributing.md`; this file holds the scoring. Scores are never shown in public replies.

## 1. Hard gates

Evaluate G1–G4 in order. Record pass/fail with evidence (URL, HTTP status, quote). The first failing gate decides the outcome. G5 is checked after scoring (see [G5 timing](#g5-timing)).

| # | Gate | Check | On fail |
|---|------|-------|---------|
| G1 | Link | URL resolves (2xx after redirects) to the project itself. No affiliate params (`ref=`, `aff=`, `utm_*`), URL shorteners or landing pages that redirect to another domain. | `needs-changes` if link is fixable (tracking params), else `declined` |
| G2 | Scope | Library, CLI, API, service, single-purpose tool or dataset whose main purpose is working with PDF. See [Scope](#scope) for what fails this gate and what doesn't. | `declined` |
| G3 | Duplicate | Link/domain/repo not already in `README.md`; no other open issue or PR for the same project. | Existing entry → `declined` (duplicate). Other open submission → see [Duplicates](#duplicates) |
| G4 | Legal | **Hosted service / website:** privacy policy AND terms of service reachable from the site. **Library / CLI / dataset:** a licence (GitHub `license` field, LICENSE file, or dataset card licence). | `needs-info` (submitter can point to them), `declined` if absent after follow-up |
| G5 | Format | Proposed line matches `- [Name](url) - Description.`: single sentence, ends with period, no marketing words (best, free, 100%, ultimate, powerful, seamless, !), description doesn't start with the name, passes `npx awesome-lint@2.3.0` once inserted. | See [G5 timing](#g5-timing). |

### Scope

G2 fails only for:

- **Generic toolkits:** a suite of the usual operations (merge, split, compress, convert, rotate, watermark, sign), alone or among unrelated tools, with **no differentiator** (see below).
- **Off-topic:** products whose main purpose isn't documents or PDF, where PDF is at most an export format (a Wix invoicing add-on). Look at what the product actually produces before deciding: a site whose core output is a printable PDF, such as a generator of colouring sheets or worksheets as vector PDFs, is a single-purpose tool, not off-topic.

G2 does **not** fail for:

- **Single-purpose tools**, even on a tools site: one conversion or utility for a specific input or task (Illustrator to PDF, email archives to PDF, crop-mark removal, printer test pages). Whether a niche tool is worth listing is a value question: it goes to scoring and always ends as a **maintainer decision**, never an automatic decline.
- **Toolkits with a differentiator**, which go to scoring and end as a **maintainer decision**. Differentiators:
  - open source, so client-side or privacy claims can be verified
  - offline or desktop delivery (no account, no telemetry)
  - capabilities beyond the usual set, such as editing existing text or images
  - a documented, checkable privacy or processing model

### G5 timing

G5 is checked **after scoring**, not in gate order, so a submission that would be declined anyway isn't first asked to fix its wording.

- **Issues:** the skill rewrites the description itself, so G5 always passes.
- **PRs:**
  - Outcome `accepted` + G5 fails → `needs-changes` (the submitter fixes the line; no local commit).
  - Outcome maintainer decision + G5 fails → stays a maintainer decision; the draft reply for "accept" is `needs-changes` with the fix.
  - Outcome `declined` → G5 is not reported.

Type classification (for G4): a GitHub/GitLab/Hugging Face repository URL is a library/CLI/dataset; anything else is a hosted service, even if it also has an open source repo (then check both, licence suffices only if the link points to the repo).

## 2. Scored criteria

Only when all gates pass. Each 0–2, total 0–10.

### Distinctiveness
- **0** Same capability as one or more existing entries, nothing new.
- **1** Overlaps existing entries but adds a notable angle (language binding, standard support, deployment model).
- **2** Covers a capability absent from the list.

### Maturity
- **0** Repo/site under ~3 months old, no releases, no docs, or a handful of commits.
- **1** Some history, README-level docs, occasional releases or a working public product.
- **2** Regular releases, proper documentation, evidence of real users (dependents, stars in the hundreds+, citations, known customers).

### Transparency
- **0** Anonymous operator, unclear pricing, unverifiable claims ("100% private", "browser-local" with no source).
- **1** Operator identifiable, pricing stated, claims partially verifiable.
- **2** Operator identifiable, pricing clear, claims verifiable (open source, documented architecture, independent validation).

### Submitter trust
Based on the GitHub account that opened the issue/PR (`GET /users/{login}`: `created_at`, `public_repos`, `followers`; plus `GET /users/{login}/events/public` if needed).
- **0** Account under 30 days old.
- **1** Account 30 days–6 months old, OR older but with no public activity other than this submission and repos for the product itself.
- **2** Account over 6 months old with real activity (contributions to other projects, varied repos).

Exemption: if the submitter is the owner, an org member or a top contributor of the submitted repository and that repository has meaningful history (Maturity ≥ 1), score **2** regardless of age.

### Description quality
- **0** Marketing copy, multiple sentences, unclear what it does.
- **1** Understandable but needs rewording.
- **2** One neutral, accurate sentence ready to use.

For issues, the skill always proposes a corrected description; this score reflects what was submitted.

## 3. Outcome

| Condition | Outcome |
|-----------|---------|
| Any gate fails | per gate table |
| Submitter trust = 0 | **maintainer decision** (never auto-accept), regardless of total |
| Total ≥ 8 | `triage:accepted` |
| Total 5–7 | **maintainer decision**: draft reply, outcome left blank with a one-line recommendation |
| Total < 5 | `triage:declined`, unless a rule in [Before declining](#before-declining) applies |

## Before declining

A decline is final, so check these first. If any applies, the outcome is a **maintainer decision** instead, with the reason stated.

1. **Group not decided.** The submission belongs to a group of similar submissions (see [Groups](#groups)) that the maintainer hasn't settled yet.
2. **Inconsistent with the list.** A comparable entry is already in `README.md` (for example, a file renamer while renamed.to is listed, or a generic toolkit while BentoPDF is listed). Name the entry.
3. **Inconsistent with this run.** A comparable submission in the same run is recommended for acceptance (for example, two PDF translation services). Name it.
4. **Decline rests on an untested claim.** The decision depends on what the product does or how well, and the evidence is only the submitter's description (for example, "a new PDF engine written from scratch").

**Product can't be checked.** If the link responds but the product itself doesn't load or can't be tried (a broken web app, login required, no demo), don't decline. The outcome is `needs-info`, with a reply that says what couldn't be checked and asks the submitter how to try it.

## Groups

Submissions offering the same capability form a group, such as HTML-to-PDF APIs, PDF-to-Markdown converters, accessibility checkers or e-invoice viewers. Within the same run, and across runs while a group is undecided:

- Score each member, then compare them: recommend the strongest one or two, and recommend declining the rest relative to them.
- All members are **maintainer decisions** until the maintainer settles the group. None is declined on distinctiveness alone.
- The report lists every group with its members, so the maintainer can decide each group in one pass.

## Duplicates

- Same project in both an open issue and an open PR: evaluate the **PR**; the issue gets the `duplicate` reply pointing to the PR. If the PR fails only G5, outcome is `needs-changes` on the PR (the submitter fixes it, no local commit).
- Two issues for the same project: evaluate the older; the newer gets the `duplicate` reply.
- Near-duplicates (different products from the same operator, or the same product under multiple names/domains) count as one submission.

## Placement

Accepted entries go at the end of the chosen section. If the submitted category is wrong, use the right one and say so in the reply.
