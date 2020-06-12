Proposal/change request should be a commit.

Then, a review would point to that commit, and record relevant information (review decision, any comments, etc). An elegant way would be using commit hash.

If we need to correct something, e.g. retroactively update data schema[0], rewriting history is possible (with a low-level API, we can create arbitrary commits, including with arbitrary timestamp in the past).

## Potential issues

* If history is rewritten, commit hashes would likely change, in which case review links break. As one workaround, there could be an intermediate step during history update: keep track of commits referenced by reviews, and update each review to point to new hash for commit under review.

[0] Hypothetically. This should not be required, since schema migrations should be recorded as part of repository history.