# Gurpreet Tandi — static portfolio

The current branch publishes a static version of the portfolio using GitHub Pages and the GitHub Actions workflow at `.github/workflows/pages.yml`.

- `static-site.zip` contains the site files, including `CNAME` for `gurpreetsgarden.fyi`.
- Update the public portfolio data in `portfolio.json` inside the archive, then replace `static-site.zip` to publish changes.
- The Cloudflare Worker, D1 database, R2 uploads, and private editor are not part of this static deployment.
- The CV content is available as a page section; the dynamic PDF upload/download workflow is not included.

After enabling GitHub Pages with the GitHub Actions source in repository Settings → Pages, set the custom domain to `gurpreetsgarden.fyi`.
