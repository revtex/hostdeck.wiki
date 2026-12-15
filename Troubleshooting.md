Find the message you see, or the thing that isn't working.

## Connecting with SSH

### "No login method worked"

The server turned down everything Hostdeck tried. Check these in order:

1. **The user name.** If **User** is empty, Hostdeck uses your name on this computer, which is often wrong for a server.
2. **The key.** Is the right one chosen under **Private Key File**? Is its public key on the server? [Copy it there](SSH-Keys#put-it-on-a-server) if you can log in another way.
3. **The server's rules.** Many servers don't accept passwords at all, or don't let `root` log in.

To compare, run `ssh -v user@server` in a local terminal and see if that gets in.

### "The host key for … has changed"

The server isn't the one Hostdeck remembers. If you know it was reinstalled, remove the line the message names from `~/.ssh/known_hosts` and connect again. If you don't know why it changed, ask whoever runs the server before you go on. [More about this](SSH-Connections#is-it-really-my-server).

### "Nothing is accepting connections on that port"

The computer answered, but no SSH server is listening there. Check the **Port**, and that SSH is running on the server.

### "The server didn't answer in time" or "can't be reached from this network"

Check the address first. Then ask yourself: do you need a VPN, or a [jump host](SSH-Connections#jump-hosts-reaching-a-server-behind-another)? A firewall may also be in the way.

### The connection keeps dropping

Set **Reconnect When Dropped** to Yes, and see [When a connection drops](SSH-Connections#when-a-connection-drops).

### The server sent "a host certificate, which Hostdeck can't check yet"

Some companies sign their servers' keys with a certificate. Hostdeck doesn't support that yet.

## Passwords

### It keeps asking for my password

- Was **Save in Keyring** switched on when you typed it?
- Does your desktop have a keyring? Small window managers often don't. Install GNOME Keyring or KeePassXC, or use [Hostdeck's vault](Passwords-and-Logins#keyring-or-vault).
- An [SSH key](SSH-Keys) avoids the question altogether.

### It uses an old password

Right-click the connection and choose **Forget Saved Passwords**. If the password comes from a credential profile, change it there.

### I forgot the vault's master password

It can't be recovered. Close Hostdeck, rename `~/.config/hostdeck/vault.age`, and save your passwords again as you connect.

## Files

### The page says "Nothing to Browse"

Go to a tab with a connected SSH session. Local terminals, remote desktops and the other types have no files to show.

### "Can't browse files"

The server has SFTP switched off, which is common on routers and very small systems. The terminal still works.

### A file I edited didn't change on the server

Look for a message at the bottom of the window. You may not have permission to write there: see [Files that need root](Files#files-that-need-root). Also check that the connection was still open when you saved.

## Remote desktops

### "The server didn't accept the login"

For Windows, try the user name as `DOMAIN\user`, or `PCNAME\user` for an account on the PC itself. A PIN doesn't work over RDP. Use the account's password.

### The tab is black, or looks wrong

Press **Connect Again**. If that doesn't help, try [FreeRDP's own window](Remote-Desktops#if-a-windows-pc-doesnt-work-well-in-the-tab).

### There's no sound

Sound isn't supported yet.

## Serial ports

### "You may not use this device"

Your user isn't in the right group. [Here's how to fix it](Other-Connection-Types#serial).

### I see nothing, or garbage

Garbage means the **Speed** is wrong. If you see nothing at all, press Enter, then check the cable and the port.

## Hostdeck itself

### It isn't in my menu

Log out and back in. If you unpacked the `.tar.gz`, make sure `~/.local/bin` is in your `PATH`.

### "File(s) couldn't be read and were skipped"

One of your connection files has a mistake in it, probably from editing it by hand. Start `hostdeck` in a terminal to see which file, and what's wrong.

### A change made in a file doesn't show

Choose **Reload Connections** in the main menu.

## Still stuck?

[Open an issue](https://github.com/revtex/hostdeck/issues). Please include:

- what you did, and what happened instead
- the exact message
- your distribution, and what `hostdeck version` prints

Leave out real host names, user names and passwords.
