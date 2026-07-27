
# CTI Workbench

This vault is a local-first workspace for collecting sources, running investigations, linking threat-intelligence objects, building Obsidian Canvases, and eventually exporting the connected knowledge as STIX 2.1.

> [!warning] Use fictional or sanitized data in public copies of this vault.
> Do not commit customer information, credentials, malware samples, personal data, or restricted intelligence.

## Start here

1. Write the question you need to answer in [[01 Intelligence Requirements/README|Intelligence Requirements]].
2. Open a working case in [[02 Investigations/README|Investigations]].
3. Create reusable entities and observables under [[03 STIX Objects/README|STIX Objects]].
4. Record evidence and provenance in [[05 Sources/README|Sources]].
5. Connect the notes visually in [[Canvases/README|Canvases]].
6. Publish the assessment in [[04 Reports/README|Reports]].

## Vault map

- [[01 Intelligence Requirements/README|Intelligence Requirements]] — questions and priorities that guide collection.
- [[02 Investigations/README|Investigations]] — active analytic workspaces and case timelines.
- [[03 STIX Objects/README|STIX Objects]] — one reusable note per actor, malware family, indicator, observable, or other STIX object.
  - [[03 STIX Objects/SDOs/README|Domain Objects]]
  - [[03 STIX Objects/SROs/README|Relationship Objects]]
  - [[03 STIX Objects/SCOs/README|Cyber-observable Objects]]
  - [[03 STIX Objects/Meta Objects/README|Meta Objects]]
  - [[03 STIX Objects/Extensions/README|Extensions]]
- [[04 Reports/README|Reports]] — finished or review-ready intelligence products.
- [[05 Sources/README|Sources]] — provenance, evidence, reports, feeds, and collection notes.
- [[Canvases/README|Canvases]] — visual boards made with Obsidian Canvas.
- [[Templates/README|Templates]] — workflow and STIX note blueprints used through Obsidian's core Templates plugin.
- `Exports/` — generated STIX 2.1 Bundles; generated JSON files are not committed.

## Work with the plugin

CTI STIX Workbench 1.0 covers all 42 standalone STIX 2.1 object types and the
12 predefined SCO extensions. Its schemas, pattern parser, validation, and
Bundle export run locally without uploading vault content.

1. Run **Create STIX object** and choose an object type.
2. Run **Edit STIX properties** to complete its structured fields.
3. Connect context with normal wiki links and declare exportable relationships
   with entries such as `- stix:uses [[Target note]]`.
4. Run **Validate active STIX graph** before **Export active STIX graph**.

The plugin also validates and exports a directed STIX Canvas, the current
folder, or the whole vault. Whole-vault export requires confirmation, skips
untyped notes, shows progress, and can be cancelled before it writes a Bundle.

Open [[02 Investigations/Example Investigation|Example Investigation]] for a
fictional walkthrough, then export it twice to confirm that object identities
remain stable.
