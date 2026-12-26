# Portfolio Landing — Backlog

**Version:** 50
**Last updated:** 2026-12-26
**Status:** ACTIVE — LAND-24 (Sudoku Kanban link) is IN PROGRESS. LAND-23 (TradeBlotter Kanban link) is DONE. LAND-22 (Loan Origination and Energy Supplier Kanban links) is DONE. LAND-21 (Saleor interactive Kanban link) is DONE. LAND-20 (ParaBank interactive Kanban link) is DONE. LAND-19 (Learning Paths snapshot refresh to version 12) is DONE. LAND-18 project data and reviews refresh is DONE.  LAND-17 BFX Kanban link is DONE. LAND-16 Saleor report/card refresh is DONE. LAND-01 through LAND-08 closed; **the LAND-09 public-evidence programme (09A–09D) is COMPLETE**. LAND-10 review publication is DONE. LAND-11 (TradeBlotter card refresh) is DONE. LAND-12 (Learning Paths page) is DONE. LAND-13 (Learning Paths snapshot refresh) is DONE. LAND-14 (versioned, dual-theme Learning Paths page) is DONE. LAND-15 (Learning Paths snapshot refresh to version 11) is DONE.
**Source evidence:** [`portfolio-page-audit-2026-08-01.md`](portfolio-page-audit-2026-08-01.md)

## Purpose and authority

This file is the authoritative source for outstanding work in the public portfolio landing-page
repository. It is deliberately model- and tool-agnostic: an engineer or agent must be able to
resume from the repository alone, without access to a prior conversation.

Source precedence:

1. This backlog defines approved work, priority, dependencies and completion.
2. Accepted records in [`decisions/`](decisions/) define architectural choices and ownership.
3. [`project-contract.md`](project-contract.md) defines gates and working norms.
4. The audit records evidence and recommendations; it does not authorise implementation by itself.
5. `README.md` and `index.html` describe the product but are not planning sources.

Do not promote a candidate improvement into required work without recording the decision here.

## Fixed facts

- Repository: `https://github.com/GBrooks1970/portfolio`
- Published page: `https://gbrooks1970.github.io/portfolio/`
- Current implementation: one static, dependency-free `index.html` published by GitHub Pages.
- Canonical portfolio membership: `portfolio-prompts/registry.yml` in
  `https://github.com/NeoCognitus70/portfolio-prompts`.
- Registry classification: `portfolio-landing` is a support repository, not a portfolio lifecycle
  `PROJECT=` value and not an orchestration target.
- Public presentation: 15 showcase projects and two methodology entries, derived from the pinned public registry projection.
- All changes to `main`, including documentation-only changes, go through a branch and pull request.

## Priority and status model

- **P0:** public accuracy or credibility defect; complete first.
- **P1:** recurrence prevention or publication-quality control.
- **P2:** useful enhancement after the required control path exists.
- **READY:** approved and unblocked.
- **IN REVIEW:** implemented on a branch; owner merge and/or post-merge evidence is pending.
- **BLOCKED:** dependency or owner decision must be completed first.
- **PROPOSED:** unscheduled candidate; not authority to implement.
- **DONE:** acceptance criteria and completion evidence are recorded.
- **DONE WITH EXCEPTION:** the owner explicitly closed a documented evidence gap; this is not an
  unqualified pass and the exception remains visible in completion evidence.

## Current required cycle

| ID | Priority | Status | Depends on | Outcome |
|---|---|---|---|---|
| LAND-01 | P0 | DONE | — | Restore public inventory and factual accuracy |
| LAND-02 | P0 | DONE | LAND-01 | Define durable presentation ownership |
| LAND-02R | P1 | DONE | LAND-02 | Implement presentation roles in the canonical registry |
| LAND-03 | P1 | DONE | LAND-02R | Generate cards and counts from structured data |
| LAND-04 | P1 | DONE | LAND-02R, LAND-03 | Enforce registry-to-landing inventory parity in CI |
| LAND-05 | P1 | DONE | — | Add publication-quality automated gates |
| LAND-06 | P1 | DONE WITH EXCEPTION | LAND-01 | Strengthen navigation and accessibility contracts |
| LAND-07 | P2 | DONE | LAND-05, LAND-06 | Add search and social discoverability |
| LAND-08 | P2 | DONE | LAND-03, LAND-06 | Group showcases by primary capability and generate portfolio statistics |
| LAND-09A | P2 | DONE | LAND-03, LAND-05 | Publish and link a static ParaBank Serenity report |
| LAND-09B | P2 | DONE | LAND-09A | Publish and link a hand-baked Screenplay sample report |
| LAND-09C | P2 | DONE | LAND-09B | Publish and link generated calculator API documentation |
| LAND-09D | P2 | DONE | LAND-09C | Publish truthful browser-only Sudoku evidence |
| LAND-11 | P0 | DONE | — | Refresh the TradeBlotter card to the repository's current state |
| LAND-12 | P2 | DONE | — | Publish the Learning Paths document as a pinned page linked from the hero |
| LAND-13 | P1 | DONE | LAND-12 | Refresh the Learning Paths snapshot to the current edition |
| LAND-14 | P1 | DONE | LAND-13 | Publish the versioned, dual-theme Learning Paths page |
| LAND-15 | P2 | DONE | LAND-14 | Refresh the Learning Paths snapshot to version 11 |
| LAND-19 | P2 | DONE | LAND-15 | Refresh the Learning Paths snapshot to version 12 |
| LAND-20 | P2 | DONE | LAND-17 | Publish the ParaBank interactive Kanban link |
| LAND-21 | P2 | DONE | LAND-20 | Publish the Saleor interactive Kanban link |
| LAND-22 | P2 | DONE | LAND-21 | Publish the Loan Origination and Energy Supplier Kanban links |
| LAND-23 | P2 | DONE | LAND-22 | Publish the TradeBlotter Kanban link |
| LAND-24 | P2 | IN PROGRESS | LAND-23 | Publish the Sudoku Kanban link |

### LAND-01 — Restore public inventory and factual accuracy

**Priority:** P0
**Status:** DONE
**Type:** HTML, documentation and repository metadata

Add the missing ParaBank showcase and reconcile every public claim affected by the ninth showcase
project. This is an accuracy hotfix; do not wait for the future generator.

Acceptance criteria:

- [x] A **ParaBank Bank Automation** card links to the repository and default-branch CI.
- [x] The card describes the Docker-backed SUT, UI and stateful API BDD lanes, OpenAPI validation
      and REST–SOAP parity without claiming a Pages demo that does not exist.
- [x] Header, footer, README and metadata say **nine showcase projects**, not eight.
- [x] The Sudoku card states the current **48-scenario** three-stack baseline.
- [x] `portfolio-prompts` is linked from a methodology/tooling area and is not counted as a showcase
      card.
- [x] The GitHub repository homepage is set to `https://gbrooks1970.github.io/portfolio/`.
- [x] Desktop and 390px mobile checks show every card, no horizontal overflow and no console errors.
- [x] GitHub Pages deploys the merged commit successfully and the live page matches the source.

