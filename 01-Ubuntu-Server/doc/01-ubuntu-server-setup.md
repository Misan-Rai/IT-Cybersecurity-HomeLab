# Ubuntu Server — Installation and Network Setup

## Why I built this

I decided to repurpose my old HP Pavilion laptop into a home server rather than buying additional hardware. The idea was to use it as a learning environment where I could practise Linux administration, networking, troubleshooting and cybersecurity.

## Hardware and environment

- **Laptop:** HP Pavilion 14-ce3606sa
- **RAM:** 8 GB
- **Storage:** 512 GB SSD
- **Operating system:** Ubuntu Server
- **Home router:** Virgin Media Hub 5
- **Network connection:** Wi-Fi

## Installing Ubuntu Server

I downloaded Ubuntu Server and used **Rufus** to create a bootable USB drive. I booted the laptop from the USB using the HP boot menu (**Esc**, then **F9**) and chose the standard Ubuntu Server installation.

### The first installation attempt

While I was setting up Wi-Fi in the installer, the installer crashed and displayed an error report. The machine then became stuck while rebooting, so I had to shut it down manually. On my next attempt, I skipped Wi-Fi configuration in the installer and managed to get past the point where it had previously crashed.

I later completed the installation and configured Wi-Fi from Ubuntu itself. **The installation succeeded, but the original cause of the installer crash was not established.** I kept this as a separate [troubleshooting record](../troubleshooting.md#issue-1--installer-crash-during-setup).

### Storage decisions

I planned to use the full 512 GB SSD and selected LVM (Logical Volume Manager) during the installation flow. I learned that LVM can make some storage-management tasks more flexible. My original notes don't confirm the final on-disk LVM layout, so I am not presenting that setting as independently verified.

### First boot

After removing the installation USB and restarting, the laptop booted successfully into Ubuntu. I logged into the terminal and ran:

```bash
hostnamectl
```

This showed the system hostname, operating system, kernel and architecture.

I had selected **OpenSSH Server** during installation so that I could eventually administer the laptop remotely from Windows. I completed that connection after setting up Wi-Fi.

## Configuring Wi-Fi with Netplan

One of the first challenges was getting the server connected to my home network. I didn't have an Ethernet connection available, so I needed to configure Wi-Fi manually.

I edited the Netplan configuration file at:

```text
/etc/netplan/00-installer-config.yaml
```

Initially I received a YAML indentation error around the `access-points` section. I corrected the indentation, then used:

```bash
sudo netplan generate
sudo netplan try
ip -br addr
```

After confirming the network settings, my Wi-Fi interface **`wlo1`** was UP and had received a local IP address.

## Testing connectivity

I tested connectivity to an external IP address:

```bash
ping -c 4 1.1.1.1
```

**Recorded result:** Four packets received with 0% packet loss.

I separately checked name resolution:

```bash
getent ahostsv4 ubuntu.com
```

**Recorded result:** The domain resolved to IPv4 addresses successfully.

The distinction mattered: successful IP connectivity does not automatically guarantee working DNS resolution.

## What I learned

- Creating a bootable USB and selecting the correct boot device.
- Troubleshooting a failed installation without assuming its underlying cause.
- Editing and validating YAML-based Netplan configuration.
- Finding network interface names and assigned IP addresses.
- Distinguishing IP connectivity tests from DNS resolution tests.
- Why networking needs to be working before relying on remote administration.

## Related documentation

- [Setting up SSH remote access](02-ssh-remote-access.md)
- [Later network-readiness investigation](../troubleshooting.md#issue-3--network-readiness-timeout)
- [Linux command cheat sheet](linux-command-cheatsheet.md)

**Note:** This file records the initial Wi-Fi setup. The later `systemd-networkd-wait-online` issue was a separate investigation; its configuration change has passed direct readiness checks but still requires a controlled boot test.
