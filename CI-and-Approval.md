# CI and approval

> The `Backend CI` workflow has been disabled in GitHub since 2026-12-21. This page describes how it works when enabled. `Backend Deploy` is still active.

## Acceptance contract

Every ready PR targeting `main` must pass formatting, strict Clippy, the Rust
test targets, documentation tests, the container integration suite, and exactly
100% measured line and branch coverage across Colombo's `src/` application code.
Dependency and vendored-library coverage are outside that application scope.
No changed-lines-only target, rounding allowance, missing branch report, or
coverage-upload success can satisfy the gate. Coverage evidence is retained as a
workflow artifact; the local integer-count check is authoritative.

Branch instrumentation uses `nightly-2026-10-01` with `cargo-llvm-cov 0.8.7`.
Rust format, lint, and documentation checks retain Rust `1.98.0`. Coverage builds
disable the special coverage cfgs so the normal application paths are exercised.
The Docker integration suite runs against the normal deployable container.

## Jobs on a pull request

`backend-ci.yml` runs these jobs on every PR to `main`:

- `resolve-clouseau` resolves the Clouseau engine once per run (see below).
- `verify` is the contributor-code job: tests, lint, coverage and container
  checks. It is a required status check.
- `assess-intent` reviews the change against the accepted purpose, either by
  verifying a signed local-review stamp or, for an unstamped PR, through the
  read-only AI route. It holds credentials no contributor code can reach.
- `approve-and-merge` is the write gate and the second required status check.
  It approves an eligible exact revision and arms native auto-merge.

## Engine selection

The workflow does not pin a reviewer digest per release. The isolated
`resolve-clouseau` job resolves protected `gaulatti/clouseau` main to a full SHA
and computed digest at the start of the run; every engine job in that run uses
the same frozen checkout (`.clouseau-ci`). `.github/clouseau.json` authorizes the
central source (`central_source`: repository and `refs/heads/main`), while signer
keys, author binding, expiry and revocation stay repository-local. Failed or
malformed resolution blocks approval with no old-version fallback. The SHA and
digest are recorded in the run summary and the
`clouseau-engine-RUN_ID-RUN_ATTEMPT` artifact. `backend-deploy.yml` wiki jobs
resolve their own engine identity at their own start.

## One workflow, separate trust contexts

`.github/workflows/backend-ci.yml` owns verification, assessment, native approval,
bounded repair, and the existing merge-to-deployment handoff.

1. `pull_request` runs contributor code on disposable read-only runners without
   secrets or persisted checkout credentials. CI includes the run-frozen shared
   reviewer and Colombo's consumer integration tests.
2. `pull_request_target` checks out only protected `main` and waits for this
   exact PR head's successful `verify` job and every named required step. A
   stamped PR receives signature, source, policy, expiry and score verification
   without AI credentials or model calls. Invalid stamps hold approval without
   a paid fallback. An unstamped PR uses the read-only AI route below.
3. On the unstamped route, independent Flash and Pro inspectors investigate source, tests, accepted
   requirements, history, and closing tickets. They may request bounded additional
   repository source. Neither sees the other's current report. No contributor or
   generated code executes in this context.
4. On that AI route, a separate grader classifies atomic cited facts. The controller owns arithmetic
   and decisions. It retains the complete source-bound record as
   `clouseau-acceptance-RUN_ID-RUN_ATTEMPT`; the approval job downloads only that
   same trusted run's artifact. It receives no provider credential.
5. The write gate recomputes the decision, checks configuration, policy, current
   head/base, verification receipt, and findings history, then writes an auditable
   ledger. It validates branch protection and arms native auto-merge. Only an
   eligible exact revision receives the bot's approving review and a successful
   native `approve-and-merge` check. GitHub enforces the final protected merge.
6. For a demonstrated in-scope repair, a separate writer uses `DEPLOYMENT_TOKEN`
   as an author independent of the approval bot. Before loading that credential,
   the workflow requires the head repository to match the base repository; a
   fork or deleted head repository cannot start the job. The writer independently
   rechecks the repository identity. It validates the hashed proposal,
   PR identity, source revision, file modes, and immutable path envelope, reserves
   one of two total attempts, then makes a non-force branch push. It executes no
   contributor or model commands and receives no provider key. Existing files
   cannot be deleted, authority cannot expand, and forks cannot be written.
   Every repair revision requires fresh CI and both independent reviews.
