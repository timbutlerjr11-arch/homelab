# Home Lab

A small lab for practicing the IT support, networking and security skills behind my certification work. Each build gets a short write-up: goal, setup, what broke and what I learned.

**Status:** two builds complete. Nothing below is marked done until the write-up is in this repo.

## Hardware

- Mac mini, Apple Silicon, 8 GB RAM (lab host, UTM)
- HP laptop "ATLAS", Intel Core i5-1135G7, 16 GB RAM (Kali Linux workstation and KVM host)
- MacBook (admin workstation)

## Builds

| # | Build | Date |
| --- | --- | --- |
| 001 | [Security+ homelab base build: Ubuntu Server and Kali Linux in UTM](builds/001-security-plus-base-build/README.md) | Dec 10, 2026 |
| 002 | [ATLAS: Kali Linux workstation with a KVM virtual lab](builds/002-atlas-kali-kvm-workstation/README.md) | Dec 2026 |

## Labs

Hands-on exercises run on my own machines, outside a guided platform. TryHackMe labs are in [cybersecurity-labs](https://github.com/timbutlerjr11-arch/cybersecurity-labs).

| ID | Lab | Category | Date |
| --- | --- | --- | --- |
| LAB-004 | [Encryption and Digital Signatures](labs/LAB-004-encryption-and-digital-signatures/README.md) | Cryptography | Dec 11, 2026 |

## Roadmap

- [x] Virtualization host (UTM) with Ubuntu Server and Kali Linux VMs
- [x] Bare-metal Kali Linux workstation with a KVM guest, virtual networking and SSH
- [ ] Lab network documentation
- [ ] Clean VM snapshots for rollback
- [ ] Windows VM
- [ ] Linux administration: users, permissions, services, SSH hardening
- [ ] Network basics: subnetting, DNS and DHCP inside the lab network
- [ ] Packet analysis: Wireshark captures with annotated findings
- [ ] Log collection and a SIEM dashboard with sample detections
- [ ] Firewall rules and network segmentation
- [ ] Python scripts for routine admin and log parsing

## Layout

```
builds/    one folder per lab build, each with its own README
labs/      one folder per hands-on lab, each with its own README
configs/   sanitized configuration files
scripts/   automation and parsing scripts
notes/     troubleshooting logs and lessons learned
```

Folders appear as the first build lands. Configs are sanitized: no credentials, keys or real addresses.
