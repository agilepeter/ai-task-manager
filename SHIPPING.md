# Shipping AI Task Manager

Where distribution stands, and what each remaining step needs. Checked 2026-09-28.

## Works today

- `npm run tauri build -- --bundles app,dmg` produces `AI Task Manager.app` and a `.dmg` under
  `target/release/bundle/`. Verified on an Intel Mac.
- `.github/workflows/release.yml` builds macOS (universal) and Windows installers for a `v*` tag
  and attaches them to a **draft** release, together with the updater artifacts (`.sig` files
  and `latest.json`) now that `createUpdaterArtifacts` is on. The repository is public, so the
  runners cost nothing; a `workflow_dispatch` run builds without creating a release and is the
  way to rehearse.
  Both legs have been rehearsed green (2026-09-24). macOS produces `AI Task Manager_0.1.0_universal.dmg`
  plus the updater pair `AI Task Manager.app.tar.gz` / `.sig`; Windows produces the `.msi` and the
  NSIS `-setup.exe`, each with its `.sig`. `latest.json` is written when a tag creates the draft release.
- Update signing key: ours (`minisign 6CDFF96385CA8101`). The public half is in
  `src-tauri/tauri.conf.json` (verified byte-for-byte against the key file). The private half is
  password-encrypted and lives in `~/.tauri/` on the build Mac and in the repository secrets
  `TAURI_SIGNING_PRIVATE_KEY` / `TAURI_SIGNING_PRIVATE_KEY_PASSWORD` (write-only). It is backed up
  in two places on purpose, neither holding both halves: the encrypted key and its public half in
  the owner's iCloud Drive (`Backups/ai-task-manager-signing/`), the password in the owner's
  private R2 bucket (`empire-git-backups/ai-task-manager-signing/`). Losing all of these means no
  installed copy can ever accept an update again.
- The update feed is wired: `updater_endpoint_strings` and `tauri.conf.json` both point at
  `https://github.com/agilepeter/ai-task-manager/releases/latest/download/latest.json`, which
  has resolved since v0.1.0 was published.
- **v0.1.0 was published on 2026-09-24** from tag `v0.1.0` (commit 99c7d84): `release.yml` built
  both legs from the tag, the draft's assets were checked (installers, `.sig` files,
  `latest.json` naming both platforms with non-empty signatures), then the draft was published
  and the feed URL verified to resolve. Every later release follows "Cutting a release" below.
- **v0.1.1 was published on 2026-09-25** from tag `v0.1.1` (commit ae37786, run 36189989082) by the
  same recipe, and the site's embedded demo and llms rows were refreshed with
  `scripts/sync-demo-to-site.sh` in the same pass (the step 0.1.0 had skipped).
- **v0.1.2 was published on 2026-09-26** from tag `v0.1.2` (commit 2231ca3, run 36260026506),
  the first release the `publish` job published by itself: it checked the draft (the three
  installers, `latest.json` at version 0.1.2 with all seven platform entries signed and pointing
  at this tag, a dated CHANGELOG section), composed the notes, published, and confirmed the
  feed redirect and every installer URL. Confirmed by hand afterwards as intended: the release
  page read correctly, and the downloaded dmg mounted as the 0.1.2 bundle.

- **v0.1.3 was published on 2026-09-28** from tag `v0.1.3` (commit 714997a, run 36442432786)
  by the `publish` job, after CI passed on the same commit. Checked afterwards: the three
  installers and the update feed answer, the feed names version 0.1.3 with all seven platform
  entries signed, and the product page, its demo and its changelog page show 0.1.3. The
  product page's Version cell and its two download links are not written by
  `scripts/sync-demo-to-site.sh` and were brought to 0.1.3 by hand.

- **v0.1.4 was published on 2026-09-28** from tag `v0.1.4` (commit b1145b7, run 36493227524)
  by the `publish` job, after CI passed on the same commit. Checked afterwards: the three
  installers and the update feed answer, the feed names version 0.1.4 with all seven platform
  entries signed, and the product page, its demo and its changelog page show 0.1.4. This was
  the first release where `scripts/sync-demo-to-site.sh` wrote every place the page states a
  version. The page's screenshots were retaken with `scripts/make-product-shots.mjs` and
  converted with `cwebp -q 82 -m 6`; that step is by hand and belongs to any release that
  changes what a screen looks like.

