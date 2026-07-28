---
stix_type: attack-pattern
stix_id: attack-pattern--3098c57b-d623-4c11-92f4-5905da66658b
spec_version: "2.1"
created: 2015-05-15T09:12:16.432Z
modified: 2015-05-15T09:12:16.432Z
name: Initial Compromise
external_references:
  - source_name: capec
    description: spear phishing
    external_id: CAPEC-163
kill_chain_phases:
  - kill_chain_name: mandiant-attack-lifecycle-model
    phase_name: initial-compromise
---

# Initial Compromise

## Summary

As with most other APT groups, spear phishing is APT1’s most commonly used technique. The spear phishing emails contain either a malicious attachment or a hyperlink to a malicious file. The subject line and the text in the email body are usually relevant to the recipient. APT1 also creates webmail accounts using real peoples’ names — names that are familiar to the recipient, such as a colleague, a company executive, an IT department employee, or company counsel. The files they use contain malicious executables that install a custom APT1 backdoor that we call WEBC2-TABLE.

## Relationships

-

## Sources

-
