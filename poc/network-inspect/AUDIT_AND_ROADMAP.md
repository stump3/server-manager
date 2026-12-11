# Network Inspect — audit and work plan

> **Status:** experimental PoC; not production-ready and not authorized for runtime apply.
>
> **Audit baseline:** branch `variant-f-j`, commit `9cd38377fc1adbe923c4d2d5e8b59a67d7262948` (2026-09-22).
> **Audit date:** 2026-12-11.
> **Method:** remote source/tree/documentation/test inspection through GitHub. No repository checkout was available in the execution environment; local branch/HEAD/divergence/worktree state is therefore unknown. The test suite was inventoried but not executed. Findings below are source-level findings, not runtime test results.

This document records the current architecture assessment and the recommended implementation sequence. It is intentionally conservative: do not infer runtime safety from a valid Plan IR, a successful renderer call, or the presence of transaction abstractions.

## 1. Executive summary

`poc/network-inspect` has grown beyond the read-only inventory PoC described by parts of its README. The branch now contains inventory discovery, a Capability Registry, Desired State validation, a Planner, Plan IR, Plan Validator, an NGINX renderer, target mapping, NGINX preflight, and a transaction-oriented executor.

The layers are not yet a reliable end-to-end pipeline:

- Planner output is not consistently passed through Plan Validator.
- NGINX Renderer and NGINX Executor disagree on the artifact contract.
- The NGINX output is a top-level `stream {}` fragment, but there is no composition/ownership model for the live configuration.
- Some planner decisions are based on static or incomplete capability facts.
- Several Desired State fields and safety assumptions are not enforced end-to-end.
- Only NGINX has a renderer/executor path; Caddy, HAProxy, and Envoy are not deployable backends.
- The executor has useful transaction semantics, but no concrete production ExecutionPort, durable journal, locking, activation/reload, or crash recovery.
- Documentation is materially stale and describes an earlier, much smaller PoC.

**Readiness decision**

| Area | Assessment |
|---|---|
| Further read-only research and contract design | READY |
| Fixing isolated pure logic and test defects | READY after branch/worktree synchronization |
| End-to-end plan generation | BLOCKED until Planner → Validator is enforced |
| NGINX rendering/execution | BLOCKED by artifact contract mismatch |
| NGINX config composition / live-file mutation | BLOCKED by ownership and composition decisions |
| Caddy / HAProxy / Envoy deployment | NOT IMPLEMENTED |
| CLI integration | BLOCKED |
| Production runtime apply | NOT READY |

## 2. Scope and evidence limits

### Included in the review

- Inventory and provider discovery.
- Capability Registry.
- Desired State and safety policy handling.
- Planner and Plan IR.
- Plan Validator.
- NGINX Renderer.
- Target mapping and runtime preflight.
- Executor transaction model.
- Reconciliation/health-related structures.
- Tests, CLI surface, and PoC documentation.

### Not established by this audit

- Local checkout branch, commit, divergence, uncommitted changes, or worktree cleanliness.
- Actual pass/fail/skip counts, runtime duration, or behavior on a real host.
- Real NGINX reload behavior, real file-system atomicity, Docker provider discovery on a production host, or rollback under process/host crash.
- Production suitability of any apply path.

The test count below is a static inventory of declared test methods, not an executed test result.

## 3. Findings

Severity meanings:

- **P1 — blocking:** correctness, safety, or end-to-end contract defect that must be resolved before the affected path can be trusted.
- **P2 — important:** incomplete behavior or architecture that should be resolved before broader rollout.
- **P3 — maintenance:** documentation, ergonomics, or future-proofing.

### P1 — blocking findings

