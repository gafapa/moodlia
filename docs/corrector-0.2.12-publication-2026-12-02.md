# Corrector 0.2.12 publication - 2 December 2026

The English and Spanish Corrector pages now link to the v0.2.12 GitHub release
and its `moodlia-corrector-0.2.12.zip`. The description mentions the progress
and speed of each AI call and the panel that adapts to wide, medium and narrow
screens. The rendered-site test checks the 0.2.12 links and that 0.2.8 no longer
appears on those pages.

`/privacy/corrector.html` was replaced with the 0.2.12 policy from the
extension's submission materials, keeping the site's canonical link,
description and policy navigation. It now covers version 0.2.12 (last reviewed
2 December 2026), the 10-minute in-memory cache of statement files and ZIP
archives, the saved side panel width and the usual reading speed of each model.
This publication does not establish Chrome Web Store approval of 0.2.12.

The pull request's CI first failed on `npm audit --audit-level=critical`: a
critical advisory for `cross-spawn` 7.0.0-7.0.6 (GHSA-ghv9-86vm-4v8m, command
injection on Windows) was published after the last green run. `npm audit fix`
updated the lockfile without breaking changes (`cross-spawn` 7.1.2, a development
dependency through ESLint); `npm run check` still passed all 17 tests.

## Deployment

The export was built from `main` at the merge of the pull request (48fba02),
with no local changes. Compared with the canonical copy, the Corrector pages and
their RSC payloads changed as expected; every other page changed only in the
inline font CSS that the build downloads from Google Fonts (one Unicode range),
and two new font folders were added. No file was removed. The canonical copy in
the management workspace was replaced with the export, and the static-sites
content workflow created
`/opt/docker/backups/static-sites/moodlia.com-20261202T011042Z.tar.gz` and
reported `container_recreated=false`.

`node tools/verify-publication.mjs https://moodlia.com/` verified all 179 public
files byte for byte and ten clean HTTPS routes. The HTTP redirect probe timed
out, as in earlier publications. The live policy's SHA-256 is
`d68d51988e7ae35a0f98935a53ccd9248282e8b5479d628270107681a39d564d`.