- **v0.1.5 was published on 2026-09-28** (03:42 UTC on the 29th) from tag `v0.1.5` (commit
  be20883, run 36517855508) by the `publish` job, after CI passed on the same commit. A small
  keyboard release. Checked afterwards: the three installers and the update feed answer, the feed
  names 0.1.5 with all seven platform entries signed, and the product page, its demo, its
  changelog page and its twelve screenshots show 0.1.5. `docs/promo.png` was retaken for the
  first time since 0.1.0.

- **v0.1.6 was published on 2026-10-06** (00:33 UTC on the 7th) from tag `v0.1.6` (commit
  f19e53b, run 37551680867) by the `publish` job, after CI passed on the same commit. Budgets per
  agent with a runaway rule, time at the limit, and client budgets that count the whole month on
  the 31st; the unused-server finding built for this release was held back and is not announced.
  Checked afterwards: the three installers and the update feed answer, the feed names 0.1.6 with
  all seven platform entries signed, and the product page, its demo, its changelog page and its
  twelve screenshots show 0.1.6; `docs/promo.png` was retaken. First release whose user-agent and
  seat report carry the app's version: `crates/core/Cargo.toml` is now a third manifest to bump,
  and a test holds it equal to the app's.

- **v0.1.7 was published on 2026-10-15** (13:39 UTC) from tag `v0.1.7` (commit 009928b, run
  38742713193) by the `publish` job, after CI passed on the same commit (run 38741831415) and on
  the bump commit under it (run 38739154840). The macOS 27 tray fix from PR #2 (issue #1, the first
  outside report): tauri 2.12.4 with tray-icon 0.25.1, the Windows-only `webview2-com` /
  `windows-core` pins held equal to wry's, and `ci.yml` now also runs on pull requests. Checked
  afterwards: the three installers and the update feed answer, the feed names 0.1.7 with all seven
  platform entries signed, and the product page, its demo, its changelog page and its twelve
  screenshots show 0.1.7; `docs/promo.png` was retaken. Not verified on a macOS 27 machine; the
  reporter was asked to confirm.

- **v0.1.8 was published on 2026-11-04** (21:14 UTC) from tag `v0.1.8` (commit f104c21, run
  41912168211) by the `publish` job. A dependency-only release: the lockfile that cleared fifteen
  RustSec advisories (rustls, rustls-webpki, webpki-roots, and zip 9 through tauri-plugin-updater
  2.14.1), no app code changed. The product page's version spots and the changelog page were
  regenerated with `scripts/changelog-page.py` alone, so the demo rebuild in step 4 and the images
  in step 5 were skipped: the page's embedded demo and its screenshots went on reading 0.1.7 until
  0.1.9 rebuilt them.

- **v0.1.9 was published on 2026-12-02** (23:23 UTC) from tag `v0.1.9` (commit 09f8a65, run
  46992207121) by the `publish` job, after CI (run 46981558939) and the Audit (run 46981558984)
  passed on the same commit. Dependency-only again, clearing the four advisories the weekly Audit
  had failed on since 2026-11-16: SQLite 3.54.1 (libsqlite3-sys 0.39.1 through rusqlite 0.41, the
  one manifest change), url 2.5.9, cookie 0.18.3 and quinn-udp 0.5.16. Checked afterwards: the
  three installers and the update feed answer, the feed names 0.1.9 with all seven platform
  entries signed, and the downloaded dmg mounts as the 0.1.9 universal bundle with SQLite 3.54.1
  in its binary. Steps 4 and 5 were run in full, so the product page, its demo, its changelog page
  and its screenshots show 0.1.9, and `docs/promo.png` was retaken; the site's llms rows and
  sitemap dates, last touched at 0.1.7, were brought current.

## Not yet on, and why

1. **Update checks are opt-in and off by default.** A Settings toggle (`updateChecks`) turns them
   on; until a user does, the app makes no update request at all, which is what the privacy
   notes promise. The switch replaces the old build-time constant. Enabling it before a release
   exists is harmless: a 404 from the feed is a logged non-event.
