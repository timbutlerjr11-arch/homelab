# Build 002 | VM Password Recovery, SSH, and a First Real Log Import

| | |
| --- | --- |
| **Category** | Linux Administration and Log Collection |
| **Host** | Mac mini, Apple Silicon, 8 GB RAM |
| **Guest** | Ubuntu Server 26.04.1 LTS (`homelab`), UTM |
| **Date** | December 14, 2026 |

## Goal

Get real authentication logs out of the Ubuntu Server VM and into J.A.R.V.I.S., the security operations dashboard I am building, which until now had only processed synthetic data.

That goal turned into three jobs: recover access to a VM I was locked out of, enable SSH so the Mac could reach it, and copy and import the log.

## Build and Verification

| Step | What I did | Verified result |
| --- | --- | --- |
| Toolchain | Installed Homebrew, then Python 3.12 and Node on the Mac mini | `brew`, `python3.12` and `node` all run from the terminal |
| Dashboard | Installed and started J.A.R.V.I.S. locally | Dashboard loads on localhost and processes the synthetic sample (122 events, 12 alerts) |
| VM access | Reset the forgotten account password from a root shell (see Troubleshooting) | Signed in at the console with the new password |
| SSH | `sudo apt update`, then `sudo apt install -y openssh-server` | Connected to the VM from the Mac over the UTM shared network |
| Log copy | `scp` of `/var/log/auth.log` from the VM to the Mac | Transfer completed at 100% (10 KB) |
| Log import | Uploaded the file on the dashboard's Log Sources page | 90 lines read, 8 events stored, 82 non-authentication lines ignored, 1 new alert |

The 8 events were my own activity: three `sudo` commands and the SSH login made by `scp`. The login was recorded by the `sshd-session` process, the name newer OpenSSH releases log under. The dashboard's parser originally matched only `sshd` and had to be updated before it would recognize these lines.

## Troubleshooting

**Problem 1: Locked out of the VM.** I remembered neither the username nor the password, and `Login incorrect` does not say which one is wrong.

**What did not work:**

- Tapping Esc at boot to reach the GRUB menu. The window is under a second: too early opened the UEFI firmware menu, too late reached the login prompt.
- GRUB recovery mode. It boots with the graphics driver disabled, and UTM reported **"Display output is not active"**, the same symptom as the Kali installer in Build 001.

**Fix:**

1. Forced the GRUB menu to appear by restarting the VM a second time while it was still booting. Ubuntu shows the menu with a 30-second timer after an incomplete boot.
2. Pressed `e` on the normal Ubuntu entry and added `init=/bin/bash` to the end of the `linux` line, then booted with Ctrl+X. This starts a root shell instead of the normal system, for that one boot only, and keeps the display working.
3. In the root shell: `ls /home` to find the account name, `mount -o remount,rw /` to make the disk writable, `passwd <user>` to set a new password, then `sync` and `reboot -f`.

**Problem 2: `apt` could not download packages from the rescue shell.** Every request failed with `Temporary failure resolving`. With `init=/bin/bash` the normal services, including name resolution, never start. The install worked once the VM was rebooted and I was signed in normally.

**Problem 3: Typos in package commands.** `sudo spt install` returned `command not found` and `openssh-folder` returned `Unable to locate package`. Both error messages named the exact word that was wrong. Pressing the up arrow to recall and correct the last command is faster than retyping it.

## What I Learned

- Anyone with console access to a Linux machine can become root by editing the boot entry. That is why physical access, a GRUB password and full-disk encryption matter.
- A rescue shell is not a running system. Networking, DNS and logging are absent until a normal boot.
- `scp` uses SSH, so the copy itself produced a login event in the log I was collecting.
- Most lines in `auth.log` are not logins. Of 90 lines, 82 were session and service messages. Normalization is mostly deciding what to ignore.
- Log formats change between releases (`sshd` became `sshd-session`), and a parser that silently ignores unknown lines hides the problem. Checking the "ignored" count against the raw file is how it gets caught.

## Checkpoint

The VM is reachable over SSH on the lab network and its authentication log has been collected and parsed once, by hand. Three failed SSH logins were generated afterwards and are in the VM's log, not yet imported.

I worked through this build with Claude as a guide. I ran every command myself.

## Next Milestones

- Generate a failed-then-successful SSH login sequence, import it, and work the resulting alert as an incident
- Take a clean VM snapshot now that SSH is configured
- SSH hardening: key-based login, then disable password authentication
- Set a GRUB password and note what it does and does not protect against
- Document the lab network

---

[Back to Home Lab](../../README.md)
