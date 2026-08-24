# `site/` — the contents of the `chromaticeartraining.github.io` repo

This folder is **not part of the app build**. It is the source of truth for a
separate public GitHub Pages repo, mirrored by hand exactly like
`public/legal/` — editing a file here does **not** update the live site.

Upload the *contents* of this folder (not the folder itself) to the root of a
repo named **exactly `chromaticeartraining.github.io`**.

That name is load-bearing and is *not* the pattern `chromatic-legal` uses. A repo
whose name matches `<account>.github.io` is GitHub's special "user/org site" and
serves at the domain root; every other repo is a "project page" served under
`/<repo-name>/`:

| Repo | Serves at |
|---|---|
| `chromatic-legal` | `chromaticeartraining.github.io/chromatic-legal/` |
| `chromaticeartraining.github.io` | `chromaticeartraining.github.io/` |

Android fetches Digital Asset Links from `https://<host>/.well-known/assetlinks.json`
— always the host root, never a subpath, and not configurable. So a project repo
cannot verify App Links, whatever it contains.

The two repos coexist: creating this one does not affect `chromatic-legal`, and
the privacy policy URL already filed with Play stays valid. Note you only get one
root site per account.

| File | Why it exists |
|---|---|
| `.nojekyll` | Without it Jekyll strips every dot-folder, and `/.well-known/` 404s. |
| `.well-known/assetlinks.json` | Android App Links verification. **Both fingerprints are placeholders** — see below. |
| `s/index.html` | Landing page for shared exercise links. Carries its own `og:` tags. |
| `index.html` | Site root, so the domain is not a 404 and the footer link resolves. |
| `og-image.png` | Copied from `public/og-image.png`. Both landing pages reference it absolutely. |

## The fingerprints are already filled in

`.well-known/assetlinks.json` carries both, and neither is a secret — a certificate
fingerprint is public by design:

| Key | SHA-256 | Why it is listed |
|---|---|---|
| Play app signing | `E2:46:01:AF:…:3E:61:3B` | Google re-signs the AAB, so this is what real users' devices verify. |
| Upload | `99:F5:C2:47:…:BF:69` | So builds sideloaded during testing verify too. |

Re-read them if the app signing key is ever reset (Play Console → Test and release
→ Setup → App integrity) or the upload keystore is rotated. Verification is checked
at **install** time, so after changing this file the app must be reinstalled or
re-verified — reopening it will not re-check.

Full walkthrough and device testing: `docs/TODO/09-share-links.md`.