2. **macOS Gatekeeper rejects an unsigned app** (`spctl`: "no usable signature"). Needs an Apple
   Developer ID Application certificate, which only the owner can obtain: enroll in the Apple
   Developer Program (developer.apple.com, yearly fee, identity check with the owner's Apple ID),
   create a "Developer ID Application" certificate, export it as a `.p12`, then add six repository
   secrets — `APPLE_CERTIFICATE` (the `.p12`, base64), `APPLE_CERTIFICATE_PASSWORD`,
   `APPLE_SIGNING_IDENTITY`, `APPLE_ID`, `APPLE_PASSWORD` (an app-specific password),
   `APPLE_TEAM_ID`. The release workflow already reads all six and signs and notarizes with no
   edits. Until then a user opens the app once, lets macOS block it, and allows it under
   System Settings > Privacy & Security > Open Anyway (right-click > Open stopped working in
   macOS 15), or runs `xattr -dr com.apple.quarantine "/Applications/AI Task Manager.app"`.
3. **Windows SmartScreen** warns on unsigned installers. Needs a code-signing certificate (an OV
   certificate from a CA, or Azure Trusted Signing) and the matching `bundle.windows` settings in
   `tauri.conf.json`. Nothing is set up; nothing in the code blocks it.

## Cutting a release

1. Add a dated `## X.Y.Z - YYYY-MM-DD` section to `CHANGELOG.md` (not "Unreleased": the
   publish job below refuses to run without one), bump `version` in `package.json`,
   `src-tauri/tauri.conf.json`, `src-tauri/Cargo.toml` and `crates/core/Cargo.toml` (the HTTP
   user-agent and the seat report say the core crate's version, and a test in the app crate
   holds it equal to the app's; `crates/agent` and `crates/collector` stay at their own), commit.
2. `git tag vX.Y.Z && git push --tags`. The workflow builds both platforms and opens a draft
   release with the installers, the `.sig` files and `latest.json`, same as before.
3. Watch the run. A final job downloads the draft's own `latest.json` and checks it against
   the draft's actual assets: the version matches the tag, every platform's `url` points at a
   file really on the draft with a non-empty `signature`, and the dmg, the setup exe and the
   msi are all present. It then checks that `CHANGELOG.md` has that dated section, and only
   then writes release notes (the install instructions plus that section) and publishes the
   release itself. Any check failing leaves the draft as a draft and fails the job loudly
   instead of publishing something wrong. `scripts/verify-and-publish-release.sh vX.Y.Z
   --dry-run` runs the same checks by hand against an existing draft and prints the notes
   without publishing, which is also how to diagnose a run that failed. Fix whatever it
   named, then re-run the publish job from the Actions tab, or run the script by hand
   (without `--dry-run`) against the still-draft release -- a failed check leaves the
   draft exactly as it was, so nothing needs re-tagging or re-pushing. v0.1.2 was the first
   tag through this job and was confirmed by hand; later tags need only a glance at the
   release page after the job reports it published.
4. Refresh the site's embedded demo and its SEO files: `scripts/sync-demo-to-site.sh`
   rebuilds the demo itself, copies `dist-demo/` into
   `staasfund/task-manager/demo/` and bump the page's iframe `?v=`; bring the AI Task
   Manager rows in the site's `llms.txt` and `llms-full.txt` current by hand. Skipping
   this step after 0.1.0 left the site showing a stale demo build. The same script
   also regenerates the changelog page and keeps every version-specific spot on the
   product page current for the tagged release: the what's-new strip, the Version
   cell's own number and its "See what changed" link, the "Version X.Y.Z is on
   GitHub Releases for" sentence, the two direct download links, and the JSON-LD
   softwareVersion. `scripts/changelog-page.py --check` is the drift gate for all of it.
5. Retake the images when a screen changed: `scripts/make-product-shots.mjs` takes the
   product page's twelve shots and the README's own image from the browser demo (its
   header says how to run it). Convert the twelve with `cwebp -q 82 -m 6` into the site's
   `task-manager/shots/`, and copy `promo.png` over `docs/promo.png`. Every image carries
   the version in its footer, so a stale one can be seen at a glance: `docs/promo.png`
   showed v0.1.0 through five releases because no step named it.
   That footer makes every release one that changed a screen, a dependency-only one included:
   0.1.8 skipped steps 4 and 5 and left the page's demo and images reading 0.1.7 beside a page
   that said 0.1.8.

## Still upstream's

- `docs/upstream-changelog.md` is Pane's history, kept for attribution.
