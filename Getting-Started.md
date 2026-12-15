This page takes you from an empty window to a working SSH connection. You need the address of a server and a way to log in to it, either a password or an SSH key.

## The window

<p align="center"><img src="https://raw.githubusercontent.com/wiki/revtex/hostdeck/images/window.png" width="720" alt="The Hostdeck window with a list of connections on the left and no tab open"></p>

- **The sidebar** on the left lists your saved connections. The buttons at the bottom switch between **Connections** and **Files**.
- **The + button** above the sidebar adds connections and folders.
- **The box at the top** connects to an address straight away, without saving it.
- **The ☰ button** at the top right is the main menu, with tunnels, SSH keys, preferences and the rest.

Connections open as tabs in the big area.

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/revtex/hostdeck/images/add-menu.png" width="330" valign="top" alt="The + menu: new connection, new from template, new folder and two kinds of import">
  <img src="https://raw.githubusercontent.com/wiki/revtex/hostdeck/images/main-menu.png" width="230" valign="top" alt="The main menu">
</p>

## Save your first connection

<img src="https://raw.githubusercontent.com/wiki/revtex/hostdeck/images/edit-connection.png" align="right" width="360" alt="The connection window with name, protocol, folder, host, port and login">

1. Press **+** and choose **New Connection…** (or press Ctrl+Shift+N).
2. Type a **Name**. Anything you'll recognise is fine.
3. Set **Protocol** to **SSH**. It starts as Local shell, so the Host row only appears once you've changed it.
4. Type the server's address in **Host**, such as `web-01.example.com` or `192.168.1.20`.
5. Type your user name on the server in **User**.
6. Press **Save**.

You can leave every other row as it is. The port is already filled in.

<br clear="all">

## Connect

Double-click the connection in the sidebar.

<img src="https://raw.githubusercontent.com/wiki/revtex/hostdeck/images/trust-host.png" align="right" width="260" alt="The question Trust This Host, showing the server's fingerprint">

**The first time, Hostdeck asks if you trust the server.** It shows the server's fingerprint, a short code that identifies it. If someone gave you the fingerprint, compare the two. Then choose:

- **Trust and Connect** to remember the server and not be asked again
- **Connect Once** to connect this time only

**Then you log in.** Hostdeck tries your SSH keys first. If none of them works and the server accepts passwords, it asks for your password. Switch on **Save in Keyring** there if you don't want to type it every time.

You should now see the server's prompt in a tab. Type `exit` or press Ctrl+Shift+W when you're done.

<br clear="all">

## Connect without saving

For a server you only need once, press Ctrl+Shift+L, type its address in the box at the top, and press Enter.

| Type this | To open |
| --- | --- |
| `sam@example.com` | SSH |
| `sam@example.com:2222` | SSH on another port |
| `rdp://office-pc` | a Windows desktop |
| `vnc://192.168.1.30` | a VNC desktop |
| `telnet://switch` | Telnet |
| `mosh://sam@example.com` | Mosh |
| `ftp://files.example.com` | FTP, in the Files page |
| `serial:/dev/ttyUSB0` | a serial port |
| `docker:my-container` | a Docker container |
| `k8s:my-pod` | a Kubernetes pod |
| `local` | a terminal on this computer |

An IPv6 address goes in square brackets: `[fe80::1]:22`.

## Where to go next

- [Sort your servers into folders](Organising-Connections), so they can share a user name and key
- [Make an SSH key](SSH-Keys) and stop typing your password
- [Copy files](Files) to and from the server you just opened
