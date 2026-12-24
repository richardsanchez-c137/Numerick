# NUMERICK — Phase 1B Permission and Confirmation Model

**Status:** Approved for implementation
**Phase:** 1B — Permission and Confirmation
**Approval date:** 24 December 2026
**Baseline:** `main` at `596e05b`
**Implementation branch:** `feat/phase-1b-permission-model`
**Dependency:** Phase 1A structured `ToolResult` and ToolRegistry integration

## 1. Purpose

Introduce a host-enforced permission system that controls which registered tools NUMERICK may execute. The system distinguishes read-only inspection, reversible actions, consequential actions and prohibited operations.

The model may request a tool, but it must never grant permission to execute it. Permission decisions belong exclusively to the host application and the user. The same policy must protect text-agent, voice-agent, deterministic and compatibility execution paths.

## 2. Permission levels

Every registered tool must have exactly one host-defined permission level.

| Level | Name | Meaning |
|---|---|---|
| 1 | `ReadOnly` | Reads information without intentionally changing external state. |
| 2 | `Reversible` | Performs a limited action that can normally be undone without significant data loss. |
| 3 | `Consequential` | Changes user data, external state or system configuration, or performs an action with meaningful consequences. |
| 4 | `Restricted` | Must not execute through the ordinary tool system. |

Permission levels are assigned by application code, not by the model or tool-call arguments. Unknown or unclassified tools are denied by default. The permission enum must use an Unspecified sentinel as its default value. Unspecified is not an executable permission level, and tool registration must reject it.

## 3. Default execution policy

### 3.1 ReadOnly

- Executes without confirmation.
- Remains within declared resource boundaries.
- Does not modify files, application state or external services.
- Cannot gain additional permissions through model-supplied arguments.

### 3.2 Reversible

- Requires confirmation for every invocation by default.
- Confirmation identifies the exact requested action and target.
- A user may explicitly configure a preference for a specific reversible tool.
- Consent is never inferred from prior approvals or silence.
- A changed tool, target or meaningful argument invalidates prior approval.

### 3.3 Consequential

- Always requires explicit, one-time confirmation.
- Approval applies only to the exact action presented.
- Permanent or blanket approval is not supported.
- The user sees the target, scope and expected effect before approval.
- If the action cannot be described safely, execution is denied.

### 3.4 Restricted

- Never executes through the ordinary permission system.
- A confirmation prompt cannot override this classification.
- Restricted operations are not exposed as ordinary executable tools.

## 4. Current tool classification

The verified Phase 1A baseline contains nine registered tools:

| Registered tool | Permission level | Default behavior |
|---|---|---|
| `get_local_time` | ReadOnly | Automatic |
| `list_project_files` | ReadOnly | Automatic |
| `read_project_file` | ReadOnly | Automatic |
| `search_project_files` | ReadOnly | Automatic |
| `find_cpp_symbol` | ReadOnly | Automatic |
| `inspect_cpp_member_relationship` | ReadOnly | Automatic |
| `inspect_cpp_component` | ReadOnly | Automatic |
| `describe_project_architecture` | ReadOnly | Automatic |
| `open_application` | Reversible | Confirmation required |

No currently registered tool is classified as Consequential or Restricted. Future file-writing, deletion, installation, messaging, purchasing, publishing, administrative or system-configuration tools require an explicit classification before registration. Modifying user files is not ReadOnly merely because an operation may be reversible.

## 5. Confirmation requirements

### 5.1 Confirmation request

Before asking for approval, the host constructs a permission request containing:

- Tool name and permission level.
- Plain-language action description.
- Intended target or resource.
- Relevant arguments in a safe, displayable form.
- Expected effect and relevant scope or limitations.
- Whether approval is mandatory.

Sensitive arguments, credentials, tokens and private data must not be displayed unnecessarily. The model cannot rewrite the permission request to make an action appear safer.

### 5.2 Confirmation decisions

The interface supports:

- **Allow once:** Approve this exact invocation.
- **Deny:** Reject this invocation.
- **Cancel:** Abandon the pending operation.

