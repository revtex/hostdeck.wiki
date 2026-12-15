Hostdeck saves a password only when you ask it to. Passwords are never written in your connection files.

## Save a password

When Hostdeck asks for a password or a key's passphrase, switch on **Save in Keyring** before you continue. It's saved once the login has worked, so a typing mistake isn't kept.

To remove it later, right-click the connection and choose **Forget Saved Passwords**.

## Keyring or vault?

You choose where passwords are kept, under **Preferences → Connections → Passwords**.

| | Desktop keyring | Hostdeck's vault |
| --- | --- | --- |
| Where | GNOME Keyring, KWallet or KeePassXC | one encrypted file |
| Unlocked by | usually, logging in to your computer | a master password, the first time one is needed |
| Choose it if | you want it to just work | you have no keyring, or want passwords in a file you can back up |

Switching moves your saved passwords across.

> [!IMPORTANT]
> Nobody can recover a forgotten master password. If you lose it, the passwords in the vault are gone.

The vault is `~/.config/hostdeck/vault.age`. It's encrypted with [age](https://age-encryption.org), so `age -d` can open it without Hostdeck. You can change the master password or lock the vault on the same page.

## One login for many servers

If many servers share a user name and a key or password, save them as a **credential profile**:

1. Open **Preferences → Connections** and press **+** beside Credential Profiles.
2. Give the profile a name, such as `ops`, and fill in the user name, key file or password.
3. Edit a connection or a folder, and pick the profile under **Login**.

When the password changes, change it once in the profile.

If a connection or folder has its own user or key file, that comes before the profile's.

## Be asked every time

For a login that changes or shouldn't be saved, type `<ASK:User name?>` in a row such as **User**. Hostdeck asks when you connect. There's more about this under [Variables](Automation#variables).
