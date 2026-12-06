# DevSecOpsPE — The "Pro Enough" Guide to DevSecOps

A friendly, hands-on, zero-gatekeeping introduction to DevSecOps for students and new software engineers: build security into how you write, build and ship code, mostly through automation.

## Files in This Repository

- **[`pro-enough-devsecops-guide.md`](pro-enough-devsecops-guide.md)** — Full Markdown source (with Mermaid diagrams, tables, real config files and exercises).
- **[`pro-enough-devsecops-guide.html`](pro-enough-devsecops-guide.html)** — Standalone, offline, print-ready HTML handout.
- **[`pro-enough-devsecops-guide.pdf`](pro-enough-devsecops-guide.pdf)** — Ready-to-share PDF version.

## What's Inside

1. **Part 1: The Foundations** — What DevSecOps is (90-second history from waterfall to DevSecOps), shift left and shift right, permission/ethics/disclosure, the secure SDLC, threat modeling with STRIDE and data-flow diagrams, and lightweight team threat modeling.
2. **Part 2: The Core Risks** — Secure coding basics, the OWASP Top 10:2025 translated, secrets (never in Git; gitleaks, TruffleHog, push protection), an after-leak runbook, Vault/OpenBao, SOPS, cloud secret managers and OIDC, dependency risk (lockfiles, typosquatting) and SCA with Dependabot, Renovate and OSV-Scanner.
3. **Part 3: The Toolbelt** — SAST (Semgrep, CodeQL), DAST (ZAP), container hardening and scanning (distroless, non-root, Trivy, Grype), SBOMs (Syft, CycloneDX, SPDX), the supply chain incidents that shaped the field (SolarWinds, Codecov, Log4Shell, xz-utils, tj-actions, Shai-Hulud, trivy-action), SLSA/Sigstore/provenance, GitHub Actions hardening, and IaC scanning plus policy as code (Checkov, Trivy, OPA/Conftest, Kyverno).
4. **Part 4: Hands-On: From Zero to a Hardened Pipeline** — One running scenario that takes the tiny-notes app from no guardrails to pre-commit hooks, a least-privilege CI with secret scanning, SAST and SCA, a distroless image, scan + SBOM + keyless signing + provenance, an approval-and-verify deploy gate with OIDC, and Falco runtime alerting.
5. **Part 5: Running It for Real** — Runtime security and observability, incident response and blameless postmortems, DORA and vulnerability-SLA metrics, culture (security champions, paved roads), AI coding assistants and prompt injection, and a "Something broke, now what?" playbook.
6. **Appendix A:** The "Pro Enough" DevSecOps Cheat Sheet, grouped by job.
7. **Appendix B:** A–Z Glossary of every term and tool in the guide.
8. **Appendix C:** Where to Learn More (books, docs, courses, communities and hands-on labs).

## Read It Online

The latest edition of this guide, and the rest of the series, is free at **[proenough.com/guides](https://proenough.com/guides/)**.

## Suggest a Change

Corrections and improvements are welcome. [Open an issue](../../issues/new/choose) to flag a mistake, or send a pull request that edits `pro-enough-devsecops-guide.md` (the HTML and PDF are rebuilt after merging). See [`CONTRIBUTING.md`](CONTRIBUTING.md) for the details.

## Build

```bash
~/Claude/pe-guides-kit/.venv/bin/python ~/Claude/pe-guides-kit/build_guide.py ~/Claude/DevSecOpsPE/pro-enough-devsecops-guide.md
```

Writes the `.html` (diagrams inlined as SVG) and `.pdf` next to the Markdown source.

## License

© 2026 Sam Posten, ProEnough LLC. Licensed under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) (see [`LICENSE`](LICENSE)). You're free to read, print, share, and adapt it, including for classes and workshops, as long as you credit "Sam Posten, ProEnough LLC (proenough.com)" and share adapted versions under the same license.
