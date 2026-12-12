# SSH Key Authentication

- I can now manage the server from Windows with ssh homelab-z2, without a monitor or keyboard on it.

## Steps

- Generated an Ed25519 key pair on Windows with a passphrase.
- Put the public key in ~/.ssh/authorized_keys on the server.
- Added a host alias in the Windows SSH config with IdentitiesOnly yes.
- Set the Windows OpenSSH Authentication Agent to start automatically and added my key with ssh-add so I don't retype the passphrase.

## Commands to check it

```powershell
ssh homelab-z2
ssh-add -l
```

- ssh homelab-z2 connects using the alias from my config.
- ssh-add -l lists the keys loaded in the agent.

## Still open

- Password authentication is still turned on. See [security](../security.md).
