*This project has been created as part of the 42 curriculum by elbarry.*

# Born2beRoot

<div align="center">

![42 Badge](https://github.com/elbarry42/elbarry42/blob/main/42_badges/born2beroote.png)

</div>

## Description

**Born2beRoot** is a system administration project: setting up a Linux server inside a virtual machine, with strict security rules and no graphical interface, as on a real production server.

The server runs **Debian (stable)** in **VirtualBox**. Only the mandatory part was done; the bonus part (WordPress, extra service) was not.

The repository contains only `signature.txt`, the SHA1 signature of the virtual disk. The virtual machine itself is never pushed to Git.

### Main design choices

**Partitioning**
- The disk uses **LVM** (Logical Volume Manager) on top of an **encrypted** partition (LUKS), with at least two encrypted logical volumes.
- LVM groups physical volumes into a volume group and splits it into logical volumes, which can be resized later without repartitioning the disk.

**Users and hostname**
- The hostname is `elbarry42`.
- Besides `root`, a user `elbarry` exists and belongs to the `sudo` and `user42` groups.

**Password policy**
- Passwords expire every **30 days**, can be changed at the earliest **2 days** after the last change, and a warning is shown **7 days** before expiry (`/etc/login.defs`, and `chage` for existing users).
- Every password has at least **10 characters**, with an uppercase letter, a lowercase letter and a digit, no more than **3 identical characters in a row**, and does not contain the user name (PAM password quality module).
- A new password must have at least **7 characters** that were not in the old one. This rule does not apply to `root`, but every other rule does.

**sudo**
- At most **3 attempts** when the password is wrong, with a custom error message.
- Every sudo command is logged, input and output, in `/var/log/sudo/`.
- **TTY mode** is enabled, and the paths sudo can use are restricted (`secure_path`).

**SSH and firewall**
- The SSH server listens **only on port 4242**, and logging in as `root` over SSH is disabled.
- The **UFW** firewall starts with the machine and leaves **only port 4242** open.
- **AppArmor** is active at startup.

**Monitoring**
- A Bash script, `monitoring.sh`, runs **every 10 minutes** with `cron` and broadcasts system information to every terminal with `wall`: architecture and kernel version, physical and virtual CPUs, RAM, disk and CPU usage, last reboot, LVM status, active TCP connections, logged-in users, IPv4 and MAC address, and the number of sudo commands run.

**Installed services**
- `openssh-server`, `ufw`, `sudo`, the PAM password quality module, `cron`, and AppArmor (enabled by default on Debian).

### Debian vs Rocky Linux

Debian was chosen because it is recommended for a first server: its documentation is large, its releases are stable, and it is widely used on servers.

| | Debian | Rocky Linux |
| --- | --- | --- |
| Origin | Community project | Rebuild of Red Hat Enterprise Linux |
| Package manager | `apt` / `dpkg` | `dnf` / `rpm` |
| Mandatory access control | AppArmor | SELinux |
| Firewall in this project | UFW | firewalld |
| Pros | Simple to install, huge documentation and community | Close to Red Hat, common in companies |
| Cons | Packages in stable can be older | Harder to set up, SELinux is complex |

### AppArmor vs SELinux

Both are mandatory access control systems: they limit what each program can do, even if it runs as root.

- **AppArmor** uses one profile per program, based on file paths. It is easier to read and configure.
- **SELinux** labels every file and process and applies a global policy. It is more precise and stricter, but much harder to configure.

### UFW vs firewalld

Both are front ends for the kernel firewall (netfilter).

- **UFW** (Uncomplicated Firewall) uses simple commands such as `ufw allow 4242`. It suits a single server with a few rules.
- **firewalld** organizes the rules into zones and can change them while running. It is more flexible and is the default on Red Hat based systems.

### VirtualBox vs UTM

- **VirtualBox** runs on Windows, Linux and macOS on Intel, and is simple to set up.
- **UTM** is built on QEMU and runs on macOS, including Apple Silicon Macs, where VirtualBox does not work well. It needs more configuration.

## Instructions

### Check the signature

The SHA1 of the virtual disk must match `signature.txt`. With the virtual machine turned off:

```bash
shasum <vm_name>.vdi      # macOS
sha1sum <vm_name>.vdi     # Linux
```

Starting the machine changes the disk, so the signature only matches the disk as it was submitted.

### Connect over SSH

With port 4242 forwarded from the host to the virtual machine in VirtualBox:

```bash
ssh elbarry@localhost -p 4242
```

### Useful checks during the evaluation

```bash
lsblk                             # partitions and LVM
sudo aa-status                    # AppArmor
sudo ufw status                   # firewall, only 4242 open
sudo ss -tunlp                    # listening services
hostnamectl                       # hostname
getent group sudo user42          # group members
chage -l elbarry                  # password expiry rules
sudo crontab -l                   # monitoring.sh every 10 minutes
```

## Resources

- [Debian documentation](https://www.debian.org/doc/) and [The Debian Administrator's Handbook](https://debian-handbook.info/)
- [Rocky Linux documentation](https://docs.rockylinux.org/)
- Manual pages: `sudoers(5)`, `sshd_config(5)`, `ufw(8)`, `chage(1)`, `login.defs(5)`, `pam_pwquality(8)`, `lvm(8)`, `crontab(5)`, `wall(1)`
- [AppArmor documentation](https://apparmor.net/) and [SELinux project](https://github.com/SELinuxProject)
- VirtualBox and UTM user manuals

### AI usage

AI tools were used **only for documentation assistance**.
All system configuration and scripting were done manually and fully understood.

## License

This project is released under the **MIT License** (see [LICENSE](LICENSE)).
