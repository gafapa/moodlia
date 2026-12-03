# Corrector 0.2.14 publication - 3 December 2026

The English and Spanish Corrector pages now link to the v0.2.14 GitHub release
and its `moodlia-corrector-0.2.14.zip`. 0.2.14 restarts an automatic correction
that a late Moodle update of the next student's page had cancelled; the page
description is unchanged apart from the version. `/privacy/corrector.html`
covers version 0.2.14 with no other change. This publication does not establish
Chrome Web Store approval of 0.2.14.

## Deployment

The export was built from `main` at the merge of the pull request (9fd7c8c),
with no local changes. The canonical copy in the management workspace was
replaced with the export (179 files), and the static-sites content workflow
created `/opt/docker/backups/static-sites/moodlia.com-20261203T000748Z.tar.gz`
and reported `container_recreated=false`.

`node tools/verify-publication.mjs https://moodlia.com/` verified all 179 public
files byte for byte and ten clean HTTPS routes. The HTTP redirect probe timed
out, as in earlier publications. The live policy's SHA-256 is
`d7a1d1999258030abfc848b42c2c2145062ce9f366332de0b80abd65fed2458c`.
