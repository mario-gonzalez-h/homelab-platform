# Homelab Technical Specification

- Build one platform that shows system design, security, and operations skills, instead of a lot of small unrelated labs.

## Goal

- Run the same Spring Boot and Python service on a K3s cluster at home and on AWS.
- Deploy with GitHub Actions, scan images with Trivy, and define the AWS side with Terraform.
- Monitor it with Prometheus and Grafana.
- Prove it works: restore from a backup, break things on purpose, and run a load test.

## Plan

- Phase 1: Ubuntu Server install (done).
- Phase 2: Network and SSH (done).
- Phase 3: Shared storage (done).
- Phase 4: Docker Engine and Compose.
- Phase 5: Spring Boot API, Python worker, and Postgres in Compose.
- Phase 6: GitHub Actions with Trivy scanning.
- Phase 7: K3s, Helm, and TLS.
- Phase 8: Prometheus and Grafana.
- Phase 9: Terraform and AWS.
- Phase 10: Ansible to rebuild the host from scratch.
- Phase 11: Backup restore test, failure tests, and a load test.

## Budget

- I have a small budget, so I'm keeping AWS costs low.
- Anything I only need for a demo gets destroyed with terraform destroy afterward.
- I will set an AWS budget alert before building anything.
- I'm using the NAS and the 2 TB SSD for storage and backups so I'm not paying for subscriptions.

## Using GenAI

- I'm using Claude to plan the project and explain commands.
- I run every command myself and write down what I learn.
- I added Claude to the GitHub repo as an assistant I trigger with @claude. See decision 0004.

## Still to write

- Requirements: availability target, recovery time, and expected load.
- Trust boundaries: how I access the server, what is exposed, and where secrets live.
- An architecture diagram, once the design settles.