Completion evidence: implementation commit `fe30c92058317564ac2bf07a0c96e29b75701e28` merged through
[PR #5](https://github.com/GBrooks1970/portfolio/pull/5) as
`69811285eead431290d5c70f3ee3d7288206a33c`. The exact merge commit was published successfully by
[Pages run 30706419372](https://github.com/GBrooks1970/portfolio/actions/runs/30706419372).
The live URL returned HTTP 200 and its line-ending-normalised HTML exactly matched `origin/main`
(SHA-256 `CE1EA5B76D73058D0CAD75798025C11E9B838B43038DE5D8E03CC141149D21DB`). Live browser checks at
1280 × 720 (3 columns) and 390 × 844 (1 column) found 9 cards, no horizontal overflow and no console
warnings/errors. See the original
[implementation log](implementation-logs/2026-08-01_land-01_portfolio-accuracy.md) and immutable
[publication closure](implementation-logs/2026-08-01_land-01_publication-closure.md).

### LAND-02 — Define durable presentation ownership

**Priority:** P0
**Status:** DONE
**Type:** Decision and design documentation

Record a durable boundary between canonical portfolio membership and public-facing presentation
copy before building a generator.

Recommended decision:

- `portfolio-prompts/registry.yml` owns membership and an explicit presentation role such as
  `showcase`, `methodology` or `hidden`.
- This repository owns titles, public summaries, display order, tags and demo/report URLs in a
  structured manifest keyed by the registry project identifier.
- CI compares the two sources. Runtime browser code must not call the GitHub API or fetch the
  registry.

Acceptance criteria:

- [x] A versioned decision record defines membership, presentation roles and ownership of public
      copy.
- [x] The decision states how future projects become visible and how retired projects are removed.
- [x] `portfolio-prompts` is classified as methodology; all nine current non-meta projects are
      classified as showcases.
- [x] The decision preserves a static deployable artefact and avoids runtime GitHub/API coupling.
- [x] The backlog dependencies are reconciled if the chosen design differs from the recommendation.

Completion evidence: [`decision 001`](decisions/001-presentation-ownership.md) records the accepted
hybrid boundary, full current classification, lifecycle procedures and static-generation contract.
The separate registry-schema implementation is explicit as LAND-02R; LAND-03/04 dependencies are
reconciled accordingly. Decision commit `2dcb5868d6959c42112233bc987acf5acb08eef2` and evidence
commit `baa9a21607ac1034e3f9a4b57c4b234195e45902` merged through
[PR #7](https://github.com/GBrooks1970/portfolio/pull/7) as
`3f4f77f456fc372f6f1da813a807e48beafda5dd`. The exact merge commit was published successfully by
[Pages run 30710048684](https://github.com/GBrooks1970/portfolio/actions/runs/30710048684).
See the original
[implementation log](implementation-logs/2026-08-01_land-02_presentation-ownership.md).

### LAND-02R — Implement presentation roles in the canonical registry

**Priority:** P1
**Status:** DONE
**Type:** Cross-repository schema, validation and documentation (`NeoCognitus70/portfolio-prompts`)

Implement decision 001's registry-owned `presentation_role` without mixing the change into this
landing repository.

Acceptance criteria:

- [x] Every `projects:` row in `portfolio-prompts/registry.yml` declares exactly one
      `presentation_role`: `showcase`, `methodology` or `hidden`.
- [x] The nine current non-meta projects are `showcase`; `portfolio-prompts` is `methodology`.
- [x] Registry validation rejects missing and unsupported roles and proves lifecycle status and
      `orchestration_target` remain independent.
- [x] Registry field documentation and tests cover showcase, methodology and hidden cases.
- [x] `python tools/check-library.py` passes locally and on the current PR head.
- [x] Registry owner merges the PR and post-merge `main` CI is green.
- [x] This backlog records the merged registry commit for LAND-03/04 to consume.

Completion evidence: implementation commit
[`d9ea5d0`](https://github.com/NeoCognitus70/portfolio-prompts/commit/d9ea5d02886bf518aaebd33f72f9e1cdbe31d1f5)
and implementation-log/evidence commits through head `47f3c02db8d9ea508a3bed3090c4913351bab070`
merged through [portfolio-prompts PR #50](https://github.com/NeoCognitus70/portfolio-prompts/pull/50)
as `78a7a3e40c3ea614674dee106d78854471cee571`.
The local self-gate passed with 13 tests; current-head PR integrity
[run 30710503211](https://github.com/NeoCognitus70/portfolio-prompts/actions/runs/30710503211)
and post-merge `main` integrity
[run 30710731714](https://github.com/NeoCognitus70/portfolio-prompts/actions/runs/30710731714)
both passed. LAND-03/04 must consume the merged commit above, never the topic-branch commit.
See the immutable
[LAND-02 closure / LAND-02R review log](implementation-logs/2026-08-01_land-02-closure_land-02r-review.md)
and final [LAND-02R registry closure log](implementation-logs/2026-08-01_land-02r-registry-closure.md).

### LAND-03 — Generate cards and counts from structured data

**Priority:** P1
**Status:** DONE
**Type:** Code and generated HTML

Replace repeated hand-authored cards and numeric prose with a deterministic presentation manifest
and generator while retaining a static Pages output.

Acceptance criteria:

- [x] Structured project data has a documented schema and stable registry identifier per entry.
- [x] Card HTML, showcase count and methodology links are generated from that data.
- [x] Display order is explicit and deterministic.
- [x] Generated output is committed by the recorded strategy; contributors do not
      hand-edit generated regions.
- [x] Generation is byte-stable for unchanged input and has an executable `--check` mode.
- [x] All LAND-01 public content remains present after migration.
- [x] Every generated external link resolves for an unauthenticated visitor.
- [x] Owner merges the PR; the exact Pages deployment succeeds and the live output is verified.

Completion evidence: branch `codex/land-03-generated-portfolio` pins canonical registry merge
`78a7a3e40c3ea614674dee106d78854471cee571`; `python tools/generate_site.py --check` PASS;
3/3 deterministic tests PASS; desktop 1280 × 720 and mobile 390 × 844 checks found 9 showcase
cards, one methodology entry, 3/1 columns, no horizontal overflow, contained actions and no console
warnings/errors; all 24 external links and `LICENSE` resolve. Implementation commit
[`12d502d`](https://github.com/GBrooks1970/portfolio/commit/12d502db8f9dee1d4c0e34f0dec4d6e3c57357a9)
and evidence commit `6d2537423da4965fcf7dc0e67fd54d16308deee7` merged through
[PR #9](https://github.com/GBrooks1970/portfolio/pull/9) as
`b7037b3e2e2932b87eca5294594dc29f238be5d5`. Exact-merge
[Pages run 30716076304](https://github.com/GBrooks1970/portfolio/actions/runs/30716076304)
passed. The live URL returned HTTP 200 with 9 showcase cards, ParaBank and the methodology entry;
its line-ending-normalised HTML exactly matched the merge commit at SHA-256
`4C964DF58AF80166E0B94BA4B66E9D2900522F2855492CC74F08F9F7CD0B3326`. See the immutable
[implementation log](implementation-logs/2026-08-01_land-03-generated-portfolio.md) and
[publication closure](implementation-logs/2026-08-01_land-03-publication-closure.md).

### LAND-04 — Enforce registry-to-landing inventory parity

**Priority:** P1
**Status:** DONE
**Type:** CI and validation code

Make a missing or unknown public project a failing pull-request check rather than a visual-review
discovery.

Acceptance criteria:

- [x] Validation compares registry identifiers and presentation roles with the landing manifest.
- [x] It fails when a required showcase is absent, an unknown project is present or a methodology
      project is counted as a showcase.
- [x] It fails when the displayed/generated showcase count differs from the manifest.
- [x] Tests cover missing, extra, duplicate, hidden and methodology entries.
- [x] The check runs on pull requests without write permissions or repository secrets.
- [x] Registry source/ref and failure recovery are documented so the check is reproducible.

Completion evidence: implementation commit
[`70dec95`](https://github.com/GBrooks1970/portfolio/commit/70dec9554a7b2c098fb1ab67dd59396fe2c00c07)
on branch `codex/land-04-ci-parity`; `tools/check_registry_parity.py` rebuilt the lock from canonical
commit `78a7a3e40c3ea614674dee106d78854471cee571` and passed with 9 showcase / 1 methodology projects;
deterministic unit suite passed 10/10, including seven explicit LAND-04 parity cases; generator
`--check`, workflow least-privilege assertions, Markdown links and `git diff --check` passed.
Read-only pull-request
[run 30716526046](https://github.com/GBrooks1970/portfolio/actions/runs/30716526046)
passed at the exact implementation head. Owner merged [PR #10](https://github.com/GBrooks1970/portfolio/pull/10)
as `c70855af2c2ebbe287f2496c98704a8b554bad22`; exact-merge `main`
[parity run 30716866062](https://github.com/GBrooks1970/portfolio/actions/runs/30716866062) and
[Pages run 30716865649](https://github.com/GBrooks1970/portfolio/actions/runs/30716865649)
both passed. The live page returned HTTP 200, retained 9 cards and exactly matched `main` at
normalised SHA-256 `4C964DF58AF80166E0B94BA4B66E9D2900522F2855492CC74F08F9F7CD0B3326`.
See the immutable [implementation log](implementation-logs/2026-08-01_land-04-registry-parity.md)
and [merge closure](implementation-logs/2026-08-01_land-04-merge-closure.md).

### LAND-05 — Add publication-quality automated gates

**Priority:** P1
**Status:** DONE
**Type:** CI and validation code

The repository currently relies on the Pages deployment alone. Add fast pull-request checks for
the static artefact.

Acceptance criteria:

- [x] HTML structure and duplicate identifiers are validated.
- [x] Repository, demo/report and workflow URLs are checked with a documented policy for transient
      failures.
- [x] Internal links and required metadata are validated.
- [x] Automated accessibility checks cover landmark structure, names, focusability and contrast.
- [x] A local command reproduces the CI gate without requiring secrets.
- [x] Pages deployment remains a separate post-merge signal; a successful deploy is not treated as
      proof that content is correct.

Completion evidence: implementation commit
[`90a334b`](https://github.com/GBrooks1970/portfolio/commit/90a334b006a93e5703ba16cf3381af2f0569b15b)
on branch `codex/land-05-quality-gate`; complete local command passed canonical parity for 9
showcase / 1 methodology projects, 34 named controls, all 33 unique external link/resource targets,
16 light/dark contrast pairs and 20/20 deterministic tests. The first quality run found the dark
primary action at 2.96:1; the theme-specific text token raises it to 6.20:1. Read-only pull-request
[run 30717568452](https://github.com/GBrooks1970/portfolio/actions/runs/30717568452)
passed at the exact implementation head in [PR #11](https://github.com/GBrooks1970/portfolio/pull/11).
Owner merged PR #11 as `16c2cf2f6f83d84b1c50eb64fea3049a06f6b549`; exact-merge
[quality run 30719108064](https://github.com/GBrooks1970/portfolio/actions/runs/30719108064)
and [Pages run 30719107654](https://github.com/GBrooks1970/portfolio/actions/runs/30719107654)
both passed. The live page returned HTTP 200 with nine showcase cards and one methodology entry;
normalised live and `main` SHA-256 both equal
`455FDFA2EFF6B1F41AA01225FB1C4238D69CDE6E23019D75F4B240ED5D049F94`. See
[decision 002](decisions/002-publication-quality-gate.md), the immutable
[implementation log](implementation-logs/2026-08-01_land-05-publication-quality-gate.md) and
[merge closure](implementation-logs/2026-08-01_land-05-merge-closure.md).

Platform observation: exact-merge Pages run 30716076304 passed but reported that GitHub's generated
Pages workflow still invokes Node 20-based `actions/checkout@v4` and `actions/upload-artifact@v4`
under a forced Node 24 runtime. LAND-05 must use current Node 24 action releases for any
repository-owned workflow; the GitHub-managed Pages warning remains an external platform signal.

### LAND-06 — Strengthen navigation and accessibility contracts

**Priority:** P1
**Status:** DONE WITH EXCEPTION — owner accepted documented 390px/keyboard evidence gaps
**Type:** HTML and CSS

Acceptance criteria:

- [x] A skip link targets the project collection.
- [x] The project collection has a visible heading and coherent heading hierarchy.
- [x] Every CI badge/link has a project-specific accessible name.
- [x] Keyboard focus has an explicit, high-contrast `:focus-visible` treatment.
- [x] Primary actions provide comfortable touch targets, aiming for 44px while retaining responsive
      wrapping.
- [x] Light and dark colour schemes pass the chosen automated contrast checks — pre-delivered by
      LAND-05's 16-pair gate and dark primary-button token correction.
- [x] 390px and desktop layouts have no horizontal overflow or obscured actions — closed by owner
      acceptance of LAND-03's verified 390px baseline plus unchanged horizontal geometry; no fresh
      390px render was obtained in LAND-06.

Completion evidence: implementation commit
[`c26dcf2`](https://github.com/GBrooks1970/portfolio/commit/c26dcf2794459c904d1fdf05feb778bcdd2dd89c)
on branch `codex/land-06-accessibility`; complete local gate passed with 35 named controls, two
internal references, 33 external targets, 20 light/dark text/focus pairs and 25/25 tests.
At 1280 × 720 dark mode, browser inspection found nine cards, three columns, no horizontal/action
overflow, no console errors, nine project-specific CI name pairs and a 44.996px minimum action
height. First keyboard focus exposed the skip link with its visible ring; activating it moved focus
to labelled `main#projects`. Exact-head pull-request
[run 30719723900](https://github.com/GBrooks1970/portfolio/actions/runs/30719723900)
passed in [draft PR #12](https://github.com/GBrooks1970/portfolio/pull/12).

The available browser could not expose a 390px viewport and its security policy rejected an
embedded preview; direct keyboard activation dispatch also remained unreliable. After these gaps
were reported, the owner explicitly instructed merge. PR #12 merged as
`628b58c8cae8423d4c2d13fb6d3da66343a003a4`; exact-merge
[quality run 30720104041](https://github.com/GBrooks1970/portfolio/actions/runs/30720104041)
and [Pages run 30720103723](https://github.com/GBrooks1970/portfolio/actions/runs/30720103723)
both passed. The live page returned HTTP 200 with all LAND-06 structural markers and exactly
matched `main` at normalised SHA-256
`19D40D49BEF3FAFC9586D013015199D2196CE7689124BE873968A371ABDADC8F`.

LAND-06 is therefore DONE WITH EXCEPTION. The 390px conclusion uses LAND-03's verified one-column
390px result plus the fact that LAND-06 did not widen the grid, cards, wrapper or action padding;
this is an accepted inference, not a fresh viewport pass. See the immutable
[implementation log](implementation-logs/2026-08-01_land-06-navigation-accessibility.md) and
[merge closure](implementation-logs/2026-08-01_land-06-merge-closure.md).

### LAND-07 — Search and social discoverability

**Priority:** P2
**Status:** DONE
**Type:** Generated HTML metadata, static assets, validation and repository settings

Give the portfolio one consistent, evidence-backed identity for search engines, link previews,
browsers and its GitHub repository. Preserve the static, dependency-free visitor experience: this
item must not add analytics, cookies, client-side API calls or runtime service dependencies.

Accepted design:

- Add a versioned `data/site.json` as the landing repository's single source for the canonical URL,
  site title, public description, author identity and social-image metadata. Keep site identity
  separate from project presentation data.
- Generate an absolute HTTPS canonical URL, Open Graph metadata and minimal Twitter/X compatibility
  metadata from that source.
- Describe the visible site with a JSON-LD `WebSite` and `Person` graph. Do not claim `ProfilePage`
  while the page is primarily a project catalogue, and do not add employers, qualifications,
  locations or other identity claims that are absent from visible, verified content.
- Use an evergreen, solid-background design without a project count. Export a 1200 × 630 webpage
  preview and a separate 1280 × 640 GitHub repository preview from the same visual design.
- Publish a concise sitemap and robots policy for the one canonical public page.

Acceptance criteria:

- [x] `data/site.json` has a documented, validated schema and is the authoritative source for site
      identity metadata used by generated output.
- [x] Generated HTML contains exactly one HTTPS canonical link, and its URL agrees with `og:url`,
      the JSON-LD website URL, sitemap and configured public homepage.
- [x] Open Graph includes `og:type=website`, title, description, URL, site name, `en_GB` locale and
      an absolute image URL with MIME type, actual dimensions and meaningful alternative text.
- [x] Minimal Twitter/X compatibility metadata uses a large-image card and agrees with the Open
      Graph title, description, image and image alternative text.
- [x] Valid JSON-LD links a `WebSite` to a `Person` whose name, role, URL and `sameAs` values are
      supported by visible portfolio content; automated validation rejects malformed or drifting
      data.
- [x] A simple branded SVG favicon, 32 × 32 PNG fallback and Apple touch icon are committed,
      generated into the document head and validated as resolvable internal assets.
- [x] `assets/portfolio-social-preview-1200x630.png` and
      `assets/github-social-preview-1280x640.png` exist at their declared dimensions, remain legible
      at preview size and contain no dynamic project count or stale CI evidence.
- [x] `sitemap.xml` contains the canonical page without a fabricated freshness date; `robots.txt`
      allows public crawling and points to the sitemap.
- [x] The deterministic generator and publication-quality gate cover missing or duplicate
      canonicals, URL disagreement, required preview fields, asset existence and dimensions,
      malformed structured data, icons, sitemap and robots policy. Before merge, absolute URLs
      under the canonical site map back to local assets instead of requiring the asset to exist on
      the current public `main` deployment.
- [x] The GitHub repository description is reconciled to “Static portfolio of test-automation
      projects spanning UI, API, mobile web, WebSocket and multi-stack parity.”; the homepage stays
      `https://gbrooks1970.github.io/portfolio/`; discoverability topics include
      `test-automation`, `quality-engineering`, `portfolio`, `playwright`, `serenity-js`, `bdd` and
      `github-pages`; and the dedicated GitHub social-preview image is uploaded and verified.
- [x] The documented local gate and current-head pull-request CI pass. After owner merge, exact-merge
      quality and Pages runs pass, the live HTML matches `main`, and canonical, favicon, sitemap and
      social-image URLs return successfully.

Implementation evidence: commit `00f827a2cbdaf81241f8ab1029000e9acdc141cc` on branch
`codex/land-07-implementation`; byte-stable HTML/sitemap/robots check PASS; complete local gate PASS
for 9 showcase / 1 methodology projects, 35 named controls, 5 internal references, 34 external URLs,
20 contrast pairs and 36/36 tests. Repository description, homepage and seven topics match
`data/site.json`; the 1280 × 640 repository preview was uploaded and visually verified in GitHub
settings. See the immutable
[implementation log](implementation-logs/2026-08-02_land-07-discoverability.md). That implementation
was reviewed in [PR #15](https://github.com/GBrooks1970/portfolio/pull/15); closure evidence follows.

Completion evidence: [PR #15](https://github.com/GBrooks1970/portfolio/pull/15) merged as
`6c71e00f7ba98572945e2acb664b45a9c5fe9945`. Exact-merge
[Portfolio quality run 30734100251](https://github.com/GBrooks1970/portfolio/actions/runs/30734100251)
and [Pages run 30734099813](https://github.com/GBrooks1970/portfolio/actions/runs/30734099813)
both passed. The public HTML and six referenced supporting outputs returned HTTP 200; deployed HTML,
social PNG, PNG icons, sitemap and robots exactly matched `main`, while the SVG exactly matched the
commit-pinned raw blob after excluding Windows working-tree line-ending conversion. Live metadata
contained exactly one canonical, matching Open Graph URL/image, one `Person`, one `WebSite` and no
`ProfilePage`. Repository description, homepage, seven topics and the uploaded repository preview
remain reconciled. See the immutable
[merge closure](implementation-logs/2026-08-02_land-07-merge-closure.md).

### LAND-08 — Information architecture and portfolio narrative

**Priority:** P2
**Status:** DONE
**Type:** Presentation data, generated HTML, CSS, validation and documentation
**Origin:** Promoted from LAND-C02 by owner decision on 2026-08-02

Make the nine-showcase catalogue easier to understand by grouping every showcase under one primary
capability and presenting a small set of generated portfolio statistics. Preserve a static,
dependency-free page: nine cards do not justify client-side filters, search controls, analytics or
runtime API calls.

Accepted design:

- The landing repository owns group labels, descriptions, display order and project-to-group
  assignments because these are public presentation choices, not canonical registry facts.
- Advance the presentation manifest to a validated schema that defines ordered capability groups
  and assigns exactly one group key to every showcase project. Methodology/tooling entries remain
  outside the showcase taxonomy.
- Use these four primary groups and assignments:
  - **Web UI and end-to-end:** Magento Checkout Automation, OrangeHRM PIM Automation and ParaBank
    Bank Automation. ParaBank's tags and copy continue to expose its API scope.
  - **APIs, BDD and real-time protocols:** Bitfinex WebSocket Screenplay and Calculator Screenplay
    BDD.
  - **Multi-stack and framework design:** Hand-Baked Screenplay Pattern and Sudoku Multi-Stack
    Parity POC.
  - **Mobile and shipped products:** Markdown Renderer and Mobile Forex Automation.
- Generate a concise summary from structured data: showcase-project count, capability-group count
  and public demo/report count. Each statistic must state what it counts and must not imply live CI
  health, project freshness or evidence that the source data does not support.
- Keep the existing project cards and their primary actions. Group headings and short descriptions
  provide the narrative; do not duplicate a card across groups to represent secondary capabilities.
- Use semantic nested sections with an accessible heading hierarchy: the showcase area remains an
  `h2`, capability groups use `h3`, and card titles move to `h4`. Methodology/tooling remains a
  separate `h2` section.

Acceptance criteria:

- [x] The presentation source defines four ordered capability groups with stable keys, en-GB labels
      and concise descriptions, and assigns each of the nine showcase projects to exactly one group.
- [x] Generated output renders all four non-empty groups in the accepted order and every showcase
      card exactly once; methodology/tooling is not counted or grouped as a showcase.
- [x] Within each group, existing landing-owned project order remains deterministic and no project
      identifier, public copy, evidence action or canonical registry role drifts unintentionally.
- [x] A compact statistics summary derives the showcase count, group count and number of non-null
      public demo/report actions from structured source data; no duplicate numeric source is added to
      the template or generated HTML.
- [x] Group and card markup follows the accepted heading hierarchy, exposes programmatic section
      names, preserves the skip-link target and gives assistive technology an understandable reading
      order.
- [x] Layout and card actions remain usable at desktop and 390px widths with no horizontal overflow,
      clipped content, obscured focus or console errors; all changed interactive paths work by
      keyboard.
- [x] The generator and automated gates reject unknown or duplicate group keys, missing assignments,
      empty groups, duplicate/missing showcase cards, unstable ordering and statistics that disagree
      with their source data.
- [x] Generator, parity and site-quality tests cover the new schema, taxonomy, rendered structure,
      statistics and failure cases while retaining all LAND-03 through LAND-07 controls.
- [x] README and data-contract documentation explain presentation ownership, the grouping model and
      how statistics are calculated without presenting the taxonomy as a canonical registry field.
- [x] The complete local quality gate and current-head pull-request CI pass. After owner merge, the
      exact-merge quality and Pages runs pass and the live page matches the committed generated
      output.

Implementation evidence: commit `9e79ee645e99773ae2f7f8f8f9f947fb208ab911` on branch
`codex/land-08-implementation`; byte-stable generation and the complete local gate pass for 9
showcases, 1 methodology entry, 35 named controls, 5 internal references, 34 external URLs, 20
contrast pairs and 43/43 tests. Desktop rendering preserves the accepted 3/2/2/2 grouping with no
overflow. At a 390px override, all cards and 22 actions remain in-bounds, action targets remain at
least 44px high, keyboard focus is visible and the console is clean. See the immutable
[implementation log](implementation-logs/2026-08-02_land-08-information-architecture.md).

Completion evidence: [PR #18](https://github.com/GBrooks1970/portfolio/pull/18) merged as
`728182e41cab2c062b270a228508fde4446bc7be`. Exact-merge
[Portfolio quality run 30747708908](https://github.com/GBrooks1970/portfolio/actions/runs/30747708908)
and [Pages run 30747708632](https://github.com/GBrooks1970/portfolio/actions/runs/30747708632)
both passed. The public HTML returned HTTP 200, was 23,218 bytes and exactly matched `main` at
SHA-256 `B76F032FD98408CD58C9E23B594039799FD1AEB877AFB36E2D66E48F6DC1CD3C`.
It contained 9 showcase cards, 4 capability groups, 9 card `h4`s, the generated 9/4/4 summary and
one methodology entry. Published desktop and 390px checks found no document, card, block or action
overflow; all 22 actions remained at least 44px high and the console was clean. See the immutable
[merge closure](implementation-logs/2026-08-02_land-08-merge-closure.md).

Out of scope:

- client-side filtering, free-text search, sorting controls or browser-side GitHub API calls;
- new demos, report snapshots or documentation hosted by showcase repositories (LAND-C03);
- generated freshness or CI-health summaries (LAND-C04); and
- changes to registry membership or `presentation_role` values.

### LAND-09 — Expand public evidence through staged, repository-owned artefacts

**Priority:** P2
**Status:** DONE — all four slices LAND-09A–09D are complete; the LAND-09 programme is closed
**Type:** Cross-repository planning, static publication, landing integration and validation
**Origin:** Promoted from LAND-C03 by owner decision on 2026-08-02

Turn four existing project capabilities into useful, unauthenticated public evidence without
turning the landing repository into their build system. Delivery is deliberately serial: complete
ParaBank first, then the hand-baked reporter, calculator documentation and Sudoku evidence. This
keeps each change reviewable and prevents one landing item from being treated as authority to edit
four project repositories at once.

Accepted cross-repository delivery contract:

1. Add and merge a planning-only item in the target project's authoritative backlog or worklist.
   This landing backlog does not by itself authorise implementation in another repository.
2. Implement, validate and publish the artefact from the target repository through its own branch
   and pull request. The target repository owns source truth, generation, tests, dependencies,
   security, workflow and Pages configuration.
3. Observe the exact target merge commit's required CI and Pages deployment, then verify the public
   URL as an unauthenticated visitor. Do not add a landing link to a proposed or branch-only URL.
4. In a separate landing pull request, add the verified URL to structured presentation data,
   regenerate committed output and pass the complete portfolio quality gate.
5. Record target and landing merge/deployment evidence before closing the slice. Promote the next
   blocked slice to READY only after the current slice is closed.

Common acceptance criteria for every slice:

- [ ] The target repository's authoritative backlog records the approved scope before code,
      workflow or Pages changes begin.
- [ ] The published output is deterministic or reproducibly derived from a documented source and
      represents the latest successfully published default-branch evidence, not live CI health.
- [ ] The artefact is static, HTTPS, usable without authentication, free of credentials and visitor-
      side GitHub API calls, and contains no dependency on a running SUT or project backend.
- [ ] Publication uses least-privilege GitHub Actions permissions and occurs only after the target
      artefact's content checks pass; a failed test run must not replace the last good public output.
- [ ] The public URL returns HTTP 200 and its internal assets, navigation and core content work in a
      fresh unauthenticated browser session at desktop and 390px widths.
- [ ] Public copy labels snapshots, illustrative samples and stack-specific demonstrations
      truthfully and does not present them as current CI, whole-portfolio parity or production
      services.
- [ ] The landing manifest uses `report` for reports and `demo` only for interactive browser
      content. Before calculator integration, add and document a typed `documentation` action
      instead of disguising API documentation as a demo or report.
- [ ] Landing generation, action semantics, accessible names, evidence statistics and link checks
      remain derived and tested; only a genuinely interactive demo receives a play-style cue.
- [ ] Target and landing implementation logs record what was published, the source/ref used, known
      limitations, validation commands, pull requests, exact merge commits and Pages runs.

#### LAND-09A — ParaBank static Serenity report

**Status:** DONE
**Target repository:** `GBrooks1970/parabank-bank-automation`

ParaBank is first because its full verification already generates `target/site/serenity`, verifies
that the report contains the executed scenarios and uploads it as the `serenity-report` CI
artefact. Publish that verified static report; never publish the Docker-backed ParaBank SUT.

Slice-specific acceptance criteria:

- [x] A planning-only ParaBank pull request promotes a bounded Pages-publication item from the
      repository's currently unscheduled GitHub Pages candidate. **ParaBank PR #26 (planning,
      PB-EVID-01) merged as `6e79db0`.**
- [x] A target implementation pull request deploys the same non-trivial Serenity output accepted by
      the report-content gate after a successful full `main` verification; the deploy cannot race,
      bypass or publish a failed run. **ParaBank PR #27 merged as `d9aba95`; the `check:pages` gate
      runs after `npm run verify` and the deploy job is `push`-on-`main` only.**
- [x] The report's entry page and required relative assets work from the repository's Pages base
      path, and the published page identifies the source repository and tested default-branch ref.
      **`https://gbrooks1970.github.io/parabank-bank-automation/` and `/serenity/index.html` return
      HTTP 200; `evidence.json` names the repository and `sourceRef`.**
- [x] Public wording describes a snapshot from the latest successful publication and does not imply
      that the ParaBank container, REST service or SOAP service is hosted on Pages. **The landing
      action is labelled "Serenity report" (snapshot semantics); the evidence page states the
      Docker SUT/APIs are not hosted.**
- [x] After target publication is verified, a separate landing pull request adds the ParaBank
      `report` action, renders report semantics without a demo/play cue and updates the generated
      public-evidence count. **Landing PR #21 merged as `9b4be69`: `report` action added, no
      demo/play cue, generated public-evidence count 4 → 5.**
- [x] Exact target and landing merge CI/Pages evidence and the verified public URL are recorded
      before LAND-09A is marked DONE and LAND-09B becomes READY. **See Completion evidence below.**

Completion evidence: landing PR [#21](https://github.com/GBrooks1970/portfolio/pull/21) merged as
`9b4be69`; exact-merge [Portfolio quality run 30840610612](https://github.com/GBrooks1970/portfolio/actions/runs/30840610612)
and [Pages deployment 30840601153](https://github.com/GBrooks1970/portfolio/actions/runs/30840601153)
both succeeded. The live portfolio page returned HTTP 200 with `data-public-evidence-count="5"`, the
"Public demos and reports" statistic at 5 and the ParaBank card's "Serenity report" action linking
the verified target URL; no console errors on render. Target side: ParaBank PR #27 merged as
`d9aba95`, post-merge `main` CI [run 30755372150](https://github.com/GBrooks1970/parabank-bank-automation/actions/runs/30755372150)
green with Pages deploy; `https://gbrooks1970.github.io/parabank-bank-automation/`,
`/serenity/index.html` and `/evidence.json` all HTTP 200 with `sourceRef` = the merged commit.
See the immutable [implementation log](implementation-logs/2026-08-03_land-09a-parabank-report.md).
LAND-09B is now READY.

#### LAND-09B — Hand-baked Screenplay sample report

**Status:** DONE
**Target repository:** `NeoCognitus70/hand-baked-screenplay-pattern`
(corrected from `GBrooks1970/...`; the repository is owned by `NeoCognitus70`, so its Pages base is
`https://neocognitus70.github.io/hand-baked-screenplay-pattern/`.)

Publish a maintained illustrative output from the existing dependency-free HTML reporter. The
project already writes one self-contained `report/index.html` with inline CSS and JavaScript; the
public sample must demonstrate that capability without being misrepresented as Serenity/JS output
or as a current project test result.

Slice-specific acceptance criteria:

- [x] A planning-only target pull request defines a deterministic sample generation path and the
      sample data needed to demonstrate meaningful pass/fail reporting without making CI fail.
      **Hand-baked HBSP-27 planning [PR #42](https://github.com/NeoCognitus70/hand-baked-screenplay-pattern/pull/42) merged as `be03329`.**
- [x] The target implementation produces one self-contained HTML document with no external assets
      or runtime network requests, and automated checks prove meaningful scene/activity content and
      byte-stable output for unchanged input. **HBSP-27 impl [PR #43](https://github.com/NeoCognitus70/hand-baked-screenplay-pattern/pull/43)
      merged as `ae33a66`: `renderSampleReport()` (injected monotonic clock → byte-stable), gated by
      `spec/sample-report.spec.ts` in `npm run verify`.**
- [x] The page prominently identifies itself as an illustrative hand-baked reporter sample, states
      that it is independent of Serenity/JS and does not imply current CI status. **The banner reads
      "Illustrative sample — not a live test run … independent of Serenity/JS".**
- [x] Target Pages publishes only after the library, reporter and sample checks pass on `main`.
      **`pages.yml` runs `npm run verify` before generating/deploying, `push`-to-`main` only, with
      deploy-only Pages permissions; [Pages run 30863382627](https://github.com/NeoCognitus70/hand-baked-screenplay-pattern/actions/runs/30863382627) green.**
- [x] A separate landing pull request adds a truthful `report` action and retains the generated
      evidence count, action semantics, accessibility and external-link gates. **Landing PR #23
      merged as `d94787b`: "Sample report" action added, public-evidence count 5 → 6, full quality
      gate green.**
- [x] Exact target and landing merge CI/Pages evidence and the verified public URL are recorded
      before LAND-09B is marked DONE and LAND-09C becomes READY. **See Completion evidence below.**

Completion evidence: landing PR [#23](https://github.com/GBrooks1970/portfolio/pull/23) merged as
`d94787b`; exact-merge [Portfolio quality run 30863597028](https://github.com/GBrooks1970/portfolio/actions/runs/30863597028)
and [Pages deployment 30863596646](https://github.com/GBrooks1970/portfolio/actions/runs/30863596646)
both succeeded. The live portfolio page returned HTTP 200 with `data-public-evidence-count="6"`, the
"Public demos and reports" statistic at 6 and the Hand-Baked Screenplay Pattern card's "Sample
report" action linking the verified target URL. Target side: hand-baked HBSP-27 PRs #42 (`be03329`)
and #43 (`ae33a66`), Pages [run 30863382627](https://github.com/NeoCognitus70/hand-baked-screenplay-pattern/actions/runs/30863382627)
green; `https://neocognitus70.github.io/hand-baked-screenplay-pattern/` returns HTTP 200, self-
contained, banner + three scenes (2 pass / 1 fail), no console errors. See the immutable
[implementation log](implementation-logs/2026-08-03_land-09b-hand-baked-report.md). LAND-09C is now READY.

#### LAND-09C — Calculator generated API documentation

**Status:** DONE
**Target repository:** `NeoCognitus70/calculator-screenplay-bdd`

Publish static API documentation derived from the calculator's authoritative
`src/openApiDocument.ts`. The public page is documentation for the contract; it is not a hosted
calculator API and must not introduce a second hand-maintained OpenAPI source.

Slice-specific acceptance criteria:

- [x] A planning-only target pull request records the static rendering approach, accessibility and
      browser-support expectations, dependency/licence treatment and drift-prevention strategy.
      **Calculator CAL-21 planning [PR #30](https://github.com/NeoCognitus70/calculator-screenplay-bdd/pull/30) merged as `faee931`.**
- [x] The target implementation deterministically emits a validated OpenAPI document and a usable
      static reference from `src/openApiDocument.ts`; endpoint, schema and example checks fail if
      generated documentation drifts from the served `/openapi.json` contract. **CAL-21 impl
      [PR #31](https://github.com/NeoCognitus70/calculator-screenplay-bdd/pull/31) merged as `cd74df0`:
      pure `renderApiReference()` + emitted `openapi.json`; `check-api-docs` (in `npm run verify`)
      fails on any missing path/operation/response/schema/property, non-deep-equal `openapi.json`, or
      non-determinism.**
- [x] The static output exposes the raw generated OpenAPI document, works from the Pages base path
      and neither calls nor claims to host `/health` or `/api/calculations`. **The page links its
      relative `openapi.json`, states it is a static reference and not a running service, and the
      check fails on any `fetch`/XHR/WebSocket.**
- [x] Any renderer assets are committed or reproducibly bundled under a compatible recorded licence;
      the visitor experience does not depend on an unpinned third-party CDN. **The renderer is
      dependency-free and in-repo (inline CSS only); the check fails on any external asset ref — no
      third-party renderer or CDN is used.**
- [x] Before landing integration, the presentation schema, generator and quality gate gain a typed
      optional `documentation` action with truthful styling and accessible naming. The calculator
      card then links the verified public reference through that action. **Landing PR #25 added the
      `documentation` action type (evidence count + validation + gate), made the play cue demo-only
      (fixing report buttons), and linked the calculator "API reference".**
- [x] Exact target and landing merge CI/Pages evidence and the verified public URL are recorded
      before LAND-09C is marked DONE and LAND-09D becomes READY. **See Completion evidence below.**

Completion evidence: landing PR [#25](https://github.com/GBrooks1970/portfolio/pull/25) merged as
`a4f991c`; exact-merge [Portfolio quality run 30885016294](https://github.com/GBrooks1970/portfolio/actions/runs/30885016294)
and [Pages deployment 30885015716](https://github.com/GBrooks1970/portfolio/actions/runs/30885015716)
both succeeded. The live portfolio page returned HTTP 200 with `data-public-evidence-count="7"`, the
"Public demos, reports and docs" statistic at 7 and the Calculator card's "API reference"
`documentation` action linking the verified target URL; browser-verified computed cues are
demo → "▶", documentation → "📄", report → none. Target side: calculator CAL-21 PRs #30 (`faee931`)
and #31 (`cd74df0`), Pages [run 30884443647](https://github.com/NeoCognitus70/calculator-screenplay-bdd/actions/runs/30884443647)
green; `https://neocognitus70.github.io/calculator-screenplay-bdd/` and its `openapi.json` both return
HTTP 200. See the immutable [implementation log](implementation-logs/2026-08-04_land-09c-calculator-docs.md).
LAND-09D is now READY.

#### LAND-09D — Sudoku browser-only evidence

**Status:** DONE — this also completes the LAND-09 programme
**Target repository:** `GBrooks1970/gb.automation.smoketests.sudoku.poc`

Publish a small TypeScript-stack visualisation backed by precomputed, versioned solve payloads. The
current DEMOAPP001 browser UI fetches `/api/puzzles` and `/api/visualise/{name}`, so it cannot be
copied to static hosting unchanged. This item is evidence publishing, not authority to absorb the
40–80 hour interactive tutor (`BACKLOG-015`) or to claim UI/API parity in the Python and C# stacks.

Slice-specific acceptance criteria:

- [x] A planning-only target pull request reconciles this narrow evidence surface with open
      `BACKLOG-014`, `BACKLOG-015` and `BACKLOG-016`, records a decision boundary and keeps the tutor,
      advanced-technique and puzzle-generator outcomes separately scoped. **Sudoku BACKLOG-071 +
      **DR-040** ([PR #52](https://github.com/GBrooks1970/gb.automation.smoketests.sudoku.poc/pull/52),
      merged `619016f`) record the boundary: a single-Stack evidence surface that does not absorb
      BACKLOG-014/015/016 or claim parity.**
- [x] Before full implementation, a viability gate proves that the viewer can load at least one
      meaningful precomputed solve payload from relative static assets on the Pages base path with
      no API or server process. If the gate fails, stop and return the evidence to owner decision.
      **Viability gate PASSED 2026-08-04 (recorded in DR-040): payloads precomputed offline via
      `SolveStepTracker`; the viewer rendered grid + full playback from static files, no server.**
- [x] The implementation reuses maintained grid/player/presentation behaviour where practical,
      validates fixture provenance and schema, and prevents fixture drift from the TypeScript
      solver's current visualisation contract. **Impl [PR #53](https://github.com/GBrooks1970/gb.automation.smoketests.sudoku.poc/pull/53)
      (merged `4e504b3`): `build-pages` reuses `grid.js`/`player.js` verbatim and precomputes payloads
      via the maintained solve/visualise logic; `check-pages` fails on non-determinism, malformed
      payloads or drift.**
- [x] The page labels itself as a browser-only DEMOAPP001 TypeScript visualisation, not an
      interactive tutor, hosted solver, live API or three-stack parity demonstration. **A prominent
      provenance banner states exactly this; `check-pages` fails without it.**
- [x] Accessibility, keyboard playback, error handling, desktop/390px layout and a clean browser
      console are covered by automated and rendered checks before target Pages publication.
      **`check-pages` enforces self-containment; the live viewer was browser-verified (5 puzzles,
      "✓ SOLVED", full step playback filling all 81 cells, no console errors).**
- [x] A separate landing pull request adds the verified URL as a `demo` action and retains all
      generator, evidence-count, accessibility and external-link gates. **Landing PR #27 merged as
      `19a8797`: `demo` action added (interactive viewer → play cue), evidence count 7 → 8, full
      quality gate green.**
- [x] Exact target and landing merge CI/Pages evidence and the verified public URL are recorded
      before LAND-09D and the LAND-09 programme are marked DONE. **See Completion evidence below.**

Completion evidence: landing PR [#27](https://github.com/GBrooks1970/portfolio/pull/27) merged as
`19a8797`; exact-merge [Portfolio quality run 30927279911](https://github.com/GBrooks1970/portfolio/actions/runs/30927279911)
and [Pages deployment 30927332426](https://github.com/GBrooks1970/portfolio/actions/runs/30927332426)
both succeeded. The live portfolio page returned HTTP 200 with `data-public-evidence-count="8"`, the
"Public demos, reports and docs" statistic at 8 and the Sudoku card's "Solver visualisation" demo
action. Target side: sudoku BACKLOG-071 PRs #52 (`619016f`) and #53 (`4e504b3`), Pages
[run 30926946232](https://github.com/GBrooks1970/gb.automation.smoketests.sudoku.poc/actions/runs/30926946232)
green; `https://gbrooks1970.github.io/gb.automation.smoketests.sudoku.poc/` returns HTTP 200 and the
live viewer was verified on the real base path (banner, 5 puzzles, SOLVED, full playback, no console
errors). See the immutable [implementation log](implementation-logs/2026-08-04_land-09d-sudoku-evidence.md).

**🏁 The LAND-09 public-evidence programme is COMPLETE — all four slices (09A–09D) DONE.**

### LAND-11 — Refresh the TradeBlotter card to the repository's current state

**Priority:** P0
**Status:** DONE
**Type:** Presentation data and generated HTML
**Authority:** Owner approved recording this item and its implementation log on 2026-10-06, after the
change was prepared on a branch. The owner asked for the card to be brought into line with the
repository.

The `tradeblotter-wpf-screenplay` card said driver abstraction, Screenplay BDD and a multi-driver
comparison were planned, and linked its Phase 0 implementation record. The repository's own backlog
(v12, 2026-09-28) and changelog record TB-01 to TB-08A complete: a vendor-neutral driver contract with
FlaUI.UIA3 and WinAppDriver adapters, a C# Screenplay core, Reqnroll scenarios and a Windows-hosted CI
gate. TB-08B (native Ranorex adapter and three-driver comparison) is open and blocked on a licensed
SDK, and the project is parked by owner decision of 2026-09-21. The card understated delivered work.

Scope: `data/presentation.json` summary and documentation link for this one project, and the
regenerated `index.html`. Non-goals: group, order, tags, title, discipline and every other project.
The registry `notes` field for this project is owned by `portfolio-prompts` and is changed separately;
`data/registry-lock.json` records only project ID, slug and role, so the two changes do not depend on
each other.

Acceptance criteria:

- [x] The card summary states only what the repository's backlog and changelog record, including the
      parked state and the blocked TB-08B.
- [x] The documentation link resolves to a file that exists on the repository's default branch
      (`docs/windows-ci.md`; the raw file returned HTTP 200).
- [x] `index.html` is regenerated from `data/presentation.json`; `sitemap.xml` and `robots.txt` are
      unchanged; `python tools/generate_site.py --check` passes.
- [x] `python tools/verify_portfolio.py --registry-repository ../portfolio-prompts --skip-external`
      passes with the same counts as before the change (15 showcase, 2 methodology, 53 tests, 3 skipped).
- [x] The external-URL check (61 URLs) passes in CI. It could not run in the authoring environment,
      where every `github.com` page returned HTTP 403; CI run 37506774664 on the merge commit passed
      with no `--skip-external`.
- [x] The owner merges [PR #56](https://github.com/GBrooks1970/portfolio/pull/56) (squash, `d85a358`,
      2026-10-06T17:51:23Z).
- [x] GitHub Pages deploys the exact merge commit successfully (run 37506772130, success).
- [x] The live page returns the new summary and link, and its HTML matches `origin/main` (SHA-256
      `c1be7d4ca3cdcd9ea08989e8bbaf3593c637c6d7a6a898a1b0067d5ba1dcd18b`, line-ending normalised).

Implementation evidence: commit `89bb979` on branch `claude/busy-carson-puuex6`, based on `46209ad`;
opened for review as [PR #56](https://github.com/GBrooks1970/portfolio/pull/56) on 2026-10-06.
See the [implementation log](implementation-logs/2026-10-06_land-11_tradeblotter-card-refresh.md).
Related, not blocking: the matching `portfolio-prompts` registry notes change is commit `16dc225` on
branch `claude/busy-carson-puuex6` of `NeoCognitus70/portfolio-prompts`, merged as
[PR #112](https://github.com/NeoCognitus70/portfolio-prompts/pull/112) (`6a61b89`,
2026-10-06T17:52:01Z).

Completion evidence: [PR #56](https://github.com/GBrooks1970/portfolio/pull/56) squash-merged as
`d85a3586c3610622af325267b49278e574320763` at 2026-10-06T17:51:23Z. Exact-merge
[quality](https://github.com/GBrooks1970/portfolio/actions/runs/37506774664) and
[Pages](https://github.com/GBrooks1970/portfolio/actions/runs/37506772130) runs passed. The live page
returned HTTP 200 and its HTML matches the merged `index.html`, with the new summary and link present.
See the [publication closure](implementation-logs/2026-10-06_land-11_publication-closure.md).

### LAND-12 — Publish the Learning Paths document as a pinned page linked from the hero

**Priority:** P2
**Status:** DONE
**Type:** New generated page, hero link and gate
**Authority:** Owner asked on 2026-10-07 for Learning Paths to be added to the landing page, and chose the
pinned-copy option when told the source repository is private.

`GBrooks1970/test-automation-portfolio` holds `portfolio-docs/PORTFOLIO_LEARNING_PATHS.md`: five ordered
routes through the portfolio's tools, with captured results from a validation run. That repository is
private and has no Pages site (GitHub reported `private: true`, `has_pages: false`), so a link to it would
return 404 to every visitor and fail the external-URL gate. Under OD-LAND-10 the landing repository owns
link semantics and presentation only, so the page here is a pinned snapshot, not a second source of truth.

Scope: `data/learning-paths.json` (the snapshot: source path, source commit, the HTML the source's Markdown
generates, and its stylesheet), `tools/generate_learning_paths.py`, the generated `learning-paths.html`, one
hero link in `index.template.html` and the regenerated `index.html`, a drift check in
`tools/verify_portfolio.py`, tests, and the two counts in `tools/tests/test_site_quality.py` that a new
link changes. Non-goals: cards, groups, registry, the sitemap, and any change to the source repository.

Acceptance criteria:

- [x] The page renders from the snapshot, wraps each table in a scrollable region, links back to the
      landing page and states its source, commit and that it must not be edited by hand.
- [x] Links to private documents (the Tool Atlas and the outline) become plain text, and any link form the
      generator does not recognise fails the build.
- [x] `learning-paths.html` is checked for drift by `tools/verify_portfolio.py` (the reviews.html pattern).
- [x] `python3 tools/verify_portfolio.py --registry-repository ../portfolio-prompts --skip-external` passes
      with 15 showcase, 2 methodology, 66 named controls, 7 internal references, 61 external URLs.
- [x] `python3 tools/generate_site.py --check` passes; `sitemap.xml` and `robots.txt` are unchanged.
- [x] No horizontal page overflow at 375 px or 1280 px in Chromium.
- [x] The external-URL check passes in CI.
- [x] The owner merges [PR #58](https://github.com/GBrooks1970/portfolio/pull/58) (squash, `6e9907b`,
      2026-10-07T13:06:00Z).
- [x] GitHub Pages deploys the exact merge commit (run 37625885376, success), and the live page and
      `learning-paths.html` return HTTP 200; both match `origin/main` after line-ending normalisation.

Known limit: the snapshot is not checked against its source, because CI cannot read a private repository.
A new edition of the document needs a deliberate refresh of `data/learning-paths.json`. Refresh procedure: [`learning-paths-refresh.md`](learning-paths-refresh.md).

Implementation evidence: commit `a9c90a4` on branch `claude/land-12-learning-paths`, based on `6b6f252`. See the
[implementation log](implementation-logs/2026-10-07_land-12_learning-paths-page.md).

Completion evidence: [PR #58](https://github.com/GBrooks1970/portfolio/pull/58) squash-merged as
`6e9907b6fd619eea04735936a809d0b900c3c61f` at 2026-10-07T13:06:00Z. Exact-merge
[quality](https://github.com/GBrooks1970/portfolio/actions/runs/37625886411) and
[Pages](https://github.com/GBrooks1970/portfolio/actions/runs/37625885376) runs passed. The live
`learning-paths.html` returned HTTP 200 and matches the merged file. See the
[publication closure](implementation-logs/2026-10-07_land-12_publication-closure.md).

### LAND-13 — Refresh the Learning Paths snapshot to the current edition

**Priority:** P1
**Status:** DONE
**Type:** Snapshot refresh (data, regenerated page, evidence)
**Authority:** Owner approved the plan on 2026-10-07 with every recommended option, including P1 because the public page makes a
stale claim. Plan: [`implementation-plans/2026-10-07_land-13-refresh-learning-paths-snapshot.md`](implementation-plans/2026-10-07_land-13-refresh-learning-paths-snapshot.md).

LAND-12 published a pinned snapshot of the Learning Paths document (source commit `2b83c40`). The source document has changed once
since: `GBrooks1970/test-automation-portfolio` #289 (`13d102a336d5acbdbb2267fcc0c7f84962e27e2a`) records stage 4.4 passing after a fix,
rewrites finding 7 and corrects one bullet in section 9. The public page still says 4.4 'failed to start' and that the probe 'has no
result', so it contradicts the source. The delta is four changed content lines; the stylesheet and the two links are unchanged.

Scope: `data/learning-paths.json` (`html`, and `source.commit` set to the document's last-change commit), the regenerated
`learning-paths.html`, this entry, the plan and its index, and an implementation log. Non-goals: cards, groups, the registry, the sitemap,
robots, the hero link, the source repository, and automating the refresh (CI cannot read a private repository).

Acceptance criteria:

- [x] `data/learning-paths.json` is refreshed from the current generated HTML with a recipe that first reproduced the old snapshot exactly
      from the old source (`html` is the stripped body plus a newline); only `html` and `source.commit` change.
- [x] `python tools/generate_learning_paths.py --check` and `python tools/generate_site.py --check` pass; `index.html`, `sitemap.xml`
      and `robots.txt` are unchanged.
- [x] `python tools/verify_portfolio.py --registry-repository ../portfolio-prompts --skip-external` reports 15 showcase, 2 methodology, 66 named
      controls, 7 internal references, 61 external URLs and 20 contrast pairs. Locally 56 of 57 tests pass; the one failure,
      `test_all_registered_showcase_projects_present` (`credit-dashboard-sut` is not in the sibling `portfolio-reviews/README.md`), is
      unrelated and is skipped in CI, where that folder is absent.
- [x] No horizontal page overflow at 375 px or 1280 px in Chromium; all 8 tables stay in scroll regions.
- [x] The pull request's quality run passes in CI: [run 37639374795](https://github.com/GBrooks1970/portfolio/actions/runs/37639374795) on `1521ec7`, success (the external-URL check is enabled; no workflow contains `--skip-external`).
- [x] The owner merges [PR #61](https://github.com/GBrooks1970/portfolio/pull/61) (squash, `43d6fb8`, 2026-10-07T14:49:34Z).
- [x] GitHub Pages deploys the exact merge commit (run 37639968207, success); the live `learning-paths.html` returns HTTP 200, matches `origin/main` after
      line-ending normalisation, and shows 'passes after a fix' and not 'has not produced a result here'.

Known limit (unchanged): the snapshot is not checked against its source, because CI cannot read a private repository. The next edition of the
document needs another deliberate refresh. Refresh procedure: [`learning-paths-refresh.md`](learning-paths-refresh.md).

Implementation evidence: commit `1521ec7` on branch `chore/land-13-refresh-learning-paths-snapshot`, based on `a49da0a`, with the plan committed first as `df591be`.
See the [implementation log](implementation-logs/2026-10-07_land-13_learning-paths-refresh.md).

Completion evidence: [PR #61](https://github.com/GBrooks1970/portfolio/pull/61) squash-merged as `43d6fb8d23f1e66e9ba95be4d080e3880553db48` at 2026-10-07T14:49:34Z. Exact-merge
[quality](https://github.com/GBrooks1970/portfolio/actions/runs/37639969505) and
[Pages](https://github.com/GBrooks1970/portfolio/actions/runs/37639968207) runs passed. The live `learning-paths.html` returned HTTP 200 and
matches the merged file. See the [publication closure](implementation-logs/2026-10-07_land-13_publication-closure.md).

### LAND-14 — Publish the versioned, dual-theme Learning Paths page

**Priority:** P1
**Status:** DONE
**Type:** Generator, snapshot and page change, with a committed refresh script and runbook
**Authority:** Owner approved plan LC-V1 on 2026-10-07 ('agreed as recommended'; the switch at the top right, like the other house pages). Plan:
[`implementation-plans/2026-10-07_land-14-versioned-dual-theme-snapshot.md`](implementation-plans/2026-10-07_land-14-versioned-dual-theme-snapshot.md).

The source document (`GBrooks1970/test-automation-portfolio` #297, last-change commit `6fe8133fea6a59accba608dfe77431f8f708b5bd`, version 10) now has
frontmatter and a generated page with a metadata block, a dark palette, the house 🌓 switch and its scripts, table scroll regions, and
`<!-- doc:begin -->` / `<!-- doc:end -->` markers. The public page still shows the earlier light-only layout with no version or snapshot information.

Scope: `tools/generate_learning_paths.py` (a snapshot built from the source's markers, style, scripts and switch; a top bar with the back link and the switch;
a 'Public snapshot' row in the metadata block; no table wrapping of its own; relative `.html` names become text), `data/learning-paths.json`
(`schemaVersion` 2), the regenerated `learning-paths.html`, `tools/refresh_learning_paths_snapshot.py` with tests, `docs/learning-paths-refresh.md`, and an
implementation log. Non-goals: the registry, cards, groups, the hero link, `index.html`, `sitemap.xml`, `robots.txt`, and the source repository.

Acceptance criteria:

- [x] The snapshot is rebuilt from the source page by the committed refresh script, and the script's guards fail on a missing marker, a bad SHA or a bad item (9 tests; the refresh wrote commit `6fe8133`, item LAND-14, 2026-10-07T17:54Z, and `--check` reports the snapshot matches the source).
- [x] `learning-paths.html` shows the version, the evidence cut-off and a 'Public snapshot' row (document commit, refresh time, item), and the switch at the top
      right beside 'Back to portfolio'; private links are plain text; each table is wrapped once (8 tables, 8 wrappers).
- [x] `python tools/generate_learning_paths.py --check`, `python tools/generate_site.py --check` and `python tools/verify_portfolio.py --registry-repository ../portfolio-prompts --skip-external` pass with the same counts as LAND-13 (15 showcase, 2 methodology, 66 controls, 7 internal, 61 external, 20 contrast; 74 tests, the one failure being the known local review-index test that CI skips).
- [x] Real Chromium: both themes by system setting, click, persistence, keyboard, JavaScript off, no overflow at 1280 px and 375 px (13 of 13 checks).
- [x] The pull request's quality run passes in CI: [run 37663223836](https://github.com/GBrooks1970/portfolio/actions/runs/37663223836) on `6c234a9`, success (no workflow contains `--skip-external`, so the external-URL check was enabled).
- [x] The owner merges [PR #63](https://github.com/GBrooks1970/portfolio/pull/63) (`9537d83`, 2026-10-07T18:00:56Z).
- [x] GitHub Pages deploys the exact merge commit (run 37663545393, success); the live page returns HTTP 200, matches `origin/main` after line-ending normalisation, and shows the version block. The same 13 real-browser checks also pass against the live URL.

Known limit (unchanged): the snapshot is not checked against its source, because CI cannot read a private repository. Refresh procedure: [`learning-paths-refresh.md`](learning-paths-refresh.md).

Implementation evidence: commit `6c234a9` on branch `chore/land-14-versioned-dual-theme-snapshot`, based on `c166e71`, with the plan committed first as `4a7e448`.
See the [implementation log](implementation-logs/2026-10-07_land-14_versioned-dual-theme-snapshot.md).

Completion evidence: [PR #63](https://github.com/GBrooks1970/portfolio/pull/63) merged as `9537d83e0ed962ea3dde2d103f75a541cbd571ed` at 2026-10-07T18:00:56Z. Exact-merge
[quality](https://github.com/GBrooks1970/portfolio/actions/runs/37663545958) and
[Pages](https://github.com/GBrooks1970/portfolio/actions/runs/37663545393) runs passed. The live `learning-paths.html` returned HTTP 200 and
matches the merged file. See the [publication closure](implementation-logs/2026-10-07_land-14_publication-closure.md).

### LAND-15 — Refresh the Learning Paths snapshot to version 11

**Priority:** P2
**Status:** DONE
**Type:** Snapshot refresh (data and generated page)
**Authority:** Owner approved the plan on 2026-10-08 ('approve with recommendations'), including P2. Plan:
[`implementation-plans/2026-10-08_land-15-refresh-learning-paths-v11.md`](implementation-plans/2026-10-08_land-15-refresh-learning-paths-v11.md).

The pinned snapshot is the source document at version 10 (last-change commit `6fe8133fea6a59accba608dfe77431f8f708b5bd`). The document is now version 11
(`437e27fb8c0ac00ff9191ba373eb13010593ec1c`, `GBrooks1970/test-automation-portfolio` #301): its Status counts are generated from run records and it has a new
section 10, 'Run record', a table of the latest record for each of the 26 stages. The public page is behind, not wrong: its Status counts are the same numbers.

Scope: `data/learning-paths.json` (`html`, `source.commit`, `snapshot`) and the regenerated `learning-paths.html`, by the committed refresh script, following
[`learning-paths-refresh.md`](learning-paths-refresh.md). Non-goals: the generator and the refresh script, cards, groups, the registry, `index.html`, `sitemap.xml`,
`robots.txt`, the source repository, and any automation of the refresh.

Acceptance criteria:

- [x] The snapshot is rewritten by `tools/refresh_learning_paths_snapshot.py` with `--commit 437e27f… --item LAND-15`, and its `--check` passes (it exits 1 before the refresh).
- [x] `python tools/generate_learning_paths.py --check`, `python tools/generate_site.py --check` and `python tools/verify_portfolio.py --registry-repository ../portfolio-prompts --skip-external`
      pass with the same counts as LAND-14; `index.html`, `sitemap.xml` and `robots.txt` do not change.
- [x] Real Chromium at 1280 px and 375 px in both themes: no horizontal overflow, the switch at the top right, the section 10 table in a scroll region with 26 rows, and the version 11 and
      new-commit values in the metadata block and the 'Public snapshot' row.
- [x] The pull request's quality run passes in CI: [run 37706850153](https://github.com/GBrooks1970/portfolio/actions/runs/37706850153) on `d59d15b`, success (no workflow contains `--skip-external`, so the external-URL check was enabled).
- [x] The owner merges [PR #65](https://github.com/GBrooks1970/portfolio/pull/65) (`b045dd6`, 2026-10-08T00:24:45Z).
- [x] GitHub Pages deploys the exact merge commit (run 37707630649, success); the live page returns HTTP 200, matches `origin/main` after line-ending normalisation, and shows version 11 and the 'Run record' heading. The same 16 real-browser checks also pass against the live URL.

Implementation evidence: branch `chore/land-15-refresh-learning-paths-snapshot`, based on `7e792f6`, with the plan committed first. See the
[implementation log](implementation-logs/2026-10-08_land-15_learning-paths-refresh.md).

Known limit (unchanged): the snapshot is not checked against its source, because CI cannot read a private repository.

Completion evidence: [PR #65](https://github.com/GBrooks1970/portfolio/pull/65) merged as `b045dd63a20db9117bfba41d6a5e74f3c84bac7b` at 2026-10-08T00:24:45Z. Exact-merge
[quality](https://github.com/GBrooks1970/portfolio/actions/runs/37707631345) and
[Pages](https://github.com/GBrooks1970/portfolio/actions/runs/37707630649) runs passed. The live `learning-paths.html` returned HTTP 200 and matches the merged file;
`index.html` is unchanged. See the [publication closure](implementation-logs/2026-10-08_land-15_publication-closure.md).

## Candidate improvements — unscheduled

The following items are **PROPOSED**. They are not part of the current required cycle and must not be
implemented until promoted here by the owner. LAND-C01, LAND-C02 and LAND-C03 were promoted as
LAND-07, LAND-08 and staged LAND-09 respectively on 2026-08-02; their accepted scope and provenance
are retained above.

### LAND-C04 — Generated freshness information

Generate a last-updated value and optional CI/evidence summary during deployment. Do not call GitHub
APIs from visitors' browsers and do not imply that a stale timestamp means a project is unhealthy.

## Owner decisions

| Decision | State | Recorded outcome |
|---|---|---|
| OD-LAND-01 — Hotfix before generator | Accepted for this cycle | LAND-01 precedes LAND-03 so the missing ParaBank card is not delayed |
| OD-LAND-02 — Meta-project presentation | Accepted for this cycle | `portfolio-prompts` appears as methodology/tooling, not as the tenth showcase card |
| OD-LAND-03 — Durable data ownership | Accepted 2026-08-01 | Hybrid boundary recorded in decision 001: registry owns membership/role; landing owns public copy/order |
| OD-LAND-04 — ParaBank public artefact | Accepted 2026-08-02 | Publish the already generated and content-verified static Serenity report as LAND-09A; never publish the Docker SUT or imply that its services run on Pages |
| OD-LAND-05 — Public methodology target | Accepted 2026-08-01 | Make `NeoCognitus70/portfolio-prompts` public after a repository/history/log scan; unauthenticated access now returns 200 and secret scanning/push protection are enabled |
| OD-LAND-06 — Browser evidence exception | Accepted 2026-08-01 | Merge LAND-06 with no fresh 390px render or reliable keyboard-only Enter dispatch; retain the gaps and inherited-evidence rationale permanently |
| OD-LAND-07 — Search/social scope | Accepted 2026-08-02 | Promote LAND-C01 as LAND-07/P2 with `data/site.json`, `WebSite` + `Person`, evergreen dual preview assets, favicons, sitemap/robots, repository metadata/topics and automated plus post-merge live verification |
| OD-LAND-08 — Information architecture scope | Accepted 2026-08-02 | Promote LAND-C02 as LAND-08/P2 with four landing-owned primary capability groups, generated showcase/group/public-evidence statistics and semantic grouped sections; defer filters, new evidence and freshness/CI summaries |
| OD-LAND-09 — Public evidence scope and sequence | Accepted 2026-08-02 | Promote LAND-C03 as sequential LAND-09A through LAND-09D: ParaBank report, hand-baked sample report, calculator API documentation, then browser-only Sudoku evidence; each target plans, implements and publishes before the landing integrates its verified URL |
| OD-LAND-10 — Public evidence ownership boundary | Accepted 2026-08-02 | Target repositories own artefact truth, tests, dependencies and Pages; the landing repository owns link semantics and presentation only; no Pages output may claim to host a Docker SUT, backend or live CI status |

## Maintenance rules

- Update the version and date whenever item status or scope changes.
- Do not tick acceptance criteria without exact evidence.
- Record a completed development task in `docs/implementation-logs/` before marking it DONE.
- Preserve resolved items in this file or a linked archive; do not erase the decision trail.
- Keep en-GB spelling and avoid model-specific instructions.

## LAND-10 - Publish September review snapshots

**Status:** DONE
**Priority:** P0
**Authority:** Owner requested resolution of the stale public reviews page on 2026-09-29.

Import the merged central index snapshot and convert its local links to public GitHub
links using the registry-owned repository slugs. Keep provenance in data/reviews.json,
provide deterministic regeneration, and fail CI if reviews.html drifts.

Acceptance: all three September bundles and six primary links are public; complete
quality gate and desktop/mobile browser checks pass; exact merged Pages deployment
succeeds and live bytes match the generated output. Publication evidence follows
in a dated closure record after deployment.

LAND-10 completion: [PR #50](https://github.com/GBrooks1970/portfolio/pull/50)
merged as `9bfc866fecd86223a8bd9ae0e221b632f8f0f366`. Exact-merge
[quality](https://github.com/GBrooks1970/portfolio/actions/runs/36604272084) and
[Pages](https://github.com/GBrooks1970/portfolio/actions/runs/36604270554) passed.
The live page matches merged output, includes all three September bundles and has
six working primary links. See [publication closure](implementation-logs/2026-09-29_land-10-publication-closure.md).

## LAND-16 — Refresh Saleor capabilities and public report links

**Priority:** P0
**Status:** DONE
**Authority:** Owner requested merge PRs and update the landing page after Saleor delivery on 2026-10-18.

Update the Saleor card from its earlier foundation summary to the delivered capabilities. Add the published static Serenity report and CI actions. Preserve deterministic/live-SUT evidence boundaries and tracked dependency maintenance. Plan: [LAND-16](implementation-plans/2026-10-18_land-16-saleor-reports.md).

Acceptance criteria:

- [x] Saleor summary and report/CI actions reflect the delivered project; report is not labelled a live demo.
- [x] Generated output and full local/PR quality gates pass, including external links and a non-vacuous wrong-count parity test.
- [x] Desktop and 390px mobile checks pass for layout, overflow, console and keyboard/report navigation.
- [x] Exact-merge quality and Pages runs pass; live content and report navigation are verified.
- [x] Immutable implementation/publication evidence is recorded before closing the item.

LAND-16 pre-publication evidence: [implementation log](implementation-logs/2026-10-18_land-16_saleor-report-links.md). Full local gate passed with 74 tests and external URLs enabled; PR and deployment evidence are pending.

LAND-16 completion: [PR #74](https://github.com/GBrooks1970/portfolio/pull/74) merged as `b8a2350b04de2b7d770b142845e9e36bb9bfe924`. Exact-merge [quality](https://github.com/GBrooks1970/portfolio/actions/runs/39139175731) and [Pages](https://github.com/GBrooks1970/portfolio/actions/runs/39139175222) passed. The live page matches the merged output and its Saleor report action reaches the published evidence. See the [publication closure](implementation-logs/2026-10-18_land-16_publication-closure.md); the preceding pre-publication capture is retained as history.


## LAND-17 — Publish the BFX interactive Kanban link

**Priority:** P2
**Status:** DONE
**Authority:** Owner approved refreshing, verifying and merging existing PR #46 on 2026-10-18.

Add the Interactive Kanban board action to the BFX card while retaining current landing content and inventory. Plan: [LAND-17](implementation-plans/2026-10-18_land-17-bfx-kanban.md).

Acceptance criteria:

- [x] Existing PR is reconciled with current main; generated output and baselines reflect the single new action.
- [x] Full local and PR quality gates pass with external links and an effective wrong-count rejection test.
- [x] Desktop/mobile, keyboard, console, navigation and board interaction checks pass.
- [x] Exact-merge quality and Pages succeed; live landing bytes and board navigation are verified.
- [x] Immutable implementation and publication records are captured before closure.

LAND-17 pre-publication evidence: [implementation log](implementation-logs/2026-10-18_land-17_bfx-kanban-refresh.md). Full local gate passes with 74 tests and external links enabled; refreshed PR and deployment evidence remain pending.

LAND-17 completion: [PR #46](https://github.com/GBrooks1970/portfolio/pull/46) merged as `61af8cb4f28454860e87ee2c4dd5a58e55f1a810`. Exact-merge [quality](https://github.com/GBrooks1970/portfolio/actions/runs/39173135247) and [Pages](https://github.com/GBrooks1970/portfolio/actions/runs/39173135151) passed. Live HTML matches the merge and board navigation works. See the [publication closure](implementation-logs/2026-10-18_land-17_publication-closure.md); earlier pre-publication evidence is retained as history.

## LAND-18 — Project data and review publication

**Priority:** P1. **Status:** DONE (2026-11-06). Owner approved implementation, commits, pushes, PRs and merges on 6 November 2026.

Plan: [project data and review refresh](implementation-plans/2026-11-06_project-data-and-review-refresh.md).

- [x] Audit all 17 public entries and update evidence-bounded summaries.
- [x] Preserve all eight November bundles and six focused records in the central public export.
- [x] Isolate central generation, pin published sources and derive per-project review actions.
- [x] Complete local/PR gates and browser checks.
- [x] Merge landing implementation and verify exact-merge Pages and live bytes.
- [x] Append immutable publication evidence and close this item.

Product findings, audit exceptions and pending owner rehearsals remain with their owning projects.

LAND-18 publication: [PR #82](https://github.com/GBrooks1970/portfolio/pull/82), merge `69e4fdc410d73b5c6e54567bd1113973d48df702`. Exact-merge quality and Pages passed; both live HTML files match the merged bytes. See [publication closure](implementation-logs/2026-11-06_land-18_publication-closure.md).

## LAND-19 — Refresh the Learning Paths snapshot to version 12

**Priority:** P2
**Status:** DONE
**Type:** Snapshot refresh (data and generated page) and one generator link rule
**Authority:** Owner approved the plan on 2026-11-24 ('Approve as recommended'), including P2. Plan:
[`implementation-plans/2026-11-24_land-19-refresh-learning-paths-v12.md`](implementation-plans/2026-11-24_land-19-refresh-learning-paths-v12.md).

The pinned snapshot is the source document at version 11 (last-change commit `437e27fb8c0ac00ff9191ba373eb13010593ec1c`). The document is now version 12
(`7fa013c470a2442d2a0c3c74ceb00db94ba1f823`, `GBrooks1970/test-automation-portfolio` #380): the outline moved to `portfolio-docs/reference-history/`, and two links
to it changed. The public page is behind by metadata only. The generator refused the new link form, so `public_link()` now also accepts an optional
`reference-history/` prefix (the link still becomes plain text); every other folder still fails closed.

Scope: `data/learning-paths.json`, the regenerated `learning-paths.html`, `tools/generate_learning_paths.py` (`public_link()` only) and one test, following
[`learning-paths-refresh.md`](learning-paths-refresh.md). Non-goals: the refresh script, cards, the registry, `index.html`, `sitemap.xml`, `robots.txt`, the source
repository, automating the refresh, and the `reviews.html` line-ending mismatch on Windows checkouts.

Acceptance criteria:

- [x] The snapshot is rewritten by `tools/refresh_learning_paths_snapshot.py` with `--commit 7fa013c… --item LAND-19`, and its `--check` passes (it exits 1 before the refresh).
- [x] A test shows `reference-history/<name>.md` becomes text while `reference-history/../`, deeper folders and other folders still fail.
- [x] `generate_learning_paths.py --check`, `generate_site.py --check` and `verify_portfolio.py --registry-repository ../portfolio-prompts --skip-external` pass with the same counts as `main`
      and one more test; `index.html`, `sitemap.xml` and `robots.txt` do not change.
- [x] Real Chromium at 1280 px and 375 px in both themes: no horizontal overflow, the switch at the top right, Version 12 and the `7fa013c` / LAND-19 'Public snapshot' row.
- [x] The pull request's quality run passes in CI ([run 45666023197](https://github.com/GBrooks1970/portfolio/actions/runs/45666023197) on `cdca301`), and the owner merges [PR #85](https://github.com/GBrooks1970/portfolio/pull/85) (`af06a53`, 2026-11-26T21:00:04Z).
- [x] GitHub Pages deploys the exact merge commit; the live page matches `origin/main` after line-ending normalisation and shows Version 12 (Pages run 45895018563; SHA-256 `3881a66e…`; 16 of 16 browser checks against the live URL).

Implementation evidence: branch `chore/land-19-refresh-learning-paths-v12`, based on `3cdf163`, with the plan committed first. See the
[implementation log](implementation-logs/2026-11-25_land-19_learning-paths-refresh.md).

Completion evidence: [PR #85](https://github.com/GBrooks1970/portfolio/pull/85) merged as `af06a5327a14aee4a5bc8bcc0647cf4657f9a863` at 2026-11-26T21:00:04Z. Exact-merge
[quality](https://github.com/GBrooks1970/portfolio/actions/runs/45895020051) and
[Pages](https://github.com/GBrooks1970/portfolio/actions/runs/45895018563) runs passed. The live `learning-paths.html` matches the merged file;
`index.html` is unchanged. See the [publication closure](implementation-logs/2026-11-26_land-19_publication-closure.md).

## LAND-20 — Publish the ParaBank interactive Kanban link

**Priority:** P2
**Status:** DONE
**Authority:** Stage 2 of the owner-approved portfolio
[P-13 completion plan v1](https://github.com/GBrooks1970/test-automation-portfolio/blob/main/docs/implementation-plans/2026-12-20_p-13-kanban-rollout-completion.md)
(approved 2026-12-20, 'Approve v1'). The owner asked for this landing PR on 2026-12-20 ('continue stage 2 registry and landing PRs').
That plan is the design of record; no separate landing plan is written.

Add an Interactive Kanban board action to the ParaBank card, pointing at the board ParaBank publishes at
`https://gbrooks1970.github.io/parabank-bank-automation/kanban/` (delivered in
[GBrooks1970/parabank-bank-automation#96](https://github.com/GBrooks1970/parabank-bank-automation/pull/96), merge `d298743`).
It follows the LAND-17 BFX pattern: a `demo` action alongside the existing Serenity report.

Scope: `data/presentation.json` (ParaBank `actions.demo`), the regenerated `index.html`, and the count baselines it moves
(public evidence 19 to 20, external URLs 70 to 71, interactive elements 89 to 90). The ParaBank test that no report link carries
the demo play cue now targets the report URL exactly and also asserts the new demo link.

Acceptance criteria:

- [x] `generate_site.py --check` passes and the full `verify_portfolio.py` gate passes with external links enabled, including the live board URL.
- [x] The wrong-evidence-count fixture is still rejected at the new count.
- [x] The pull request's quality run passes in CI and the owner merges it.
- [x] GitHub Pages deploys the exact merge commit; the live landing page shows the action and it reaches the board.

Pre-merge evidence (2026-12-20): `verify_portfolio.py --registry-repository ../portfolio-prompts` passes with external links enabled (80 tests; 16 showcase, 90 named controls, 71 external URLs). The live board returns HTTP 200, is byte-identical to the committed board (23,601 bytes) and renders 12 cards in 6 columns (8 Done, 4 Parked).

LAND-20 completion: [PR #88](https://github.com/GBrooks1970/portfolio/pull/88) merged as `c1a7ae9c34cb237218c1502ee001aa3561356793`
(2026-12-20T19:57:17Z, owner instruction 'Merge both on green') after its quality run passed
([run 50672418347](https://github.com/GBrooks1970/portfolio/actions/runs/50672418347)). On the exact merge, [quality](https://github.com/GBrooks1970/portfolio/actions/runs/50672649914)
and [Pages](https://github.com/GBrooks1970/portfolio/actions/runs/50672648687) passed. The live `index.html` matches the merge commit after line-ending
normalisation and contains the ParaBank `Interactive Kanban board` demo link; clicking it in a real browser opened the live board
(`parabank-bank-automation — Implementation Kanban v1`, 12 cards in 6 columns). The card was inspected at the browser pane's narrow width only
(about 370 px), where it fitted cleanly.

## LAND-21 — Publish the Saleor interactive Kanban link

**Priority:** P2
**Status:** DONE

Stage 3 of the [P-13 Kanban rollout plan v3](https://github.com/GBrooks1970/test-automation-portfolio/blob/main/docs/implementation-plans/2026-12-20_p-13-kanban-rollout-completion_v3.md). Add the live board as an Interactive Kanban board action on the Saleor card alongside its existing report and documentation, following LAND-20.

The [Saleor merge](https://github.com/GBrooks1970/saleor-graphql-automation/pull/35) (`695ee530`) passed [main verification and Pages deployment](https://github.com/GBrooks1970/saleor-graphql-automation/actions/runs/50849611561). The [live board](https://gbrooks1970.github.io/saleor-graphql-automation/kanban/) returns HTTP 200 and matches the exact committed board (32,567 bytes).

Acceptance criteria:

- [x] The generator check and portfolio quality workflow pass for this pull request.
- [x] After the owner merges, the portfolio deploys the exact merge and the live card opens the board.

Closure evidence (2026-12-23): merged in [#90](https://github.com/GBrooks1970/portfolio/pull/90) (`ec3c6a6`). Its Portfolio quality and Pages runs passed, and the live landing page carries the Saleor board link.

## LAND-22 — Publish the Loan Origination and Energy Supplier Kanban links

**Priority:** P2
**Status:** DONE

Step 3 of the owner-approved [P-13 stage 4 boards plan v1](https://github.com/GBrooks1970/test-automation-portfolio/blob/main/docs/implementation-plans/2026-12-23_p-13-stage-4-boards.md) (approved 2026-12-23). That plan is the design of record. Add an Interactive Kanban board action to both cards, following LAND-21.

  - Loan Origination: [board](https://gbrooks1970.github.io/loan-origination-parity/kanban/), delivered in [loan-origination-parity#34](https://github.com/GBrooks1970/loan-origination-parity/pull/34) (`0ec20fd`).
  - Energy Supplier: [board](https://gbrooks1970.github.io/energy-supplier-portal-automation/), delivered in [energy-supplier-portal-automation#9](https://github.com/GBrooks1970/energy-supplier-portal-automation/pull/9) (`37776d5`).

Count baselines moved: public evidence 21 to 23, external URLs 72 to 74, interactive elements 91 to 93.

Acceptance criteria:

- [x] The generator check and portfolio quality workflow pass for this pull request.
- [x] After the owner merges, the portfolio deploys the exact merge and both live cards open their boards.

Closure evidence (2026-12-23): merged in [#91](https://github.com/GBrooks1970/portfolio/pull/91) (`ec6ab2b`). Its Portfolio quality and Pages runs passed, and the live landing page carries both board links.

## LAND-23 — Publish the TradeBlotter Kanban link

**Priority:** P2
**Status:** DONE

Step 4.3 of the owner-approved [P-13 stage 4 boards plan v1](https://github.com/GBrooks1970/test-automation-portfolio/blob/main/docs/implementation-plans/2026-12-23_p-13-stage-4-boards.md) (approved 2026-12-23). That plan is the design of record. Add an Interactive Kanban board action to the TradeBlotter card, following LAND-22.

  - TradeBlotter: [board](https://gbrooks1970.github.io/tradeblotter-wpf-screenplay/), delivered in [tradeblotter-wpf-screenplay#27](https://github.com/GBrooks1970/tradeblotter-wpf-screenplay/pull/27) (`1e0304f`).
  - The card summary now names the Appium WinCore adapter, which replaced WinAppDriver in [tradeblotter-wpf-screenplay#25](https://github.com/GBrooks1970/tradeblotter-wpf-screenplay/pull/25) (`852f5c1`).

Count baselines moved: public evidence 23 to 24, external URLs 74 to 75, interactive elements 93 to 94.

Acceptance criteria:

- [x] The generator check and portfolio quality workflow pass for this pull request.
- [x] After the owner merges, the portfolio deploys the exact merge and the live card opens the board.

Closure evidence (2026-12-26): merged in [#92](https://github.com/GBrooks1970/portfolio/pull/92) (`ed6a356`). Its Portfolio quality run (51947137939) and Pages run (51947136440) passed, and the live landing page carries the board link.

## LAND-24 — Publish the Sudoku Kanban link

**Priority:** P2
**Status:** IN PROGRESS

Step 6 of the owner-approved [P-13 stage 5 boards plan v1](https://github.com/GBrooks1970/test-automation-portfolio/blob/main/docs/implementation-plans/2026-12-26_p-13-stage-5-boards.md) (approved 2026-12-26). That plan is the design of record. Add an Interactive Kanban board action to the Sudoku card, following LAND-23.

  - Sudoku: [board](https://gbrooks1970.github.io/gb.automation.smoketests.sudoku.poc/kanban/), delivered in [gb.automation.smoketests.sudoku.poc#158](https://github.com/GBrooks1970/gb.automation.smoketests.sudoku.poc/pull/158) (`3caea06`).
  - The card's demo and report actions already link the visualiser and the parity page, so the board uses the documentation action. The two existing links do not change.

Count baselines moved: public evidence 24 to 25, external URLs 75 to 76, interactive elements 94 to 95.

Acceptance criteria:

- [ ] The generator check and portfolio quality workflow pass for this pull request.
- [ ] After the owner merges, the portfolio deploys the exact merge and the live card opens the board.