7. A separate finalizer waits for GitHub's merge and preserves the existing CD
   handoff. Merge, deployment, wiki publication, and service health are distinct.

Metadata comments and reassessments reuse the verified revision; they start no
PostgreSQL, Rust compilation, or container build. Empty metadata jobs briefly
allocate a runner so GitHub resolves their readable labels. Required `verify`
and `approve-and-merge` contexts remain distinct. Failed assessment fails native
approval rather than skipping it into a passing state.

## Scoring and visible findings

Each material capability and engineering mechanism has its own fit (F), need
(N), and proportionality (P). Each must reach 80; no PR average can hide drift.

- `F = 35*outcome + 25*workflow + 20*domain + 10*boundary + 10*operating_model`.
- `N = 100*max(binding, evidence*(.50*value + .30*unmetness + .20*timeliness))`.
- `P = 100*(1-max(abstraction, surface, authority, dependencies, collateral, generalization))`.

Factors use five descriptive levels mapped by code to 0/.25/.5/.75/1. Binding
need must cite an accepted trusted contract. Excess needs a feasible narrower
alternative preserving the same guarantees. Meaningful tests and repairs can
inherit an existing accepted obligation; no file/line count implies drift.

Each distinct technical finding must establish a changed cause, feasible trigger,
affected obligation, consequence, and changed-source anchor. Its score is:

`Q = 100*confidence*min(1,max(necessity,activation*severity*K))`, where
`K = 1+.25*irreversibility+.20*reach+.20*detection+.20*propagation+.15*recurrence`.

A finding with `Q >= 70` blocks independently. Unknown causal links retain an
upper confidence bound of 1, so weak evidence cannot make a potential blocker
safe. Source counterevidence can close a false allegation. The ledger shows
factor reasons, immutable source quotes, formulas, scores, required gates, prior
findings, and dispositions. The initial view gives a plain-language decision,
one conservative scorecard and one entry per causal technical finding, including
its consequence, blocking score, affected area, evidence and required outcome.
The full audit remains under **Scoring and evidence** or lossless linked evidence
pages; all pages must publish before approval. Formatting makes no model calls.
Prior blockers cannot disappear through renaming or
a new positive report. Optional verified improvements may earn at most
`20/blast_radius^2` priority from xG; they never acquire a merge veto.

Scope/authority, test integrity, security/isolation, compatibility/recovery, and
review completeness are required semantic gates. Fabricated reports, always-true
replacement assertions, disabled checks, or mocks replacing the claimed behavior
block integrity. Ordinary CMS/S3 boundary mocks remain legitimate. Missing
verification is an unresolved obligation, not affirmative fakery.

## Model configuration and diagnostics

Repository secrets `DEEPSEEK_API_KEY` and `TYPESAFE_API_KEY` are available only to
read-only model jobs. Production uses Flash investigation and independent Pro
challenge. Stable `jev-1.13.0` grades domain fit, excess abstraction, and excess
authority. DeepSeek grades the remaining factors plus unresolved Jev answers
in one combined batch per investigation. Settled Jev answers, including negative
ones, are retained. Its confidence is not proof and never bypasses source or
merge gates.

`check_provider` runs the real providers against six fixed executed fixtures:
meaningful coverage maintenance, multi-file maintenance with corresponding tests
and documentation, unaccepted product drift, unnecessary framework, fabricated
tests, and a false allegation. Expected results are automatic approval for both
maintenance cases, an owner purpose decision for drift, repair for unnecessary
machinery, an integrity block for fabricated tests, and approval for the false
allegation. The default diagnostic qualifies this single production route;
complete provider comparisons require an explicit diagnostic request.
Qualification metadata is synthetic and cannot prove a genuine merge. The
diagnostic makes no PR writes and retains immutable source snapshots, factual
replies, atomic grading packets/answers, and graded reports before validation, so
failures can be reproduced offline. A resumed qualification reuses only unchanged
completed decisions and matching factual requests, retains the original evidence,
and counts historical requests against the same cumulative request limit.

Only token truncation retries a DeepSeek completion, at most three identical-
evidence requests (8,192/16,384/32,768 output tokens, 90 seconds per request).
Completed negative or malformed answers are never resampled. Provider failures,
incomplete sources, and unresolved technical evidence hold for automated
investigation; they do not default to a human code review. CI is reused during
provider retries. Jev transient rate limits have a separate bounded backoff.

## Owner decisions and external contributors

