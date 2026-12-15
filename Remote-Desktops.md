Hostdeck opens Windows desktops with RDP, and Linux or other desktops with VNC. Both appear in a tab, next to your terminals.

<p align="center"><img src="https://raw.githubusercontent.com/wiki/revtex/hostdeck/images/desktop.png" width="720" alt="A remote Linux desktop open in a tab"></p>

## Connect to a Windows PC

First, on the Windows PC, switch on **Settings → System → Remote Desktop**. Windows Home doesn't have this setting.

1. Press **+**, choose **New Connection…** and set **Protocol** to **RDP**.
2. Type the PC's name or address in **Host**.
3. Type your Windows user name in **User**. For a work account, write `DOMAIN\user`.
4. Save, and double-click it.

The first time, Hostdeck shows the PC's certificate fingerprint and asks if you trust it. That's normal, as most PCs make their own certificate. If the certificate later changes, Hostdeck refuses to connect and tells you which line to remove if you expected it.

The desktop takes the size of the tab when you connect. If you resize the window afterwards, the picture is scaled. Disconnect and connect again for a new size.

Linux computers running `xrdp` work the same way.

## Connect to a VNC desktop

1. Press **+**, choose **New Connection…** and set **Protocol** to **VNC**.
2. Type the computer's address in **Host**.
3. Type the **Port**. Display numbers work too: `1` means port 5901.
4. Save, and double-click it.

> [!WARNING]
> VNC isn't encrypted. On a network you don't trust, send it through SSH: type an SSH connection's name in **Jump Hosts**. The computer itself will do, if it runs an SSH server. Then set **Host** to `localhost`.

## In the tab

The two buttons above the picture are:

- **Scale to the Window** fits the whole desktop in the tab. Switch it off to see it at full size.
- **Send Ctrl+Alt+Delete**, because pressing those keys yourself reaches your own computer.

Text you copy on one side can be pasted on the other. With VNC, only plain English letters, digits and symbols come through for now; accents and emoji don't.

F6 and F9 go to the remote desktop while you're in it. Use Ctrl+F6 and Ctrl+F9 for Hostdeck's own shortcuts.

To watch without touching anything, set **View Only** in the connection.

## Wake a sleeping computer

Fill in the computer's **MAC Address** under **Wake-on-LAN** in the connection. Hostdeck then wakes it before connecting, and waits up to a minute for it to answer. Wake-on-LAN has to be switched on in that computer's own settings too.

## If a Windows PC doesn't work well in the tab

Install FreeRDP 3 (the `freerdp` package on Arch, `freerdp3-x11` on Debian and Ubuntu) and set **Open in FreeRDP's Own Window** to Yes in the connection. Hostdeck still looks after the connection, but the desktop opens in a separate window that you can resize freely.

## Not supported yet

RDP has no sound, printers, shared drives or smart cards. Connections through a Remote Desktop Gateway don't work either.
