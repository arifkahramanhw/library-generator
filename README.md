# Library Generator

[![Latest release](https://img.shields.io/github/v/release/arifkahramanhw/library-generator?label=release)](../../releases/latest) [![Downloads](https://img.shields.io/github/downloads/arifkahramanhw/library-generator/total)](../../releases) ![Platform](https://img.shields.io/badge/platform-Windows%2010%2F11-0078D6) ![Altium Designer](https://img.shields.io/badge/Altium%20Designer-25.4-A5915F)

*Component libraries for Altium Designer, from a part number.* Altium and Altium Designer are trademarks of Altium Limited; this program is not made, endorsed or supported by Altium.

A Windows desktop program that turns a **Manufacturer Part Number** into a reviewable Altium Designer library set: schematic symbol (`.SchLib`), PCB footprint (`.PcbLib`), 3D model and the integrated library Altium compiles (`.IntLib`).

![Symbol view](docs/screenshots/2_symbol.png)

| PCB footprint | 3D model |
|---|---|
| ![Footprint view](docs/screenshots/3_footprint.png) | ![3D model view](docs/screenshots/4_model3d.png) |

## Why

* **Every value says where it came from.** Pins, pads, models and parameters carry their source: the maker's pin table or datasheet, a distributor API, EasyEDA/LCSC, KiCad, or your own edit. Nothing unverified is shown as verified, and a similar part number or package is never substituted.
* **Your library standards.** Symbols, footprints, layers and line widths follow a library profile: fixed symbols for passives, MOSFETs, LEDs, TVS diodes and crystals (the program's own, or imported once from your own `.SchLib` / `.PcbLib`), large ICs and FPGAs split by function or by bank, 3D bodies on Mechanical 1 (top) / Mechanical 2 (bottom), pads always *Simple*.
* **Footprints and 3D bodies from the standards** when the source has none: IPC-7351B land patterns and JEDEC bodies (SOIC, SOT, TSSOP, QFN MO-220, DFN MO-229, chip passives …), drawn from the package's own measurements.
* **Altium in the loop, never driven blindly.** Source libraries are written and read back without Altium. Altium compiles the `.IntLib` once, through the program's own job, and the result is checked before it is copied.
* **Release checks on every build:** unique pins, pin ↔ pad match, named pins, parts covered, pads apart, parameters, banks. A golden set of about 40 parts is replayed before every release.
* **Polite to every site.** Only official APIs and public pages are used:
  * one request at a time per site, at least 1.5 s apart;
  * a site that answers 429 or a bot check is left alone for at least 30 minutes;
  * the program never disguises itself, rotates its IP address or bypasses a CAPTCHA.

## What's new in 1.1.1

* **Parameters on every part:** Manufacturer, Supplier 1, Supplier Part Number 1, Package / Case and Category, from the distributors' own listings of the exact part number.
* **Part numbers sold by several makers** (KBP206G, BC547B): the listing of another maker that the distributors also name for that number can provide the CAD data.
* **3D:** a surface-mount model that its source places slightly into the board is set on the board.
* **Faster add to a project library**, with two backups kept per library.

## What's new in 1.1.0

* **Add to a project library:** the part goes straight into your project's own `.SchLib` and `.PcbLib`, checked in Altium or written without it. A library open in Altium is closed, updated and reopened by itself; every other component stays byte for byte, and backups are kept.
* **Did you mean:** a part number that is not listed exactly gets the distributors' numbers that differ only in the packing ending; none is used by itself.
* **Update notice:** the program tells you when a new version is out and installs it after checking its SHA-256.
* **3D:** ball packages (WLCSP, BGA) get solder balls; EasyEDA model rotations follow EasyEDA's own sense.

## How it works

```mermaid
flowchart LR
    MPN[Part number] --> S[Search<br/>distributor APIs,<br/>EasyEDA/LCSC, KiCad]
    S --> D[Maker datasheet<br/>pin table, package drawing]
    D --> B[Build<br/>symbol, IPC-7351B footprint,<br/>3D model]
    S --> B
    B --> C[Checks<br/>pin-pad match, pin names,<br/>pad spacing, 3D placement]
    C --> W[Native writer<br/>.SchLib / .PcbLib<br/>read back]
    W --> A[Altium job<br/>.IntLib, project library]
```

1. **Search.** The part number goes to the distributor APIs (DigiKey, Mouser, Avnet, Nexar; each optional), EasyEDA/LCSC and the KiCad libraries. Only an exact match is used; a near number is offered, never taken.
2. **Datasheet.** The maker's datasheet is downloaded and its pin table and package drawing are read, so pin names and dimensions come from the maker, not from a guess.
3. **Build.** Symbol, footprint and 3D model come from the best source that agrees with the datasheet. When no source has a footprint, it is drawn from the IPC-7351B formulas and the package's own measurements; pad numbers always come from the maker.
4. **Check.** Every part passes the same checks before it can be saved: every pin has a pad and every pad a pin, names are present, pads keep their spacing, and the 3D body sits on the footprint at the right height.
5. **Write.** The program writes Altium's binary `.SchLib` / `.PcbLib` itself and reads every file back. Altium Designer, when installed, compiles the `.IntLib` and checks the project libraries through its scripting system.

## Built with

| Area | Technology |
|---|---|
| Application | Python 3.13, PySide6 (Qt 6, Qt WebEngine) |
| Interface | React, TypeScript, Vite; English and Turkish |
| 3D | Open CASCADE (STEP reading, placement and checks) |
| Altium | own record writer and reader for Altium's binary `.SchLib` / `.PcbLib` (OLE compound files); DelphiScript jobs for `.IntLib` and project libraries |
| Quality | about 1,300 automated tests, a golden set of about 40 parts replayed before each release, batch runs of 200+ real parts |
| Packaging | PyInstaller, Inno Setup; update check with SHA-256 verification |

## Download

Get the latest version from **[Releases](../../releases/latest)**:

| File | What it is |
|---|---|
| `LibraryGenerator_Setup.exe` | The installer: desktop shortcut, Start menu entry and uninstaller. No admin rights needed. |
| `Library_Generator_User_Guide.pdf` | User guide (English). |
| `Library_Generator_Kullanim_Kilavuzu.pdf` | Kullanım kılavuzu (Türkçe). |
| `SHA256SUMS.txt` | Checksums: `Get-FileHash <file>` must print the same value. |

Requirements: Windows 10/11 (64-bit), about 1.5 GB free disk. **Altium Designer** is optional (tested with 25.4.2): without it the program writes and checks `.SchLib` / `.PcbLib`; with it, it also compiles the `.IntLib`.

> The program is not code-signed yet, so Windows SmartScreen may say "Windows protected your PC" on first start. Check the checksum, then choose *More info → Run anyway*.

## Known limitations

* **Windows only, Altium only.** Output is Altium's own `.SchLib` / `.PcbLib` / `.IntLib`. The writer is tested with Altium Designer 25.4.2; other versions are expected to read the files but are not tested.
* **Review is part of the flow.** Datasheet tables are read by rules, not understood: pin types, missing pin names and packages the program could not match are marked *review required*, never guessed. A library is ready when its checks are green and you have looked at it.
* **3D bodies drawn by the program are standard bodies,** not the maker's model: a JEDEC outline (SOIC, TSSOP, QFN, DFN …) or a shaped block at the package's measured size. When a real STEP model exists (maker, EasyEDA/LCSC, KiCad) it is preferred. Packages without a known height (some BGAs) get no 3D body.
* **Online sources can change.** EasyEDA/LCSC and distributor APIs are outside this project; when one changes or refuses, the program says so and carries on with the others.
* **Large download.** The package carries Python, Qt WebEngine and the OpenCascade 3D kernel (~1.2 GB unpacked).

## Documentation

* **How it is built:** [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md): layers, design decisions, 3D checks and testing.
* **User guide:** `Library_Generator_User_Guide.pdf` (English) and `Library_Generator_Kullanim_Kilavuzu.pdf` (Türkçe) are in each [release](../../releases/latest).
* **Problems and questions:** [Issues](../../issues).

## Settings

API keys (DigiKey, Mouser, Avnet, Nexar; all optional) are entered under **Settings → Providers**. They are kept in Windows Credential Manager, never in a file, a log or a backup.

## Licences and trademarks

This repository holds the program's releases only; the source code is private.

* Library Generator 1.1.0 and later: free to use under its [freeware licence](LICENSE); the source code is private. Version 1.0.0 was published under the MIT License.
* Open-source parts shipped with the program and their licences: `THIRD_PARTY_NOTICES.txt` in the program folder.
* No library, 3D model or datasheet of others is part of the program. EasyEDA/LCSC, KiCad and CAD-site files are downloaded at the user's request, and every built part's checks state their licence.
* Altium and Altium Designer are trademarks of Altium Limited. This project is not affiliated with or endorsed by Altium Limited. Other product names are trademarks of their owners.

