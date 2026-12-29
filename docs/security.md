# Security Checklist

## Done

- SSH key login with an Ed25519 key and a passphrase. The private key only lives on my Windows PC, and I have a backup in my password manager.
- SSH password login and root login are off.
- Remote access is through Tailscale, and SSH is only allowed on the Tailscale interface. UFW blocks everything else coming in.
- Automatic security updates are on, with an automatic reboot at 09:00 UTC when needed.
- Git uses my GitHub noreply email, and GitHub blocks pushes that would expose my real one. My first eight commits were made before this and still show my real address.
- Actions are pinned to commit SHAs.
- The Claude assistant only starts for my comments, is read only, and its API key is a repo secret.

## Open

- Move the server from Wi-Fi to Ethernet.
- Run apt update and apt upgrade by hand once a month for the regular updates.
- Branch protection on main. First block force pushes and deletion, then require pull requests before Claude is allowed to write code.

## Dependabot policy

- I only merge an action update after the release is 14 days old, and I check the SHA against the tag first.

## Planned

- Trivy image scanning in CI.
- Secrets management with SOPS or sealed secrets.
- AWS: MFA on the root account, no access keys, and a budget alert.
- AWS: GitHub OIDC role instead of stored keys.