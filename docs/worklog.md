# Worklog

## 12.2026

- Installed Ubuntu Server 26.04.1 LTS on the Micron NVMe. Windows 11 stays on the Samsung NVMe.
- Set up Wi-Fi with Netplan and checked it still works after a reboot.
- Prepared the Inland 2 TB SSD and mounted it at /srv/homelab.
- Set up SSH key authentication and the Windows SSH agent.
- Decided to build one main hybrid cloud project instead of several separate servers.
- Created the homelab-platform repo on GitHub.
- Next: Docker Engine.
- Decided to add a Claude assistant to the repo (see decision 0004).
- Dependabot opened a pull request for claude-code-action 1.0.298. I'm leaving it open until the release is 14 days old.
- Turned off SSH password login and turned on UFW (build log 05 and 06).- 12.18.2026: GitHub blocked a push that would have exposed my real email (GH007). I switched my Git email to the GitHub noreply address and turned the email block back on.
- Set up Tailscale and limited SSH to it (decision 0005, build log 09).