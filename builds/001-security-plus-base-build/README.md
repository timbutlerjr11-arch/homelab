# Build 001 | Security+ Homelab on an Apple Silicon Mac

| | |
| --- | --- |
| **Category** | Virtualization and Lab Setup |
| **Host** | Mac mini, Apple Silicon, 8 GB RAM |
| **Hypervisor** | UTM |
| **Date** | December 10, 2026 |

## Goal

Build a Security+ practice environment with two separate ARM64 virtual machines: **Ubuntu Server** for Linux administration and defensive security practice, and **Kali Linux** for future security labs.

## Build and Verification

| Virtual machine | Configuration | Verified result |
| --- | --- | --- |
| Ubuntu Server | Ubuntu 26.04.1 LTS, 4 GB RAM, local console access | Installed updates, rebooted successfully, and signed in to the `homelab` shell |
| Kali Linux | Kali 2026.3 ARM64, 4 GB RAM, Xfce desktop | Installed from the official ARM64 ISO, ejected the installer, and signed in to the desktop |

I left SSH disabled during Ubuntu setup and verified access through the UTM console. With 8 GB of RAM on the Mac mini, I run one VM at a time.

## Troubleshooting

**Problem:** When I started the Kali installer, UTM's main display reported **"Display output is not active."**

**Fix:** I added a Serial device in UTM and completed the text installer through **Terminal 1**. After installation, I changed the VM's graphics setting to `virtio-gpu-pci` and verified that Kali booted to its graphical login and Xfce desktop.

## Checkpoint

The base homelab is built. Both VMs have booted successfully and accepted a local login. Kali was shut down cleanly at the end of the session.

## Next Milestones

- Document the lab network
- Create clean snapshots for rollback

---

[Back to Home Lab](../../README.md)
