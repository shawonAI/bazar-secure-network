# Bazar — Secure Network Design for a National Retail Chain

A self-directed security project: designing the IT infrastructure for a fictional
national supermarket chain ("Bazar"), analysing it from an attacker's perspective,
and hardening it. The approach is **build it → break it → harden it**.

> Bazar is fictional. This repository is an educational / portfolio project. All
> testing is performed against a self-owned, isolated lab — never any real system.

## What this project demonstrates

- **Secure network architecture** for a multi-site enterprise (stores, warehouses, HQ, data centre, cloud, DR)
- **Network segmentation** and defence in depth (VLANs, security zones, DMZ, isolated card-data environment)
- **Threat modelling** using the Cyber Kill Chain and MITRE ATT&CK
- **PCI-DSS scoping** for card-payment data
- **Incident response & regulatory awareness** (UK GDPR / ICO breach notification)

## Scope — the chain

| Element | Figure |
| --- | --- |
| Stores (express + superstore) | 120 |
| Regional distribution centres | 3 |
| Head office | 1 |
| Core data centre + cloud + DR site | 1 each |
| Staff | ~6,000 |
| Payments | Card (PCI-DSS in scope) |
| E-commerce | Website + mobile app + home delivery |

## Repository structure

```
bazar-secure-network/
├── README.md                   # this file
└── docs/
    ├── architecture.md         # full design: tiers, zones, connectivity, controls
    ├── diagram.svg             # architecture diagram
    └── lab-pentest-report.md   # attack → harden → forensics write-up
```

## Architecture at a glance

See [`docs/architecture.md`](docs/architecture.md) for the full design and
[`docs/diagram.svg`](docs/diagram.svg) for the diagram.

The design layers protection from the outside in: stores are internally segmented,
connect to the core over encrypted links, and the data centre is zoned so that the
card-data environment (CDE) is sealed off from everything else.

## Threat model (worked example)

Modelled on the 2013 Target breach: an attacker phishes a supplier, steals its
access, and attempts to reach card data. The design stops this with least-privilege
supplier access, MFA, network segmentation, boundary IDS/IPS, a sealed and tokenised
CDE, SIEM monitoring, and a tested incident-response + ICO-notification process.

## Roadmap

- [x] Requirements & scope
- [x] Logical architecture (stores, connectivity, data centre, cloud, DR, suppliers)
- [x] Security architecture (defence in depth)
- [x] Proof of concept — attacked a representative slice in an isolated lab (Kali + Metasploitable 2)
- [x] Hardening recommendations (attack step → control)
- [x] Forensics — reconstructed the attack from logs

See [`docs/lab-pentest-report.md`](docs/lab-pentest-report.md) for the full
attack → harden → investigate write-up.

## Author

Shawon — MSc Cyber Security. Interests: OSINT and digital forensics.
