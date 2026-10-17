# CI and approval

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

## One workflow, separate trust contexts

`.github/workflows/backend-ci.yml` handles the complete approval pipeline:

1. `pull_request` executes contributor code on disposable GitHub-hosted runners
   with a read-only token, no persisted checkout credential, and no secrets.
2. `pull_request_target` reads the controller only from `main`. An assessment job
   reads PR content as data and calls DeepSeek with no tools; it never executes
   contributor code. The separate merge job has approval/merge permissions but
   receives no provider credential and never downloads PR artifacts.
3. The controller validates branch protection and arms auto-merge. It requires
   the exact successful `verify` job and all named test/coverage steps from the
   latest PR-event run matching this PR and its current head SHA.
   A small fix is sent to the paid model only after this technical gate passes.
   While CI is pending, the controller waits and then dispatches a reassessment
   through this same workflow. Failed tests or incomplete coverage spend no
   provider credits. Obvious major/sensitive changes can request a human opinion
   immediately without a model call.
4. Small, evidence-supported bug fixes may receive automatic intent acceptance.
   The assessment uses the trusted policy and README, original source, recent
   commit history for affected paths, and closing ticket references. Large,
   sensitive, incomplete, or ambiguous changes request a maintainer's second
   opinion. Missing API configuration, provider failures, invalid JSON, and
   incomplete AI output take that same blocked path.
5. Only after technical readiness and intent acceptance does the controller
   submit a commit-bound approving review and complete `approval-policy`.
   GitHub enforces the final merge requirements, including an up-to-date branch.

The model is `deepseek-flash` at the official DeepSeek Chat Completions endpoint.
Set the repository Actions secret `DEEPSEEK_API_KEY`; do not add it to the test job
or to application configuration. The model is a reviewer of evidence, not an
executor or a source of test results. There is no confidence-score bypass.

To verify the provider setup independently, manually run Backend CI with
`check_provider` enabled. It sends one small fixed JSON request to DeepSeek
without checking out code, changing a PR, submitting approval, or merging.

The two event contexts may appear as separate runs of the same workflow. A
manual run with an empty PR input runs tests; a PR number reruns the trusted
controller. It always loads controller code from `main`, regardless of the ref
selected for the manual run.

## Second opinions and external contributors

The bot assigns a blocked PR to `gaulatti` and requests his review. If he authored the PR,
assignment provides the handoff; GitHub cannot request the author's own review.
This workflow does not suggest or distribute reviewers.

The bot comments with its reason and the exact command:

```
/approve-intent FULL_HEAD_SHA
```

A human with repository write, maintain, or admin permission may post that
comment. It starts reassessment automatically. A maintainer's approving review
on the same SHA also confirms intent; rerun the controller with the PR-number
input after such a review. PR authors who maintain the repository may explicitly
confirm intent by comment; an external contributor cannot grant this permission.

If `github-actions[bot]` authored a PR, it cannot approve that PR itself. An
independent maintainer must leave an actual approving review on the current SHA,
then rerun the controller or post the intent-confirmation command. For an
entirely unattended future implementation pipeline, use separate author and
reviewer identities; this workflow never impersonates an independent reviewer.

This is a product-intent decision only. It never waives a failing test or coverage
gap. New head commits invalidate both the confirmation and the bot's review.

Fork PRs follow the same acceptance criteria. GitHub's existing first-time
contributor workflow-run approval remains in effect. A maintainer must authorize
that initial CI execution when GitHub requests it; the controller never removes
this safeguard or sends write tokens/secrets to fork runners. If CI is still
pending after 45 minutes, the controller fails visibly; authorize CI and rerun
the controller after verification finishes.

## Required repository settings

An active branch ruleset for `main`, with no bypass actors, must enforce:

- required status checks `verify` and `approval-policy`, both attributed to the
  GitHub Actions app;
- branches up to date before merge;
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

The existing `backend-deploy.yml` production path remains separate. Because a
merge made using `GITHUB_TOKEN` does not trigger a new `push` workflow, the trusted
controller explicitly dispatches the existing deployment workflow after a bot
merge that matches its application/deployment paths. It verifies that `main`
still points at that merge before dispatching, and reports a failure if main has
advanced and deployment needs checking. CI/docs-only changes do not deploy.

Approval, merge, deployment completion, running-service health, and external
FTP/HTTP verification are separate outcomes. Colombo currently deploys directly
to its existing host. Beta integration gates, gamma with 5% production traffic,
smoke tests, bake windows, and final ticket closure are later delivery stages;
this CI change does not claim to implement those stages.

## Local policy regression tests

```
python3 -m unittest discover -s .github/ci -p 'test_*.py'
node --test .github/ci/*.test.cjs
```

These cover coverage rounding/missing data, incomplete AI assessments, stale PR
revisions, absent or skipped verification steps, maintainer authorization,
withdrawn reviews, protection drift, auto-merge, and the deployment handoff.