| ID | Area | Finding | Required outcome |
|---|---|---|---|
| F-01 | NGINX Renderer ↔ Executor | Renderer emits one artifact per group with `target_kind=nginx_stream_server_block`, group-specific target names and IDs. Executor expects a single `nginx_stream` artifact targeting `stream`. Renderer also lacks the `TARGET_KIND` constant referenced by tests. | Define one canonical artifact contract; update renderer, executor, fixtures, and tests together. Multi-group plans must have deterministic, explicit semantics. |
| F-02 | NGINX composition | No composition module or scope model exists. Renderer output is a top-level `stream {}` block, not a complete `nginx.conf`; there is no safe merge/replace/include strategy. | Decide ownership and composition semantics before any live-file mutation. |
| F-03 | Planner → Validator | Planner does not enforce Plan Validator as a mandatory postcondition. It can return a plan that the standalone validator rejects. | Make validation part of the only supported plan-building pipeline; invalid plans must never be reported as usable. |
| F-04 | Capability Registry | Planner contains a static PROXY Protocol assumption (`nginx: true`) rather than deriving this from explicit, probed capability evidence. | Model the capability in the registry and require positive evidence or an explicit unresolved state. |
| F-05 | Envoy provider presence | Envoy can have `present=unresolved`, while planner eligibility rejects only `absent`; static capability availability can therefore allow selection of an undetected provider. | Unknown provider presence must fail closed for planning that depends on the provider. |
| F-06 | NGINX dynamic modules | Probe can identify stream/SSL-preread as dynamic modules, but the Capability Registry does not consistently require proof that the module is loaded. | Distinguish compiled-in, dynamically available, loaded, and unavailable; only advertise runtime capability when usable. |
| F-07 | Desired State IP validation | Desired State validates an IP-like value as a non-empty string rather than a valid IP address; Planner can carry invalid values into Plan IR while Validator rejects them. | Validate with a strict IP parser at the input boundary and keep Planner/Validator contracts aligned. |
| F-08 | Exposure semantics | Desired State accepts `public`, `private`, and `localhost`, but Planner does not consistently use this field when selecting bind addresses. A localhost request can result in a public bind. | Make exposure a hard planning constraint; test all exposure modes and fail closed when impossible. |
| F-09 | Listener ownership | Unknown-owner STOP behavior is limited to `specific` port selection. Listener matching uses transport and port but does not sufficiently account for bind address; `preferred`/`any` can bypass the intended ownership guard or misclassify a listener. | Match the full endpoint identity and apply ownership policy to every selection mode. |
| F-10 | Port allocation | `_allocate_port()` returns hardcoded 443 for `any`; it does not search for or reserve a free port. Independent groups can be assigned colliding endpoints. | Implement deterministic candidate allocation with collision detection and explicit reservation within a plan. |
| F-11 | QUIC consistency | Planner conditionally records `udp.quic_sni_routing` for `passthrough`, but Plan IR construction can add QUIC routing for any non-empty QUIC object, including `not_required`. Validator can then reject the Planner result. | Normalize QUIC intent once and use the same normalized state for capability scoring, IR construction, and validation. |
| F-12 | TLS termination | NGINX capability can advertise TCP TLS termination, but renderer always emits `ssl_preread`/proxy-pass style output and does not render certificate termination. | Either implement termination correctly or mark it unsupported for this renderer; never silently render a different behavior. |
| F-13 | SNI input safety | SNI values are not sufficiently constrained to DNS names before being inserted into NGINX configuration text. Newlines and NGINX directive delimiters could inject configuration directives. | Validate and safely serialize hostnames; add adversarial injection tests. Syntax-checking alone is insufficient. |
| F-14 | Safety Policy | Safety policy is not fully schema-validated. Missing or unknown actions can become `None`, while some checks only block explicit `stop`/`exclude_from_plan` actions. | Validate policy schema and enum values; malformed or unknown policy must fail closed. |
| F-15 | Containerized providers | Provider discovery is primarily host-binary based (`which`/host commands). Docker listener correlation does not establish provider capability inside a container. A containerized NGINX may exist while the registry reports it absent. | Add an explicit container-provider discovery contract or clearly report the limitation and prevent false absence claims. |
| F-16 | Provider execution coverage | Planner has mechanisms for NGINX, Caddy L4, HAProxy, and Envoy, but only NGINX has renderer/executor code. No provider dispatch or multi-provider transaction coordinator exists. | Make planner eligibility reflect implemented backends; add provider dispatch and coordinated transaction semantics before enabling additional providers. |

### P2 — important findings

