# My Linux Command Cheat Sheet

I'm keeping this as a reference while learning Linux through my Ubuntu Server home lab. These are commands I've used during guided practice, and I'll update the notes as I understand them better.

## Networking

| Command | What it does | When I'd use it |
|---|---|---|
| `ip -br link` | Shows network interfaces and their status | To see whether my Wi-Fi adapter is UP or DOWN |
| `ip -br addr` | Shows network interfaces and assigned IP addresses | To check whether my server has an IP address |
| `ip -4 addr show wlo1` | Shows IPv4 information for my Wi-Fi interface | To check the Wi-Fi IP address |
| `ping -c 4 1.1.1.1` | Sends four test packets to an external IP address | To test internet connectivity without relying on DNS |
| `getent ahostsv4 ubuntu.com` | Looks up IPv4 addresses for a domain | To check DNS resolution |

## Netplan

| Command | What it does |
|---|---|
| `sudo netplan generate` | Generates network configuration and reports configuration errors |
| `sudo netplan try` | Temporarily applies network settings and allows confirmation or rollback |

## Things I've learned

- Linux network interface names can look like `wlo1`.
- An interface being UP doesn't always mean internet access is working.
- YAML indentation matters when configuring Netplan.
- An IP ping and a DNS lookup test different things.
- `sudo` allows a command to run with administrative privileges.


## SSH and System Administration

| Command | What it does | When I'd use it |
|---|---|---|
| `systemctl status ssh --no-pager` | Checks the SSH service status | To see whether SSH is running |
| `ssh username@server-ip` | Connects to another computer using SSH | To access Ubuntu from Windows |
| `ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub` | Displays the fingerprint of an SSH public host key | To verify the server's identity |
| `uname -s` | Shows the kernel name | To confirm I'm using a Linux environment |

### Things to remember

- SSH stands for Secure Shell.
- A running SSH service doesn't necessarily mean a remote connection will succeed.
- Always verify a new server's host key fingerprint before trusting it.
- Commands entered after an SSH login run on the remote server.
- `systemctl` is used to manage and inspect Linux services.
- I'm still learning how SSH authentication works.


## SSH Session Commands

| Command | What it does |
|---|---|
| `whoami` | Shows which user I'm logged in as |
| `exit` | Closes my current shell session |
| `ssh -v username@server-ip` | Connects through SSH and shows detailed connection information |

### SSH Authentication

SSH can use different methods to verify someone's identity.

- Public key authentication uses cryptographic keys.
- Password authentication uses the account password.
- My SSH client attempted public key authentication before falling back to a password.
- I successfully connected using my Ubuntu account password.

I'm still learning how SSH keys work.

## Package Management (APT)

| Command | What it does |
|---|---|
| `sudo apt update` | Refreshes information about available packages and versions |
| `sudo apt upgrade` | Installs available software upgrades |
| `apt list --upgradable` | Lists packages with available upgrades |
| `apt policy package-name` | Displays installed and available package versions |

### Phased Updates

Ubuntu sometimes rolls out updates gradually to reduce
the risk of faulty updates affecting many systems.

A phased update does not necessarily indicate a problem
with the server.

## Terminal Pager Controls

| Key | Action |
|---|---|
| `q` | Exit the pager |
| `Space` | Move down one page |
| `g` | Go to the beginning |
| `G` | Go to the end |

## Files and Directory Navigation

| Command | What it does |
|---|---|
| `pwd` | Displays the current working directory |
| `ls` | Lists visible files and directories |
| `ls -a` | Lists all entries, including hidden files |
| `ls -d directory` | Displays the directory itself rather than its contents |
| `cd directory` | Changes the current directory |
| `cd ..` | Moves up one directory |
| `cd ~` | Returns to the home directory |
| `mkdir directory` | Creates a new directory |
| `touch filename` | Creates an empty file or updates its timestamps |

### Linux Paths

| Symbol | Meaning |
|---|---|
| `/` | Root directory |
| `~` | Home directory |
| `.` | Current directory |
| `..` | Parent directory |

