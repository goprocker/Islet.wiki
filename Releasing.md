# Releasing

1. Bump `version` in `package.json` and commit.
2. Push a tag, for example `git tag v2.3.8` then `git push origin v2.3.8`.
3. `.github/workflows/release.yml` runs the tests, builds the NSIS installer and publishes to GitHub Releases: `Islet-Setup-X.exe` (what people download), and for auto-update `Islet-Update-X.exe` (same bytes, from `build/update-asset.js`), its `.blockmap` and `latest.yml`. The site counts only `Islet-Setup` downloads, so updates aren't counted. To leave your own test downloads out, add them to the `OWN` map in `landing/stats.js` and `landing/build-stats.js`.
4. The installer ships `Islet-Guide.pdf` (an `extraResources` entry in `package.json`), so rebuild the guide first if it changed: `node_modules\electron\dist\electron.exe docs\guide\gprint.js`, then copy `docs/guide/out.pdf` to `Islet-Guide.pdf`.
5. Update the website: the version in `landing/downloads.html`, every `href="/Islet-Setup-…"` in `landing/*.html`, and the redirects in `landing/netlify.toml`, including `/own`: the owner's download link to `Islet-Update-X.exe`, which the site doesn't count.

## Signing

The workflow's SignPath signing steps stay off until the repo secrets `SIGNPATH_API_TOKEN` and `SIGNPATH_ORGANIZATION_ID` are set. Once they are, the signed installer replaces the unsigned one and `build/rehash.js` recomputes the hashes in `latest.yml`.
