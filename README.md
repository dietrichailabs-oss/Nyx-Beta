<p align="center">
  <img src="assets/banner.png" alt="Nyx — Local-First AI Assistant for Windows" width="100%" />
</p>

# Nyx Windows Beta

<p align="center">
  <a href="https://github.com/dietrichailabs-oss/Nyx-Beta/releases/tag/1.0.0RC8"><img src="https://img.shields.io/badge/latest-RC8-5d5fef?style=for-the-badge" alt="Latest release: RC8" /></a>
  <a href="https://github.com/dietrichailabs-oss/Nyx-Beta/issues/new?template=bug_report.yml"><img src="https://img.shields.io/badge/report-a%20bug-d73a4a?style=for-the-badge" alt="Report a bug" /></a>
  <a href="https://github.com/dietrichailabs-oss/Nyx-Beta/issues"><img src="https://img.shields.io/badge/view-open%20issues-f0ad4e?style=for-the-badge" alt="View open issues" /></a>
</p>

Nyx is a **local-first Windows AI assistant** by Dietrich AI Labs. This public repository distributes beta builds, tester documentation, release notes, and verification information. It is not the private development repository.

> [!IMPORTANT]
> **Nyx Beta 1.0 RC8 is now available.** RC8 completed independent exact-package review, package-content and compliance validation, installer/portable lifecycle testing, source/runtime immutability checks, and a final read-only reconciliation of the protected RC7 rollback checkpoint before publication authorization.

## Download Nyx RC8

