# Phase 6: Sabotage Incident Report

**Fault file:** KOTOR-SABOTAGE.pkt (one fault set by a partner, unknown to me ahead of time)

1. **Symptom:** REPUBLIC-PC1 could ping SITH-PC1 (192.168.50.11), but its pings to SITH-PC2 (192.168.50.12) timed out with 100% loss.
2. **Observations:** A tracert from REPUBLIC-PC1 to 192.168.50.12 reached its default gateway (10.10.10.1) on hop 1 and then timed out on every hop after that, so the failure was past the router, at SITH-PC2.
3. **Root cause:** Running ipconfig on SITH-PC2 showed it had a misconfigured default gateway of 192.168.50.254, an address where no router exists, so it could not send replies off its own network.
4. **Exact change:** On SITH-PC2, Config → Settings, I changed the Default Gateway from 192.168.50.254 to 192.168.50.1 (MANAAN-R1's Fa0/1 address).
5. **Verification:** From SITH-PC2, pings to its gateway 192.168.50.1 and across the router to REPUBLIC-PC1 (10.10.10.11) both succeeded 4/4 (TTL 127, one router hop), confirming the issue was fixed.

## Evidence (screenshots/)
- sabotage-1-republic-tracert.png: ping to .12 fails; tracert stops after 10.10.10.1
- sabotage-2-sith-pc2-ipconfig.png: gateway shown as 192.168.50.254
- sabotage-3-gateway-fixed.png: ipconfig before (.254) and after (.1)
- sabotage-4-verified.png: ping 192.168.50.1 and 10.10.10.11 both 4/4
