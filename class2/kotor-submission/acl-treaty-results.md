# Phase 7 (optional): Treaty of Manaan ACLs

File: KOTOR-MANAAN-TREATY-ACL.pkt (router config saved with copy running-config startup-config)

## ACL listing (`show access-lists`, screenshot acl-1-show-access-lists.png)
```
Extended IP access list REPUBLIC_BORDER
    10 deny ip 10.10.10.0 0.0.0.255 192.168.50.0 0.0.0.255
    20 permit ip any any
Extended IP access list SITH_BORDER
    10 deny ip 192.168.50.0 0.0.0.255 10.10.10.0 0.0.0.255
    20 permit ip any any
```
Applied: Fa0/0 `ip access-group REPUBLIC_BORDER in`, Fa0/1 `ip access-group SITH_BORDER in`.

## Checkpoint D

| Source | Destination | Expected | My prediction | Actual | Screenshot |
|---|---|---|---|---|---|
| REPUBLIC-PC1 | 10.10.10.1 (own gateway) | PASS | Blocked | **PASS** (TTL 255) | acl-2-republic-gateway.png |
| REPUBLIC-PC1 | SITH-PC1 192.168.50.11 | BLOCKED | Blocked | **BLOCKED** (unreachable from 10.10.10.1) | acl-3-republic-to-sith.png |
| REPUBLIC-PC1 | REPUBLIC-PC2 10.10.10.12 | PASS | Pass | **PASS** (TTL 128) | acl-4-republic-local.png |
| SITH-PC1 | REPUBLIC-PC1 10.10.10.11 | BLOCKED | Blocked | **BLOCKED** (unreachable from 192.168.50.1) | acl-5-sith-to-republic.png |
| SITH-PC1 | 192.168.50.1 (own gateway) | PASS | Pass | **PASS** (TTL 255) | acl-6-sith-gateway.png |
| SITH-PC1 | SITH-PC2 192.168.50.12 | PASS | Pass | **PASS** (TTL 128) | acl-7-sith-local.png |

Why my first prediction was wrong: line 10 only matches traffic going *to* the other network. A ping to the router's own address doesn't match line 10, so it falls through to line 20 (permit ip any any).

## Keywords
- `deny ip` blocks all IP traffic for the given source/destination network pair.
- `0.0.0.255` is a wildcard mask: 0 = must match, 255 = anything, so it covers a whole /24.
- `permit ip any any` lets all other traffic through, so the hidden "deny everything else" at the end of every ACL doesn't block everything.
- `in` checks packets as they arrive on that port, before routing.
- 10 and 20 are sequence numbers. They're spaced so new lines (like 15) can be added in between later.

## Why two ACLs?
Each ACL guards the traffic coming in from its own network. If SITH_BORDER were removed from Fa0/1, a ping from REPUBLIC-PC1 to SITH-PC1 would still be blocked by REPUBLIC_BORDER on Fa0/0. But Sith traffic could then cross into the Republic network. A Sith ping would reach REPUBLIC-PC1, and only the reply would be blocked on its way out. Two inbound ACLs stop each side's traffic at its own door. That's bilateral isolation.
