# Security Policy

[LibraxisAI](https://github.com/LibraxisAI) ships local-first inference engines, open weights, and clinical AI infrastructure. We treat security reports the way a clinic treats critical incidents — fast, quiet, structured.

---

## Reporting a vulnerability

**Please do not open a public GitHub issue for security problems.**

Send a private report to:

- **Security & group contact:** [contact@libraxis.ai](mailto:contact@libraxis.ai)
- **Builder lab (Vetcoders):** [hello@vetcoders.io](mailto:hello@vetcoders.io)

### What to include

- The repo, model checkpoint, or endpoint affected.
- A clear description of the issue and its impact.
- Reproduction steps (or a proof-of-concept).
- Suggested mitigation, if you have one.
- Whether you would like credit and how (handle / name).

### What to expect

- **Acknowledgement within 72 hours.**
- **Triage and severity scoring within 7 days.**
- **Remediation timeline** depending on severity:
  - Critical (data exposure, auth bypass, RCE): days, with private patch first.
  - High: 1–2 weeks.
  - Medium: scheduled in next minor release.
  - Low: tracked, fixed when the area is touched.
- **Credit.** If you want it, we will list you in the affected repo's `SECURITY.md` or release notes once the fix is public.

---

## Scope

In scope:

- All public repos under [`github.com/LibraxisAI`](https://github.com/LibraxisAI) — unless explicitly archived
- `libraxis.com` and `api.libraxis.com` — public site and operated endpoints
- Model packages published under [`huggingface.co/LibraxisAI`](https://huggingface.co/LibraxisAI)

Sister organizations [**Vetcoders**](https://github.com/vetcoders) and [**Loctree**](https://github.com/Loctree) maintain their own security policies — report to them directly for issues inside their orgs.

Out of scope:

- Third-party services we use (Cloudflare, Hugging Face, GitHub, etc.) — report to them
- Social engineering of team members
- DoS / volumetric attacks — use responsible testing
- Findings already reported — we will tell you if we know

---

## Disclosure

We practise **coordinated disclosure**:

1. You report privately.
2. We acknowledge, triage, fix.
3. We coordinate the public disclosure window with you (default: 90 days from report, shorter if patched faster).
4. After patch + window, we publish an advisory and credit if requested.

---

<sub>© 2024–2026 LibraxisAI</sub>
