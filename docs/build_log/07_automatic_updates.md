# Automatic Updates

- I checked that security updates install by themselves, and I turned on an automatic reboot for kernel updates.
- Date: 12.17.2026

## What I found

- unattended upgrades was already enabled and checks daily.

```text
$ systemctl is-enabled unattended-upgrades
enabled

$ cat /etc/apt/apt.conf.d/20auto-upgrades
APT::Periodic::Update-Package-Lists "1";
APT::Periodic::Unattended-Upgrade "1";
```

- Automatic reboot was off. The lines in 50unattended-upgrades are commented out.
- The server time zone is UTC.
- A test run found nothing waiting, but apt list --upgradable showed 13 regular updates. Automatic updates only install security fixes, so I install those by hand.

## What I changed

- I added a separate file so the change survives package upgrades. Kernel updates only take effect after a reboot, so I let the server reboot at 09:00 UTC (3 AM in Texas) when an update needs one.

```text
$ printf 'Unattended-Upgrade::Automatic-Reboot "true";\nUnattended-Upgrade::Automatic-Reboot-Time "09:00";\n' | sudo tee /etc/apt/apt.conf.d/52unattended-upgrades-local
```

## How I checked it

```text
$ apt-config dump | grep 'Unattended-Upgrade::Automatic-Reboot'
Unattended-Upgrade::Automatic-Reboot "true";
Unattended-Upgrade::Automatic-Reboot-Time "09:00";
```

- The update job runs around 06:31 UTC every day, so it finishes before the 09:00 reboot.

## Notes

- The server only reboots when an update needs it.
- I need to give Docker containers a restart policy so they come back after a reboot.
- I will run sudo apt update and sudo apt upgrade by hand once a month.
- The log is in /var/log/unattended-upgrades/.