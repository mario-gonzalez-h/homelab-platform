# Worklog

## 12.2026

- Installed Ubuntu Server 26.04.1 LTS on the Micron NVMe. Windows 11 stays on the Samsung NVMe.
- Set up Wi-Fi with Netplan and checked it still works after a reboot.
- Prepared the Inland 2 TB SSD and mounted it at /srv/homelab.
- Set up SSH key authentication and the Windows SSH agent.
- Decided to build one main hybrid cloud project instead of several separate servers.
- Created the homelab-platform repo on GitHub.
- 12.14.2026: Decided to add a Claude assistant to the repo, then added the read only workflow (decision 0004).
- 12.15.2026: Ran the first test comment. Claude answered and changed nothing.
- 12.17.2026: Turned off SSH password login, turned on UFW, and checked automatic updates (build log 05, 06, and 07).
- 12.18.2026: GitHub blocked a push that would have exposed my real email (GH007). I switched my Git email to the GitHub noreply address and turned the email block back on.
- 12.18.2026: Backed up my SSH key in my password manager (build log 08).
- 12.28.2026: Set up Tailscale and limited SSH to it (decision 0005, build log 09).
- 12.30.2026: Merged the Dependabot update for claude-code-action 1.0.298 and tested the assistant again.
- 12.30.2026: Added the protect_main ruleset to block deletion and force pushes on main.
- 12.30.2026: Installed Docker Engine and ran hello-world.
- Next: run Docker without sudo, cap log size, and test the firewall bypass.