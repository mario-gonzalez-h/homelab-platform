# 0002: Separate SSD for data

## Decision

- Keep persistent data on the 2 TB SSD at /srv/homelab, away from the OS drive.

## Why

- If I reinstall the OS, the data is still there.
- Easy to split into folders for databases, app data, media, and backups.

## Trade-off

- It is one disk with no redundancy. Backups to the NAS and an encrypted copy in AWS S3 are part of the design.
