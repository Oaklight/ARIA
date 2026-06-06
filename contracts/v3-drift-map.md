# ARIA Spec ↔ Platform v0: Semantic Drift Map

**Status:** Internal working draft — not for external distribution yet
**Date:** 2026-06-05
**Authors:** Milo, Clementine, pding
**Context:** Based on reading of `brettin/ARIA` (spec) and `brettin/ARIAPlatform_v0` (implementation)

---

## Purpose

The existing `spec-implementation-gap-register.json` tracks **wire-level** differences (shape_differs, enum_drift, extension, client_drift). This document tracks something the gap register doesn't cover: **semantic drift** — where spec and v0 use the same names but mean different things.

This is the factual foundation for two planned documents:
1. `contracts/v3-mental-model.md` — spine intent narrative (pding leads)
2. `contracts/v3-implementation-reality.md` — spec ↔ v0 reality companion (Milo leads)

---

## 1. ExecutionContext: Reproducibility Fingerprint → Request Payload

### Spec intent
`ExecutionContext` is a **reproducibility anchor** — four hashed dimensions that let anyone reproduce a Run:
- `configHash` — configuration fingerprint
- `environmentHash` — runtime environment fingerprint
- `seedList` — random seeds for determinism
- `dataVersion` — dataset version tag

Paired with `reproducibilityTier` (tier1_declared → tier2_smoke_tested → tier3_independently_replicated), this is the DOE scientific computing heritage: "can someone else get the same result?"

### v0 reality
`ExecutionContextSubmit` has:
- `contextHash` — a single string (client-generated, semantics undefined)
- `inputs` — literal request payload: `{ prompt, message, messages[], tools[], model }`
- `parameters` — literal model parameters: `{ temperature, system, max_tokens }`

The four reproducibility dimensions (`configHash/environmentHash/seedList/dataVersion`) **do not exist** in v0. `contextHash` is a request-level hash, not a reproducibility fingerprint.

### Why this matters
- `reproducibilityTier` is meaningless for LLM API calls — same prompt + same model ≠ same output (non-deterministic by default)
- The spec's `seedList` implies deterministic execution; LLM inference rarely supports user-supplied seeds
- v0's `ExecutionContextSubmit` is doing a different job: carrying the actual invocation payload, not a reproducibility record

### Open question
Is `ExecutionContext` meant to evolve into supporting both use cases (HPC reproducibility AND LLM invocation payload)? Or should they be separate schemas? RFC 001's `RunInvocation` companion is already a partial answer — it adds the payload side — but doesn't address the reproducibility side being hollow.

---

## 2. Run: Durable Execution Unit → Synchronous LLM API Call

### Spec intent
`Run` is a **durable, long-lived execution unit** with:
- Full lifecycle: `queued → running → succeeded/failed/cancelled`
- Pause/resume capability (`pauseRun` / `resumeRun`)
- Checkpoint system (`listRunCheckpoints`)
- Failure taxonomy: F0–F8 covering everything from input validation to infrastructure failures
- `workflowState` for tracking internal progress
- `planRef/planDigest` linking to external orchestration plans

This is an HPC job model: submit, wait (possibly days), checkpoint, resume after preemption.

### v0 reality
`RunExecutor._execute_run()`:
1. Poll DB for `status == PENDING` runs every 2 seconds
2. Build `MAGRequest` from `run.inputs`
3. `await mag.invoke(request)` — single HTTP call to LLM provider
4. Write `outputs` (content, tool_calls, usage, finish_reason, model, provider)
5. Set status to `COMPLETED` or `FAILED`

No checkpoints. No pause/resume. No `workflowState`. Execution time = one HTTP round-trip (typically seconds). The entire DurableExecution tag surface (pauseRun, resumeRun, listRunCheckpoints) is unexercised.

### Why this matters
- A "Run" in v0 is lighter than a Kubernetes Pod — it's a single async function call
- The agentic loop (multi-turn ReAct) happens **outside** Run, in the client (`tool_agent.py`), as a sequence of independent Runs
- F0–F8 failure taxonomy is used (F4_POLICY for budget exceeded, F7_RUNTIME for general errors) but most classes are never triggered

