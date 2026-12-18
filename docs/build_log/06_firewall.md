# Firewall

- I turned on UFW and blocked all incoming traffic except SSH.
- Date: 12.17.2026

## What I did

- I allowed SSH before enabling the firewall so I would not cut my own connection.

```text
$ sudo ufw default deny incoming
$ sudo ufw default allow outgoing
$ sudo ufw allow 22/tcp comment 'SSH'
$ sudo ufw enable
```

## How I checked it

```text
$ sudo ufw status verbose
Status: active
Default: deny (incoming), allow (outgoing), disabled (routed)

To                         Action      From
22/tcp                     ALLOW IN    Anywhere                   # SSH
22/tcp (v6)                ALLOW IN    Anywhere (v6)              # SSH
```

- [A new terminal still connected over SSH.]

## Notes

- Docker can bypass UFW for ports it publishes, so I need to check that when I install Docker.
- Later I want SSH limited to the VPN only.