A Reversible tool may additionally support an explicit user preference to allow that tool without repeated prompts. Consequential tools never support permanent or blanket approval.

### 5.3 Approval binding

Approval is bound to the exact invocation and identifies at least the tool name, validated arguments, intended target, request/execution context, decision and expiry/invalidation state. Approval is single-use and cannot be transferred to another call, target, turn or modified arguments.

A model-generated claim such as "the user approved this" is not authorization.

### 5.4 Ambiguous or unavailable confirmation

- Ambiguous answers fail closed.
- Silence is not approval.
- A timed-out confirmation request does not execute the tool.
- If the confirmation provider is unavailable, approval-required actions are denied.
- A stale approval is never reused.

## 6. Text and voice confirmation

Both modes use the same host-owned policy and decision validation. The confirmation provider may differ by mode.

**Text:** Display the action and wait for a direct user decision. Anything other than explicit approval does not authorize execution.

**Voice:** Speak a clear description and request an explicit response. The microphone must not interpret NUMERICK's own speech as approval. Ambiguous or incorrectly transcribed responses do not authorize execution. The user can deny or cancel. Voice approval is not delegated to the language model for interpretation.

## 7. Enforcement architecture

### 7.1 Host ownership

The model cannot change permission levels, override a denial, create an approval record, reuse an expired approval, execute a Restricted tool or bypass confirmation through another agent path.

### 7.2 Registry enforcement

The permission gate protects the actual execution boundary. Checking only the ordinary model-directed loop is insufficient. The deterministic `inspect_cpp_member_relationship` path and every compatibility interface, including `executeLegacy`, receive identical protection. No public execution path may invoke a registered handler without passing through policy enforcement.

### 7.3 Tool metadata

Tool registration carries host-side permission metadata. It is not a model-controlled instruction or a mechanism for the model to grant authorization. Existing Phase 1A argument validation remains in force.

### 7.4 Execution flow

1. Receive a tool request.
2. Validate the tool name and argument structure.
3. Look up the registered tool and host-defined permission level.
4. Reject unknown or unclassified tools.
5. Evaluate the permission policy.
6. Request user confirmation when required.
7. Validate and consume the exact approval decision.
8. Execute the handler only after authorization.
9. Record the final structured result.
10. Return the safe result through the existing ToolAgent conversation protocol.

No handler is entered before authorization succeeds.

## 8. Denial and cancellation semantics

Reuse the existing `ToolResult` statuses:

| Event | Status | Error code |
|---|---|---|
| User denies an action | `Rejected` | `PermissionDenied` |
| Policy denies an action | `Rejected` | `PermissionDenied` |
| Restricted tool requested | `Rejected` | `PermissionDenied` |
| Approval unavailable | `Rejected` | `PermissionDenied` |
| User cancels a pending operation | `Cancelled` | `Cancelled` |
| Approved execution succeeds | `Succeeded` | `None` |

For denied or cancelled pending actions, the handler is not invoked, `handlerInvoked` remains false, successful output remains empty and a safe message explains the outcome. A permission denial is not a handler failure.

## 9. Global cancellation and stop behavior

The user needs a reliable way to stop pending agent activity. The implementation must:

- Cancel a pending confirmation immediately.
- Prevent the next tool call from starting after cancellation is observed.
- Prevent another model/tool round from starting after cancellation is observed.
- Invalidate unused pending approvals when the relevant operation is cancelled.
- Report cancellation through structured diagnostics.
- Never report a cancelled action as successful.

The current ToolRegistry and handlers execute synchronously. Immediate interruption of an already-running, non-cooperative handler cannot be promised by merely adding a cancellation flag. Implementation must distinguish cancellation before execution, while awaiting confirmation, between agent steps and during an already-running handler. Cooperative handler cancellation and enforced deadlines require an execution-context/cancellation mechanism and must not be claimed until implemented and tested.

## 10. Audit and privacy

Permission events should record timestamp, tool name, permission level, approval decision, handler-invocation state, final structured outcome and a safe action summary. Logs must not contain raw credentials, tokens or unnecessarily sensitive arguments.

