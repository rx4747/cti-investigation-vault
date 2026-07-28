# Templates

This folder contains two complementary template sets:

- `CTI Workflows/` provides practical notes for requirements, investigations,
  collection plans, evidence, confidence, reports, sources, and export review.
- `STIX 2.1/` provides one note template for every standalone STIX object type
  plus all predefined Cyber-observable Object extensions.

To use them in Obsidian, enable the core **Templates** plugin and set
**Template folder location** to `Templates`. The STIX templates are intentionally
explicit: fields that accept nested objects include short comments describing
the child structure expected by the plugin.

Templates create drafts, not automatically valid intelligence. Fill required
values, add only properties supported by the selected type, validate before
export, and use the property editor for nested lists and predefined extensions.
For a complete worked graph, import `Examples/OASIS APT1/apt1.json` instead of
copying individual example notes.
