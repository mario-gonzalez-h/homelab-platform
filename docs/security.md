# Security Checklist

## Done

- SSH key login with an Ed25519 key and a passphrase. The private key only lives on my Windows PC.
- SSH password login and root login are off.
- UFW is on, with incoming blocked and only SSH allowed in.
- Actions are pinned to commit SHAs.
- The Claude assistant only starts for my comments, is read only, and its API key is a repo secret.
- Turn on automatic security updates.
- Git uses my GitHub noreply email, and GitHub blocks pushes that would expose my real one. My first eight commits were made before this and still show my real address.


## Open

- Move the server from Wi-Fi to Ethernet.
- Back up my SSH private key.
- Branch protection on main. First block force pushes and deletion, then require pull requests before Claude is allowed to write code.
- Run apt update and apt upgrade by hand once a month for the regular updates.

## Dependabot policy

- I only merge an action update after the release is 14 days old, and I check the SHA against the tag first.

## Planned

- Remote access with Tailscale or WireGuard so no ports are open to the internet.
- Limit SSH to the VPN once it is set up.
- Trivy image scanning in CI.
- Secrets management with SOPS or sealed secrets.
- AWS: MFA on the root account, no access keys, and a budget alert.
- AWS: GitHub OIDC role instead of stored keys.