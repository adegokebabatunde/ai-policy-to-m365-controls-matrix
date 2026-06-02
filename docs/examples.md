# Worked examples

Three policy statements mapped end to end.

## Example 1 — "Regulated data must not be shared externally"

- **Control(s)**: Purview DLP across Exchange, SharePoint, OneDrive.
- **Enforcement mode**: `Full` — a block action prevents the share in the
  standard path.
- **Licensing**: M365 E3/E5 or compliance add-on.
- **Residual gap**: content already copied to an unmanaged personal device
  before the policy applies.
- **Decision**: pair with Endpoint DLP and device-compliance Conditional Access
  to shrink the gap; accept the residual offline-copy risk with review.

## Example 2 — "Staff must not paste regulated data into web AI tools"

- **Control(s)**: Endpoint DLP paste controls + managed-browser (Edge) data
  protection + Conditional Access requiring a compliant device.
- **Enforcement mode**: `Partial` — enforced on managed devices and the managed
  browser, not on an unmanaged laptop with a different browser.
- **Licensing**: M365 E5 / E5 Compliance + Intune.
- **Residual gap**: unmanaged personal devices using non-Edge browsers.
- **Decision**: roadmap item to extend MAM coverage; advisory training in the
  interim.

## Example 3 — "AI output must not be treated as source of truth"

- **Control(s)**: awareness training + labeling of AI-assisted documents.
- **Enforcement mode**: `Advisory` — there is no technical control that can
  enforce human judgment.
- **Licensing**: none.
- **Residual gap**: entirely dependent on user behavior.
- **Decision**: accept as a training/culture control; measure via spot checks,
  not technical telemetry.
