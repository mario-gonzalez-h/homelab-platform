# SSH Hardening

- I turned off SSH password login and root login on homelab-z2 so only my key can get in.
- Date: 12.17.2026

## What I found

- Password login was on. The setting came from the cloud init file, not the main config.

```text
$ sudo sshd -T | grep -Ei 'passwordauthentication|permitrootlogin'
permitrootlogin prohibit-password
passwordauthentication yes

$ sudo cat /etc/ssh/sshd_config.d/50-cloud-init.conf
PasswordAuthentication yes
```

- SSH uses the first value it reads, and it reads the files in sshd_config.d in alphabetical order.

## What I changed

- I added a new file named 01-hardening.conf so it is read first. I left the cloud init file alone because it can be regenerated.

```text
PasswordAuthentication no
PermitRootLogin no
```

- I checked the config with sshd -t, then reloaded SSH.

## How I checked it

```text
$ sudo sshd -T | grep -Ei 'passwordauthentication|permitrootlogin'
permitrootlogin no
passwordauthentication no
```

- A password only login from Windows was refused.

```text
mario@<server-ip>: Permission denied (publickey).
```

- [Key login from a second terminal still works.]

## Notes

- If SSH breaks, I can use the physical console and delete 01-hardening.conf.
- My private key only exists on my Windows PC. [Where I backed it up, no path.]