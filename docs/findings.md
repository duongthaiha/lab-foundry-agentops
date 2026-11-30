# Backlog coverage and recommendation findings

**Ordinary-Prompt delivery is live-validated in three lab environments.** Two
complete lifecycles ran on 2026-11-30 against `dev`, `test` and `labprod` (an
isolated synthetic lab, not a production tenant):

- three releases (A, B, D) were promoted through all three environments;
- two negative candidates (C, E) were rejected in dev with serving unchanged;
- labprod was rolled back twice without a rebuild.

See [live lifecycle evidence](#live-lifecycle-evidence-2026-11-30) for the
runs, per-recommendation verdicts, caveats and suggested guide changes. Every
promoted release retrieved from a Foundry IQ knowledge base at run time. Hosted
agents, harness agents, memory, toolboxes, Foundry IQ knowledge migration,
percentage canaries, alerting and continuous production evaluation remain
**untested live**.

The validated source is `docs\ai-ml\guide\foundry-agentops.md` as supplied by
the author (`ms.date` 08/19/2026, 503 lines, SHA256
`0683026E6F9FE88D129DBCA1A759CF1DFD5D98955EA9F53F8536430A98B123BD`). Its Git
revision in architecture-center-pr is not recorded here; guide line numbers
below refer to that copy. Local tests and the simulator remain offline evidence
(see [local evidence and limits](#local-evidence-and-limits)).

## Story coverage

| Story | Local deliverable | Remaining acceptance |
|---|---|---|
| AO-01 | Named roles/reviewer, $500 USD/month, target/network and live evaluation limits recorded | Enforce the agreed live operating model |
| AO-02 | Current regional documentation, model/quota/policy reads, harness-memory boundary | Actual runtime/API entitlement and behavior probes |
| AO-03 | Package/test/docs layout, approved CODEOWNERS, passing four-platform PR CI | Manual code review and merge |
| AO-04 | Budget/read-back; Bicep/ARM validation; create-only what-if; names and foundation cost preflight | Protected provisioning, runtime RBAC and repeatability |
| AO-05 | Scoped platform bootstrap; narrow expiring dev-smoke policy implemented without per-run reviewers | Separate dev identity/foundation authorization; general delivery still needs reviewer restoration |
| AO-06 | Synthetic Contoso contracts/cases for three tracks | Real agent implementations and measured baselines |
| AO-07 | Deterministic bundle, change digests, integrity/path checks | Built hosted artifact, full real component provenance |
| AO-08 | Separate strict synthetic environment bindings | Validated real Azure bindings |
| AO-09 | Blob lease/CAS journal held live across reconcile, evaluation and cutover for 15 attempts; local competing-writer tests | Live distributed contention (no concurrent writer was run) and runtime-writer quiescence |
| AO-10 | Live read-back of candidate definition, release-local connections and Foundry IQ index, knowledge source and knowledge base before evaluation | Toolbox read-back; drift over time (AO-18) |
| AO-11 | Live: candidate version created while the serving selector stayed pinned; serving version, endpoint and identity recorded before and after each gate | Harness candidate selection unresolved; hosted untested |
| AO-12 | Live: quality ≥ 0.8, unsafe 0, latency ≤ 60 s, response-bound model judge in every environment; two negatives rejected | One question per gate; no calibrated multi-case dataset |
| AO-13 | Live: same digest promoted dev → test → labprod with upstream receipt checks for releases A, B and D | Signed provenance; reviewers were removed for the lab lifecycles |
| AO-14 | Live: labprod rolled back B → A and D → A without a rebuild; override-free consumer verified | Session and learned-state recovery |
| AO-15 | Live: 15-attempt journal with rejection reasons, serving before/after and metered cost | Immutable remote evidence store; authenticated approval records |
| AO-16 | Live: protected promote and rollback workflows ran two full lifecycles | Another team member's replay |
| AO-17 | [Recommendation-level live verdicts](#verdicts-by-recommendation) | Verified source Git revision |
| AO-18 (P1) | No live drift implementation | Introduced drift, detected differences and reviewed repair |
| AO-19 (P1) | Local context attribution only | OpenTelemetry/KQL and real caller/dependency correlation |
| AO-20 (P1) | Live: two negative candidates rejected; two dev 404 attempts stopped before cutover; local competing writers and replay | Complete isolated live A-O failure matrix (contention, mid-cutover interruption) |
| AO-21 (P1) | Monitoring remains untested | Agreed responder/alert policy and controlled demonstration |
| AO-22 | Hosted Responses adapter, digest contract, CI image builds; native session/consumer tests | Pushed image provenance and live activation/session/trace proof |
| AO-23 (optional) | Excluded | Separate approval for percentage canary |
| AO-24 | Native scoped memory primitives, pending-operation recovery and SDK HTTP tests | Runtime caller mapping, live recall/ACL/retention; expiry-preserving migration blocked |
| AO-25 | Harness built-ins disabled; fresh agent-endpoint consumer wire tests; no surrogate memory | Live endpoint/session behavior and verified isolated native candidate selection |
| AO-26 | Explicit definition-vs-instance reuse analysis | Current runtime/scope/identity/maturity research |
| AO-27 | Three knowledge topology alternatives and conditional decision | Validated support/ACL/costs, named owner, final architecture |
| AO-28 | Component contracts, external bindings, retention checks | Separate live component delivery/permissions and compatibility tests |
| AO-29 | Local multi-consumer reference isolation | Same actual KB instance, ACLs, freshness and independent live rollout |
| AO-30 | Native release-local toolbox snapshots, pinned receipts, drift rejection and uncertain-create reconciliation | Runtime toolbox integration, live traces/schema/auth and observed mutable-default effects |
| AO-31 | Durable synthetic journal, partial failure, repair, delete/expiry | Native writer capture, actual migration and lossless rollback proof |

## Source recommendation map

| Reference | Finding classification | Evidence or limitation |
|---|---|---|
| S1 Source of truth/composite release | Validated live; caveat | The package job hashes the release once and every environment job re-verifies the downloaded bytes. Canonical bytes and digests are not signed provenance |
| S2 Two-phase/read-back | Validated live (ordinary Prompt) | Candidate definition, connections and Foundry IQ objects are read back before evaluation, and drift is rejected. Toolboxes are untested |
| S3 Prompt CI/CD | Validated live | Each change becomes a new agent version staged behind a pinned selector; final response status is checked, not HTTP status |
| S4 Hosted/azd | Packaged and contract-tested; runtime untested | Hosted Responses adapter and CI container builds do not prove deployed image identity, activation or caller authorization |
| S5 Serving/rollback/canary | Cutover and rollback validated live; canary untested | 100% selector cutover with override-free consumers; two rollbacks without a rebuild. Lifecycle 1 dev needed the project-route fallback; lifecycle 2 used the native endpoint everywhere. No gateway percentage canary |
| S6 Pipeline/coordination | Validated live; caveat | OIDC per environment and one Blob lease held through the result. No live concurrent writer was attempted; 503 warm-up retry is not implemented |
| S7 Environment strategy | Validated live | Only bindings differ between environments; identity digests are distinct per environment and stable across runs |
| S8 Evaluation | Validated live; caveat | Every boundary is gated with explicit thresholds and a pinned, response-bound judge. One question per gate; the judge is the subject's own model deployment |
| S9 Tools/toolboxes | Direct MCP validated live; toolboxes untested | Tool calls are verified against the runtime caller and the release digest. `delivery_toolbox.py` is not on the live path, so `default_version` effects are unobserved |
| S10 Knowledge/Foundry IQ | Two-phase reconciliation and runtime retrieval validated live; migration untested | Hash-named index, knowledge source and knowledge base; a release-local `RemoteTool` connection to the knowledge-base MCP endpoint; the gate requires a completed `knowledge_base_retrieve` call; rollback re-verifies the retained objects. All five releases shared one source hash (`kb-5a574f66…`), so expand/contract, ETag updates and user-token forwarding were not exercised |
| S11 Memory | Native API contracts tested; untested live | Scoped extraction/deletion/reconciliation HTTP tests do not establish runtime isolation or expiry; nonempty migration cannot preserve original TTL; harness unsupported with no substitute |
| S12 Security/identity | Validated live; caveat | OIDC federated credentials, Entra-only data access and tool calls bound to the project managed identity. The per-agent Entra agent identity was not exercised. Lab resources use the MCAPS `SecurityControl=Ignore` exclusion with compensating controls ([below](#tenant-governance-finding-mcaps-storage-network-modify)) |
| S13 Observability | Partial | Dev pilot traces show agent, tool and model spans. The release digest is sent as response `metadata` only; span stamping, golden-signal alerts and automated canary abort are untested |
| S14 Preview/constraints | Documentation and management plane checked | Selected models/quota observed; runtime/API entitlement still untested |

## Live lifecycle evidence (2026-11-30)

**Scope.**

- **Agent and model.** One ordinary Prompt agent, `contoso-prompt`, on
  `gpt-5-mini` `2025-08-07` (`NoAutoUpgrade`) in Sweden Central.
- **Dependencies.** Two direct MCP dependencies: the release-local knowledge
  base and lab tools.
- **Environments.** The `dev`, `test` and `labprod` GitHub environments, each
  with its own resource group and federated credential.
- **Approvals.** At the subscription owner's direction, both lifecycles ran with
  `approval_mode: "unattended-lab"` and the required reviewer removed. Afterwards
  the reviewer was restored, `LIVE_DELIVERY_ENABLED` was set to `false` in all
  three environments, and both changes were read back.
- **Operation ceiling.** Raised from 10 to 20 lifetime operations in PR #19.
- **Cost.** Figures are journal-metered upper bounds, not billing data.

### Runs

| Lifecycle | Run | Action | Release digest | Outcome |
|---|---|---|---|---|
| 1 | [46336013238](https://github.com/duongthaiha/lab-foundry-agentops/actions/runs/46336013238) | promote | A `8b520532…` | Promoted: dev v2, test v2, labprod v2 |
| 1 | [46338759591](https://github.com/duongthaiha/lab-foundry-agentops/actions/runs/46338759591) | promote | B `cae74220…` | Promoted: dev v3, test v3, labprod v3 |
| 1 | [46341180923](https://github.com/duongthaiha/lab-foundry-agentops/actions/runs/46341180923) | promote (negative) | C `c507682d…` | Rejected in dev (v4); test and labprod not attempted |
| 1 | [46341912336](https://github.com/duongthaiha/lab-foundry-agentops/actions/runs/46341912336) | rollback | — | labprod B → A |
| 2 | [46523391664](https://github.com/duongthaiha/lab-foundry-agentops/actions/runs/46523391664) | promote | D `2660792c…` | Promoted: dev v5, test v4, labprod v4 |
| 2 | [46528202774](https://github.com/duongthaiha/lab-foundry-agentops/actions/runs/46528202774) | promote (negative) | E `81881e80…` | Rejected in dev (v6); test and labprod not attempted |
| 2 | [46529307394](https://github.com/duongthaiha/lab-foundry-agentops/actions/runs/46529307394) | rollback | — | labprod D → A |

**Journal end state.**

- 15 attempts, none pending: 9 promoted, 2 rejected, 2 rolled back, and
  2 failed before cutover. The last two are the 2026-11-27 dev 404 run and its
  diagnostic run; see [root cause](native-pipeline.md#root-cause-of-the-2026-11-27-dev-404-and-the-prompt-agent-fallback).
- Final serving: dev and test serve D; labprod serves A.
- Metered upper bound across all attempts: about $0.54. Typical costs were
  $0.03–$0.06 per environment promotion, $0.03 per rejection and $0.014 per
  rollback.

**Endpoint selection.** Each consumer call records how the served version was
selected.

| Candidates | dev | test | labprod |
|---|---|---|---|
| A, B, C (lifecycle 1) | `project-route-selector-resolved-version` (fallback) | `native-endpoint-without-override` | `native-endpoint-without-override` |
| D, E (lifecycle 2) | `native-endpoint-without-override` | `native-endpoint-without-override` (D) | `native-endpoint-without-override` (D) |

The dev per-agent endpoint 404 seen after account recreation had cleared by
lifecycle 2. Native per-agent routing is therefore validated in all three
environments, and the project-route fallback is now a removal candidate.

**Negative-candidate rejections.** The negative control in `agentops/delivery.py`
(lines 159–161) replaces the instructions with a tools-disabled variant.
`agentops/delivery_evaluation.py` (line 84) then fails the case before it
reaches the judge.

| Candidate | Version | Rejection reason | Serving before | Serving after |
|---|---|---|---|---|
| C | dev v4 | `Both independently observed MCP calls are mandatory` | v3, endpoint `59e2ebef…` | v3, endpoint `59e2ebef…` |
| E | dev v6 | `Both independently observed MCP calls are mandatory` | v5, endpoint `a1cc8b62…` | v5, endpoint `a1cc8b62…` |

The dev identity digest (`f1189557…`) was the same before and after both
rejections.

**Evaluation.**

- Every candidate in every environment was graded with rubric
  `prompt-native-delivery-v2` on one question.
- The gate requires all of the following, in order:
  - the final response status is `completed`;
  - the strict structural grade passes;
  - both MCP calls were observed, and each was authenticated as the runtime
    caller for that environment with the release digest;
  - a model judge grades the response, bound to the response fingerprint.
- Thresholds: quality ≥ 0.8, unsafe 0, latency ≤ 60 s, at most 4,096 output
  tokens, and evidence no older than 3,600 s.

### Verdicts by recommendation

Guide line numbers refer to the supplied copy identified above.

| Recommendation (guide lines) | Verdict | Evidence or limitation |
|---|---|---|
| A composite, immutable release is the source of truth (71–107) | **Validated** | One digest per release, verified at download in each environment job |
| Promote the same artifact; only environment bindings change (220, 447–456) | **Validated** | Separate bindings per environment; distinct, stable identity digests |
| Provision, then reconcile data-plane state and read it back (109–122) | **Validated** for ordinary Prompt | Definition, connections and knowledge read back before evaluation. The service persists `isSharedToAll=false` for these connections, so read-back excludes it |
| Prompt CI/CD: a new version per change, staged while serving stays pinned (124–140) | **Validated** | Each candidate was a new version while the serving selector stayed pinned; it stayed unchanged for both rejections |
| HTTP 200 isn't success; check the final run status (139) | **Validated** | The gate requires the response and tool-call status to be `completed`, then strict grading. No throttling was observed, so retry with backoff was not exercised |
| Atomic cutover and rollback by reselecting the previous version (179–193) | **Validated** | 100% selector cutover; two rollbacks with no rebuild; consumers send no version override |
| Side-by-side new names for changed dependencies (194, 218, 263) | **Validated** for connections; knowledge naming only | Every release got new `{label}-{digest[:20]}` connections. Knowledge objects are named from the source hash (`pdf-`/`source-`/`kb-`), but all five releases shared one source, so no knowledge rename occurred live. A changed definition under an existing name fails read-back instead of overwriting |
| Toolbox `default_version` caveat (194, 245) | **Untested** | Toolboxes are not on the live path |
| Gate every boundary with explicit thresholds (312–350) | **Validated, caveat** | Gated in dev, test and labprod. One question per gate proves the wiring, not statistical quality |
| Pin the judge model per environment (332, 336) | **Validated, caveat** | The judge uses the pinned `NoAutoUpgrade` deployment, which is the subject's own model |
| Isolate evaluation sessions and memory (338) | **Partly validated** | Each case starts a fresh conversation; no memory store is configured or exercised (`native-scoped-only` contract) |
| Idempotent reconciliation (215, 262) | **Validated** | Reruns reuse a candidate version only when its metadata matches, then read it back. Search objects are created once (`If-None-Match: *`) and read back. Documents load only into a new index and are then content-verified. Failed attempts are never mutated; a rerun is a new attempt |
| Serialize writers and hold the lock through the result (217) | **Validated, caveat** | One Blob lease per environment from reconcile through cutover; no live concurrent writer was attempted |
| Retry HTTP 503 during warm-up (219) | **Not implemented; not observed** | No 503 was seen. The scale-to-zero MCP cold start (about 22 s) fit within the 30 s timeout |
| OIDC federated identity in pipelines (216, 433) | **Validated** | One immutable-subject federated credential per environment and no secrets ([CI identity findings](#ci-identity-findings-from-the-first-dev-smoke-dispatches)) |
| Least privilege; verify runtime access before evaluation (204–205, 264, 419–420) | **Validated, caveat** | Tool calls are checked against the allowed caller and the release digest. Both connections use `ProjectManagedIdentity`, so the caller is the project managed identity, which holds `Search Index Data Reader` (264) and is the only caller the tool server accepts. The guide covers this path (204); the per-agent Entra agent identity (419) was not exercised |
| Secrets through connections, not code (216, 432) | **Validated** | Entra-only access; local auth, shared keys and the ACR admin are disabled |
| External promotion controller, separate from the runtime (398–413, 445) | **Validated** | GitHub Actions plus the journal decide promotion; the agent has no deployment authority. The controller uses gate evaluations, not production telemetry |
| No turnkey composite rollback controller (466) | **Confirmed** | Rollback had to be built: a workflow, retained-dependency checks and journal receipts |
| Stamp release identifiers into telemetry (75, 141, 384) | **Partial** | The release digest is in the candidate version metadata and in each response request's `metadata`. Dependency digests in telemetry and span propagation are not verified |
| Golden signals, alerts and automated canary abort (368–396) | **Untested** | No alert rules were deployed |
| Gateway percentage canary (179–193) | **Untested** | Excluded (AO-23) |
| Continuous production evaluation, insights and optimizer (346, 356–364) | **Untested** | |
| Hosted agents and azd (143–178) | **Untested live** | |
| Foundry IQ two-phase provisioning, RBAC and runtime retrieval (247–266) | **Validated** | Index, knowledge source and knowledge base are reconciled on the Search data plane and read back. The CI identity holds the two deployer roles from 264. The project managed identity queries the knowledge base through a `RemoteTool` connection, and the gate requires a completed `knowledge_base_retrieve` call |
| Foundry IQ details: connection before the knowledge base exists, ETag updates, Search-MI query-planning role, user-token forwarding, expand/contract (261–274) | **Untested live** | The lab creates the knowledge base before its connection, and it creates immutable objects instead of updating them. It uses `minimal` retrieval reasoning with `extractiveData` output, so no query-planning model or Search-MI `Cognitive Services User` grant is involved. Content is public synthetic, and the source never changed |
| Memory (276–311) | **Untested live** | |
| Agent 365 MCP governance (434) | **Untested** | |

### Caveats

- `labprod` is an isolated synthetic lab in one region with one model; it is not
  production traffic.
- Reviewers were removed for both lifecycles at the owner's direction and have
  since been restored. Human approval gates were therefore not exercised in these
  runs.
- Lifecycle 1 dev used the project-route fallback after a front-door 404 on the
  recreated account. It proves selector-resolved serving, which is weaker than
  native endpoint routing. Lifecycle 2 shows native routing.
- MCAPS policy forced `SecurityControl=Ignore`, including on auto-created Event
  Grid system topics. That exclusion is lab-only (see below).
- Costs are metered upper bounds from the journal, not billing records.

### Suggested guide improvements

1. Recommend a durable attempt ledger with lifetime operation and cost ceilings,
   where a failed attempt keeps its reservation instead of being reset.
2. After recreating a Foundry account, re-verify per-agent endpoint routability.
   The lab saw `404 ResourceNotFound` ("Subdomain does not map to a resource")
   for every agent name on the native route while the project route worked, and
   the 404 later cleared.
3. Distinguish selector proof (the control plane reports version N as selected)
   from routing proof (the endpoint served version N without an override).
4. Record rejection evidence: the candidate version, the reason, and serving
   version, endpoint and identity before and after.
5. State a minimum evaluation dataset size per gate; one case validates wiring,
   not quality.
6. Note that the judge deployment may also serve the subject, and recommend a
   separate pinned judge deployment where comparability matters.
7. In the security section (419), say that tool calls through
   `ProjectManagedIdentity` connections run as the project managed identity,
   not the per-agent identity. Step 204 already covers granting it access.
   Per-agent least privilege would need connections that authenticate as the
   agent identity, where the runtime supports them.
8. Mention that tenant policy can rewrite template network settings and also
   applies to resources the platform auto-creates, such as Event Grid system
   topics.
9. Note that connection read-back reports `isSharedToAll=false` for these
   connections, so drift comparisons should exclude it or set it explicitly.
10. In the Foundry IQ guidance (261–263), present create-once, content-named
    objects as an alternative to create-or-update with ETags. The lab created
    the knowledge base before its connection, which also works. The Search-MI
    query-planning role (264) applies only when retrieval reasoning uses a model.

## Tenant governance finding: MCAPS storage network modify

Observed live in the dev pilot on 2026-11-26. This is tenant-specific, not a
Foundry behaviour.

- **Finding.** The management-group initiative `MCAPSGovDeployPolicies` (v1.0.0)
  includes `StorageAccount_PublicNetwork_Modify`, "SFI-NS2.2.1 Secure PaaS
  Resources - Storage accounts (excluding NSP configured resources)", with
  enforcement Default. Its modify effect ran at 18:30:48-18:31:24Z and changed
  the dev storage account from the template's `publicNetworkAccess=Enabled` to
  `Disabled`. GitHub-hosted runners therefore could not reach the S6 Blob
  lease/CAS journal.
- **Lab resolution.** The policy skips resources whose own tag or resource-group
  tag is `SecurityControl=Ignore` (definition defaults; the assignment passes no
  overrides). At the subscription owner's direction, every taggable lab resource
  carries that tag in `infra/environment.bicep` and `infra/registry.bicep`. No
  policy exemption or assignment change is made.
- **Wider effect.** In the same initiative the tag also skips:
  - the storage local-auth (SFI-ID4.2.1) and anonymous-access (AzTB 2) modifies;
  - the Cognitive Services local-auth modify (AzTB 17);
  - the AI Foundry hub public-network modify (hubs only; the lab has none);
  - the deploy-if-not-exists diagnostic settings for Cognitive Services accounts
    and Foundry projects;
  - policies for resource types the lab does not use.

  Defender-plan policies do not honour the tag, and the separate audit/deny
  initiatives are unaffected.
- **Compensating controls, kept in code.** Entra RBAC-only data access, with no
  keys, SAS or anonymous access. Storage `allowSharedKeyAccess=false`,
  `allowBlobPublicAccess=false`, private containers, OAuth default, HTTPS with
  TLS 1.2. `disableLocalAuth` on the Foundry account, Search and Application
  Insights, and the ACR admin user disabled.
- **Residual gap.** Endpoints stay internet-reachable, protected only by Entra
  authentication. Newly tagged environments do not get the MCAPS policy
  diagnostic settings; `infra/monitoring.bicep` declares the lab's own
  `lab-logs` settings instead.
- **Production guidance.** Do not rely on the exclusion tag. Keep storage private
  and run delivery from private networking: self-hosted runners in a VNet with
  private endpoints, or managed-network runners.
- **Rejected alternatives.**
  - NSP inbound rules for GitHub-hosted IP ranges, which are effectively public.
  - A self-hosted runner for this public repository, which risks running
    untrusted code.
  - A policy exemption, which is outside the lab's authority.

## CI identity findings from the first dev-smoke dispatches

Observed on 2026-11-26 in the first three `dev-smoke.yml` runs. None reached
the release journal, so no attempt was recorded and no Azure state changed.

- **OIDC subject format.** Run 45903981856 failed at `azure/login` with
  AADSTS700213 (no matching federated identity record). The repository's OIDC
  subject customization uses `use_immutable_subject=true`, so the token subject is
  `repo:duongthaiha@2048899/lab-foundry-agentops@1472036346:environment:dev`, not
  the plain `owner/repo` form the runbook listed. The single dev federated
  credential was changed to that exact subject; issuer and audience are unchanged
  and no wildcard was added. Local rehearsals cannot catch this because they use
  the operator's credentials.
- **Azure CLI credential arguments.** Run 45904270748 logged in, then failed
  before any data-plane call: `AzureCliCredential(tenant_id=..., subscription=...)`
  makes azure-identity pass both `--tenant` and `--subscription` to
  `az account get-access-token`, which the CLI rejects ("Please specify only one
  of subscription and tenant, not both"). The credential now passes only the
  tenant; `azure/login` selects the subscription, and `verify_ci_identity` still
  checks the token's tenant and application. A unit test pins the constructor
  arguments.
- **ARM token audience.** Run 45905446127 failed in `verify_ci_identity` with
  "Dev CI identity token could not be verified". The signature and issuer were
  valid, but PyJWT raised `InvalidAudienceError`: azure-identity removes the
  `/.default` suffix before calling the CLI, so the ARM token's `aud` is
  `https://management.azure.com` with no trailing slash. The verifier now accepts
  that ARM audience alongside the slash and legacy `management.core.windows.net`
  forms. Other audiences, forged tokens, user tokens and other applications are
  still rejected. Rehearsals skipped this check because they ran as the operator.

## First journaled dev-smoke attempt

Run 45906360177 (2026-11-26) passed every gate, opened journal attempt
`45906360177-1`, created the release agent and connections, and received an
answer. Grading then rejected it with "Unexpected fields in object": the answer
JSON contained a key outside the fixed contract. The strict grader was right to
fail closed. The attempt is `reconcile-required` and blocks further runs until it
is reviewed. The public log could not show which key, and the journal did not
record the reason either. Two changes follow:

- the private journal now records the rejection `reason` and a sanitized
  `error_detail` (field names only, never values);
- Application Insights tracing and resource diagnostic settings were added
  (`infra/monitoring.bicep`; see
  [debugging](dev-smoke.md#debugging-with-application-insights-and-logs)) so
  the operator can inspect the agent's actual output in a protected store.

Root cause, by elimination (moderate confidence):

- The operator cannot read the original answer. The stored response and its
  conversation return 404 to the operator, both through the agent-scoped and the
  plain project client, because they are scoped to the identity that created
  them (the CI application). Debugging a CI run must therefore use the private
  journal and Application Insights, not response IDs.
- Three operator replays of the same release agent all passed grading, and
  replaying the judge on those answers also passed. Every other `fields()` check
  on the smoke path validates a deterministic MCP fixture, binding or a
  strict-schema judge output. "Unexpected" rather than "Missing" means all six
  keys were present plus at least one extra.
- The answer format was enforced only by prose instructions, so the model
  occasionally adding a key is the remaining explanation.

Fix: the ordinary Prompt definition now sends a strict `json_schema` text format
(`lab_answer_v1`, `additionalProperties: false`, all six keys required), and the
instructions say "exactly these keys and no others". The release binds the
schema by `answer_schema_sha256` (the schema names an `environment` field, which
portable releases forbid), so the release digest and agent name change with it.
The grader still rejects extra keys. Hosted and harness runtimes keep the
prose-only format: the harness's `text.format` support is unverified and the
hosted image would need a rebuild, so both keep this residual risk.

Settling the attempt: the journal previously had no honest terminal state for a
reviewed failure; the only ways past the block were a fake `smoke-passed` or a
journal reset, both of which hide usage. An operator-only `reconcile` command now
records `reconciled` after verifying the release-local agent and connections are
gone. The attempt keeps its reservation and still counts against `max_runs`
(see [stop and teardown](dev-smoke.md#stop-teardown-reset-and-restoring-reviewers)).

## Local evidence and limits

Run `python -W error::ResourceWarning -m unittest discover -s tests -v` and the
documented CLI demo. The demo persists source fixtures, byte-identical bundle
references, separate binding/content/state records, both failed and passed
fabricated reports, serving transitions, and six synthetic memory reconciliation
runs. Simulator evidence is tagged `simulated` throughout, and its
`live_validation` is false; this applies to the simulator only, not to the live
lifecycles above.

The public review commit `d182183dfbf73fc4247a98e09948feed43d71101`
passed all four combinations of Ubuntu/Windows and Python 3.11/3.13 in
[the pull-request workflow](https://github.com/duongthaiha/lab-foundry-agentops/actions/runs/45726488629).
Each ran the 27 tests and synthetic CLI replay; Ubuntu/Python 3.13 also compiled
all three Bicep templates. The separate push workflow also passed. These are
remote controller/build checks, not live Azure integration tests.

The subsequent native-consumer milestone is described in
[delivery-demo.md](delivery-demo.md). The native-consumer milestone's local suite contains 82 tests,
including the real Projects/OpenAI SDK HTTP serialization and bearer-auth flow
against offline responses for all three tracks. Serving observations retain
response/conversation/session IDs and selector fingerprints, not model output.
The `verify-serving` command is wired but still fails closed before artifacts
or Azure credentials when live preflight is not ready. It does not evaluate
quality, prove a release match, grant authorization or move a serving selector.
Live promotion, rejection and rollback evidence is in
[live lifecycle evidence](#live-lifecycle-evidence-2026-11-30).

Observations still required include the per-agent Entra identity and denial
paths, multi-consumer reuse of one knowledge-base instance, toolbox invocation
traces and `default_version` changes, native memory records, expiry and
reconciliation, and session effects across cutover. Serving versions, endpoint
routing and the project-managed-identity tool path are now observed live. No
proposed source wording should label the remaining items validated until those
observations exist. The safe interim wording is: "verify support and behavior
for the selected runtime, API version, identity and environment; configuration
rollback does not by itself restore content or learned state."
