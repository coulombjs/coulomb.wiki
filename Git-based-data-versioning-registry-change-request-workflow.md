Proposal/change request should just be a regular commit[0].

What makes it a CR would be review: an external data item that points to that commit and keeps relevant information (decision, any comments, etc). An elegant way to link reviews to commits could be using commit hash.

If we need to correct something, e.g. retroactively update data schema[1], rewriting history is possible (with a low-level API, we can create arbitrary commits, including with arbitrary timestamp in the past).

A commit could contain changes to multiple items, which many existing registry change request workflows use.

## Potential issues

* Ideally, since reviews link to commits, registry information including reviews should be decoupled from the data (kept in a separate repository).

  This would simplify maintenance, e.g. if registry repository needs to be changed in a substantial way (possibly altering Git commit hashes) data repository and its history would stay the same.

  Naturally, this would mean that any changes recorded during review workflow cannot themselves be subject to review workflow, which is a welcome constraint.

* If data repository’s history is rewritten, commit hashes would likely change, in which case registry’s review links would break.

  As one workaround, there could be an intermediate step during history update: keep track of commits referenced by reviews, and update each review to point to new hash for commit under review.

[0] Ideally, like with Git PRs, it could be a range of commits, but for simplicity it could start with a commit.

[1] Hypothetically. This should not be required, since schema migrations should be recorded as part of repository history.