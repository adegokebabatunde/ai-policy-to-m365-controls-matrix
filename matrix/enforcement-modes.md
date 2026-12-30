# Enforcement modes — Full / Partial / Advisory

The single most useful column in the matrix is the **enforcement mode**. It
tells a reader, at a glance, how much trust to place in a control. Assign it
honestly — an inflated `Full` is worse than an accurate `Advisory`.

## Definitions

### Full
The control **technically prevents** the prohibited action, or technically
guarantees the required one, with no reliance on user choice in the normal path.

- Example: a DLP policy that **blocks** external sharing of content matching a
  sensitive info type.
- Test: can a motivated, non-malicious user complete the prohibited action
  through the standard interface? If no, it is `Full`.

### Partial
The control **reduces** the risk meaningfully but has a known bypass, scope
limit, or dependency on conditions you do not fully control.

- Example: Endpoint DLP blocking paste into web AI tools **on managed devices
  using the managed browser** — but not on an unmanaged personal laptop.
- Test: does the control work in most paths but leave a defined gap? Then it is
  `Partial`, and the gap goes in the **Residual Gap** column.

### Advisory
The control **informs, deters, or detects** but does not prevent. Enforcement
depends on user behavior, after-the-fact review, or training.

- Example: a DLP **policy tip** that warns a user, or an awareness statement
  that AI output is not authoritative.
- Test: if the only thing standing between the user and the action is their own
  compliance, it is `Advisory`.

## How to assign a mode

1. Identify the **standard path** a typical user would take.
2. Ask whether the control stops the action in that path automatically.
3. Identify **bypasses** — unmanaged devices, alternate browsers, legacy auth,
   pre-existing links, offline copies.
4. If a bypass exists, downgrade from `Full` to `Partial` and record the gap.
5. If there is no technical prevention at all, it is `Advisory`.

## Why honesty matters

A matrix full of green `Full` labels that do not survive a pen test destroys
trust with auditors and leadership. A matrix that openly marks `Partial` and
`Advisory` rows — and routes their residual gaps to a risk decision — is the
artifact a mature program actually wants.

## Agent coverage extension

The `agent-coverage/` module uses these modes unchanged and adds two values that
apply only within that module:

- `None` — no network control acts on an agent workflow step. Stronger than
  `Advisory`, which still informs or detects.
- `Not assignable` — coverage has not been established, so no mode is assigned.

This file remains the canonical definition of Full, Partial and Advisory.
See `agent-coverage/status-vocabulary.md`.
