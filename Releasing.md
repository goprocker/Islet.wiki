# Releasing

1. Bump `version` in `package.json` and commit.
2. Push a tag, for example `git tag v2.3.5` then `git push origin v2.3.5`.
3. `.github/workflows/release.yml` runs the tests, builds the NSIS installer and publishes the `.exe`, `.blockmap` and `latest.yml` to GitHub Releases. Auto-update needs all three.
4. Update the website: the version in `landing/downloads.html`, every `href="/Islet-Setup-…"` in `landing/*.html`, and both redirects in `landing/netlify.toml`.

## Signing

The workflow's SignPath signing steps stay off until the repo secrets `SIGNPATH_API_TOKEN` and `SIGNPATH_ORGANIZATION_ID` are set. Once they are, the signed installer replaces the unsigned one and `build/rehash.js` recomputes the hashes in `latest.yml`.
