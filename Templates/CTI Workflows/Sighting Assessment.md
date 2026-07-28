---
stix_type: note
stix_id:
spec_version: "2.1"
created_by_ref:
labels:
  - sighting-assessment
created:
modified:
revoked:
confidence: 50
lang: en
abstract: "Assess where, when, and how an Indicator or observable was seen, including provenance, count, context, and confidence."
# Required Note property: uncomment and add at least one typed STIX note.
# object_refs:
#   - "[[Typed STIX object]]"
---

# {{title}}

## Content

### What was sighted

**Indicator or observable:**

**Sighting source identity:**

**Where observed:**

**Detection or collection method:**

### Time and count

| First seen (UTC) | Last seen (UTC) | Count | Exact or estimated |
|---|---|---:|---|
|  |  |  |  |

### Observation context

| Context | Value | Source |
|---|---|---|
| Asset, tenant, or sensor |  |  |
| User or identity context |  |  |
| Process or network context |  |  |
| Related observables |  |  |

### Assessment

**Summary:**

**Confidence:** Low / Medium / High

**Benign explanation or false-positive risk:**

**Corroboration and contradictory evidence:**

### STIX Sighting decisions

- [ ] first_seen is not later than last_seen.
- [ ] count represents related sightings without double counting.
- [ ] sighting_of_ref and where_sighted_refs identify the intended objects.
- [ ] summary is true only when detailed observations are intentionally omitted.

### Action

**Escalation, containment, collection, or indicator-lifecycle change:**

## Related notes

-

## Relationships

-
