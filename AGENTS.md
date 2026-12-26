# Working on arenmarcoosi.com

Keep work within `aremar2k2/arenmarcoosi.com` and preserve existing changes.
Before editing, verify the origin, working branch, base commit and intended target.
This site's Cloudflare Pages project is `arenmarcoosi-com` in the
**Aren Marcoosi Personal Website** account. Its production branch is `main`.
Keep other projects, game assets, private files and secrets out of this work.

## Independent review

Follow this workflow for every code change and every production release candidate.

1. Assign a reviewer for this project who is separate from the implementer.
   Keep paused specialists paused. If independent review is unavailable, say so
   and withhold release readiness.
2. Give the reviewer the owner's request, acceptance criteria, project boundaries,
   verified base commit, exact candidate (commit or complete identified diff),
   relevant tests and supporting evidence, and release restrictions.
3. The reviewer works read-only. Independently compare the candidate against the
   verified base, inspect the diff and evidence against the acceptance criteria,
   and rerun relevant read-only checks. Report blockers, each check rerun and its
   result, and any gaps, including checks that could not be run.
4. The implementer fixes blockers and supplies the updated candidate and evidence.
   The reviewer must recheck every updated candidate. Report release readiness
   only after the reviewer has checked the exact candidate and cleared all blockers.

## Owner approval and pull requests

Review never grants owner approval. Follow all owner approval requirements.
Obtain explicit owner approval before deploying and before changing DNS.
Whoever opens a pull request owns it until it is ready to merge.
