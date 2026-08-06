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

- Current deployed commit: `c25866a8e147f5279cef00177fc86e1bacc292d`
- Successful Pages workflow run: `31128230262` ([run](https://github.com/Carl6231/scop-studio-site/actions/runs/31128230262))
- Successful Pages deployment: `5784991571` (environment `github-pages`, ref `main`)
- The deployment labels the public information site as live while keeping the downloadable application release gated.
- English and Chinese home browser titles are explicitly `SCOP Studio`.
