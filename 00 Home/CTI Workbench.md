# CTI Workbench

This vault keeps intelligence requirements, sources, analysis, STIX objects,
visual context, and finished reporting in one local workspace.

> [!warning] Keep operational vaults private.
> Do not commit credentials, customer information, restricted intelligence,
> malware samples, exploit payloads, or personal data.

## First run: official OASIS APT1 Bundle

1. Install and enable [CTI STIX Workbench](https://github.com/rx4747/cti-stix-workbench).
2. Open [[Examples/OASIS APT1/Generated Notes/Import Overview|APT1 Import Overview]]
   to browse the 76 linked objects already included in this vault.
3. Open [[Examples/OASIS APT1/APT1 Investigation.canvas|APT1 Investigation]]
   to explore 46 visible objects connected by 30 labeled relationships.
4. Open `Examples/OASIS APT1/apt1.json` and run **Open in STIX viewer** to
   inspect the canonical Bundle.
5. To make an editable copy, run **Import STIX Bundle as notes**, choose a
   destination, and confirm the 76-object preview.
6. Inspect APT1, its indicators, malware, tools, attack patterns, Report, and
   30 authored Relationships.
7. Run **Validate current folder as STIX**, then **Export current folder as
   STIX** and review the JSON before sharing it.

The imported notes preserve object IDs, nested properties, external references,
and explicit Relationships. `created_by_ref` is optional in STIX 2.1, so the
example is valid without it.

## Build your own investigation

1. Define the question in [[01 Intelligence Requirements/README|Intelligence Requirements]].
2. Open a case under [[02 Investigations/README|Investigations]].
3. Record provenance in [[05 Sources/README|Sources]].
4. Create reusable entities under [[03 STIX Objects/README|STIX Objects]].
5. Explore context in [[Canvases/README|Canvases]].
6. Prepare the assessment in [[04 Reports/README|Reports]].

Use **Create STIX object** and **Edit STIX properties** for structured content.
Normal wiki links remain navigation. Declare an exportable relationship only
when you intend one, for example `- stix:uses [[Target note]]`.

Saving a changed versioned object advances `modified` while preserving its
identity and creation metadata. Only version or revoke objects whose creator
you are authorized to represent; otherwise create a new object with a new ID.

## Vault map

- [[01 Intelligence Requirements/README|Intelligence Requirements]]
- [[02 Investigations/README|Investigations]]
- [[03 STIX Objects/README|STIX Objects]]
  - [[03 STIX Objects/SDOs/README|Domain Objects]]
  - [[03 STIX Objects/SROs/README|Relationship Objects]]
  - [[03 STIX Objects/SCOs/README|Cyber-observable Objects]]
  - [[03 STIX Objects/Meta Objects/README|Meta Objects]]
  - [[03 STIX Objects/Extensions/README|Extensions]]
- [[04 Reports/README|Reports]]
- [[05 Sources/README|Sources]]
- [[Canvases/README|Canvases]]
- [[Templates/README|Templates]]
- [[Examples/OASIS APT1/Generated Notes/Import Overview|OASIS APT1 example]] —
  attributed official Bundle with 76 browseable generated notes and a
  generated investigation Canvas.
- `Exports/` — local generated Bundles; JSON is ignored by Git.

The plugin runs entirely on the local device and supports active graph, Canvas,
folder, and whole-vault validation and export. Whole-vault operations require
confirmation and can be cancelled before a Bundle is written. Folder scopes
keep their boundary while resolving links to typed notes elsewhere in the
vault through those notes' persisted STIX IDs.
