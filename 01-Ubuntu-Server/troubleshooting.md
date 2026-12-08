# Ubuntu Server — Troubleshooting Investigations

These are problems I encountered while using my Ubuntu Server. I have separated the **observed result**, the **change made** and **what remains unverified**. I received guidance while investigating them, but ran the practical commands on my lab server.

## Issue 1 — Installer crash during setup

### What I was trying to do

I was installing Ubuntu Server on my old HP Pavilion laptop to use as a dedicated home lab server.

### What happened

During setup, the installer crashed while I was trying to configure Wi-Fi and displayed an error report. My original troubleshooting record included the reference:

```text
subiquity/apply_autoinstall_config
```

The laptop then became stuck while rebooting and I had to shut it down manually.

### What I did

On the second installation attempt, I **skipped configuring Wi-Fi in the installer** and was able to proceed beyond the point where it had crashed. After Ubuntu Server was installed, I configured Wi-Fi from the installed system using Netplan.

### Resolution and outcome

**The installation was completed successfully using this workaround.** The installer crash itself was not reproduced or root-caused, so I cannot claim I fixed the underlying installer bug.

The successful installation and later Wi-Fi tests are documented in [Installation and Network Setup](doc/01-ubuntu-server-setup.md).

### What I learned

An installer crash is not the same as a failed network connection. An error report is a useful starting point, but a workaround that gets an installation working is not proof of the crash's original cause.

---

## Issue 2 — SSH termination during shutdown

### What I was investigating

While practising `journalctl`, I found an SSH service log showing that a process had received a `SIGTERM` signal. I wanted to understand whether SSH had crashed unexpectedly.

### Investigation

I used service and boot filters, including:

```bash
systemctl status ssh.service --no-pager
journalctl -u ssh.service -b -1 --no-pager
journalctl -b -1 --no-pager
```

I examined the surrounding shutdown events and found journal evidence of an orderly system power-off. A `sudo` journal entry recorded `shutdown now` under the lab account.

### Conclusion

The surrounding evidence was **consistent with a deliberate system shutdown**, rather than an unexplained SSH service crash. Receiving `SIGTERM` means a process has been asked to terminate, not necessarily that anything failed.

A command being recorded under an account is not definitive proof of the particular human who typed it.

### Evidence limitations

The original timestamped journal output is not saved in the uploaded GitHub archive. I should recover and redact retained logs if they are still available, rather than inventing output.

Related notes: [Services and Journal Logs](doc/05-services-and-journal.md).

---

## Issue 3 — Network-readiness timeout

### Problem

While inspecting journal logs, I came across a failure of `systemd-networkd-wait-online.service`. The original readiness check was timing out after approximately **two minutes**, even though Wi-Fi itself was working.

### Investigation

I inspected the interfaces and found:

- **`wlo1` (Wi-Fi):** `routable` and `configured`.
- **`eno1` (Ethernet):** `no-carrier` and `configuring`. No Ethernet cable was connected.

The original generated `ExecStart` instructions required both Ethernet and Wi-Fi to reach at least `degraded` during the first readiness check:

```bash
/lib/systemd/systemd-networkd-wait-online -i eno1:degraded -i wlo1:degraded
```

The service was a `Type=oneshot` unit with sequential checks. Because disconnected Ethernet could not satisfy the first check, it could time out before reaching the later Wi-Fi/DNS check.

### Resolution performed

1. Created a backup of `/etc/netplan/00-installer-config.yaml` before editing the file.
2. Ran `sudo cmp` on the original and its `.bak` backup. The exit code was **`0`**, showing the two files matched **before the change**.
3. Edited the existing Ethernet configuration to include `optional: true`. (The example below omits other settings and any Wi-Fi credentials.)

   ```yaml
   ethernets:
     eno1:
       optional: true
   ```

4. Ran `sudo netplan generate`; its exit code was **`0`**, confirming that the generation command succeeded.
5. Ran `sudo systemctl daemon-reload` and inspected the updated unit definition using `systemctl cat` and the loaded command using `systemctl show -p ExecStart`.
6. Verified that the first loaded readiness check now required Wi-Fi, not disconnected Ethernet:

   ```bash
   /lib/systemd/systemd-networkd-wait-online -i wlo1:degraded
   ```

The updated second loaded check also explicitly targeted `wlo1` with routable-state and DNS readiness criteria:

```bash
/lib/systemd/systemd-networkd-wait-online --any --dns -o routable -i wlo1
```

**I did not run `netplan apply` or restart live networking as part of this investigation** because I was accessing the server over SSH.

### Verification performed

I manually ran the two generated readiness conditions with ten-second timeouts:

**Check 1 — Wi-Fi meets at least `degraded`:**

```bash
sudo /lib/systemd/systemd-networkd-wait-online -i wlo1:degraded --timeout=10
echo $?
```

Recorded exit status: **`0`**.

**Check 2 — Routable Wi-Fi with DNS readiness:**

```bash
sudo /lib/systemd/systemd-networkd-wait-online --any --dns -o routable -i wlo1 --timeout=10
echo $?
```

Recorded exit status: **`0`**.

These results establish that the **two direct readiness conditions passed under the network conditions at the time**.

### Status and limitation

**Likely cause identified; configuration updated; both direct readiness checks passed.** I have **not yet verified a complete boot** after the change, so I cannot claim the original startup delay has been permanently resolved.

A controlled reboot should only be carried out when I have local console access and a recovery plan in case SSH or networking does not return.

### Evidence to add if available

- Redacted journal lines showing the original timeout.
- Redacted `networkctl` output showing the two interface states.
- Before-and-after `ExecStart` output.
- Terminal output for the two validation commands and exit codes.

**Security note:** Do not upload the complete Netplan configuration or `.bak` file without removing Wi-Fi credentials and other sensitive network details.
