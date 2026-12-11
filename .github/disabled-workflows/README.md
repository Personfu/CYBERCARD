# Disabled GitHub Pages deployment

The former `deploy-pages.yml` workflow is archived here because GitHub Pages
is not enabled for this repository. It failed on the latest push before uploading
`public-site`, while the application is served through its separate hosting
configuration. The workflow no longer runs or attempts to publish this repo.

If GitHub Pages is intentionally enabled later, review the site contents and
repository visibility, configure Pages to deploy through GitHub Actions, and
then move the workflow back into `.github/workflows/`.
