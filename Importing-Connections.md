Hostdeck can read connections from other programs, so you don't have to type them again. Your original files aren't changed.

**Saved passwords are never imported.** Hostdeck asks for each one the first time you connect, and can save it then.

## From your SSH config

Press **+** and choose **Import SSH Config**. The hosts in `~/.ssh/config` appear in a folder called **SSH config**.

- Names with `*`, `?` or `!` in them are left out, because they're patterns and not servers.
- The address, user, port, key file and jump host are read. `Include` and `Match` aren't.
- You can run it again later. It only adds hosts that aren't in the folder yet.

## From another program

Press **+** and choose **Import Connections…**, then pick the file. You can pick several at once.

| Program | Which file to pick |
| --- | --- |
| **PuTTY** on Linux | the files in `~/.putty/sessions` |
| **PuTTY** on Windows | a `.reg` file (see below) |
| **MobaXterm** | an exported `.mxtsessions` file, or `MobaXterm.ini` |
| **Remmina** | the `.remmina` files in `~/.local/share/remmina` |
| **Ásbrú** | `~/.config/asbru/asbru.yml`, or an export |

Folders with a dot in front are hidden. Press Ctrl+H in the file window to show them.

Each program's connections go into a new folder, with their own folders inside. At the end you see what was imported and what was left out.

### Getting PuTTY's sessions out of Windows

On the Windows computer, open a command prompt and run:

```bat
reg export HKCU\Software\SimonTatham\PuTTY\Sessions putty.reg
```

Copy `putty.reg` to your Linux computer and import it.

## If connections need a key that isn't here

Sessions from Windows often point at something like `C:\keys\web.ppk`. Copy the key file to this computer, then open **SSH Keys** in the main menu. Missing keys are listed there, and you can point all their connections at the right file in one go. See [PuTTY keys](SSH-Keys#putty-keys).
