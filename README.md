# Library Generator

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

## Download

Get the latest version from **[Releases](../../releases/latest)**:

| File | What it is |
|---|---|
| `LibraryGenerator_Setup.exe` | The installer: desktop shortcut, Start menu entry and uninstaller. No admin rights needed. |
| `LibraryGenerator_portable.zip` | The same program without installation: unzip anywhere and run `LibraryGenerator.exe`. |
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

* **User guide:** `Library_Generator_User_Guide.pdf` (English) and `Library_Generator_Kullanim_Kilavuzu.pdf` (Türkçe) are in each [release](../../releases/latest).
* **Problems and questions:** [Issues](../../issues).

## Settings

API keys (DigiKey, Mouser, Nexar, Farnell; all optional) are entered under **Settings → Providers**. They are kept in Windows Credential Manager, never in a file, a log or a backup.

## Licences and trademarks

This repository holds the program's releases only; the source code is private.


* Library Generator 1.1.0 and later: free to use under its [freeware licence](LICENSE); the source code is private. Version 1.0.0 was published under the MIT License.
* Open-source parts shipped with the program and their licences: `THIRD_PARTY_NOTICES.txt` in the program folder.
* No library, 3D model or datasheet of others is part of the program. EasyEDA/LCSC, KiCad and CAD-site files are downloaded at the user's request, and every built part's checks state their licence.
* Altium and Altium Designer are trademarks of Altium Limited. This project is not affiliated with or endorsed by Altium Limited. Other product names are trademarks of their owners.

