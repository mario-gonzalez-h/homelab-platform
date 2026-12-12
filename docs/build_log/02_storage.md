# Shared Storage

- The Inland 2 TB SATA SSD is for persistent data: databases, app data, media, and backups.

## Steps

- Repartitioned the disk with GPT.
- Formatted it as ext4 with the label HOMELAB.
- Created /srv/homelab and added an entry to /etc/fstab using the disk's UUID.
- Gave my user ownership of the mount.

## Commands to check it

```bash
lsblk -f
findmnt /srv/homelab
sudo mount -a
```

- lsblk -f shows the disks, their filesystems, and labels.
- findmnt confirms what is mounted at /srv/homelab.
- mount -a mounts everything in fstab, so a typo shows up now and not at the next boot.

## Notes

- I used the UUID in fstab because device names like sda can change.
- This is one disk with no redundancy, so backups matter. See [0002](../decisions/0002_storage_layout.md).
