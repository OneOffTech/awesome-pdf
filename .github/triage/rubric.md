# Submission rubric

Applies identically to issues (Add entry form) and pull requests. Public criteria live in `contributing.md`; this file holds the scoring. Scores are never shown in public replies.

## 1. Hard gates

Evaluate G1–G4 in order. Record pass/fail with evidence (URL, HTTP status, quote). The first failing gate decides the outcome. G5 is checked after scoring (see [G5 timing](#g5-timing)).

| # | Gate | Check | On fail |
|---|------|-------|---------|
| G1 | Link | URL resolves (2xx after redirects) to the project itself. No affiliate params (`ref=`, `aff=`, `utm_*`), URL shorteners or landing pages that redirect to another domain. | `needs-changes` if link is fixable (tracking params), else `declined` |
| G2 | Scope | Library, CLI, API, specialised service or dataset for PDF. **Out of scope:** generic online PDF toolkits (site offering the usual merge/split/compress/convert/rotate/watermark set, alone or among other unrelated tools), unless it offers a capability not already present in the README. Also out: tools only tangentially about PDF (QR generators, screenshot tools, invoicing apps that merely export PDF). | `declined` |
| G3 | Duplicate | Link/domain/repo not already in `README.md`; no other open issue or PR for the same project. | Existing entry → `declined` (duplicate). Other open submission → see [Duplicates](#duplicates) |
| G4 | Legal | **Hosted service / website:** privacy policy AND terms of service reachable from the site. **Library / CLI / dataset:** a licence (GitHub `license` field, LICENSE file, or dataset card licence). | `needs-info` (submitter can point to them), `declined` if absent after follow-up |
| G5 | Format | Proposed line matches `- [Name](url) - Description.`: single sentence, ends with period, no marketing words (best, free, 100%, ultimate, powerful, seamless, !), description doesn't start with the name, passes `npx awesome-lint@2.3.0` once inserted. | See [G5 timing](#g5-timing). |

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
| Total < 5 | `triage:declined` |

## Duplicates

- Same project in both an open issue and an open PR: evaluate the **PR**; the issue gets the `duplicate` reply pointing to the PR. If the PR fails only G5, outcome is `needs-changes` on the PR (the submitter fixes it, no local commit).
- Two issues for the same project: evaluate the older; the newer gets the `duplicate` reply.
- Near-duplicates (different products from the same operator, or the same product under multiple names/domains) count as one submission.

## Placement

Accepted entries go at the end of the chosen section. If the submitted category is wrong, use the right one and say so in the reply.
