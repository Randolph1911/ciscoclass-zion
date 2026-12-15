# KOTOR Lab — Addressing Plan (Phase 0, written before building)

## 1. Which hosts are on which network?
- **Republic (Coruscant):** REPUBLIC-PC1, REPUBLIC-PC2
- **Sith (Korriban):** SITH-PC1, SITH-PC2

## 2. Network details

| Network | Network ID | Subnet mask | Usable host range | Broadcast | Prefix |
|---|---|---|---|---|---|
| Republic | 10.10.10.0 | 255.255.255.0 | 10.10.10.1 – 10.10.10.254 | 10.10.10.255 | /24 |
| Sith | 192.168.50.0 | 255.255.255.0 | 192.168.50.1 – 192.168.50.254 | 192.168.50.255 | /24 |

## 3. Router interface addresses
- **Fa0/0 (Republic side):** 10.10.10.1
- **Fa0/1 (Sith side):** 192.168.50.1

**Why different subnets?** Each router port belongs to a different network, so the router can tell which side a packet is going to and send it out the right port. Different subnets don't make traffic private; they're what let the router connect the two sides.

## 4. Default gateways
- **Republic PCs:** 10.10.10.1
- **Sith PCs:** 192.168.50.1

## 5. Who needs the router?
- **No router needed:** Republic PC1 ↔ Republic PC2, and Sith PC1 ↔ Sith PC2 (they talk through their own switch).
- **Router needed (Layer 3 forwarding):** any Republic PC ↔ any Sith PC, because they're on completely different networks.

## 6. Predictions: can a Republic PC reach a Sith PC?

| When | Prediction | Why |
|---|---|---|
| Before the router is configured | **No** | Router ports are shut down and have no IP addresses |
| After the router is configured | **Yes** | Both ports are addressed and up, and the PCs know their gateway |
| After the ACL treaty | **No** | The ACLs deny Republic ↔ Sith traffic at the router; local and own-gateway pings still work |
