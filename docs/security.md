# Security Checklist

## Done

- SSH key login with an Ed25519 key and a passphrase. The private key is on my Windows PC, with a backup in my password manager.
- SSH password login and root login are off.
- Remote access is through Tailscale, and SSH is only allowed on the Tailscale interface. UFW blocks other incoming traffic, except ports published by Docker (see Open).
- Automatic security updates are on, with an automatic reboot at 09:00 UTC when needed.
- Git uses my GitHub noreply email, and GitHub blocks pushes that would expose my real one. My first eight commits were made before this and still show my real address.
- Actions are pinned to commit SHAs.
- The Claude assistant only starts for my comments, is read only, and its API key is a repo secret. I keep a small prepaid balance with auto reload off, so the balance is the most it can spend.
- Branch protection on main blocks deletion and force pushes.
- My Tailscale login uses two factor authentication.

## Open

- Docker ports bypass UFW. I need to bind container ports to localhost or the Tailscale address, and check from another device that nothing is reachable by accident.
- Move the server from Wi-Fi to Ethernet.
- Run apt update and apt upgrade by hand once a month for the regular updates.
- Require pull requests on main before Claude is allowed to write code.

## Dependabot policy

- Dependabot checks every week. I only merge an action update after the release is 14 days old, and I check the SHA against the tag first.

## Planned

- Trivy image scanning in CI.
- Secrets management with SOPS or sealed secrets.
- AWS: MFA on the root account, no access keys, and a budget alert.
- AWS: GitHub OIDC role instead of stored keys.