# Pages rollback record

Rollback policy for `Carl6231/scop-studio-site`:

1. Identify the last production commit shown in the site footer and the GitHub Actions Pages deployment.
2. Revert the offending change through a pull request, or dispatch the Pages workflow from the last known-good commit.
3. Verify the public root, `/zh/` root, 404 route, search index, and product/trust pages after rollback.
4. Record the restored commit, deployment run, public URL checks, and reason in this file.

## Initial production record

- Known-good commit: `5ecaca8493cbbf61c21749beac463ff20bc8a83e`
- Successful Pages workflow run: `31127536210` ([run](https://github.com/Carl6231/scop-studio-site/actions/runs/31127536210))
- Successful Pages deployment: `5784616825` (environment `github-pages`, ref `main`)
- Production root: <https://carl6231.github.io/scop-studio-site/> — HTTP 200
- Simplified Chinese root: <https://carl6231.github.io/scop-studio-site/zh/> — HTTP 200
- 404 route: <https://carl6231.github.io/scop-studio-site/404.html> — HTTP 200
- Production browser checks: root/Chinese route headings, stamped commit, search, and 390px overflow checks passed.

## Current production record

- Current deployed commit: `2e010889e01d380109d09fff800497591e0732d4`
- Successful quality workflow run: `31129179022` ([run](https://github.com/Carl6231/scop-studio-site/actions/runs/31129179022))
- Successful Pages workflow run: `31129203011` ([run](https://github.com/Carl6231/scop-studio-site/actions/runs/31129203011))
- Successful Pages deployment: `5785563396` (environment `github-pages`, ref `main`)
- Production verification: root, `/zh/`, and `404.html` returned HTTP 200; canonical/alternate metadata, PNG social card, favicon, search, stamped commit, keyboard skip link, 390px overflow, no-JavaScript content, and axe-core home audits passed.
- The deployment labels the public information site as live while keeping the downloadable application release gated.
- English and Chinese home browser titles are explicitly `SCOP Studio`.