| ID | Area | Finding | Required outcome |
|---|---|---|---|
| F-17 | Plan Validator | Validator does not fully cross-check listener transport against topology/routing and backend transport. | Add cross-field invariants for transport, topology, routing, listener and backend. |
| F-18 | Topology coverage | `SEPARATE_PORTS` is not generated as a first-class topology; existing test coverage does not prove that topology. `SEPARATE_IPS` is limited; `REMOTE_NODE` is present in IR but not supported by Desired State/Planner. | Define supported topology matrix and either implement each topology end-to-end or explicitly reject it. |
| F-19 | IP inventory | Public IPv4 summary can count interface records rather than unique addresses. Planner may infer multiple IPs that later resolve to fewer unique values; candidate fallback is limited. | Deduplicate at the fact boundary and make candidate selection robust to failed resolution. |
| F-20 | Group identity | `group_id()` joins service IDs with `+`, while service IDs can themselves contain `+`; distinct sets can collide. | Use an unambiguous canonical encoding or stable digest and test collision cases. |
| F-21 | Transaction durability | Backup handles are local to `execute()`; `rollback_available` is not an externally actionable recovery interface. There is no durable journal, crash recovery, concurrency lock, or activation/reload lifecycle. | Define durable transaction records, lock scope, recovery API, and activation/verification stages before runtime apply. |
| F-22 | Reconciliation / health | Current logic is mainly listener classification (KEEP/REUSE/CHANGE/CREATE). It does not provide full config drift detection, backend health, periodic reconciliation, or safe REMOVE lifecycle. | Define desired-vs-actual reconciliation and health semantics; keep destructive actions disabled until separately reviewed. |

### Cross-cutting documentation and integration gaps

1. `poc/network-inspect/README.md` is stale: it describes a two-file, read-only inventory PoC and future work that is already present in the branch.
2. README's test inventory is stale: it references test modules that are absent from the current test directory and reports an obsolete total.
3. Module docstrings in Desired State and Capability Registry still describe Planner-related work as future/not implemented.
4. The shared UDP topology research note contains stale implementation-status statements.
5. The CLI wrapper exposes inventory/capability output but not a complete plan → validate → render → preflight → execute workflow.
6. No concrete production ExecutionPort or NGINX command adapter was identified.
7. No composition module, Caddy/HAProxy/Envoy renderer, durable reconciliation engine, or runtime apply CLI was identified.
8. The PoC does not have a dedicated CI workflow running its full test suite.

## 4. Test inventory and verification strategy

Static inventory found 12 test modules and 381 declared `test_*` methods. This is not a claim that 381 tests pass.

| Test module | Declared tests |
|---|---:|
| `test_executor.py` | 91 |
| `test_plan_validator.py` | 55 |
| `test_planner.py` | 59 |
| `test_nginx_preflight.py` | 50 |
| `test_nginx_renderer.py` | 30 |
| `test_target_mapping.py` | 30 |
| `test_capabilities.py` | 18 |
| `test_net_facts.py` | 16 |
| `test_inventory_build.py` | 10 |
| `test_providers_caddy.py` | 8 |
| `test_run_command.py` | 7 |
| `test_desired_state.py` | 7 |
| **Total** | **381** |

Recommended baseline command, to run from the repository root after synchronizing the intended branch:

```bash
python3 -m unittest discover -s poc/network-inspect/tests -p 'test_*.py' -v
```

The following renderer/executor contract tests are expected to expose the current mismatch and must be treated as baseline regressions to resolve, not as confirmed executed failures in this audit:

- `test_nginx_executor_is_pinned_to_the_renderers_contract`
- `test_renderer_and_executor_target_kind_constants_still_agree`
- `test_valid_multi_group_renderer_output_no_longer_triggers_multiple_stream_blocks`
- `test_multiple_nginx_groups_still_resolve_to_exactly_one_target`
- `test_multi_group_renderer_output_executes_through_the_transaction`

### Required additional tests

- Planner output always passes Plan Validator, or returns a structured failure.
- Invalid IP, localhost/public exposure, and bind-address collision cases.
- Unknown listener owner under `specific`, `preferred`, and `any` port selection.
- Port allocation across multiple groups with no duplicate endpoint.
- QUIC `not_required` / `passthrough` / unsupported combinations.
- Provider absent vs unresolved vs present; NGINX dynamic module compiled vs loaded.
- TLS passthrough vs termination capability/rendering matrix.
- SNI newline, semicolon, whitespace, wildcard, IDNA, and malformed hostname injection cases.
- Invalid/missing/unknown Safety Policy actions.
- Duplicate public IP records and candidate fallback.
- Group ID collision cases.
- Multi-group artifact aggregation and exact target mapping.
- Failure injection at backup, apply, verify, rollback, and interrupted transaction recovery.
- NGINX integration in an isolated temporary configuration tree; do not point tests at a production config.
- Containerized provider discovery fixtures.
- End-to-end tests for every topology marked supported.

