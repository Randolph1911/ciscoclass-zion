# Phase 5: Simulation Mode (ARP / MAC / IP explanation)

Filters: ARP + ICMP only. Simple PDU sent from REPUBLIC-PC1 (10.10.10.11) to SITH-PC1 (192.168.50.11).

## What I saw
- The first PDU **failed**. REPUBLIC-PC1 first sent an ARP request (broadcast) asking for its gateway's MAC address, 10.10.10.1. The router answered. Then the router sent its own ARP broadcast on the Sith side, from 000A.418D.1502 to FFFF.FFFF.FFFF, asking "who has 192.168.50.11?". The waiting ping was dropped while that happened. (screenshots: sim-1 to sim-4, sim-4b-first-ping-failed.png)
- The second PDU went straight through with no ARP, because every ARP table was already filled in. KORRIBAN-SW1 flooded it to both Sith PCs because its MAC table entry had aged out. SITH-PC2 dropped its copy. (sim-5)
- At SITH-PC1 (sim-6): Layer 3 = Src 10.10.10.11 → Dst 192.168.50.11, ICMP type 8 (echo request). Layer 2 = 000A.418D.1502 (router Fa0/1) → 0001.4203.60D7 (SITH-PC1). The reply went out as ICMP type 0.

## Answers
1. **Does the source IP change at Manaan?** No. It stays 10.10.10.11 from REPUBLIC-PC1 all the way to SITH-PC1. The router reads the IP header but doesn't rewrite the addresses.
2. **Does the destination MAC change across the router?** Yes. On the Republic side the frame is addressed to the router's Fa0/0 MAC. The router builds a new frame for the Sith side: from its Fa0/1 MAC (000A.418D.1502) to SITH-PC1's MAC (0001.4203.60D7).
3. **What must the Republic PC know to reach a different subnet?** Its default gateway (10.10.10.1). It doesn't need the remote PC's MAC address.
4. **Why does the router need two interface addresses?** The addresses tell the two sides of the network apart. The router belongs to two separate networks, so it needs an address in each one (10.10.10.1 and 192.168.50.1). That way it can be the gateway for each side and forward traffic between them.