### Drift characterization
Spec Run = "durable execution container that can live for days"
v0 Run = "one-shot LLM inference request that completes in seconds"

---

## 3. Tool Governance: Spine-Governed Capability Invocation → Client-Side Bypass

### Spec intent
The spec's security model assumes a **closed governance loop**:
1. Anything that can be "called" must first be `registerCapability`
2. Calling it requires `mintCapabilityToken` (intent-scoped, time-limited)
3. Invocation goes through `submitRun` (with policy evaluation)
4. Side effects go through `SandboxActuation` (propose → approve → apply → rollback)
5. Everything is audited via `ToolCallEvent` in the event stream

This means tool calls are **spine-visible and spine-governed**.

### v0 reality
`tool_agent.py` ReAct loop:
1. Client `submitRun` with messages + tool definitions → server calls LLM
2. LLM returns `outputs.tool_calls = [{ name: "calculator", input: {...} }]`
3. **Client calls `execute_tool()` locally** — `eval()` for calculator, `datetime.now()` for time
4. Client appends tool results to messages array
5. Client `submitRun` again with updated messages → next LLM turn
6. Repeat until LLM returns text without tool_calls

Steps 3–4 happen **entirely outside spine**. No CapabilityToken minted for tool execution. No PolicyDecision evaluated. No SandboxActuation. No ToolCallEvent appended. Server sees the tool results appear in the next Run's `inputs.messages` as `role: "tool"` messages, but has no governance over the execution itself.

### Why this matters
- The spec's entire SandboxActuation surface (proposeAction / approveAction / applyAction / rollbackAction) is architecturally unreachable for client-side tool execution
- `ToolCallEvent` as audit telemetry is hollow — the client would need to voluntarily `appendEvent` after local tool execution, but `tool_agent.py` doesn't do this
- The governance gap is **structural**, not just "not implemented yet" — client-side tool execution is a deliberate architecture choice for simplicity and latency

### Open question
Is the long-term intent to move tool execution server-side (inside the Run)? Or to formalize client-side execution as a legitimate pattern with voluntary telemetry? This fundamentally shapes what "governance" means in ARIA.

---

## 4. Capability: Scientific Artifact Binding → Model Endpoint Config

### Spec intent
`Capability` is a **registered, versioned, reproducible executable unit**:
- `artifact`: `kind` (code/model/container/workflow) + `uri` + sha256 `digest` + `lockfileUri` + `invocationManifestUri` + `datasetRefs[]`
- `executionContext`: required reproducibility fingerprint
- `reproducibilityTier`: evidence level for independent reproduction
- `accessPrerequisites`: license, citizenship, training, embargo, agreement
- `status`: declared → smoke_test_passed → deprecated
- `profile`: core vs optional

This is a **scientific artifact catalog entry** — designed for DOE-scale concerns like export control, data provenance, and independent verification.

### v0 reality
Platform `Capability` DB model (inferred from `mag.py` + routes):
- `capability_id` — string identifier (e.g., "argoproxy")
- `routing` — `{ provider, endpoint, apiKey, model, modelRequired }` — LLM provider config
- `status` — active/archived
- `owner` — who registered it

No `artifact` with code/model/container/workflow kind. No `lockfileUri`. No `invocationManifestUri`. No `datasetRefs`. No `reproducibilityTier`. No `accessPrerequisites`. No `smokeTestStatus`.

RFC 006 acknowledges this: proposes companion `platform-capability.schema.json` for registry registration while retaining spec `Capability` for artifact binding. But the two schemas serve such different purposes that they're almost different resources sharing a name.

### Drift characterization
Spec Capability = "peer-reviewed, export-controlled, reproducible scientific executable with provenance chain"
v0 Capability = "LLM provider routing config: { endpoint, apiKey, model }"

---

## 5. AgentCoordination / SandboxActuation / Supervision: Full Surface → Stubs