- Absolute paths start from the root directory.
- Relative paths start from the current directory.
- Administrative privileges are only needed when the
  current user lacks the required permissions.
## File Management

| Command | What it does |
|---|---|
| `cat filename` | Displays the contents of a file |
| `nano filename` | Opens a file in the Nano text editor |
| `cp source destination` | Copies a file |
| `mv source destination` | Moves or renames a file |
| `rm -i filename` | Removes a file after asking for confirmation |

### Nano Keyboard Shortcuts

| Shortcut | Action |
|---|---|
| Ctrl + O | Save the file |
| Enter | Confirm the filename |
| Ctrl + X | Exit Nano |

### Safety Notes

- Create backups before editing important configuration files.
- Check the destination before copying or moving files.
- Files deleted using rm do not normally go to a recycle bin.
- Check your current directory before deleting files.

## File Permissions

| Command | What it does |
|---|---|
| `ls -l` | Displays detailed file information, including permissions and ownership |
| `chmod o-r filename` | Removes read permission from others |
| `chmod g-w filename` | Removes write permission from the group |
| `chmod u+x filename` | Adds execute permission for the owner |
| `chmod 600 filename` | Gives only the owner read and write permissions |

### Symbolic Permissions

| Symbol | Meaning |
|---|---|
| u | Owner |
| g | Group |
| o | Others |
| a | All |
| + | Add permission |
| - | Remove permission |
| = | Set permissions |

### Numerical Permissions

| Value | Permission |
|---|---|
| 4 | Read |
| 2 | Write |
| 1 | Execute |
| 0 | No permission |

Numerical permissions follow the order:
Owner, Group, Others.

| Mode | Owner | Group | Others |
|---|---|---|---|
| 600 | rw- | --- | --- |
| 644 | rw- | r-- | r-- |
| 660 | rw- | rw- | --- |
| 700 | rwx | --- | --- |
| 755 | rwx | r-x | r-x |

### Security Principle

Least privilege means giving users only the permissions
they need to perform their tasks.

## Administrative Privileges

`sudo` allows an authorised user to execute commands with
elevated privileges, normally as the root user.

Whether sudo is required depends on the permissions needed
for a task, not the current working directory.

The root user and the root directory (/) are different things.

Only use sudo when necessary to reduce the risk of accidental
system changes. This follows the principle of least privilege.

## User and Group Management

| Command | Purpose |
|---|---|
| `whoami` | Show the effective username |
| `id username` | Show a user's UID, primary GID and group memberships |
| `getent group` | List available groups |
| `getent group groupname` | Look up a specific group |
| `sudo groupadd groupname` | Create a group |
| `sudo adduser --disabled-password username` | Create a user without password-based login |
| `sudo usermod -aG groupname username` | Add a user to a supplementary group without removing existing memberships |

### Important notes

- UID = User ID.
- GID = Group ID.
- A user's primary group is shown by `gid=`.
- `groups=` includes primary and supplementary memberships.
- `getent group` may not list users who belong through their primary group.
- `usermod -G` without `-a` can replace existing supplementary group memberships.

## Ownership and Permissions

| Command | Purpose |
|---|---|
| `ls -ld /srv/finance-team` | Inspect a directory's ownership and permissions |
| `sudo chgrp finance-team /srv/finance-team` | Change the directory's group owner |
| `sudo chmod 750 /srv/finance-team` | Set owner/group/others permissions |
| `chmod g-w,o-r file.txt` | Remove group write and others' read permissions |

### Permission Values

- Read = 4
- Write = 2
- Execute = 1
- Owner / Group / Others = three-digit permission notation

Example: `750` = `rwxr-x---`

For directories:
- `r` allows listing entry names.
- `w` and `x` together normally allow creating and deleting entries.
- `x` allows entering or traversing a directory.

Changing group ownership does not automatically change the permission bits.

## Testing Access as Different Users

