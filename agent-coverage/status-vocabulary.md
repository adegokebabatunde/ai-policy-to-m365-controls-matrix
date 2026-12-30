# Status vocabulary

This module uses **two separate fields** for every workflow step. Keep them separate. Merging them recreates the error this module exists to prevent: a policy that exists, for traffic that never reaches it.

| Field | Question it answers |
|---|---|
| `coverage_status` | Did this step's traffic reach a network control that can act on it, and was that proven? |
| `effective_enforcement_mode` | Given that coverage, how strongly does the network control enforce on this step? |

The same coverage values are reused for `data_protection_status` (see `method.md`, section 2), which records Purview coverage separately from network enforcement.

All values are plain ASCII so they can be typed and filtered reliably in Excel. The full list of allowed values for every field is in [`templates/allowed-values.csv`](templates/allowed-values.csv).

## Coverage status

| Value | Definition | Minimum evidence |
|---|---|---|
| `Enforced tested` | Traffic is acquired and supported, a policy is linked, and both an approved and a prohibited test produced the expected result within the evidence validity period | Linked approved and prohibited transaction traces with matching log entries |
| `Enforced untested` | Traffic is acquired and supported, and a policy is linked, but no valid test exists | Configuration evidence |
| `Acquired not inspected` | Traffic reaches the enforcement point, but the protocol, request type, or connector is not supported by the control | An observed log entry with no policy decision, or a documented limitation reference |
| `Not acquired` | Traffic does not reach the enforcement point | A trace showing no log entry, path analysis, or a documented limitation reference |
| `Unknown` | Not yet established. **Default for every step.** | None |
| `Out of scope` | Deliberately excluded from this assessment | Rationale recorded in the register `notes` field |

### Rules

1. Every step starts as `Unknown`.
2. A step may be set to `Enforced tested` only with linked approved **and** prohibited traces whose evidence has not expired (see `evidence-collection.md`, section 6).
3. A status is never raised without evidence. When evidence expires, the step returns to `Enforced untested`.
4. Every step that is not `Enforced tested` or `Out of scope` must have an open residual gap log entry. This includes `Enforced untested` (gap type `Untested`).
5. A step that is `Enforced tested` with mode `Partial` must also have a gap entry of type `Bypass`.
6. Where it is unclear whether an excluded request is forwarded but not inspected, or not forwarded at all, use `Not acquired`. Both produce no enforcement; the conservative value avoids implying visibility that has not been shown.

## Mapping to enforcement modes

The enforcement modes are defined in [`../matrix/enforcement-modes.md`](../matrix/enforcement-modes.md). **That file remains the canonical definition** of `Full`, `Partial` and `Advisory`. Apply its five-step assignment method to the **step's own traffic path**.

| Coverage status | `effective_enforcement_mode` |
|---|---|
| `Enforced tested` | `Full` if the tested control stops the prohibited action on this step's standard path with no known bypass. Otherwise `Partial`, with the bypass recorded in the gap log. |
| `Enforced untested` | `Partial` at most. A Full claim requires a test. |
| `Acquired not inspected` | `Advisory` only if the logged traffic is reviewed by a named role on a defined cadence (record it in `notes`). Otherwise `None`. |
| `Not acquired` | `None` |
| `Unknown` | `Not assignable` |
| `Out of scope` | `Not assignable` |

`Full` applies only to the restriction that was tested. Record that restriction in `notes` (for example, "destination category block").

### Values specific to this module

These two values extend, and do not change, the canonical vocabulary. They are used only in `agent-coverage/`.

| Value | Meaning | Why it is needed |
|---|---|---|
| `None` | No network control acts on this step. It neither prevents, informs, nor detects. | `Advisory` still informs or detects. Traffic that never reaches the control does neither, so `Advisory` would overstate coverage. |
| `Not assignable` | A mode cannot be assigned until coverage is established | Prevents a guessed mode on an `Unknown` step |

`effective_enforcement_mode` describes the **network control** only. Compensating controls such as application permissions or connector restrictions are recorded in the residual gap log.
