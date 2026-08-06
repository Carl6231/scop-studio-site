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
- Product claim review: PASS for pre-release wording; no download action, checkout, payment, SaaS, clinical, universal-capacity, or service-level claim is exposed.

This record proves the site candidate, not a desktop application release. The download remains gated by the separate Studio release evidence record.

Production re-check after Pages deployment: root, `/zh/`, and `404.html` returned HTTP 200; both language titles, search, stamped commit, public-site status copy, and 390px mobile overflow checks passed.
