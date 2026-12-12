# Homelab Platform

- A hybrid cloud and DevSecOps project.
- A Spring Boot and Python service that runs on a K3s cluster on my own hardware and on AWS.
- I'm writing down every step and every decision as I go.

## Where I am

- Done: Ubuntu Server install, network, shared storage, SSH key access.
- Next: Docker Engine and Docker Compose.
- Planned: the app, CI/CD with GitHub Actions, K3s, monitoring, Terraform and AWS, Ansible, backup and failure tests.

## Hardware

- HP Z2 Tower G5, Intel Xeon W-1250P, 64 GB ECC RAM, NVIDIA T1000.
- Ubuntu Server 26.04.1 LTS on a 1 TB NVMe (hostname homelab-z2).
- Windows 11 kept on a separate 512 GB NVMe.
- 2 TB SATA SSD for persistent data, mounted at /srv/homelab.

## Docs

- [Technical specification](docs/technical_specification.md)
- [Security checklist](docs/security.md)
- [Worklog](docs/worklog.md)
- [Build log](docs/build_log/)
- [Decisions](docs/decisions/)