### Test gates

1. Unit suite passes.
2. Static architecture/contract checks pass.
3. Planner → Validator property/invariant tests pass.
4. Renderer output is validated in an isolated provider config.
5. Preflight proves exact target identity and composition scope.
6. Transaction tests prove rollback and recovery behavior.
7. Only then consider an opt-in runtime integration test on a disposable VM.

## 5. Recommended work plan

The order below is dependency-driven. Do not start provider expansion, CLI integration, or runtime apply before the earlier gates are complete.

### Stage 0 — synchronize and establish a reproducible baseline

**Goal:** ensure work starts from the intended remote branch and capture actual local/test state.

Tasks:
- Fetch and inspect `origin/variant-f-j`; record local HEAD, remote HEAD, ahead/behind, worktree status, and untracked files.
- Do not overwrite or reset user changes. Resolve divergence explicitly.
- Run the existing unit suite and record exact pass/fail/error/skip counts and duration.
- Confirm the five renderer/executor contract regressions above.
- Record Python version and required system/tool dependencies.

Acceptance:
- A reproducible baseline report exists.
- No user changes were discarded.
- Every known failure is classified as pre-existing, environment-related, or introduced by subsequent work.

### Stage 1 — restore core contract correctness (P1)

**Goal:** make Desired State → Planner → Plan IR → Validator deterministic and internally consistent.

Tasks:
1. Enforce Desired State validation at the public planning boundary.
2. Make Plan Validator mandatory after Plan IR construction.
3. Align Planner and Validator invariants for IPs, exposure, QUIC, transport, topology, and backend.
4. Replace static PROXY Protocol assumptions with registry-backed evidence.
5. Fail closed on unresolved provider presence and unloaded dynamic modules.
6. Fix endpoint identity and unknown-owner handling for all port-selection modes.
7. Implement collision-safe port allocation or reject `any` until a real allocator exists.
8. Resolve group ID collision risk.
9. Harden Safety Policy schema and default-deny behavior.
10. Validate and safely serialize SNI values.
11. Make TLS termination unavailable until a renderer genuinely supports it.

Acceptance:
- Every successful Planner result passes Plan Validator.
- Invalid or unresolved safety-critical inputs produce explicit structured failures.
- No unsupported capability is advertised as usable.
- All new regression tests pass.

### Stage 2 — settle NGINX artifact and configuration ownership (P1 architecture gate)

**Goal:** define exactly what the NGINX renderer produces and what resource it is allowed to manage.

Human decisions required before implementation:
- Is the managed target a complete standalone NGINX configuration, a top-level include fragment, or a specific managed include file?
- Who owns the live `stream {}` block and its include graph?
- Can other Server-manager modules (Panel, Hysteria2, etc.) write to the same file or include tree?
- Is the composition contract `COMPLETE_FILE`, `INCLUDED_FRAGMENT`, or an explicit unresolved state?
- What is the conflict policy when unmanaged content already defines `stream {}`?
- What exact file identity, symlink, ownership, permissions, and include-chain checks are required?

Implementation after decisions:
1. Define a typed composition scope and artifact contract.
2. Align Renderer and Executor target kind/name/artifact ID.
3. Implement deterministic multi-group aggregation.
4. Validate the composed candidate with the actual NGINX binary/config context.
5. Preflight the exact managed target and reject ambiguous ownership.
6. Add isolated integration fixtures for existing HTTP and stream sections.
7. Add backup, apply, verify, and rollback tests for the composed result.

Acceptance:
- One unambiguous artifact contract is shared by renderer, executor, and tests.
- Multi-group output is deterministic and valid.
- No unmanaged configuration is silently deleted or rewritten.
- No live file is changed when ownership/composition cannot be proven.

**Hard stop:** do not implement a generic merge or overwrite of `/opt/remnawave/nginx.conf` before the ownership/composition decision is recorded.

### Stage 3 — provider and topology capability truthfulness (P1/P2)

**Goal:** expose only provider/topology combinations that are actually implemented and testable.

