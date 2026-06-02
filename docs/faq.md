# FAQ

**Q: Isn't an Advisory control just a failure?**
No. Some requirements — like "use human judgment on AI output" — cannot be
technically enforced by anyone. Marking them Advisory and backing them with
training is the correct, honest outcome.

**Q: Why include licensing in the matrix?**
Because a control you are not entitled to is not a control. Surfacing the
licensing dependency early prevents designing an enforcement model you cannot
actually deploy.

**Q: How granular should a policy statement be?**
Atomic. One testable requirement per statement. If a sentence contains "and",
it is probably two statements that map to different controls.

**Q: Does this cover Copilot specifically?**
Yes — Copilot honors permissions and label-based encryption, so the
classification and access rows directly shape what Copilot can surface. See the
companion sensitivity-label repo for the labeling foundation.

**Q: Can I publish my completed matrix?**
Only after anonymizing. Remove tenant names, internal URLs, and any
organization-identifying detail. Use the companion anonymization checklist.

**Q: How often should the matrix be reviewed?**
Whenever the AUP changes, when a new Microsoft 365 control becomes available,
or at least quarterly.
