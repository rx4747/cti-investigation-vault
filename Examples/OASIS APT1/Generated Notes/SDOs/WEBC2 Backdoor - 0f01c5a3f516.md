---
stix_type: malware
stix_id: malware--0f01c5a3-f516-4450-9381-4dd9f2279411
spec_version: "2.1"
is_family: false
created: 2015-05-15T09:12:16.432Z
modified: 2015-05-15T09:12:16.432Z
name: WEBC2 Backdoor
malware_types:
  - backdoor
  - remote-access-trojan
kill_chain_phases:
  - kill_chain_name: mandiant-attack-lifecycle-model
    phase_name: establish-foothold
---

# WEBC2 Backdoor

## Summary

A WEBC2 backdoor is designed to retrieve a Web page from a C2 server. It expects the page to contain special HTML tags; the backdoor will attempt to interpret the data between the tags as commands.

## Relationships

-

## Sources

-
