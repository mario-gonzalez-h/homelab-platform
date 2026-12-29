# 0005: Tailscale for remote access

## Date

- 12.28.2026

## Decision

- Use Tailscale to reach the server, and only allow SSH on the Tailscale interface.
- Nothing is open for SSH on my home network or the internet.

## Why

- No router changes and no port forwarding.
- Traffic is encrypted, and each device has to sign in with my account.
- It is free for personal use and quick to set up.

## Alternatives I considered

- Plain WireGuard: more control and no third party, but I would need an open port on my router and I would manage the keys myself.
- Keep SSH open on my home network: simpler, but any device on my Wi-Fi could reach it.
- Port forwarding SSH to the internet: too risky.

## Choices I made

- I signed in with a personal account, and I turned on two factor login for it.
- I turned off key expiry for the server so it does not drop off the network.
- I did not turn on Tailscale SSH. I still use OpenSSH with my own key.

## Risks I'm accepting

- If Tailscale is down or my account is locked, I can only use the physical console.
- Whoever controls my Tailscale login controls my network, so that account needs two factor login.
- Every device on my network can reach every port on the server. That is fine while it is only my PC. I will add access rules if I add more devices.

## Review

- Revisit when I add other devices or when Docker services start listening on ports.