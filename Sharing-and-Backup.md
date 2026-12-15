Connections are small text files, one for each connection, in folders that match your sidebar. Passwords are never in them. That makes them easy to back up and share.

## Share connections with your team

Use a folder that everyone can reach: a git repository, or one synced by Nextcloud, Syncthing or similar.

1. Open **Preferences → Connections** and press **+** beside **Shared Folders**.
2. Choose the folder.

It appears at the top of your sidebar. Add and edit connections in it as usual; they're saved in the shared folder. With git, you commit and push yourself.

When others have changed something, get their changes (with git, `git pull`) and choose **Reload Connections** in the main menu.

Everyone logs in as themselves, if you leave **User** and the key out of the shared connections. Hostdeck then uses each person's own name and keys.

**Stop Sharing…** in the folder's menu takes it out of your sidebar. The files stay where they are.

## Send someone a folder

Right-click the folder, choose **Export…** and pick where to put it. The other person adds it under **Shared Folders**, or copies it into `~/.config/hostdeck/connections`.

Look through it before you send it. There are no passwords in it, but there are addresses, user names and any variables or macros' names you've used.

## Back up, or move to another computer

Copy this folder:

```
~/.config/hostdeck
```

On the new computer, install Hostdeck, close it, and put the folder in the same place.

Two things aren't in it:

- **Your SSH keys**, which are in `~/.ssh`. Copy them yourself, and keep them private.
- **Saved passwords**, if they're in your desktop's keyring. Hostdeck asks for them again on the new computer. If you use the vault, they're in the folder, and your master password opens them.

## Where everything is

| What | Where |
| --- | --- |
| Connections | `~/.config/hostdeck/connections/` |
| Preferences | `~/.config/hostdeck/settings.toml` |
| Credential profiles, without passwords | `~/.config/hostdeck/credentials.toml` |
| Macros, clusters and templates | `macros.toml`, `clusters.toml` and `templates.toml` in the same folder |
| The vault, if you use it | `~/.config/hostdeck/vault.age` |
| Trusted RDP certificates | `~/.config/hostdeck/known_rdp_hosts` |
| Trusted SSH servers | `~/.ssh/known_hosts` |
| Session logs | `~/.local/share/hostdeck/logs/` |

You can edit the files in a text editor. Choose **Reload Connections** in the main menu afterwards.
