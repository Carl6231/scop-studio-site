# Local acceptance record

Status: PASS for the locally rendered pre-release product-information candidate

Environment:

- Quarto 1.10.18
- Google Chrome 150.0.7871.189 for browser checks
- axe-core 4.12.1

Checks completed on 2026-08-07:

- `quarto render`: PASS; 14 English/Chinese routes.
- Internal route and anchor check: PASS; zero broken internal links.
- Search index check: PASS; English and Chinese product/trust content present in `search.json`.
- Leakage scan: PASS; no local paths, tokens, localhost values, or sample identifiers in the rendered site.
- Browser check: PASS; desktop, 390px mobile, search, reciprocal language links, one homepage H1, and no horizontal overflow.
- axe checks: PASS; 0 violations on English and Chinese home routes.
- Metadata and publishing assets: PASS; every rendered route has one canonical URL, one description, reciprocal `en`/`zh-Hans`/`x-default` alternates, one PNG social preview, and a favicon; `robots.txt` and `sitemap.xml` are present.
- Accessibility behavior: PASS; the keyboard skip link moves focus to the document landmark, focus-visible styling is present, reduced-motion mode changes scrolling to `auto`, and 720px/360px viewport checks have no horizontal overflow.
- No-JavaScript resilience: PASS; a JavaScript-disabled browser still exposes the page title, homepage H1, and core text.
- Performance budget: PASS; local browser measurements stayed below the 10-second document-load and 2 MB transfer thresholds.
- Link and structure checks: PASS; 14 HTML routes, relative links, anchors, main/nav landmarks, and image alt text passed the CI-equivalent scanner. `axe-core` 4.12.1 reports zero violations on English and Chinese home routes.
- Product claim review: PASS for pre-release wording; no download action, checkout, payment, SaaS, clinical, universal-capacity, or service-level claim is exposed.

This record proves the site candidate, not a desktop application release. The download remains gated by the separate Studio release evidence record.

Production re-check after Pages deployment: root, `/zh/`, and `404.html` returned HTTP 200; both language titles, search, stamped commit, public-site status copy, and 390px mobile overflow checks passed.
