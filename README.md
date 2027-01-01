<p align="center"><img src="assets/nyx-rc9-demo-screenshot.png" alt="Nyx RC9 Nightglass workspace with illustrative anonymized system data" width="100%" /></p>

# Nyx — Local AI Workspace

<p align="center">
  <img src="https://img.shields.io/badge/Windows-11%20x64-0078D4?style=for-the-badge&logo=windows" alt="Windows 11 x64" />
  <img src="https://img.shields.io/badge/Ubuntu-26.04%20amd64-E95420?style=for-the-badge&logo=ubuntu" alt="Ubuntu 26.04 amd64" />
  <img src="https://img.shields.io/badge/Lubuntu-26.04%20amd64-0068C8?style=for-the-badge&logo=lubuntu" alt="Lubuntu 26.04 amd64" />
  <img src="https://img.shields.io/badge/Nyx%20OS-amd64-28bcb6?style=for-the-badge" alt="Nyx OS amd64" />
</p>

<p align="center">
  <a href="https://github.com/dietrichailabs-oss/Nyx-Beta/releases/tag/1.0.0RC9.5"><img src="https://img.shields.io/badge/latest-RC9-5d5fef?style=for-the-badge" alt="Latest release candidate: RC9" /></a>
  <a href="https://github.com/dietrichailabs-oss/Nyx-Beta/issues/new?template=bug_report.yml"><img src="https://img.shields.io/badge/report-a%20bug-d73a4a?style=for-the-badge" alt="Report a bug" /></a>
  <a href="https://www.dietrichailabs.com/nyx.html"><img src="https://img.shields.io/badge/Dietrich%20AI%20Labs-website-28bcb6?style=for-the-badge" alt="Official website" /></a>
</p>

**Private. Local. Powerful.** Nyx is a local-first AI workspace from Dietrich AI Labs for running supported local models, managing knowledge and projects, and using supervised computer tools. This public repository distributes beta installers, release information, and tester documentation; it is not the private development repository.

*RC9 UI preview. Illustrative conversation and fictional hardware/model inventory and usage figures, shown for demonstration and privacy.*

## Download Nyx 1.0 RC9 (Release Candidate)

**[Official release and full notes](https://github.com/dietrichailabs-oss/Nyx-Beta/releases/tag/1.0.0RC9.5)**

| Platform | Download | Version | SHA-256 |
|---|---|---|---|
| Windows 11 x64 | [Windows installer (100,236,080 bytes)](https://github.com/dietrichailabs-oss/Nyx-Beta/releases/download/1.0.0RC9.5/Nyx-Core-1.0.0-rc.9.5-Windows-x64-Setup.exe) | 1.0.0-rc.9.5 | `c27d559c3a7cf11e47e7d66e4d693edbc755645be3506484dce3d9b0cfdb17bd` |
| Ubuntu 26.04 / Lubuntu 26.04 / Nyx OS (amd64) | [Linux DEB (87,147,240 bytes)](https://github.com/dietrichailabs-oss/Nyx-Beta/releases/download/1.0.0RC9.5/nyx-core_1.0.0-rc.9_ubuntu26.04_amd64.deb) | 1.0.0-rc.9 | `f6d202e22a676dd2f8add6bd7ec0baf3f188adab1166505990cecb34e709bf20` |

Windows includes the RC9.5 update refinements. Linux is the separately tested RC9 build; Ubuntu 24.04 is not included. The Windows installer uses Dietrich AI Labs' self-issued Authenticode publisher certificate and may show a Windows trust warning on machines that do not already trust it. Download only from the official release and verify the complete SHA-256.

## What's new

- Nightglass workspace, unified custom window chrome, and Watch Live agent progress.
- Faster controlled workflows; scale the work to the model and job instead of unnecessarily using the largest model. Recorded build/test results and final project links appear in chat.
- Local Ollama model discovery on both platforms; managed GGUF / llama.cpp model setup and downloads on Windows; optional user-controlled Smart Web.
- Native installed application for Windows and Ubuntu 26.04 / Lubuntu 26.04 / Nyx OS; persistent local profile and separate session authorization.
- Signed official website update discovery, verified package download and in-app managed installation. Windows restart dialog matches the app; Update Now requires user authorization, with Restart Now or Later after installation.
- Windows Nyx taskbar identity and tray icon. Computer Use starts off; saved permissions remain separate from an active authorization.

## Platform features

| Feature | Windows 11 x64 | Ubuntu / Lubuntu 26.04 / Nyx OS amd64 |
|---|---|---|
| Local Ollama backend and project agents | Supported | Supported |
| Managed GGUF / llama.cpp setup and downloads | Supported | Not available in RC9 |
| Native desktop app control | Supervised, subject to permissions and app compatibility | Not available in RC9 |
| Signed website update checks | RC9.5 | RC9 |
| Optional downloadable voice packs | Windows add-ons | Not available in RC9 |

Not every installed application is recognized by name. If a launch request is ambiguous, name the exact app; no unrestricted PC control is implied.

## Getting started

1. Download the installer for your platform, then verify its SHA-256. On Windows, run the official setup and accept the EULA. On Ubuntu 26.04 / Lubuntu 26.04 / Nyx OS, open the DEB with the system package installer or run `sudo apt install ./nyx-core_1.0.0-rc.9_ubuntu26.04_amd64.deb` from the package directory.
2. Open Nyx from the Start menu or applications menu and choose a local backend and model. Model weights are separate downloads; choose one that fits your RAM/VRAM. Local CPU inference may be slower.
3. Use Main Chat for normal chat. Choose Projects and Watch Live when building a project with agents. Review permission requests and exact actions before approving them. Review output and run tests before relying on it.
4. Open Settings → Updater → Check for Updates Now. An authenticated available update can be downloaded and installed from the app; the OS may request administrator approval. Optional automatic checks are available while Nyx is open.

### Uninstall or upgrade

- Windows: use Settings → Apps → Installed apps → Nyx → Uninstall, or the Start menu's Uninstall Nyx entry. The installer uses separate version directories and an unchanged EULA receipt for authorized in-app upgrades. Back up local projects and settings before changing versions.
- Linux: remove the `nyx-core` package through the system package manager, or use `sudo apt remove nyx-core`. Nyx's personal data and separately installed models are not part of the DEB; back up projects and settings before removal. The current Linux release is the first public Linux package, so no earlier public Linux-to-RC9 upgrade is available to test.

### Voice add-ons

Voice support: standard system voice is available on Windows. [Listen to five optional voices on our website](https://www.dietrichailabs.com/nyx-voices/) and [download individual available Windows voice installers](https://github.com/dietrichailabs-oss/Nyx-Beta/releases/tag/voice-packs-1.0.0-rc.1). Shared engines are reused; voices are not bundled into the core setup.

## Privacy and beta limitations

Nyx is local-first; web and computer tools are explicitly controlled. Model and provider features vary by hardware and installed backend. AI responses and generated code can be wrong; beta agent workflow completion depends on task, model, and available resources. Keep backups and review important changes. No claim of unrestricted agent reliability is made. The included EULA and third-party notices govern use of the release.

## Support

- [Official Nyx page](https://www.dietrichailabs.com/nyx.html)
- [Release notes and downloads](https://github.com/dietrichailabs-oss/Nyx-Beta/releases/tag/1.0.0RC9.5)
- [Report an issue](https://github.com/dietrichailabs-oss/Nyx-Beta/issues/new?template=bug_report.yml)
- [Older RC8 release](https://github.com/dietrichailabs-oss/Nyx-Beta/releases/tag/1.0.0RC8)

**Dietrich AI Labs** · Local-first software. Built to last.