# Bazar — Architecture & Security Design

A secure network design for a fictional national supermarket chain. The design is
full-scale; hands-on lab testing targets a representative slice.

## 1. Scope

A national supermarket chain: 120 stores (express + superstore), 3 regional
distribution centres, 1 head office, a core data centre with cloud and a
disaster-recovery (DR) site, ~6,000 staff, thousands of POS tills, and hundreds of
connected suppliers. Card payments bring **PCI-DSS** into scope.

## 2. Logical tiers

- **Store tier** (×120) — tills, back-office, scanners, CCTV, Wi-Fi
- **Distribution centres** (×3) — warehouse and stock systems
- **Head office** — corporate staff, email, HR
- **Core data centre** — ERP, central databases, Active Directory
- **Cloud** — e-commerce website and mobile app
- **DR site** — standby copy of critical systems
- **WAN** — links every store, DC and HQ to the data centre, plus supplier connections

## 3. The store (the repeatable building block)

Each store is split into separate VLANs, connected only through the store firewall
with strict rules — never one flat network:

1. **Card / POS VLAN** — tills and payment devices; the PCI cardholder data
   environment (CDE). Most locked down.
2. **Back-office VLAN** — store server, stock, ordering.
3. **CCTV VLAN** — cameras and recorder, isolated (cameras are weak IoT devices).
4. **Staff Wi-Fi VLAN** — reaches only the specific back-office service it needs.
5. **Guest Wi-Fi VLAN** — customers; internet only, no path to any internal system.

Segments can still communicate where genuinely needed — but only through controlled
firewall rules, not by sharing a network.

## 4. Store-to-core connectivity

- **Topology:** hub-and-spoke. Stores connect to a regional distribution-centre hub;
  hubs connect to the core data centre.
- **Transport:** internet links wrapped in **encrypted VPN tunnels** (or SD-WAN with
  encryption). Card data never crosses the public internet unencrypted.
- **Resilience:** each store has a primary line plus an automatic backup (e.g. 4G/5G)
  so tills keep working during an outage.
- **Security response:** a compromised device or IP is isolated/blocked automatically,
  with alerting.

## 5. Core data centre — defence in depth

Layered zones, a firewall at every boundary:

```
INTERNET
  | firewall
[ DMZ ]        -> public website + mobile app front-end
  | firewall
[ App zone ]   -> ERP (inventory, finance, business apps)
  | firewall
[ Data zone - deepest ]
     - Central databases
     - Active Directory (logins)
     [ CDE ] -> card payment data, walled off in its OWN sealed sub-zone
```

The card-data environment (CDE) is isolated even from the other databases and Active
Directory, so a breach of those still cannot reach card data — a PCI-DSS requirement
and sound design.

## 6. Cloud, DR and suppliers

**Cloud / e-commerce**

- Public front-end in a cloud DMZ, behind a Web Application Firewall (WAF) and DDoS
  protection.
- Payments routed through a **payment gateway / hosted payment page**, so real card
  numbers ideally never touch Bazar's own systems — shrinking PCI scope.
- The app reaches core systems over a secure API/VPN with least privilege — never
  direct database access.

**Disaster recovery (DR) site**

- Geographically separate mirror of critical data-centre systems.
- Continuous replication; fails over if the primary data centre is lost.
- Same security zoning as primary — DR must not become a soft back door.
- Backups tested regularly, with recovery drills.

**Supplier connections**

- Dedicated, isolated segment (B2B portal or VPN) — never the general network.
- Least privilege, MFA, monitoring, and access reviewed regularly.

## 7. Security controls — defence in depth

Worked example: stopping a Target-style supplier breach (an attacker phishes a
supplier, steals its access, and tries to reach card data). Controls, layer by layer
as the attacker moves inward:

1. **Least privilege + deprovisioning** — a supplier account reaches only the one
   system it needs; unused access is removed.
2. **MFA on all remote/supplier access** — a stolen password alone will not work.
3. **Network segmentation of supplier connections** — the supplier lands in an
   isolated zone and cannot roam toward payments.
4. **Firewalls + IDS/IPS at each zone boundary** — detect and block lateral movement.
5. **Sealed CDE + tokenisation** — even if the data zone is reached, card data is
   walled off and stored as useless tokens, not real numbers.
6. **Monitoring / SIEM** — logs and alerts flag unusual access.
7. **Device control policy** — restricts which devices can connect.
8. **Incident response + breach notification** — notify affected customers and report
   to the ICO within 72 hours (UK GDPR), alongside PCI-DSS obligations.

## 8. Threat-model foundation

- **Cyber Kill Chain** (Reconnaissance → Weaponisation → Delivery → Exploitation →
  Installation → C2 → Actions on Objectives).
- **MITRE ATT&CK** for attacker tactics and techniques.
- Retailers are typically weakest at **Reconnaissance** (easily discoverable
  information) and **Delivery** (phishing staff and third parties) — easy recon makes a
  convincing phish, which is how most real retail breaches land.
