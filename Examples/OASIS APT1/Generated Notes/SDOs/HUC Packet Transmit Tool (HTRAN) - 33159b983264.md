---
stix_type: malware
stix_id: malware--33159b98-3264-4e10-a968-d67975b6272f
spec_version: "2.1"
is_family: false
created: 2015-05-15T09:12:16.432Z
modified: 2015-05-15T09:12:16.432Z
name: HUC Packet Transmit Tool (HTRAN)
malware_types:
  - backdoor
  - remote-access-trojan
kill_chain_phases:
  - kill_chain_name: mandiant-attack-lifecycle-model
    phase_name: establish-foothold
---

# HUC Packet Transmit Tool (HTRAN)

## Summary

When APT1 attackers are not using WEBC2, they require a “command and control” (C2) user interface so they can issue commands to the backdoor. This interface sometimes runs on their personal attack system, which is typically in Shanghai. In these instances, when a victim backdoor makes contact with a hop, the communications need to be forwarded from the hop to the intruder’s Shanghai system so the backdoor can talk to the C2 server software. We have observed 767 separate instances in which APT1 intruders used the publicly available “HUC Packet Transmit Tool” or HTRAN on a hopThe HTRAN utility is merely a middle-man, facilitating connections between the victim and the attacker who is using the hop point.

## Relationships

-

## Sources

-