**Product:** `Nyx Beta 1.0 RC8`  
**Version:** `1.0.0-rc.8`  
**Build:** `2026.08.09-rc8`  
**Windows file version:** `1.0.0.8`  
**Publisher:** `Dietrich AI Labs`  
**Signing:** `UNSIGNED PUBLIC BETA`  
**Release tag:** [`1.0.0RC8`](https://github.com/dietrichailabs-oss/Nyx-Beta/releases/tag/1.0.0RC8)

| Download | Use | SHA-256 |
|---|---|---|
| `Nyx_Beta_1.0_RC8_Setup.exe` | Normal Windows installation | `801522C41836629A12899B381636611896F5DDFD8E3AB91BD6724D902B9F37EA` |
| `Nyx_Beta_1.0_RC8_Portable.zip` | Portable one-directory runtime | `7DDFDB17C34A127CD089078AEC20B1C6489C290F5AD96E25FC353416B02D1A63` |

Use only the files attached to the official [`1.0.0RC8` release](https://github.com/dietrichailabs-oss/Nyx-Beta/releases/tag/1.0.0RC8), then verify the SHA-256 values above.

> [!WARNING]
> RC8 is an **unsigned beta**. Windows SmartScreen or antivirus software may inspect, delay, or warn about these files. Only run copies obtained from the official Dietrich AI Labs release channel. A warning should never be bypassed for a copy obtained from a mirror, message attachment, or rehosted package.

## What changed in RC8

RC8 is primarily a **hardening, release-quality, runtime, packaging, and verification milestone**. The goal was to take the mature RC7 application, tighten the exact production candidate, refresh its Windows runtime coherently, and prove the final public bytes through an independent release gate.

### Runtime and packaging hardening

- Production runtime refreshed coherently to **CPython 3.14.7**.
- Windows runtime uses **OpenSSL 3.5.7** and **Expat 2.8.2**.
- Tcl/Tk runtime moved to the current **9.0.4** line carried by the CPython Windows distribution.
- Build tooling moved to **PyInstaller 6.22.0** for proper Tcl/Tk 9 embedded-data handling.
- One-directory Windows runtime preserved.
- Installer and portable package identities are independently frozen and hash-bound.
- Runtime SBOM, third-party notices, and license provenance were regenerated against the actual shipped runtime rather than copied forward from an older package.
- SPDX 2.3 package/file relationships, package verification codes, file checksums, native TkDND attribution, and build-tool provenance were independently checked before final approval.

### Security and privacy hardening

- RC8 preserves local-first operation and explicit user control over local backends.
- Credential storage remains DPAPI-backed with no plaintext fallback in the accepted RC8 source lineage.
- Sensitive release metadata and package contents were checked for secrets, private/internal paths, QA debris, development files, and superseded package material.
- Public installer and Nyx executable remain intentionally **NotSigned** for this public beta; Microsoft-signed runtime components retain their own signatures where applicable.

### Lifecycle and reliability validation

Focused RC8 validation covered the production runtime and the exact package path, including:

- release metadata and Windows version identity;
- local generation Start / Stop / recovery behavior;
- Agent local-window lifecycle;
- standard-user DPAPI save / retrieve / delete smoke behavior;
- Smart Web HTTPS/certificate/peer compatibility under the approved focused scope;
- bounded local HTML parser compatibility/hardening;
- Expat / ElementTree compatibility;
- runtime asset inventory;
- traceback / late-callback regression checks;
- installer negative-EULA refusal;
- installer positive-EULA acceptance and exact installed-file reconciliation;
- installed real-Nyx GUI launch and deterministic exact-window cleanup;
- uninstall with zero shipping-payload residue;
- portable-to-payload byte/hash reconciliation.

## Final RC8 verification summary

The exact public RC8 package passed the independent final gate before Chairman publication authorization.

Key frozen results:

- Exact source candidate: **256/256 paths**, clean and unchanged.
- Exact packaged runtime: **159/159 files**, unchanged.
- Public payload / portable: **201/201 files exact**.
- SPDX file SHA1 values: **200/200 independently reproduced**.
- SPDX file SHA256 values: **200/200 independently reproduced**.
- Analyzed-package SPDX verification codes: **19/19 independently reproduced**.
- Third-party license manifest: **34/34 files**, zero unbound component/version rows.
- Installer negative EULA gate: **PASS**.
- Accepted-EULA installation: **201/201 installed hashes exact**.
- Installed Nyx launch / exact-window cleanup: **PASS**.
- Uninstall shipping residue: **0**.
- Final public cleanliness scan: **PASS**.

The protected RC7 rollback checkpoint was then reconciled **read-only** against its accepted historical baseline:

- Primary protected checkpoint: **879/879 exact**.
- Missing / extra / mismatched files: **0 / 0 / 0**.
- Accepted checkpoint manifest SHA-256: `F917DB659FFDD52ED3FC9E339B376D0F0ADE46B0549215621441697A5B4FE418`.
- Checkpoint content, root metadata, owner, and ACL remained unchanged during reconciliation.
- Secondary RC7 workspace corroboration: **8,353/8,353 exact**.

## Smart Web / WEB-008 disclosure

Smart Web remains **optional and off by default**. When the user enables it, an active query may be sent to a public search service over HTTPS, and more than one outbound request may occur. Nyx does not claim proxying, Tor routing, anonymity, or IP concealment.

The historical RC8 WEB-008 campaign status remains exactly:

```text
DEFERRED / NOT PASS / FINAL CANDIDATE CAMPAIGN NOT EXECUTED
```

RC8 reached publication under the independently approved WEB-008 exception. This status is intentionally not represented as a PASS.

## Quick start

1. Open the [`1.0.0RC8` release](https://github.com/dietrichailabs-oss/Nyx-Beta/releases/tag/1.0.0RC8).
2. Download `Nyx_Beta_1.0_RC8_Setup.exe` for a normal Windows installation or `Nyx_Beta_1.0_RC8_Portable.zip` for the portable build.
3. Verify the SHA-256 value against the table above.
4. Run Nyx.
5. Complete first-run local model/backend setup as needed.
6. Review [TESTER_GUIDE.md](TESTER_GUIDE.md) before broader testing.

Nyx does not silently download a model or silently change backends. Ollama and GGUF/llama.cpp remain separately configured local backends under user control.

## Hardware requirements

Nyx can run without a dedicated GPU, but local-model speed and practical model size depend heavily on CPU, RAM, GPU/VRAM, model quantization, context length, backend support, drivers, and storage.

### Minimum supported target

| Component | Minimum target |
|---|---|
| Operating system | Windows 10 22H2 or Windows 11, 64-bit |
| CPU | Intel Core i5-8400 or AMD Ryzen 3 3100/3200G class or better |
| System RAM | 8 GB |
| Storage | SSD strongly recommended; allow roughly 15–30 GB for Nyx, Ollama, and a small starter-model set |
| GPU | Optional for small CPU-run models |

### Recommended target

| Component | Recommended target |
|---|---|
| Operating system | Windows 11, 64-bit |
| CPU | Intel Core i5-10400/i5-12400 or AMD Ryzen 5 3600/5600 class or better |
| System RAM | 16 GB minimum; 32 GB preferred for larger workflows and agent projects |
| Storage | Internal SSD or NVMe for active models |
| GPU | Supported NVIDIA or AMD discrete GPU with at least 8 GB VRAM |
| Preferred VRAM | 12 GB or more for larger contexts, larger models, and less CPU/RAM spillover |

See [HARDWARE_REQUIREMENTS.md](HARDWARE_REQUIREMENTS.md) for full guidance.

## Privacy and external services

Nyx is local-first. Local model chats are intended to run on your own machine through a configured local backend. Optional online/search features can contact external services only when enabled or invoked.

Do not submit passwords, API keys, private documents, regulated information, or other sensitive material to an external search feature unless you understand and accept the destination and risk.

## Known beta notes

- RC8 is a release candidate / public beta, not the final stable Nyx 1.0 release.
- RC8 is unsigned and can trigger Windows reputation/security warnings.
- First launch may require Ollama installation or a separately configured GGUF/llama.cpp backend.
- Local-model performance varies significantly with hardware, drivers, model size, quantization, and storage.
- Smart Web is optional and can transmit the active query to a public search service when enabled.
- Nyx is Windows-focused today. Linux work and future Nyx OS integration are separate roadmap items.
- Beta output should not be treated as professional medical, legal, financial, or security advice.

## Report a problem

The in-app **Bug Report** tool is preferred when Nyx can open. When the app cannot be used, report the issue directly on GitHub:

### [Open a Nyx bug report](https://github.com/dietrichailabs-oss/Nyx-Beta/issues/new?template=bug_report.yml)

Before filing, check the [open issues](https://github.com/dietrichailabs-oss/Nyx-Beta/issues) for an existing report.

Useful reports include what happened, expected behavior, reproduction steps, Nyx version/package, Windows version, hardware, selected model/backend, and sanitized screenshots or log excerpts.

Never post passwords, API keys, private documents, full diagnostic archives, serial numbers, credentials, or sensitive local paths in a public issue.

## Documentation

- [INSTALL.md](INSTALL.md) — installation guidance
- [TESTER_GUIDE.md](TESTER_GUIDE.md) — beta testing guidance
- [HARDWARE_REQUIREMENTS.md](HARDWARE_REQUIREMENTS.md) — hardware and model-size guidance
- [KNOWN_ISSUES.md](KNOWN_ISSUES.md) — expected limitations and live issue links
- [SMARTSCREEN_NOTES.md](SMARTSCREEN_NOTES.md) — Windows warning explanation
- [SECURITY_AND_PRIVACY.md](SECURITY_AND_PRIVACY.md) — beta safety and privacy notes
- [CHANGELOG.md](CHANGELOG.md) — release history

## Current release identity

```text
Product: Nyx Beta 1.0 RC8
Version: 1.0.0-rc.8
Build: 2026.08.09-rc8
Windows file version: 1.0.0.8
Release tag: 1.0.0RC8
Signing: UNSIGNED PUBLIC BETA
```

Previous public release candidate: `1.0.0-rc.7`

## Publisher and support

**Dietrich AI Labs**

DietrichAILabs.com is the official public product, download, documentation, checksum, and support hub. GitHub provides the public source repository, issue tracker, development history, and release mirror. For support, email **dietrichailabs@gmail.com**; GitHub Issues remains the preferred public bug-report channel.

---

## Official Links

- [Official website](https://www.dietrichailabs.com/)
- [Product page](https://www.dietrichailabs.com/nyx.html)
- [Download center](https://www.dietrichailabs.com/downloads.html)
- Support: [dietrichailabs@gmail.com](mailto:dietrichailabs@gmail.com)

DietrichAILabs.com is the official product, download, documentation, checksum, release-information, status, and guides hub. GitHub provides source repositories, issues, development history, and release mirrors where applicable.
