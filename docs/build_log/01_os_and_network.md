# OS Installation and Network

- Installed Ubuntu Server 26.04.1 LTS on the Micron 1 TB NVMe.
- The Samsung NVMe with Windows 11 was not touched.
- Hostname is homelab-z2. I created my admin user and installed OpenSSH Server.
- Updated the packages and rebooted into the new kernel.

## Wi-Fi

- The server uses the Intel AX210 adapter, configured with Netplan and systemd-networkd, WPA2-Personal.
- I had the wrong interface name in the Netplan file at first, so I fixed it.
- I'm not writing the network name or password in these docs.

## Commands I used

```bash
sudo netplan generate
sudo netplan try
ping -c 3 1.1.1.1
```

- netplan generate checks the config for syntax errors.
- netplan try applies it and rolls back by itself if I don't confirm, so I can't lock myself out.
- ping confirms I can reach the internet. I ran it again after a reboot.
