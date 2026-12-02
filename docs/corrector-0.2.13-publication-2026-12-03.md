# Corrector 0.2.13 publication - 3 December 2026

The English and Spanish Corrector pages now link to the v0.2.13 GitHub release
and its `moodlia-corrector-0.2.13.zip`. The description says that teacher
criteria apply by scope (course criteria to the whole course, task criteria to
all its students, student criteria to that student in every task) and that, with
Ollama, the evidence sent per call is sized to the model context. The
rendered-site test checks the 0.2.13 links.

`/privacy/corrector.html` covers version 0.2.13 (last reviewed 3 December
2026). Its only content change: teacher criteria are saved by course, assignment
and student and are never copied into another course or assignment (until
0.2.12 the last course and assignment criteria were copied as defaults). The
site's canonical link, description and policy navigation were kept, and the
policy body matches the extension's `marketplace/privacy-policy.html`. This
publication does not establish Chrome Web Store approval of 0.2.13.

## Deployment

The export was built from `main` at the merge of the pull request (347036b), with
no local changes. The canonical copy in the management workspace was replaced
with the export (179 files), and the static-sites content workflow created
`/opt/docker/backups/static-sites/moodlia.com-20261202T233539Z.tar.gz` and
reported `container_recreated=false`.

`node tools/verify-publication.mjs https://moodlia.com/` verified all 179 public
files byte for byte and ten clean HTTPS routes. The HTTP redirect probe timed
out, as in earlier publications. The live policy's SHA-256 is
`55ffa7146af4176d061c343af76aa7e63b6107fefd58e1be5430d40b9d896d8d`.
