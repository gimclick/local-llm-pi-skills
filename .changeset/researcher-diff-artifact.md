---
"mattpocock-skills": patch
---

`code-review` and `implement` now hand the reviewers the committed diff through a verified file artifact instead of a pasted diff. The parent writes the resolved `merge-base..HEAD` diff to `.pi/review-<head-sha>.diff`, checks it against `git diff --stat`, and only then launches a reviewer, which reads the file in full with `read` and reports partial coverage for anything it cannot read. A missing, empty, or mismatched artifact stops the review before any reviewer runs. The artifact is deleted after both axes report, and `.pi/` is gitignored.
