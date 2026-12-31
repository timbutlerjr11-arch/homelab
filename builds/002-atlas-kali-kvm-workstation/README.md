# Build 002: ATLAS, Kali Linux workstation with a KVM virtual lab

**Status:** Phase 1 (foundational infrastructure) complete. Ongoing project.

## Goal

Turn an old college laptop into a dedicated security workstation and virtual lab, so I can practice Linux administration, networking, virtualization and both offensive and defensive security on hardware I own.

## Hardware

| Part | Spec |
| --- | --- |
| Machine | HP laptop |
| CPU | Intel Core i5-1135G7 |
| Memory | 16 GB RAM |
| Storage | 256 GB NVMe SSD, LUKS-encrypted |

## Stack

- Kali Linux (bare-metal host)
- Ubuntu Server 26.04.1 LTS (guest VM)
- QEMU/KVM, libvirt and virt-manager
- OpenSSH
- Python, Bash and Git

## Architecture

| Component | Role |
| --- | --- |
| Kali Linux | Physical host and security workstation |
| Ubuntu Server | Virtual server and test target |
| QEMU/KVM | Virtualization layer |
| Virtual NAT network | Host-to-guest communication |
| SSH | Remote administration of the server VM |

```
HP laptop (Kali Linux host, LUKS)
└── QEMU/KVM + libvirt
    └── Virtual NAT network
        └── Ubuntu Server VM  <── SSH from host
```

## What I did

- [x] Created a bootable Linux installation USB
- [x] Installed Kali Linux on bare metal
- [x] Configured LUKS-encrypted storage
- [x] Recovered access to a local account through GRUB
- [x] Updated and audited system packages
- [x] Enabled hardware virtualization
- [x] Deployed an Ubuntu Server virtual machine
- [x] Set up virtual networking between host and guest
- [x] Established SSH access from the host to the server VM
- [x] Organized a working directory structure for lab work

## Tools on the workstation

Installed and available for upcoming labs. Each one gets its own write-up as I use it.

- Nmap
- Wireshark
- Burp Suite
- Metasploit
- Hashcat
- John the Ripper
- Gobuster

## Skills practiced

Linux administration, command-line work, system troubleshooting, virtualization, network configuration, disk encryption, account recovery and remote server management.

## Next steps

- [ ] Create VM snapshots
- [ ] Harden SSH
- [ ] Implement firewall rules
- [ ] Analyze authentication logs
- [ ] Deploy isolated, intentionally vulnerable VMs
- [ ] Run vulnerability assessments against my own lab machines
- [ ] Add a SIEM and threat monitoring
- [ ] Write Python scripts for security automation
- [ ] Document penetration testing and incident response exercises

## Scope

All security testing happens inside this lab, on machines I own, for educational purposes.
