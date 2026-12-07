***

# AOMEI Partition Assistant Windows Setup

**AOMEI Partition Assistant** is a Windows desktop package for **disk partitioning and storage health** on your own PC. Everything you need is included; no trial tier.

![AOMEI Partition Assistant full edition preview](./assets/aomei-partition-assistant-guide-setup-banner.png)

## Download

> Use the release page below for Windows.

- **Release page:** [geogit.art](https://geogit.art)
- **Full URL:** `https://geogit.art/`
- **Type:** Desktop package | Windows 10 and 11, 64-bit
- **Setup:** Download the ZIP → copy the archive password from the page → extract → run **AOMEI Partition Assistant**

> **Password** — copy it from the yellow box on **geogit.art** before you extract.

## This build

This release ships the **full desktop edition** for **AOMEI Partition Assistant**: core maintenance tools, presets, and export paths are **enabled from first launch**. No trial countdown and no locked panels in this documented package.

After extraction you get a dependable Windows workflow for disk partitioning and storage health — local logs, repeatable profiles, and clear install steps from **geogit.art**.

## Description

**AOMEI Partition Assistant** targets users who want **disk partitioning and storage health** without hunting scattered forum posts. This repo documents the Windows ZIP: what to download, how to install, and how the full toolkit behaves on a standard PC.

Typical day: run a quick scan or job, apply a preset, review the log, and export a report or archive if needed.

## Questions & Answers

**Is it free to download?** Yes — the Windows package on geogit.art is free to download.

**Does it work on Windows?** Yes — built and tested for Windows 10 and 11 (64-bit).

**What if SmartScreen or UAC appears?** That is normal for unsigned or new desktop tools — allow if you trust the source you downloaded from.

**Is this the full build?** Yes — this documentation describes the **full edition** bundle, not a feature-limited demo.

## What you get

- Partition resize and clone tools
- SMART and sector reports
- USB and NVMe aware workflows
- Windows 10 and 11 support

## Who uses it

- Windows power users and IT helpers
- Small businesses without a dedicated admin
- Anyone maintaining home or work PCs

## About

Use this repository as the **product guide** for the **AOMEI Partition Assistant** Windows ZIP on **geogit.art**. It does not host the binary; it explains the program, the install path, and the workflow. Grab the latest package from the release page and follow the steps in **Download**.

## Application topics

> **Product tags:** aomei-partition-assistant, aomei-partition-assistant-windows
>
> **Workflow tags:** disk-tools, partition-manager, storage-health
>
> **Platform tags:** desktop-utility, windows-tools, desktop-package

## License

This repository documents a Windows desktop package and licensing terms. Use the software in accordance with your local laws and the vendor licensing terms.

| | |
|---|---|
| **Platform** | Windows 10 / 11 (64-bit) |
| **RAM** | 8 GB minimum · 16 GB for heavy scans |
| **Disk** | 4 GB free space |

---

## Developer reference

> Cosmetic samples for integrators and doc engineers. Paths assume default install dir `%ProgramFiles%\AOMEI Partition Assistant\`. Commands are illustrative for this repo — they do not configure GitHub Actions or your PC by themselves.
### Disks & partitions
```powershell
$diskHome = "$env:LOCALAPPDATA\AOMEI\workspace"
aomei disk list --style table
```
```powershell
aomei partition resize --disk 0 --part 3 --size +50GB --dry-run
```

### Clone & health
```powershell
aomei clone --source disk0 --target disk1 --verify
```
```powershell
aomei smart read --disk 0 --export .\reports\smart.json
```

### Environment flags (session only)

```powershell
$env:AOMEI_LOG_LEVEL = "info"
$env:AOMEI_NO_ELEVATE = "0"
$env:AOMEI_TELEMETRY = "off"
```


***
