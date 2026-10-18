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
   The PR is sent to the paid model only after this technical gate passes.
   The read-only assessment job waits until CI completes before calling AI.
   Failed tests or incomplete coverage spend no
   provider credits. Incomplete file evidence requests a second opinion.
4. The shared, publicly pinned Clouseau action assesses repository purpose,
   supported intent, and test integrity using the trusted contract and README,
   original source, recent affected-path history, patches, and closing tickets.
   Meaningful coverage improvements and in-scope maintenance have no file/line
   cutoff. Product drift, unsupported requirements, and unresolved concerns need
   the owner's second opinion. Review-control and purpose-contract changes also
   require explicit owner confirmation after the AI assessment. Provider failures
   and incomplete output cannot receive automatic approval. Missing or token-truncated
   completions retry automatically inside the same read-only assessment, at most
   three attempts with identical evidence and one-/two-second delays. The output
   budget starts at 4,096 tokens, doubles only after token truncation, and is capped
   at 16,384 per request; each request retains its 90-second timeout. Logs show only
   fixed attempt/outcome/token-budget fields. Complete verdicts (including owner
   handoffs, integrity rejection, and invalid evidence) stop retries immediately.
   Other provider failures or exhausted retries still fail closed. CI and the
   container are not rerun for these provider retries.
   Detected fake tests, test-only bypasses, or fabricated evidence block approval
   even when a maintainer has confirmed intent. The model must explain concrete
   assertions and failure cases; percentages alone do not establish test quality.
5. Only after technical readiness and intent acceptance does the native
   `approve-and-merge` job submit a commit-bound approving review and succeed.
   Failed or missing assessment cannot skip this required job into a passing
   state. Review details are written to the native job summary, without an
   additional API check that could attach to another run's suite. Branch
   protection requires the actual native job. A separate finalization
   job waits for GitHub to merge, then preserves the existing CD handoff.
   GitHub enforces the final merge requirements, including an up-to-date branch.

The model is `deepseek-flash` at the official DeepSeek Chat Completions endpoint.
Set the repository Actions secret `DEEPSEEK_API_KEY`; do not add it to the test job
or to application configuration. The model is a reviewer of evidence, not an
executor or a source of test results. There is no confidence-score bypass.

To verify the provider setup independently, manually run Backend CI with
`check_provider` enabled. It checks structured provider output, then runs three
fixed scenarios through the actual production assessment and live model:
meaningful coverage maintenance, an unrelated music feature, and test-only
validation bypasses. The expected verdicts are automatic approval, second
opinion, and integrity block. These synthetic metadata/CI fixtures calibrate AI
judgment; they do not establish a real PR merge. The diagnostic never checks out
contributor code, changes a PR, submits approval, or merges.

The two event contexts may appear as separate runs of the same workflow. A
manual run with an empty PR input runs tests; a PR number reruns the trusted
controller. It always loads controller code from `main`, regardless of the ref
selected for the manual run.

GitHub leaves dynamic job names unevaluated when a whole job is skipped. The
verification and approval jobs therefore briefly allocate a runner to resolve
their labels, while event guards control every work step. Only code-verification
events start PostgreSQL or run the verification steps; metadata events display
`metadata-only` with those steps skipped and no database service. Only ready
`pull_request_target` events execute the approval steps; other events display
`metadata-only-approval`. The required `verify` and `approve-and-merge` check
names stay distinct from these empty metadata jobs. A failed assessment still
fails the real approval job before the controller can run.

## Second opinions and external contributors

The bot assigns a blocked PR to `gaulatti` and requests his review. If he authored the PR,
assignment provides the handoff; GitHub cannot request the author's own review.
This workflow does not suggest or distribute reviewers.

The bot comments with its reason and the exact command:

```
/approve-intent FULL_HEAD_SHA
```

A human with repository write, maintain, or admin permission may post that
comment. It requests a rerun of the exact trusted PR metadata workflow, whose
verification steps and database service stay off; contributor code is not rebuilt. A maintainer's
approving review
on the same SHA also confirms intent; rerun the controller with the PR-number
input after such a review. PR authors who maintain the repository may explicitly
confirm intent by comment; an external contributor cannot grant this permission.

If `github-actions[bot]` authored a PR, it cannot approve that PR itself. An
independent maintainer must leave an actual approving review on the current SHA,
then rerun the controller or post the intent-confirmation command. For an
entirely unattended future implementation pipeline, use separate author and
reviewer identities; this workflow never impersonates an independent reviewer.

This is a product-intent decision only. It never waives a failing test, coverage
gap, or detected test-integrity failure. New head commits invalidate both the
confirmation and the bot's review.

Fork PRs follow the same acceptance criteria. GitHub's existing first-time
contributor workflow-run approval remains in effect. A maintainer must authorize
that initial CI execution when GitHub requests it; the controller never removes
this safeguard or sends write tokens/secrets to fork runners. If CI is still
pending after 65 minutes, the assessment fails visibly; authorize CI and rerun
the controller after verification finishes.

## Required repository settings

An active branch ruleset for `main`, with no bypass actors, must enforce:

- required status checks `verify` and native `approve-and-merge`, both attributed
  to the GitHub Actions app;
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

## Local policy regression tests

Colombo's event-routing tests read the actual workflow YAML and evaluate its
conditions with GitHub's expression library. They cover normal and draft PRs,
comments, manual modes, failed/cancelled/skipped assessments, and guard-removal
regressions. The required `Test workflow routing` CI step runs them. With Node.js
20 or newer. First check out the exact reviewed Clouseau release used by this workflow (the consumer test verifies its Git identity):

```
git clone --no-checkout https://github.com/gaulatti/clouseau.git .clouseau-ci
git -C .clouseau-ci checkout --detach bc4f5d2d1c220da9dd719178e3eb95f2ed56721c
npm ci --prefix .github/tests --ignore-scripts
npm test --prefix .github/tests
```

The four provider integration tests import the real `requestReview` implementation
from that exact checkout; only the external HTTP transport and backoff clock are
fixtures. They prove recovery with identical evidence, bounded token/attempt/delay
budgets, exhaustion without partial approval, and no retry of complete negative or
invalid output. CI obtains this public checkout with read-only permissions and no
persisted credentials. `.clouseau-ci` is excluded from Git and the application image.

These checks evaluate routing and provider recovery; they do not replace
the real tests, coverage gate, container integration, or hosted metadata run.

```
# In a checkout of the exact public Clouseau revision pinned by backend-ci.yml:
./scripts/verify-coverage
```

The source and tests live in `gaulatti/clouseau`; Colombo contains its purpose
contract and configuration rather than copied controller files. Clouseau enforces
100% coverage of its own Python and JavaScript sources. Its regressions cover
coverage rounding/missing data, incomplete AI assessments, stale PR
revisions, absent or skipped verification steps, maintainer authorization,
withdrawn reviews, protection drift, auto-merge, and the deployment handoff.
