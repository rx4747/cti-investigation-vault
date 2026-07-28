---
stix_type: attack-pattern
stix_id: attack-pattern--0bea2358-c244-4905-a664-a5cdce7bb767
spec_version: "2.1"
created: 2015-05-15T09:12:16.432Z
modified: 2015-05-15T09:12:16.432Z
name: Lateral Movement
kill_chain_phases:
  - kill_chain_name: mandiant-attack-lifecycle-model
    phase_name: move-laterally
---

# Lateral Movement

## Summary

Once an APT intruder has a foothold inside the network and a set of legitimate credentials, it is simple for the intruder to move around the network undetected. They can connect to shared resources on other systems. They can execute commands on other systems using the publicly available 'psexec' tool from Microsoft Sysinternals or the built-in Windows Task Scheduler ('at.exe').

## Relationships

-

## Sources

-