Records distinguish an action requested, approved, executed and completed successfully. Approval alone is never evidence of successful execution. This phase does not require a new general-purpose logging framework or a comprehensive diagnostic-export system.

## 11. Permission preference storage

Saved preferences must be explicitly selected by the user, stored separately from model-generated conversation content, inspectable and revocable, limited to their declared scope, and denied by default when missing, malformed or unreadable. Consent is never inferred from silence, previous behavior or model output. Consequential and Restricted operations cannot receive permanent authorization.

## 12. Regression-test requirements

### Classification

- Every registered tool has an explicit permission level.
- Unknown or unclassified tools are denied.
- Model arguments cannot override permission metadata.

### Automatic execution

- ReadOnly tools execute without confirmation.
- Existing read-only outputs and workspace restrictions remain unchanged.

### Reversible actions

- `open_application` requests confirmation by default.
- Approval authorizes exactly one matching invocation.
- Denial prevents handler invocation.
- Changed arguments invalidate approval.
- Explicit preferences apply only within their declared scope.

### Consequential and Restricted actions

- Consequential actions require one-time approval.
- Repeated calls require separate approval.
- Restricted actions remain blocked even if a confirmation is offered.
- A model-generated approval claim cannot authorize execution.

### Agent compatibility

- Model-directed calls pass through the permission gate.
- Deterministic relationship inspection cannot bypass the gate.
- Text and voice use the same policy.
- Legacy registry interfaces cannot bypass the gate.
- The existing conversation protocol remains compatible.

### Cancellation and failure

- Cancelling a pending confirmation prevents execution.
- Cancellation between calls prevents the next call.
- Missing confirmation providers fail closed.
- Ambiguous confirmation does not authorize execution.
- Denial uses `Rejected` / `PermissionDenied`.
- Cancellation uses `Cancelled` / `Cancelled`.
- Diagnostics accurately report whether the handler was invoked.

## 13. Implementation sequence

### Step 1 — Permission architecture

- Add permission-level definitions with Unspecified as the fail-closed default; reject unclassified registration.
- Add host-owned permission metadata to registered tools.
- Define permission decisions and confirmation interfaces.
- Classify all nine existing tools.
- Test all current classifications and verify that Unspecified permission metadata is rejected.

### Step 2 — Confirmation policy

- Implement default policy evaluation.
- Add text and voice confirmation providers.
- Bind approvals to exact invocations.
- Implement denial, expiry and cancellation of pending approvals.

### Step 3 — Execution enforcement

- Place enforcement at the registry execution boundary.
- Ensure all ToolAgent paths use the same gate.
- Protect compatibility interfaces.
- Prevent handler entry without authorization.
- Add permission audit events.
- Integrate global stop behavior at supported boundaries.

### Step 4 — Regression and integration verification

- Test all permission levels, approval/denial, text/voice parity and bypass resistance.
- Test cancellation behavior and limitations.
- Run the complete CTest suite and clean Release verification.
- Run manual text and voice integration tests.
- Update project-state documentation.

Each step must be independently buildable and testable before proceeding.

## 14. Out of scope

This specification does not itself implement general Windows UI Automation, arbitrary shell/script execution, file modification/deletion tools, full cooperative cancellation for every existing handler, enforced per-tool timeout infrastructure, a new logging framework, a graphical settings application, autonomous approval or broad operating-system control. Timeout enforcement and deeper runtime recovery remain explicit outstanding reliability work.

## 15. Acceptance criteria

Phase 1B is complete only when:

1. Every registered tool has an explicit permission classification.
2. Read-only execution works without unnecessary prompts.
3. Reversible actions require confirmation by default.
4. Consequential actions require exact, one-time confirmation.
5. Restricted actions cannot be authorized.
6. Enforcement occurs before handler invocation.
7. No agent or compatibility path bypasses the permission gate.
8. Text and voice use the same host-owned policy.
9. Pending operations can be cancelled safely at supported boundaries.
10. Permission decisions are logged without exposing sensitive data.
11. Automated and manual integration tests pass.
12. Documentation matches actual implementation and limitations.

**Governing principle:** NUMERICK may propose an action, but only the host permission system and the user's explicit authorization may allow it to proceed.
