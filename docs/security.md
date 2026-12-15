# Security Checklist

## Done

- SSH key authentication with an Ed25519 key and a passphrase.
- The private key stays on my Windows PC.
- Actions are pinned to commit SHAs. I only merge Dependabot updates after the release is at least 14 days old and I've compared the SHA to the tag.

## Open

- Disable SSH password authentication. I will test key login from a second terminal first.
- Turn on the firewall (UFW), allowing SSH first.
- Turn on automatic security updates.
- Move the server from Wi-Fi to Ethernet.

## Planned

- Remote access with Tailscale or WireGuard so no ports are open to the internet.
- Trivy image scanning in CI.
- Secrets management with SOPS or sealed secrets.
- AWS: MFA on the root account, no access keys, and a budget alert.
- AWS: GitHub OIDC role instead of stored keys.
- Branch protection on main once I'm ready for a pull request flow.