Tasks:
- Define a support matrix for NGINX, Caddy L4, HAProxy, and Envoy by transport, routing mode, TLS behavior, and topology.
- Keep unimplemented renderer mechanisms ineligible in Planner.
- Decide how containerized providers are discovered and addressed.
- Implement or explicitly reject `SEPARATE_PORTS`, `SEPARATE_IPS`, and `REMOTE_NODE`.
- Make multi-provider planning and execution either coordinated transactionally or explicitly unsupported.
- Deduplicate network facts and add candidate fallback behavior.

Acceptance:
- Each advertised capability maps to a tested implementation path.
- Unsupported/unresolved provider/topology combinations fail with actionable reasons.
- No plan can silently skip groups because a renderer does not handle their mechanism.

### Stage 4 — execution durability, reconciliation, and health (P2)

**Goal:** turn the transaction abstraction into a recoverable, observable execution subsystem.

Tasks:
- Define durable transaction journal schema and lifecycle.
- Define lock scope and concurrency policy per managed target.
- Expose backup handles/recovery metadata through a stable API.
- Add crash/interruption recovery and idempotent retry semantics.
- Separate prepare, apply, activation/reload, verify, and rollback phases.
- Add config drift detection and backend health checks.
- Define safe REMOVE semantics separately; keep removal disabled until reviewed.
- Provide a concrete ExecutionPort only after target ownership and composition are settled.

Acceptance:
- Failure at every phase has deterministic recovery behavior.
- Concurrent operations on the same target are serialized or rejected.
- Recovery works after process interruption in an isolated integration environment.
- Health and drift status are explicit; no false claim of convergence.

### Stage 5 — CLI, CI, and controlled rollout (P2/P3)

**Goal:** expose the completed workflow without turning a PoC into an unsafe installer path.

Tasks:
- Add a dedicated CI workflow for the complete unit and architecture test suite.
- Update the PoC README and module docstrings to describe the actual architecture and status.
- Add a CLI flow for inventory → desired state → plan → validate → render → preflight → review.
- Keep apply behind explicit opt-in, a clear diff/preview, and a separate confirmation step.
- Add disposable-VM integration tests before any Server-manager production integration.
- Keep the PoC disconnected from the production installer until all gates pass and a separate integration review is approved.

Acceptance:
- CI is required for changes to this PoC.
- CLI never treats `planned` as authorization to apply.
- Preview identifies exact targets, listeners, ports, bind addresses, artifacts, and rollback expectations.
- Runtime apply remains disabled unless all safety and integration gates pass.

## 6. Implementation order and dependencies

```text
Stage 0: branch sync + real baseline
   |
   v
Stage 1: Desired State / Planner / Validator / capability / input safety
   |
   v
Stage 2: NGINX artifact contract + ownership/composition decision
   |
   v
Stage 3: provider + topology support matrix and truthful eligibility
   |
   v
Stage 4: durable execution + recovery + reconciliation/health
   |
   v
Stage 5: CI + CLI preview + disposable-VM integration
   |
   v
Separate production integration review
```

Parallelizable after Stage 0:
- Documentation cleanup can proceed alongside Stage 1.
- Test fixture expansion can proceed alongside the relevant fixes.
- Provider discovery research can proceed during Stage 1, but must not enable new provider mechanisms before their renderers/executors exist.

## 7. Explicit non-goals until the gates pass

Do not:
- connect the PoC to the main installer or production CLI;
- overwrite or rewrite the live NGINX configuration;
- merge arbitrary `stream {}` fragments without an ownership contract;
- enable Caddy/HAProxy/Envoy planning as if those providers were deployable;
- apply listener changes or remove existing listeners;
- enable `REMOTE_NODE` or mixed-provider execution;
- interpret `outcome=planned` as permission to execute;
- claim rollback safety without durable recovery evidence.

## 8. Final assessment

The PoC is a useful experimental architecture foundation, not a production network configurator. Its strongest pieces are the read-only inventory/correlation work, explicit data models, pure validation components, target registry direction, and transaction-state-machine design. Its principal weakness is integration: the contracts are not yet enforced across the complete path, and the NGINX path has a concrete renderer/executor mismatch plus an unresolved live-config ownership problem.

**Recommended next engineering step:** Stage 0 on the actual local checkout, followed by Stage 1's Planner → Validator and NGINX renderer/executor contract regressions. Do not begin NGINX composition implementation until the human ownership decision in Stage 2 is recorded.