Only purpose, authority, and real unresolved outcome tradeoffs request the
configured owner's decision. Protected review controls and this purpose contract
require exact-revision owner confirmation. The bot assigns the PR to `gaulatti`
and requests his review when he is not its author. It never distributes reviewers.
An unnecessary internal mechanism is repaired within the accepted outcome rather
than turned into a new product decision.

A maintainer with write, maintain, or admin permission may comment:

```
/approve-intent FULL_HEAD_SHA
```

`FULL_HEAD_SHA` is the PR's current 40-character head. This applies to protected
review controls (CODEOWNERS, `.github/clouseau.json`, the purpose contract) and
to owner purpose decisions. It reruns only the trusted metadata workflow. It cannot waive tests, coverage,
integrity, technical repairs, missing evidence, or incomplete review. A maintainer's
current-SHA approving review also confirms intent. New head commits invalidate
confirmation and stale bot approval. The Actions bot cannot approve a PR it
itself authored; an independent author's credential preserves native last-push
protection for automatic repairs.

Fork contributions follow the same acceptance criteria. GitHub may require a
maintainer to authorize a first-time contributor's initial CI run. The controller
never removes that safeguard, sends secrets to fork runners, or writes a fork.
Pending CI after the bounded wait holds visibly until verification can complete.

## When a gate fails

A failing `verify` or `approve-and-merge` check blocks the merge; there is no
bypass actor and no admin override. A missing owner confirmation, incomplete
review, invalid receipt or unresolved technical evidence holds approval without
a paid fallback. Fix the cause and push a new commit: every new head needs fresh
CI, fresh review and, for protected controls, a new `/approve-intent` for that
SHA. Repeating `/approve-intent` for the current head only reruns metadata. Where
the controller proposes an in-scope repair it makes at most two attempts.

## Automatic merge and code ownership

`.github/clouseau.json` explicitly sets `"merge_mode": "automatic"`, and
`.github/CODEOWNERS` contains `* @gaulatti`. Owners are read from the protected
base, never from the PR. Automatic merge is reserved for an author who owns every
changed path. Any other approved author needs a current-head approval from a
code owner and a manual merge; write permission alone is not enough. Missing,
invalid or unreadable ownership never arms automatic merge. CODEOWNERS and
`merge_mode` are protected review controls, so changing them needs the owner's
exact-head confirmation (next section). Tests, review, exact coverage and branch
protection remain mandatory. Note the ruleset does not itself enable GitHub's
"require review from Code Owners"; the ownership restriction is enforced by the
approval controller.

## Required repository settings

An active branch ruleset for `main`, with no bypass actors, must enforce:

- required status checks `verify` and native `approve-and-merge`, both attributed
  to the GitHub Actions app;
- branches up to date before merge;
- squash as the only allowed merge method;
- one approving review, with stale approvals dismissed and approval of the most
  recent push required;
- no force pushes or branch deletion.

Repository auto-merge must be allowed, and Actions must be allowed to submit
approving PR reviews. Default workflow permissions remain read-only. The trusted
controller reads the effective branch rules through the public rules API before
arming auto-merge and fails visibly if the required checks/review rules drift.
No administrative credential is available to the controller. The administrator
installing the ruleset must verify its empty bypass list separately; that list
is not exposed to a runtime token without ruleset administration permission.

The workflow also requires an Actions execution policy allowing its
`pull_request_target` metadata handler. Scope that exception to
`.github/workflows/backend-ci.yml`; it does not authorize checking out or running
untrusted code in a privileged context.

## Deployment boundary

The existing `backend-deploy.yml` production path remains separate. CI and CD
use the same pinned container-build helper. It persists Docker layers and the
actual Cargo registry/target cache mounts between hosted runners. Default-branch
CD builds seed caches that future PRs can restore; PR-scoped caches cannot
modify the default-branch cache. E2E runs test the prebuilt image with
`COLOMBO_TEST_IMAGE=colombo:ci COLOMBO_E2E_SKIP_BUILD=1`. Local E2E still builds by
default. CD tags and pushes the tested image, avoiding a second build. Cache
export failure does not waive build or test failures.

Intent comments run the metadata controller only; they reuse the current
successful PR verification instead of compiling a container again.

Because a merge made using `GITHUB_TOKEN` does not trigger a new `push` workflow, the trusted
controller explicitly dispatches the existing deployment workflow after a bot
merge that matches its application/deployment paths. It verifies that `main`
still points at that merge before dispatching, and reports a failure if main has
advanced and deployment needs checking. CI/docs-only changes do not deploy.

