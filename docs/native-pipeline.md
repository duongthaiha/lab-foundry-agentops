# Native dev -> test -> prod delivery and rollback

**Exercised live in two three-environment lifecycles (2026-11-30).** Releases A,
B and D were promoted dev → test → labprod, negative candidates C and E were
rejected in dev with serving unchanged, and labprod was rolled back twice. See
[live lifecycle evidence](findings.md#live-lifecycle-evidence-2026-11-30). These
workflows call the real Foundry/Blob/Search adapters, not the simulator.
`tests/test_delivery_pipeline.py` exercises the complete orchestrator with
service fixtures. The earlier successful dev smoke remains separate evidence.

Scope: ordinary Prompt agents, two direct MCP dependencies, and the existing
`dev`, `test`, `labprod` GitHub environments. `labprod` targets
`foudnry-agentops-lab-prod`, an isolated synthetic lab, not a production tenant.
Hosted agents, harness agents, memory, percentage canaries and destructive
infrastructure rollback are not enabled by this path.

## Unit of deployment and release sequence

`promote.yml` packages one canonical `release.json` on reviewed `main`, once
per run. Its SHA256 covers instructions, model/version, publisher source hash,
tool contract, **MCP OCI image hash**, answer schema, evaluation policy and source
revision. Only that JSON is uploaded, never the PDF, source passages, private
bindings or model responses. Every stage downloads the same artifact and
verifies canonical bytes against the same digest. Environment resource IDs,
endpoints, identities and prices are separately bound by the reviewed policy.

New native bundles use evaluation profile `prompt-native-delivery-v2`, with
`max_case_usd: null`: there is no per-request or combined-case monetary cap.
This is a fixed reviewed contract, not an operator waiver. The existing
quality, safety, latency, token and tool-call limits are unchanged. Legacy
`two-dependency-v1` bundles remain loadable for the separate probe/smoke paths,
whose $0.05 controls are unchanged; this native entrypoint refuses to silently
reinterpret one as the new profile.

The stage sequence is:

1. GitHub environment approval, then live run/branch/protection/policy checks
   **before Azure login**. The Entra token must belong to that environment's
   reviewed application, not an interactive operator.
2. Acquire the single shared Blob lease. Reserve bounded usage and persist
   intent before any cloud mutation. Never replace the historical journal.
3. Read back the model, blocking jailbreak policy, project identity, dependency
   endpoints, resource sizes and authentication settings. Reconcile immutable
   hash-named knowledge and release-local connections; reject existing drift.
4. On the first deployment only, create a separately authorized, tools-disabled
   "not ready" baseline. This initial version is immediately serving and is
   explicitly **not** an evaluated release. Existing unowned agents are refused.
5. Observe the stable native endpoint; create and invoke an isolated regular
   candidate by exact version; observe the unchanged stable endpoint again.
   Grade real citations, both MCP calls, release-bound authenticated tool caller,
   environment fixture, semantic quality and safety with the response-bound judge.
6. Reject without cutover if any grade fails. On success, recheck content,
   connections, identity, definition and evaluation freshness. Test also requires
   dev's identical digest and current serving read-back; prod requires test's.
7. Persist retained rollback intent, pin the native selector to the candidate
   at 100%, then invoke the stable endpoint with a fresh conversation and **no
   version override**. A missing/wrong service-reported version fails the stage.
   For prompt agents whose per-agent endpoint is unroutable at the gateway, see
   [the pinned project-route fallback](#root-cause-of-the-2026-11-27-dev-404-and-the-prompt-agent-fallback).

There is no unconditional "implementation incomplete" exception in this
entrypoint. It remains closed until its actual authorization prerequisites are
met. The older generic `agentops.delivery probe` gate remains closed for the
unfinished three-runtime experiment.

## Platform preparation (once per environment)

Do not rebuild or tear down restored dev. Inventory its current resources and
reuse them. The original manual guide's sections 1-4 describe the foundation,
MCP, RBAC and tracing setup; the same templates now accept `environment=test`
and `environment=labprod`. Omitting the parameter preserves the dev names.
Use the minimal `dev-pilot*.bicep` templates for this pipeline, not the older
`environment.bicep` platform workflow, whose names and resource set differ.

For each missing target, the platform operator first reviews current quota,
global-name availability, policy and standing cost, then performs an
**Incremental** what-if/deployment. Example for test (repeat with `labprod` and
RG suffix `prod`):

```powershell
$Environment = 'test'
$Rg = 'foudnry-agentops-lab-test'
# Invoke-LabAz is the exit-code-checking wrapper in manual-experiment.md.
Invoke-LabAz deployment group what-if --resource-group $Rg `
  --template-file infra\dev-pilot.bicep --parameters environment=$Environment
Invoke-LabAz deployment group create --resource-group $Rg --name pipeline-base `
  --mode Incremental --template-file infra\dev-pilot.bicep --parameters environment=$Environment
$Base = Invoke-LabAz deployment group show --resource-group $Rg --name pipeline-base `
  --query properties.outputs -o json | ConvertFrom-Json
```

Never use Complete mode. Keep `SecurityControl=Ignore` on the RG and every
taggable resource, together with explicit Entra-only/local-auth-disabled,
HTTPS/TLS and nonanonymous-storage protections.

Build the MCP image once from reviewed source, or use the restored image after
reviewing its provenance. Import that **digest**, not a tag/rebuild, into each
environment's ACR. Confirm the imported OCI manifest hash is identical.
Deploy `dev-pilot-mcp.bicep` with `environment`, the environment-local immutable
image URI, tenant, its Entra MCP audience, and the **new project MI object ID**
as `allowedCaller`. The UAMI is for ACR pull, not tool invocation. Apply
`monitoring.bicep` and `tracing-access.bicep` using each target's own outputs,
as in manual-guide section 4.

Keep three separate CI apps, with no client secret and an exact environment
federation. This repository uses the ID-bearing subject template:
`repo:duongthaiha@2048899/lab-foundry-agentops@1472036346:environment:<environment>`.
Read back the current repository OIDC subject configuration; do not substitute
a branch wildcard or the simpler owner/repo subject. The issuer is
`https://token.actions.githubusercontent.com`; audience is `api://AzureADTokenExchange`.

Required scoped grants:

| Identity | Scope and role |
|---|---|
| Each environment CI app | Reader on its RG; Foundry User on its account; connection read/write on its project; Search Service Contributor and Search Index Data Contributor on its Search service |
| Every CI app | Reader on the **dev journal storage account** and Blob Data Contributor on its `release-locks` container only |
| Test CI / prod CI | Read-only native agent metadata on the preceding dev / test project only |
| Each project MI | Search Index Data Reader on its Search service; Monitoring Metrics Publisher on its App Insights |
| Each MCP UAMI | AcrPull on its own registry |

Reuse dev's existing grants instead of creating duplicate assignments. CI never
needs Owner, User Access Administrator, subscription Contributor or permission
to create role assignments. The existing dev connection-writer role is scoped
only to dev; create separately reviewed equivalents for test/prod with
`Microsoft.CognitiveServices/accounts/projects/connections/read` and `/write`.

For the preceding-project readback, a custom role needs only these permissions
at that preceding project; do **not** give the downstream deployment app
Foundry User on the upstream account:

```json
{
  "Actions": ["Microsoft.CognitiveServices/accounts/projects/read"],
  "DataActions": ["Microsoft.CognitiveServices/accounts/AIServices/agents/read"],
  "NotActions": [],
  "NotDataActions": []
}
```

Add a reviewed role name and exact assignable scope when creating that custom
role. `agents/read` is the provider's advertised native-agent read operation.
Verify effective get-agent/get-version access before enabling delivery.

## GitHub controls and private configuration

Restore and read back the owner reviewer, exact `main` branch policy and
`can_admins_bypass=false` on **all three environments**, following
[the existing restoration checklist](live-gates.md#temporary-reviewer-deferral).
The narrow dev-smoke unattended exception is not extended to full promotion.
By default (`approval_mode` absent or `"human"`) each stage and each rollback
waits for the named human's environment approval; the controller additionally
checks that run's approval history. The agent must never approve its own
deployment.

**Time-boxed unattended lab validation.** At the owner's explicit request, a
policy may set `"approval_mode": "unattended-lab"` so the workflow itself can be
validated end to end without a per-stage click. It is accepted only when the
policy lifetime is **at most 24 hours**, and the environment still has the exact
`main` branch policy and `can_admins_bypass=false`. It waives only the
required-reviewer rule and the run's approval-history record; admission,
main-only dispatch, current main SHA, binding digest, release/action allowlists,
price freshness, the $500 projection, operation/$0.50 accounting, leases,
evaluation, upstream receipts and rollback protections are unchanged. Removing
reviewers is a separate, deliberate environment change: restore them and
return to `"human"` mode (new policy IDs) as soon as the validation completes.

Set the following separately in each GitHub environment:

| Setting | Meaning |
|---|---|
| `LIVE_DELIVERY_ENABLED` variable | `false` until bootstrap/configuration review is finished; then `true` |
| `DELIVERY_BINDING` secret | The private JSON configuration below |
| `DELIVERY_POLICY` variable | Canonical JSON policy binding the executing main SHA, approved release digests, configuration digest and bounds |

Promotion and rollback pass only the named `DELIVERY_BINDING` secret to the
reusable workflow, which declares it required and selects the target
environment. This follows the [reusable-workflow secret contract](https://docs.github.com/en/actions/how-tos/reuse-automations/reuse-workflows#using-inputs-and-secrets-in-a-reusable-workflow)
without broad secret inheritance. Configure the binding in each environment;
the required declaration checks the caller's wiring, while CLI validation
rejects an empty or mismatched value before Azure login.

`DELIVERY_BINDING` has four fields:

```text
current: existing dev-smoke binding shape, but for this environment:
  tenant_id, subscription_id, client_id
  search_resource_id, storage_resource_id, tool_resource_id, tool_image
  target:
    environment, project_endpoint, project_resource_id, search_endpoint
    storage_endpoint, tool_mcp_url, tool_audience
    prices: input_per_million, output_per_million, tool_call_upper_bound_usd,
            safety_call_upper_bound_usd, provenance
upstream: null for dev; preceding environment's target object for test/prod
journal_endpoint: dev storage's Entra-authenticated Blob endpoint, identical in all three
journal_resource_id: exact ARM ID of that same dev storage account
```

Use live deployment outputs, not the pre-restoration MI/FQDN. Keep tenant and
subscription identical to the approved lab. Each target uses a distinct project.
`tool_image` must end in `@sha256:<the hash in the release>`. The shared journal
is still `release-locks/delivery-state.json`; the pipeline adds separate
`delivery_pipeline` and `native` state without changing `dev_smoke` history.

For a preview of the exact positive release digest on a clean reviewed checkout:

```powershell
$Revision = git rev-parse HEAD
$ToolHash = '<reviewed 64-character MCP manifest SHA256, without sha256:>'
python -m agentops.delivery_pipeline prepare --output .lab\release-preview `
  --source-revision $Revision --tool-image-sha256 $ToolHash
# Repeat in a NEW output directory with --negative to review the negative digest.
```

This is local packaging, not deployment. The workflow independently packages
the same canonical bytes and refuses any digest absent from the policy.
Use `agentops.contracts.fingerprint(parse_json(...))`, not a hash of
pretty-printed JSON, for the private configuration digest.

The policy schema is:

```json
{
  "mode": "prompt-delivery-v1",
  "id": "<new environment-specific policy ID>",
  "source_revision": "<current reviewed main SHA: execution code, including rollback>",
  "binding_digest": "<fingerprint of the complete DELIVERY_BINDING>",
  "release_digests": ["<reviewed release SHA256>"],
  "actions": ["promote", "rollback"],
  "valid_from": "<UTC timestamp>",
  "expires_at": "<UTC timestamp, no more than seven days later>",
  "price_checked_at": "<UTC timestamp, at most seven days old>",
  "estimated_monthly_usd": 260,
  "max_operations": 10,
  "allow_bootstrap": true,
  "approval_mode": "human"
}
```

`approval_mode` is optional and defaults to `"human"`; `"unattended-lab"` is the
time-boxed exception described above.

The monthly estimate is illustrative, **not observed spend or a quote**.
Replace it with the reviewed estimate based on current prices. Use a
different policy ID for each environment/binding and each changed policy.
The executing revision must be current `main`; an older retained release may
be explicitly allowlisted for rollback under the current reviewed operator code.

This native pipeline has **no aggregate observed-spend admission check**.
`spend_checked_at`, `spend_observed_usd` and spend-waiver metadata are not
accepted by its strict policy schema. It does not query Cost Management or
alternative usage APIs and does not infer or fabricate observed spend.
The former observed-spend-plus-reservations $30 review check is removed; no
aggregate $30/$40 compliance is claimed.

The independent **$500 monthly estimate** bound and seven-day price freshness
check remain. This is a reviewed projection, not billing verification or a
change to the existing Azure budget. The **$0.05 per-request and combined-case
checks are removed from this native path**. Token usage and current price
evidence remain mandatory, and their measured upper bounds are still recorded.
The separate **$0.50 cumulative operation reservation** is still enforced;
removing the case cap does not remove that operation bound. Reservations and
measured usage stay in the ledger, including failed attempts, and are never
reset by changing policy IDs. `max_operations` is a **lifetime** ceiling compared
with every attempt in the shared ledger, not a per-policy budget; a policy may set
at most twenty. This is separate from, and does not reset, the retained
dev-smoke history. The first live lifecycle used ten attempts (two failed dev
attempts plus A/B/C/rollback); a second lifecycle (new release, negative
candidate, rollback) needs five more, so its policies set `max_operations` to at
most sixteen.
These checks are not a provider billing hard cap: a charge can occur before
the client observes an error, and standing resource cost continues while idle.

Review new policies against the updated schema and current `main`; remove
obsolete spend fields rather than supplying zero or `null`. This code change
does not open admission or authorize workflow dispatch. Owner approvals,
release allowlisting, source/configuration binding, CI identity/RBAC, leases,
evaluation and rollback protections remain mandatory. Prepare release A only
after the change is merged, using its new main SHA, and keep the separate B
wording PR unmerged until A is verified serving in labprod.

## Run promotion and rollback

After both the code and environment configuration have been reviewed:

```powershell
gh workflow run promote.yml --repo duongthaiha/lab-foundry-agentops --ref main `
  -f tool_image_sha256=$ToolHash
```

Approve each environment in GitHub when requested. Dev/test/prod invoke the
same artifact and re-evaluate locally; a failed job blocks downstream jobs.
Keep the release artifact and private journal for the rollback retention window.
Artifacts have 90-day retention. This workflow requires that artifact to remain
available; archive the JSON for audit if needed, but an audit copy does not
extend GitHub's rollback-download window. Raw evaluation and rollback records remain in
Entra-protected Blob, not public workflow artifacts.

Demonstration: promote release A; make a reviewed instruction/source revision
for B and promote B; dispatch a separately allowlisted negative candidate C
with `-f negative=true`. C really disables tools; its observed missing calls
must produce `status=rejected`, a failing dev job and skipped test/prod.
Do not call a failed infrastructure request an evaluation-rejection demo.

Roll prod back from B to the retained, previously evaluated A:

```powershell
gh workflow run rollback.yml --repo duongthaiha/lab-foundry-agentops --ref main `
  -f environment=labprod -f artifact_run_id=<B-promotion-run-id> -f digest=<B-release-digest>
```

Approve this new run separately. It downloads B's existing manifest, not a
rebuild of A. The target version/digest comes only from the protected retained
receipt. It verifies both retained definitions and dependency/content/identity
context, switches the native selector, and verifies a fresh consumer request
executed A. Retained indexed content is checked against its original watermark;
rollback does not download today's PDF or re-ingest old content.
The structured result records both `release_digest` (B) and
`restored_release_digest` (A). No versions, sources, connections or infrastructure
are deleted, and the rollback does not roll back mutable user memory.

## Failure and pause behavior

Native consumer SDK failures retain `request_failure` in the protected
`native.<environment>.history` record: consumer stage, conversation/Responses
operation, error type, HTTP status when available, and an allowlisted service
error code. Unknown top-level codes are omitted with `service_error_code_redacted=true`;
an absent code stays null and is never inferred from HTTP 404. Only recognized
inner error codes, known parameter names, a UUID-shaped request ID and fixed
labels for explicit service messages such as "No conversation found with id"
can add detail. An unrecognized message generates no label. SDK messages,
raw response bodies and raw headers are not copied. The original exception is rethrown,
with no added request or retry, and public error redaction is unchanged.
This diagnostic does not identify a missing resource without service evidence,
authorize a replay, or retroactively enrich an earlier failed attempt.

An ordinary grading rejection is terminal and leaves serving unchanged.
Failures before the first target mutation are recorded as
`failed-before-mutation`. After idempotent dependency/candidate work starts, a
failed promotion is recorded as `failed-before-cutover` only after a fresh
readback confirms the serving selector is unchanged and no retained cutover
intent exists. Both outcomes consume the operation allowance and allow a new,
approved attempt; immutable partial dependencies are verified and reused.

A timeout, partial creation with unverified serving state, selector uncertainty
or failed consumer check after retained cutover intent is `reconcile-required`,
not a successful release. Do not promote again or clear the ledger in that
state. Recover an uncertain promotion by the exact retained rollback. An
uncertain rollback can be retried only for the same environment and current
release digest; it verifies the retained versions and current selector and
avoids repeating a completed cutover. The shared lease plus CAS guards
participating writers. It cannot prevent a portal administrator changing native
serving concurrently; such drift is rejected, not silently repaired.

Other uncertain operations need operator inspection/reconciliation; never clear
the ledger or create a new policy ID to retry them. A successful stage rerun
verifies the existing serving receipt instead of creating another version.
Rollback refuses a stale digest, missing prior evaluated release, changed old
version, missing dependency, altered content or changed MCP image. Keep the
dependency graph available for the rollback window.

To pause, close `LIVE_DELIVERY_ENABLED` and disable `promote.yml`,
`rollback.yml` and `diagnose-dev-baseline.yml`; disablement is rechecked
by active writers. Changing a GitHub
variable alone does not rewrite variables already captured by a running job.
No cleanup or automatic teardown is scheduled by these workflows. Restored dev
and any subsequently provisioned test/prod resources stay available and continue
incurring standing cost until the operator explicitly chooses otherwise.

### Diagnose a failed first dev response without retrying promotion

If the initial baseline consumer got `NotFoundError`, first correlate the
agent endpoint POST and inner `create_response` in the dev account's
`AzureDiagnostics` using `CorrelationId`. A 404 alone does not distinguish a
missing model, conversation or other resource. In particular, a CI-created
conversation returning 404 to an operator is not proof it was missing for CI.
Private failure records retain a UUID-shaped service request ID when available;
use it and the UTC time for a service-side investigation. Do not copy raw
headers, prompts, error bodies or private bindings to the public log.

If that evidence is inconclusive, use **Diagnose existing dev baseline**, not
**Re-run jobs**. Review the current main SHA and a new dev-only policy with
`actions: ["diagnose-baseline"]`, only the failed artifact digest, and
`allow_bootstrap: false`. Keep test and labprod closed. After a separate
go-ahead, open dev admission for the new run, dispatch with the original
`artifact_run_id` and `digest`, and approve its dev environment in GitHub.
Close dev admission when it terminates. The job consumes one of the twenty
lifetime operations and retains its own $0.50 reservation even if the request fails.
It allows one diagnostic request sequence per failed promotion: one fresh
conversation and one response on the unmodified serving endpoint. It never
bootstraps, creates a candidate, evaluates, cuts over or advances downstream.
`baseline-responded` verifies the baseline only; it is not release acceptance.

### Root cause of the 2026-11-27 dev 404 and the prompt-agent fallback

Release A run 46044578611 and diagnostic run 46330819669 both failed on the
**per-agent endpoint route**
`{project}/agents/{name}/endpoint/protocols/openai/{conversations|responses}`.
Direct probes against the recreated dev account showed the gateway returning
HTTP 404 with body code `ResourceNotFound` and message
`Subdomain does not map to a resource.` for **every** agent name (including
nonexistent ones) and every api-version, while the project route
`{project}/openai/v1/...` served the same agent normally. The request was
rejected by the front door before reaching the agent, so the agent, version,
model, protocol configuration and RBAC were not the cause.

For **prompt agents only**, the consumer (native evaluation, serving check and
dev smoke) now falls back to the project route when, and only when, the error is
exactly that gateway signature: `APIStatusError` 404, code `ResourceNotFound`,
message starting `Subdomain does not map to a resource`, and a request path
containing both `/agents/` and `/endpoint/protocols/`. Any other 404 (missing
conversation, agent or version), any other status and any hosted or harness
agent re-raise unchanged.

A versionless `agent_reference` on the project route serves the **latest**
version, not the selector. The fallback therefore resolves the selector by a
control-plane read, pins that exact version in `agent_reference`, verifies the
service-reported version, and re-reads the selector afterwards; any mismatch
fails the stage. Results record `selection` as
`native-endpoint-without-override` or `project-route-selector-resolved-version`
(`project-route-pinned-version` for dev smoke) and
`agent_endpoint_unavailable`. This proves the release is serving at the
selected version, but it is weaker than endpoint-side selection: it does not
prove the native endpoint itself routes to it. Re-test the native endpoint
after any account recreation and remove the fallback when the route works.

**Later observation (2026-11-30).** In lifecycle 1, dev releases A, B and C still
recorded `project-route-selector-resolved-version`. In lifecycle 2, dev releases
D and E recorded `native-endpoint-without-override`, and test and labprod were
native throughout. The dev 404 was transient, so the fallback is now a removal
candidate. Keep it only while account-recreation re-tests are still pending.
