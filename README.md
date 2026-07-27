<div align="center">

# CTI Investigation Vault

**A clean Obsidian starter vault for structured cyber threat intelligence work.**

[![Obsidian](https://img.shields.io/badge/Obsidian-vault-7c3aed)](https://obsidian.md)
[![Template](https://img.shields.io/badge/GitHub-template-238636)](https://github.com/rx4747/cti-investigation-vault/generate)
[![License](https://img.shields.io/badge/license-CC%20BY%204.0-blue)](LICENSE)

[Use this template](https://github.com/rx4747/cti-investigation-vault/generate) · [Download ZIP](https://github.com/rx4747/cti-investigation-vault/archive/refs/heads/main.zip) · [Get the plugin](https://github.com/rx4747/cti-stix-workbench/releases/latest) · [Sponsor](https://github.com/sponsors/rx4747)

</div>

This repository is the vault: Markdown notes, Canvas files, analyst workflows,
and a complete set of STIX 2.1 note templates. There is no build step and no
plugin code hidden inside it.

It is deliberately clean. The repository contains no `.obsidian` directory,
installed plugins, personal settings, generated Bundles, credentials, or real
operational intelligence. Obsidian creates its local settings when you first
open your own copy, and Git ignores them from that point on.

## Start in two minutes

1. Select [**Use this template**](https://github.com/rx4747/cti-investigation-vault/generate)
   or [download the ZIP](https://github.com/rx4747/cti-investigation-vault/archive/refs/heads/main.zip).
2. Open the copied folder as a vault in Obsidian.
3. Open `00 Home/CTI Workbench.md`.
4. Enable Obsidian's core **Templates** plugin and set its template folder to
   `Templates`.
5. Open `02 Investigations/Example Investigation.md` to explore the fictional
   example, its linked STIX objects, and the starter Canvas.

The vault works as plain Markdown on its own. Install
[CTI STIX Workbench](https://github.com/rx4747/cti-stix-workbench) when you want
schema-aware object creation and property editing, graph validation, stable
identifiers, and STIX Bundle export from a note graph, Canvas, folder, or the
whole vault.

## What is included

| Area | Purpose |
| --- | --- |
| `00 Home/` | A simple starting point and map of the vault. |
| `01 Intelligence Requirements/` | Questions, priorities, and collection direction. |
| `02 Investigations/` | Working cases, hypotheses, timelines, gaps, and next actions. |
| `03 STIX Objects/` | Reusable domain objects, relationships, observables, and extensions. |
| `04 Reports/` | Review-ready and finished intelligence products. |
| `05 Sources/` | Evidence, provenance, feeds, reports, and collection notes. |
| `Canvases/` | Visual investigation boards using Obsidian Canvas. |
| `Templates/CTI Workflows/` | Eight practical analyst workflow templates. |
| `Templates/STIX 2.1/` | Templates for all 42 standalone STIX object types and 12 predefined SCO extensions. |
| `Exports/` | Local Bundle output; generated JSON is ignored. |

## Template integrity

The 54 files under `Templates/STIX 2.1/` are generated from the versioned STIX
catalog in the plugin repository. [`.cti-template-manifest.json`](.cti-template-manifest.json)
records the expected SHA-256 digest of every generated template.

Template refreshes arrive as reviewable pull requests that can change only the
STIX template tree and this manifest. The synchronization never includes an
`.obsidian` directory, local settings, investigation notes, or exports.

## A sensible workflow

1. Write the intelligence question before collecting data.
2. Open one investigation note and record scope, hypotheses, confidence, and gaps.
3. Keep reusable actors, malware, indicators, and observables as separate notes.
4. Link evidence and entities normally so the vault remains easy to browse.
5. Make exportable STIX relationships explicit:

   ```markdown
   - stix:uses [[Target note]]
   ```

6. Review the connected graph, validate it with the plugin, and export only
   when the evidence and assessment are ready.

Ordinary `[[wiki links]]` are contextual. A link becomes a STIX Relationship
only when it uses the explicit `stix:<relationship-type>` form. Canvas edges
follow the same rule: they must connect file nodes, be directed, and carry an
explicit STIX relationship label.

## Safe by default

The included Frost Lantern investigation is entirely fictional. It uses the
reserved `.invalid` domain and TEST-NET addresses, so it cannot be confused
with live infrastructure.

Keep real investigation vaults private. Never commit credentials, customer
information, restricted reporting, malware samples, exploit payloads, or
personal data to a public copy of this template.

## Support the project

If the vault saves setup time, you can support continued maintenance through
[GitHub Sponsors](https://github.com/sponsors/rx4747). Suggestions and focused
improvements to the templates are welcome through issues and pull requests.

## License

Vault notes, templates, and Canvases are licensed under the
[Creative Commons Attribution 4.0 International license](LICENSE). The plugin
is a separate Apache-2.0 project.