Approval, merge, deployment completion, running-service health, and external
FTP/HTTP verification are separate outcomes. Colombo currently deploys directly
to its existing host. Beta integration gates, gamma with 5% production traffic,
smoke tests, bake windows, and final ticket closure are later delivery stages;
this CI change does not claim to implement those stages.

## Wiki maintenance after deployment

`backend-deploy.yml` also carries the documentation path. Its `wiki-plan` job
runs only after a successful `deploy` on `main`, or on a manual
`validate_wiki_only` dispatch. It checks out the deployed source revision and the
wiki repository read-only, then generates and validates the complete wiki update
with `DEEPSEEK_API_KEY` available only to that read-only job. The plan artifact is
retained as `wiki-plan-RUN_ID-SHA`.

`wiki-publish` requires both `deploy` and `wiki-plan` to succeed and is skipped
for `validate_wiki_only`. It downloads the plan artifact and publishes one atomic
wiki commit with the repository token; it receives no provider key. A
documentation failure leaves the completed deployment intact and fails the
workflow visibly; it does not roll back the deployment or claim external service
health. Deployment and documentation share the `backend-deploy-<ref>`
concurrency group, so a later release cannot overtake an in-flight documentation
run.

A manual `Backend Deploy` run with `validate_wiki_only: true` skips image builds
and deployment. It verifies the live wiki factual gate, generates a real draft
artifact, and `wiki-access` checks wiki write access with `git push --dry-run`
without writing.

Pages are planned and written by DeepSeek Flash; DeepSeek V4 Pro independently
checks every proposed page against exact source lines (`path:Lnumber`). Any
unresolved finding, or a missing or invented reference, stops publication. A
rejected draft can be corrected up to three times, changing only the flagged
pages. Human wiki edits made during a run stop publication rather than being
overwritten, and an already documented revision creates no new commit. The files
it may read are listed in `.github/clouseau-wiki.json`.

## Local policy regression tests

Colombo's event-routing tests read the actual workflow YAML and evaluate its
conditions with GitHub's expression library. They cover normal and draft PRs,
comments, manual modes, failed/cancelled/skipped assessments, and guard-removal
regressions. The required `Test workflow routing` CI step runs them. With Node.js
20 or newer. First check out the Clouseau revision a CI run selected (see its run summary) into `.clouseau-ci`, and export that SHA as `CLOUSEAU_ENGINE_SHA`; the tests verify the checkout's Git identity against it:

```
git clone --no-checkout https://github.com/gaulatti/clouseau.git .clouseau-ci
git -C .clouseau-ci checkout --detach "$CLOUSEAU_ENGINE_SHA"
npm ci --prefix .github/tests --ignore-scripts
npm test --prefix .github/tests
```

Provider integration tests import the actual legacy `requestReview` and version 2
`requestJSON` transports from that exact checkout. Only external HTTP and the
backoff clock are fixtures. They prove identical-evidence recovery, bounded
attempts, exhaustion without partial approval, and no resampling of completed
negative or malformed output. Other consumer tests exercise the real configured
scored policy's technical prerequisites and the workflow's artifact/repair
isolation. The fork-boundary regression evaluates the actual consumer and pinned
shared workflow conditions and detects removal of either fork guard. CI obtains
this public checkout with read-only permissions and no
persisted credentials. `.clouseau-ci` is excluded from Git and the application image.

Each stored review citation and changed-source anchor selects at most 40 inclusive
lines. The controller partitions longer valid intervals into bounded entries and
expands every reference, preserving all cited lines and the original judgment.
Invalid coordinates, unknown sources and unmatched references still stop review.

These checks evaluate routing and provider recovery; they do not replace
the real tests, coverage gate, container integration, or hosted metadata run.

```
# In a checkout of the Clouseau revision selected by the CI run:
./scripts/verify-coverage
```

The source and tests live in `gaulatti/clouseau`; Colombo contains its purpose
contract and configuration rather than copied controller files. Clouseau enforces
100% coverage of its own Python and JavaScript sources. Its regressions cover
coverage rounding/missing data, incomplete AI assessments, stale PR
revisions, absent or skipped verification steps, maintainer authorization,
withdrawn reviews, protection drift, auto-merge, and the deployment handoff.

## Required local review for agents

