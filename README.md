# FirmwareScope

Firmware security analysis CLI. Format detection, ELF sections, CVE lookup, SBOM (CycloneDX/SPDX), HTML reports. v1.0.0.

FirmwareScope is the tool. Its source lives in [firmware-security-toolkit](https://github.com/JamesMarcusAnderson/firmware-security-toolkit). This repository is the product site and downloads mirror.

## What it does

- Format detection — identifies firmware image formats
- ELF section analysis — sections, strings, and vulnerability-pattern flagging
- CVE lookup — matches found components against known CVEs
- SBOM generation — CycloneDX / SPDX output
- HTML reports — a readable report for each scan

## Install / download

Download the v1.0.0 release assets from [firmware-security-toolkit v1.0.0](https://github.com/JamesMarcusAnderson/firmware-security-toolkit/releases/tag/v1.0.0):

- `firmwarescope-1.0.0-linux-x86_64`
- `firmwarescope-1.0.0-macos-arm64`
- `firmwarescope-1.0.0-windows-x86_64.exe`

## Quickstart

## Quickstart

```console
firmwarescope firmware.bin --all --html report.html --sbom-cyclonedx sbom.cyclonedx.json --sbom-spdx sbom.spdx.json
```

`firmwarescope --help` lists every flag.

## What it finds

Point FirmwareScope at a firmware image and it reports the format, the ELF sections and strings it can read, the components it can fingerprint, the CVEs matching those components, and a CycloneDX/SPDX SBOM — plus an HTML report of the same findings.

Measured example: an OpenWrt 23.05.5 scan found 23 CVEs (3 critical, 6 high, 13 medium, 1 low), with 2 components fingerprinted, in 8.44 s core scan time (8.81 s full).

## Honest limits

- v1 works from strings and banners only — no filesystem extraction.
- A CVE match means the component version is an affected version. It is not proof of a reachable exploitation path.
- Findings depend on what the binary exposes. A component FirmwareScope cannot fingerprint is reported as unfingerprinted, not as safe.

## Source

The tool's source code, tests, and full documentation live in [firmware-security-toolkit](https://github.com/JamesMarcusAnderson/firmware-security-toolkit).

## Sales site

FirmwareScope verification services and the product site: https://autistaudit.com

## Files in this repository

This repository is the product site and downloads mirror.

| File | What it is |
|---|---|
| `index.html` | The sales page: what the product is, who it's for, what v1 does and does not do, sample report, what the buyer gets, price ($129 one-time), Buy buttons. |
| `download.html` | The post-payment page. The Stripe Payment Link redirects here after a successful payment; it links the product download file. |
| `styles.css` | Shared stylesheet for both pages. |
| `shared.js` | Shared header and footer: the markup both pages use lives here once, so a change in one place updates both pages. Each page loads it and marks its navigation with a `data-page` value on its body element. |
| `firmwarescope-1.0.0-linux-x86_64.zip` | Linux product bundle. |
| `sample-report.html` | Sample scan report. |
| `README.md` | This file. |
