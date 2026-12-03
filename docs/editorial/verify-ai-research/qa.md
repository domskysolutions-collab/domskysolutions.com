# Review record — AI research guide

3 December 2026. Coordinator self-review, not an independent external review or owner approval. No additional agents were launched for this change.

## Editorial review

- Opening gives a practical decision: inspect the consequential claims, narrow unsupported wording and hold missing evidence. Browser plus editor is sufficient; no forced purchase.
- Sources directly support the limited points attributed to them. All three library pages were opened. No new vendor entitlement, price, error rate or benchmark is asserted.
- The worked policy, product name and quantities are explicitly fictional before the excerpt and in its table caption. The examples demonstrate manual reasoning, not observed AI or vendor behavior. No tests are invented.
- Source existence is separated from claim support, scope, access and currency. Provider documentation is separated from practical test evidence. Conflicts can block recommendations. The final editor retains release responsibility.
- Coverage is narrower than the existing lean content workflow: it explains the claim-level source check and supplies a blank ledger. The existing workflow and assistant comparison are contextual links. The new guide is discovered in both indexes.
- Voice uses Domsky/editorial advice without a fabricated personal-use story. The existing truthful author metadata is preserved. Candidate publication date is 3 December 2026; no revision date is invented. Actual source inspection on this date supports the verification metadata. No visible “Facts last verified” statement added.
- Cover is an editorial three-stage summary, using the repository logo and palette. It is not a screenshot, score or promise of automatic publication. Inspected full-size and at thumbnail size; no clipping observed. It remains a review draft.

## Automated checks

- `npm run check`: PASS. Includes lint/typechecks; content validation, quality tests and presentation; stack/utility/API regressions; production build and secret scan; metadata, structured data, H1 and internal-link verification across 38 routes.
- `npm run content:check`: PASS with warnings, zero errors. This new article has no updated date (intentional for first publication) and no incoming structured-article related reference. Guides and Blog discovery are separately verified. Existing articles retain older verification and incoming-link warnings; this change does not refresh their evidence dates.
- Draft visual validator: PASS, 1600 × 900 SVG, 2,783 bytes, no warnings. The draft source and staged public copy are checked for exact equality. The validator's `--check-site-path` mode refuses drafts because it requires an approved visual; that approval remains pending. Do not mark the manifest approved merely to pass this release-mode gate.
- `git diff --check`: PASS, apart from Git's existing LF/CRLF normalization notice.

An existing Guides test assumed the “More guides” group contained no real articles. It initially failed when the first additional guide was registered. The assertion now preserves the existing additional guides and verifies automatic fixture discovery while excluding the draft and review fixtures. Production discovery code is unchanged. The full suite passed after this correction.

## Browser checks

Built production output inspected with installed Chrome/Playwright at 1440 × 1000 and 390 × 844. One H1; canonical matches the candidate URL; cover loaded; every contents anchor resolves; no document-level overflow; no JavaScript page errors. New guide occurs once in Guides and is discoverable in Blog. Screenshots reviewed at desktop/mobile and cover at 1600 px / 320 px.

Preview files are outside the repository at `D:/domskysolutions/verify-ai-research-preview/`: `article-desktop.png`, `article-mobile.png`, `example-desktop.png`, `example-mobile.png`, `guides-desktop.png`, `guides-mobile.png`, `cover.png`, `cover-thumbnail.png` and `browser-checks.json`.

## Remaining decisions

Owner editorial/visual approval and release authorization remain pending. No merge, production deployment, email or social distribution performed. Existing large-bundle Vite warning remains; no dependency or unrelated layout changes were introduced. A contextual backlink from the older workflow can be considered in a later edit; it is not required for index discoverability.

## Release authorization — 3 December 2026

The owner subsequently requested “validate, marge nad deploy”, approving this concrete article and cover for merge and production release. This supersedes the pending-approval status above. The visual manifest is now approved; rerun the approval and site-path checks against the unchanged artwork before merge. No newsletter or social distribution is included in this authorization.
