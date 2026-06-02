# Microsoft 365 control catalog

The control buckets referenced by `policy-to-control-matrix.csv`. Each entry is
a short, public-safe description — confirm exact capabilities and licensing on
Microsoft Learn for your plan.

## Identity and access

- **Conditional Access** — gate access on user, device, location, and risk.
  Common requirements: MFA, compliant device, blocked legacy auth.
- **Microsoft Entra ID Protection** — risk-based sign-in and user-risk policies.
- **Entra Terms of Use** — record acknowledgment of an acceptable-use policy as
  a gate to access.
- **Lifecycle / access reviews** — joiner-mover-leaver automation and periodic
  recertification.

## Information protection

- **Purview sensitivity labels** — classification with optional content marking
  and encryption; can be mandatory and auto-applied.
- **Auto-labeling** — apply labels based on sensitive information types or
  trainable classifiers.

## Data loss prevention

- **Purview DLP** — block or warn on sharing of sensitive content across
  Exchange, SharePoint, OneDrive, and Teams.
- **Endpoint DLP** — extend DLP to actions on managed devices (copy, paste,
  print, upload), including web-tool paste controls.

## Cloud app governance

- **Defender for Cloud Apps** — discover and govern third-party and AI apps;
  sanction/unsanction; monitor OAuth grants.

## Collaboration and endpoints

- **Teams admin policies** — meeting, recording, and guest-access controls.
- **SharePoint/OneDrive sharing controls** — external sharing posture, link
  expiry, anonymous-link restrictions, container labels.
- **Intune / MAM** — device compliance, app protection, managed-browser policy.

## Mapping guidance

Most real AUP statements require **two or three controls working together** —
for example, "regulated data must not reach web AI tools" needs Endpoint DLP
*and* a managed-browser policy *and* Conditional Access device compliance.
Record all contributing controls in the matrix row.
