# Never publish a file from inside a workflow

A workflow that decodes an embedded copy of a tracked file - a base64/gzip blob, or a heredoc - and then commits it is a trap with a run button. The copy is frozen at the moment somebody pasted it. It does not track the file it overwrites, nothing in CI compares the two, and when the workflow runs it replaces every later change to that file with the snapshot, in one commit that looks like ordinary work and passes review because there is no diff to review.

Five workflows in `.github/workflows/` did exactly this with `backend/src/pilots.js`, `backend/test.mjs` and `backend/src/worker.js`. When they were read on 24 December 2026, four of the five embedded `pilots.js` copies were already stale - 9, 14, 24 and 28 changed lines - and every embedded `test.mjs` was 8 to 10 KB smaller than the real one. One carried the retired 0.65 payout rate against the 0.70 the code and the copy now state. A single dispatch would have reverted that work and pushed it straight to `main`.

Do it the other way: change the file in a branch and open a pull request, so the change is visible and reviewable. If the intent is a rule rather than an edit - keep a slot alive, require a signature, refuse a transition while a flag is off - write it as a test in `backend/test.mjs` or as a step that reads the file, and let it fail loudly. A rule that exists only inside a gzipped blob is a rule nobody can read, review, or keep true.

Deleted on 24 December 2026, for the record:

- `.github/workflows/enforce-slot-invariant.yml`
- `.github/workflows/fix-founding-pilot.yml`
- `.github/workflows/implement-founding-pilot.yml`
- `.github/workflows/model-cold-start.yml`
- `.github/workflows/require-signed-pilot.yml`