| Command | Purpose |
|---|---|
| `sudo -u username -- whoami` | Run whoami as another user |
| `sudo -u finance-trainee -- ls -a /srv/finance-team` | Test directory listing as the trainee |
| `sudo -u finance-trainee -- touch /srv/finance-team/test.txt` | Test whether the trainee can create a file |

`sudo -u` runs the command as the specified user. It does not give that user root privileges.

A Permission denied result can be a successful security test when access is intentionally restricted.

## Useful ls Options

| Option | Meaning |
|---|---|
| `-a` | Include hidden entries |
| `-l` | Long format with ownership and permissions |
| `-d` | Inspect the directory itself |

Examples:
- `ls -la` — Detailed listing including hidden entries.
- `ls -ld /srv/finance-team` — Detailed information about the directory itself.

## Access Control Lists (guided theory)

These commands were discussed in guided learning; they are **not proof of a completed ACL lab on my server**.

| Command | What it does |
|---|---|
| `getfacl filename` | Displays file or directory ACL entries |
| `sudo setfacl -m u:sarah:r-- filename` | Example of adding a read-only ACL for a named user |

- The **ACL mask** can limit the effective permissions of a named-user or group entry.
- Effective ACL permissions may be narrower than an entry's displayed permissions.
- Permissions on parent directories can still block access.

[More detailed ACL notes](04-access-control-lists.md).

## Service Inspection and systemd

| Command | What it does |
|---|---|
| `systemctl status ssh.service --no-pager` | Shows the SSH service state without a pager |
| `systemctl status ssh.socket --no-pager` | Shows the SSH socket state |
| `systemctl --failed --type=service --no-pager` | Lists failed service units |
| `systemctl cat UNIT` | Shows a unit's on-disk definition and drop-ins |
| `systemctl show UNIT -p ExecStart --no-pager` | Shows the `ExecStart` property systemd has loaded |
| `sudo systemctl daemon-reload` | Reloads systemd unit definitions (does not restart services) |

**Remember:** `active` is not the same as `enabled`. A socket unit can activate a service on demand. A `Type=oneshot` service can run its commands in sequence.

## Journal Logs and Searching

| Command | What it does |
|---|---|
| `journalctl -u ssh.service --no-pager` | Shows SSH-related journal entries |
| `journalctl -b -1 --no-pager` | Shows entries from the previous boot when available |
| `journalctl -p warning -n 15 --no-pager` | Shows recent warning-or-higher severity entries |
| `journalctl --since 'YYYY-MM-DD HH:MM:SS'` | Limits entries to after a given timestamp |
| `journalctl --until 'YYYY-MM-DD HH:MM:SS'` | Limits entries to before a given timestamp |
| `grep -F 'text'` | Matches literal text rather than a regular expression |
| `grep -n 'text'` | Adds output line numbers to matching lines |

- `SIGTERM` is a termination request. It does not, on its own, prove a crash.
- Investigate events surrounding a log entry before deciding on a cause.

## Network Readiness and Safe Configuration Checks

| Command | What it does |
|---|---|
| `networkctl list --no-pager` | Lists network interfaces and status |
| `networkctl status eno1 --no-pager` | Shows detailed information for Ethernet |
| `networkctl status wlo1 --no-pager` | Shows detailed information for Wi-Fi |
| `sudo netplan get ethernets` | Inspects Ethernet settings in Netplan |
| `sudo cmp file-a file-b` | Compares files; returns `0` if identical |
| `echo $?` | Displays the last command's exit status |

- `no-carrier` means the interface is not detecting a physical link, not necessarily that it is administratively disabled.
- `routable` is a network operational state; `configured` is a setup state.
- `sudo netplan generate` validates/generates configuration but does **not** apply it to live networking.
- `sudo systemctl daemon-reload` reloads unit definitions but does **not** restart `systemd-networkd`.
- A direct readiness check returning `0` does not automatically verify that a subsequent boot will be free of delays.

[Read the network-readiness investigation](../troubleshooting.md#issue-3--network-readiness-timeout).