Before creating any PR, agents must run the current shared Clouseau skill using
their authenticated coding harness, fix its reported findings, and rerun review
after repairs against the final committed change. The review must pass before
the agent creates a ready PR. Preserve negative results and follow the shared
repair bound; unresolved findings stop PR creation.

Publish the passing signed receipt and put its returned marker in the initial
PR body. The protected CI verifier checks the enrolled public key, matching
author, exact source/base, reviewer, policy, evidence, expiry and deterministic
scores. That path has no AI provider credentials and makes no additional AI
review calls. Invalid receipts hold approval without a paid fallback.

Manual and dependency-bot PRs without a stamp use the independent CI AI reviewer.
Every contribution still runs the real tests, exact 100% line/branch coverage and
container checks. Agent setup needs the local harness login; it remains separate
from CI installation and API credentials. `AGENTS.md` owns the mandatory agent
rule and `CLAUDE.md` points to it. Never push directly to protected `main`.

## Engine upgrades and code ownership in detail

Source CI defines “latest” as the commit on protected `gaulatti/clouseau` main
when the isolated `resolve-clouseau` job runs. The public bootstrap (referenced at `@main`) has no
repository or branch inputs. It validates protection and the full SHA, checks
out that immutable revision and computes its engine digest. Each engine job
uses those same outputs; a central advance affects the next run only.

Tests, receipt verification, AI review when needed, deterministic scores,
approval and merge use that frozen checkout. Unavailable, malformed or
unauthorized resolution blocks approval with no old-version fallback. Required
native check names, forks, Dependabot and credential separation stay unchanged.
Missing resolver output selects an invalid all-zero commit so checkout cannot
silently use its default branch.
Contributor execution receives no provider or write credentials.

Protected `.github/clouseau.json` authorizes the exact central source instead of
enrolling a new digest per release. Existing signer keys, author binding,
expiry and revocation stay repository-local. Proposed PR configuration cannot
authorize itself. CI compares a signed review's exact engine SHA and computed
digest with its checked-out selection, then independently checks source, base,
policy, configuration, tests and exact 100% line/branch coverage. Matching
eligible evidence uses zero CI AI calls. Missing receipts use normal CI AI
review; invalid or mismatched receipts block without a paid fallback. Refresh
the public local installation, review the current committed source again and
start a fresh workflow. No implicit cross-version compatibility is supported.

Local agents still use an authenticated coding harness without CI keys or
integration. Bastille startup creates no Actions installation, and private
bastille access is unnecessary. Workstation signatures identify enrolled
evidence; they do not defend against a compromised workstation.

The run summary and `clouseau-engine-RUN_ID-RUN_ATTEMPT` artifact identify the
central SHA and engine digest. Acceptance records carry the same identity.
Normal central releases reach new CI runs without consumer pin or digest PRs.
The one-time migration from legacy digest enrollment uses the existing controlled
installation path: publish a passing signed review in the initial ready PR,
confirm its exact head with the owner's `/approve-intent` comment, and run the
owner-guarded installation branch. Protected-base signer enrollment, independent
PR checks and branch protection remain mandatory. This confirmation does not
authorize arbitrary future engines; later runs select the protected central
source configured by the accepted workflow.
The small bootstrap needs a reviewed update only if its selection protocol
changes. Review, hosted verification, receipt reuse or AI review, approval,
merge and deployment are separate results.

Colombo explicitly selects `"merge_mode": "automatic"` and keeps
`.github/CODEOWNERS` (`* @gaulatti`) on the protected base. Automatic merge is
reserved for authors who own every affected path, read from the protected base.
Other approved authors need current-head code-owner approval and a manual merge;
write permission alone is insufficient. With this explicit mode, missing, invalid
or unreadable ownership never arms automatic merge. CODEOWNERS and
`merge_mode` are protected review controls. Tests, review, exact coverage and
branch protection remain mandatory.

Source CI and the wiki jobs in `backend-deploy.yml` each resolve protected
`gaulatti/clouseau` main once at their own start and freeze their own run
identity: the SHA and computed digest are not shared between the two workflows.
The wiki plan and publish jobs check out that exact SHA, verify it with the
engine's `verify-engine` operation and record it in the plan artifact
(`work/clouseau-engine.json`). A resolution failure fails the wiki run closed.
Normal central releases reach both workflows without consumer update PRs.
The resolution job is independent of `build-and-push` and `deploy`; deployment
commands and triggers are unchanged. Because `backend-deploy.yml` is a deploy
trigger path, merging this workflow change itself starts a deployment run.
