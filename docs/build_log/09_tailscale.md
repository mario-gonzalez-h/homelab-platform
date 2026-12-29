# Tailscale

- I set up Tailscale so I can reach the server without opening anything on my network, and I limited SSH to it.
- Date: 12.28.2026

## What I did

- Installed Tailscale on my Windows PC and on the server, and signed both in with the same account.
- Added a second SSH alias that points at the server's Tailscale address.

## How I checked the route

```text
$ echo ${SSH_CLIENT%% *}
100.x.x.x
```

- An address starting with 100 means I came in through Tailscale.

## Firewall

- I added a rule for SSH on the tailscale0 interface, then removed the old rule that allowed SSH from anywhere.
- I rebooted the server and SSH over Tailscale still worked.

```text
$ sudo ufw allow in on tailscale0 to any port 22 proto tcp comment 'SSH over Tailscale'
$ sudo ufw delete allow 22/tcp
```

- SSH on my home network now times out, which is what I wanted.

```text
$ ssh homelab-z2
Connection timed out
```

## Notes

- If Tailscale breaks, I can use the physical console and run sudo ufw allow 22/tcp.
- I do not write my Tailscale addresses or account name in these docs.