# Home Lab

A small lab for practicing the IT support, networking and security skills behind my certification work. Each build gets a short write-up: goal, setup, what broke and what I learned.

**Status:** setting up. Nothing below is marked done until the write-up is in this repo.

## Hardware

- Mac mini (lab host)
- MacBook (admin workstation)

## Roadmap

- [ ] Virtualization host with a Linux server VM and a Windows VM
- [ ] Linux administration: users, permissions, services, SSH hardening
- [ ] Network basics: subnetting, DNS and DHCP inside the lab network
- [ ] Packet analysis: Wireshark captures with annotated findings
- [ ] Log collection and a SIEM dashboard with sample detections
- [ ] Firewall rules and network segmentation
- [ ] Python scripts for routine admin and log parsing

## Layout

```
builds/    one folder per lab build, each with its own README
configs/   sanitized configuration files
scripts/   automation and parsing scripts
notes/     troubleshooting logs and lessons learned
```

Folders appear as the first build lands. Configs are sanitized: no credentials, keys or real addresses.
