---
stix_type: note
stix_id:
spec_version: "2.1"
created_by_ref:
labels:
  - export-review
created:
modified:
revoked:
confidence:
lang:
object_marking_refs: []
abstract:
authors: []
object_refs: []
external_references: []
# external_references item fields:
#   source_name:
#   external_id:
#   description:
#   url:
#   hashes: {}
granular_markings: []
# granular_markings item fields:
#   selectors: []
#   lang:
#   marking_ref:
extensions: {}
---

# {{title}}

## Content

### Scope

Record whether the review covers an active graph, Canvas, folder, or confirmed
whole-vault export.

### Validation summary

| Objects | Relationships | Warnings | Blocking errors | Skipped notes |
|---:|---:|---:|---:|---:|
|  |  |  |  |  |

### Blocking diagnostics

-

### Object and identifier review

- [ ] Object types and required properties match the analyst's intent.
- [ ] Persisted IDs match their STIX object types.
- [ ] Observable IDs are stable for the same contributing properties.
- [ ] Duplicate object versions are intentional.

### Relationship and reference review

- [ ] Every exported relationship is explicit and directionally correct.
- [ ] Referenced objects are included or intentionally external.
- [ ] Ordinary wiki links and unlabeled Canvas edges were not exported.

### Marking and handling review

- [ ] Object and granular markings are valid and sufficient.
- [ ] The Bundle contains no credentials, personal data, restricted
      intelligence, malware binaries, or exploit payloads.
- [ ] Source licensing and redistribution restrictions permit export.

### Custom content review

- [ ] Custom properties and extensions are deliberate.
- [ ] Local extension schemas match their registered checksums.
- [ ] No local schema path appears in the Bundle.

### Analyst decision

**Decision:** Pending

Record approval, rejection, required corrections, and the reviewer.

### Output record

Record the generated Bundle path and UTC review time only after a successful,
complete write.

## Relationships

-
