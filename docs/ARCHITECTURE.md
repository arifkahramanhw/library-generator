# How Library Generator is built

A short tour of the design for readers who want to know what happens between typing a part number and getting an Altium library. The source code is private; this page describes it.

## Layers

```mermaid
flowchart TB
    UI[React + TypeScript page<br/>in Qt WebEngine] <-->|QWebChannel bridge:<br/>commands, events, codes| B[Application bridge<br/>jobs, cancel, progress]
    B --> P[Providers<br/>distributor APIs]
    B --> C[CAD sources<br/>EasyEDA/LCSC, KiCad,<br/>maker models]
    B --> D[Datasheet reader<br/>pin tables, package drawings]
    P & C & D --> L[Library builder<br/>choice, land pattern,<br/>3D placement, checks]
    L --> W[Native Altium writer and reader<br/>.SchLib / .PcbLib]
    W --> M[Project library merge<br/>backup, read-back, install]
    W --> J[Altium job runner<br/>DelphiScript, one job at a time]
```

| Layer | What it does |
|---|---|
| **Page** | React and TypeScript, served from the program itself inside Qt WebEngine. Every message the page shows comes from a code with an English and a Turkish text, so no raw error reaches the user. |
| **Bridge** | Python (PySide6). Long work runs as cancellable jobs on worker threads; the page gets started, progress, result and error events. |
| **Providers** | One adapter per distributor API, behind one interface: OAuth where needed, retries with backoff, an offline cache, a per-provider request ledger and the provider's own reported quota. |
| **CAD sources** | EasyEDA/LCSC, the KiCad libraries (a local copy or the online repositories) and makers' own models. Each answer records where it came from and under which licence. |
| **Datasheet reader** | Downloads the maker's datasheet and reads pin tables, package drawings and package height tables by rules. What it cannot read for certain is marked for review, never guessed. |
| **Library builder** | Picks the best source that agrees with the datasheet, draws IPC-7351B land patterns and JEDEC bodies when no source has them, places and checks the 3D model. |
| **Native writer and reader** | Writes Altium's binary library records itself and reads every file back. |
| **Project library merge** | Adds a part to the user's own `.SchLib` / `.PcbLib`: merge into a copy, read it back, keep a backup, replace the file in one rename. Every other component stays byte for byte. |
| **Altium job runner** | Runs DelphiScript jobs in the user's Altium Designer for what only Altium can do (the `.IntLib`, the check of a project library). One job at a time, with a recovery path when Altium is interrupted. |

## Decisions that shape the code

* **Provenance on every value.** A pin name, pad, model or parameter carries its source. A check that could not run says "not checked", not "passed".
* **No substitution.** A part number is matched exactly (separators aside). A near number, another maker's part of the same name or a similar package is offered as a hint and never used by itself.
* **Pad numbers come from the maker.** Package standards give geometry, never the electrical numbering.
* **Polite to every site.** One request at a time per site, at least 1.5 s apart. A site or API that answers 429 or a bot check is left alone for at least 30 minutes, on every request path, and the search goes on with the other sources. No disguise, no IP rotation, no CAPTCHA solving.
* **The user's files are sacred.** Nothing is written into a user's library until the merged copy has been read back; the last step is one rename, and a backup is kept.
* **Altium is never driven blindly.** The program writes and checks the source libraries without Altium; Altium is asked only for what it alone can do, and its answer is read back against the plan.

## 3D models

A model from a maker, EasyEDA/LCSC or KiCad is placed on the footprint (the source's stated placement when it fits the pads, otherwise a search over the orientations) and checked:

* the body rests on the board surface, or its pins go through the drilled pads;
* every pad meets a contact of the model;
* the outer size matches the maker's drawing;
* when several orientations fit the pads equally well, the part is flagged so that pin 1 of the model is checked once.

A model that fails is not used. When no model exists, the program draws a JEDEC body or a block at the package's measured size and says that it is a placeholder, not the maker's model.

## Testing

| Kind | What it covers |
|---|---|
| **Unit and integration tests** | About 1,300 tests: providers with fake HTTP sessions, the datasheet rules, land patterns, 3D placement, the native writer and reader, the merge, the bridge commands and every message code in both languages. Each test runs on its own temporary data folders, so no test touches a real cache, log or library. |
| **Page tests** | Vitest for the page logic, plus a type check of the whole page. |
| **Golden set** | About 40 parts replayed before every release; their libraries must come out the same. |
| **Batch runs** | Hundreds of real part numbers through the whole chain with live sources, each added to a project library and read back: the main source of new rules. |
| **Release scan** | Before every build, the package is scanned for any name or text of private libraries and projects. |