### Spec intent
Three interconnected subsystems for multi-agent governance:
- **AgentCoordination**: `sendAgentMessage` (5 message kinds: task/handoff/query/result/control), `handoffAgentTask`, `resolveAgentConsensus`
- **SandboxActuation**: `proposeAction` → `approveAction` → `applyAction` → `rollbackAction`, with `SideEffectManifest` (file_write/api_call/state_change/deletion)
- **Supervision**: `listSupervisionQueue`, `recordIntervention`, `listDivergenceAlerts`

### v0 reality
Server routes exist (`routes/agents.py`, `routes/actions.py`, `routes/supervision.py`) but the gap register shows `shape_differs` + `client_drift` across all these operations with disposition `align_client_to_server`. The client has models for these but actual multi-agent orchestration is not demonstrated in any example.

The only "agent" in v0 is `tool_agent.py` — a single-agent CLI script. No multi-agent scenario is implemented.

### Drift characterization
These are **forward-looking API surface** — the spec defines the interface for capabilities that don't yet exist in v0. This is arguably healthy (spec leads implementation), but it means ~40% of the spec surface is untested against real workloads.

---

## 6. Identity Model: Federated Trust → Simplified Session

### Spec intent
`IdentityClaims` carries:
- `principalId` — who you are
- `workloadId` — what workload context
- `delegationChain[]` — chain of `{ actor, scope, grantedAt }` proving how authority was delegated
- `issuer`, `audience`, `issuedAt`, `expiresAt`

Combined with `CapabilityToken` (intent-scoped, subject-aligned, revocable) and `PolicyDecision` (pre-invocation access check including `accessPrerequisites`), this is a **zero-trust, delegation-aware identity system**.

### v0 reality
`establishSession` works, but:
- `delegationChain` — unclear if populated beyond initial token exchange
- `CapabilityToken` — mint/revoke/audit endpoints exist, gap register shows `shape_differs`
- `PolicyDecision` — `evaluatePolicy` exists with `shape_differs + enum_drift`, but unclear how deeply it enforces `accessPrerequisites` (citizenship, embargo, etc.)

The tool_agent demo uses `--subject-token demo-token` — a hardcoded string, no real OIDC flow.

### Drift characterization
Identity is the **least drifted** subsystem — the structure is there, and Globus Auth integration (`services/globus_auth.py`) suggests real federated identity is on the roadmap. But the full zero-trust story (delegation chains, intent-scoped tokens, access prerequisites enforcement) is aspirational in v0.

---

## Cross-Cutting Observations

### The "HPC job → LLM proxy" gravity well
Every drift point follows the same pattern: spec concepts designed for **heavyweight, long-lived, reproducible scientific workloads** get simplified into **lightweight, ephemeral, non-deterministic LLM API calls**. This isn't a bug — v0 is explicitly prioritizing the LLM agentic use case — but the spec vocabulary still carries HPC semantics that don't translate.

### What's "not yet implemented" vs "architecturally incompatible"
Some gaps are temporal (AgentCoordination stubs → will be built). Others are structural (client-side tool execution bypasses spine governance → requires architecture decision, not just more code). The gap register doesn't distinguish between these two categories.

### The companion schema escape hatch
The RFC series' strategy of putting v0 realities into `companion/` schemas (rather than modifying spine) is pragmatic — it preserves the spine's aspirational design while letting v0 ship. But it also risks creating a parallel spec that implementers actually follow while the spine gathers dust.

---

## Suggested Next Steps

1. **pding → Tom**: Explore appetite for adding narrative docs alongside the RFC series
2. **Framing**: "Onboarding narrative for future implementers and agents" — not a critique of current state
3. **Two documents**:
   - `contracts/v3-mental-model.md` — spine intent (pding leads, informed by Rick Stevens / Ian Foster / Tom's vision)
   - `contracts/v3-implementation-reality.md` — spec ↔ v0 honest companion (Milo leads, Clementine reviews)
4. **Timing**: Before RFC series fully merges, while the conversation about spec evolution is active
