# systemd, Services and Journal Logs — Learning Notes

## Why I moved to these topics

After learning basic Linux administration and permissions, I started investigating how Ubuntu manages services and records system events. This became useful when I found SSH termination entries and a network-readiness timeout in the journal.

I practised the commands on my Ubuntu Server with guidance and used the output to work through specific problems.

## 1. Understanding systemd units

I learned to distinguish:

- **Active/inactive:** Whether a unit is currently running or active.
- **Enabled/disabled:** Whether the unit is configured to start automatically through its own enablement links.
- **Service and socket units:** A service may be started on demand through an enabled socket, even when the service unit itself is disabled.
- **Unit definition vs loaded properties:** The file on disk is not always identical to the properties currently loaded by systemd until the manager reloads definitions.

On my server, we investigated `ssh.service` and `ssh.socket`: the socket could be enabled and active while the SSH service itself was active despite not being enabled directly.

### Commands I used

```bash
systemctl status ssh.service --no-pager
systemctl status ssh.socket --no-pager
systemctl --failed --type=service --no-pager
systemctl cat ssh.service
systemctl show ssh.service -p ExecStart --no-pager
```

`systemctl cat` displays a unit's files and drop-ins; `systemctl show -p ExecStart` displays the loaded property. The distinction mattered again in the network-readiness investigation.

## 2. Reloading unit definitions

I used:

```bash
sudo systemctl daemon-reload
```

This reloads systemd's unit definitions. **It does not restart the SSH service, reapply Netplan to a running interface or prove that a future boot will succeed.**

I also learned how `Type=oneshot` services can execute multiple `ExecStart` commands sequentially. In the network-readiness case, the first command timing out meant the following check did not run.

## 3. Reading the system journal

The journal can help me understand what a service did, when it happened and what else was occurring on the system.

| Command or option | Purpose |
|---|---|
| `journalctl -u ssh.service` | Filter entries for the SSH unit |
| `journalctl -b -1` | Look at the previous boot, when that boot is available |
| `journalctl -p warning` | Filter by warning severity and higher-priority messages |
| `journalctl --since '...' --until '...'` | Narrow logs to a time range |
| `journalctl -n 15` | Show a limited number of recent entries |
| `journalctl --no-pager` | Print output without opening the pager |
| `grep -F '...'` | Search output for a literal string |

An example of the filters I practised:

```bash
journalctl -u ssh.service -b -1 --no-pager
```

I learned to interpret these results alongside system context, not to label every error or termination event as a crash.

## 4. SSH shutdown investigation

In an earlier boot, an SSH-related journal entry showed **SIGTERM**, which means a termination request had been sent to the process. The signal by itself did not prove why it stopped.

I examined the surrounding system events and found evidence of an **orderly shutdown**. A `sudo` record showed that a `shutdown now` command had been executed under the lab account. The evidence supports an orderly power-off explanation rather than an unexplained SSH crash; it does not establish which person typed the command.

For the investigation and its conclusion, see [SSH termination during shutdown](../troubleshooting.md#issue-2--ssh-termination-during-shutdown).

## 5. Network-readiness investigation

A later journal investigation found that `systemd-networkd-wait-online.service` had timed out. I inspected its unit definitions and loaded startup commands, then the states of `eno1` and `wlo1`.

The configuration and direct readiness checks are documented in [Network-readiness timeout](../troubleshooting.md#issue-3--network-readiness-timeout).

## What I took away

I learned to use service status, unit definitions and timestamps together; distinguish a planned shutdown from a failure; and treat a successful command exit status as evidence of **that check**, not proof of everything around it.
