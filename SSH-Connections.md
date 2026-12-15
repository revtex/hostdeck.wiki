SSH is built into Hostdeck. It doesn't use the `ssh` program or read `~/.ssh/config` when it connects, though it can [import that file](Importing-Connections#from-your-ssh-config).

## How Hostdeck logs in

It tries these in order until one works:

1. **Your keys.** First the key set on the connection, its folder or its credential profile, then the ones in your SSH agent. If no key is set, the agent's come first, then `~/.ssh/id_ed25519`, `id_ecdsa` and `id_rsa`.
2. **The server's own questions**, such as a one-time code.
3. **Your password.** You get three tries.

To choose a key, edit the connection and pick one under **Private Key File**. The list shows the keys in `~/.ssh` and any that other connections use. **Other Key File…** picks one from anywhere else.

No key yet? [Make one](SSH-Keys#make-a-key). It's safer than a password and saves typing.

## Is it really my server?

Hostdeck checks every server against `~/.ssh/known_hosts`, the same file the `ssh` command uses. A server you already trust there is trusted here too.

If a server's key has **changed**, Hostdeck refuses to connect. That happens when a server has been reinstalled, but it can also mean someone is intercepting the connection. Find out which. If the change is expected, remove the line named in the message from `known_hosts`, then connect again.

## Jump hosts: reaching a server behind another

Some servers can only be reached through a gateway. If you would type `ssh -J gateway server`, do this:

1. Save the gateway as its own connection, and check that it works.
2. Edit the server behind it and type the gateway's name in **Jump Hosts**.
3. Connect as usual. Hostdeck goes through the gateway first.

You can also write an address, such as `sam@gateway.example.com:2222`. For several hops, put them in order with commas between them. If all the servers in a folder are behind the same gateway, set it on the folder.

Jump hosts work for SSH, files, VNC and RDP.

## Proxies

Type the proxy in the connection's or folder's **Proxy** row:

- `socks5://proxy.example.com:1080`
- `http://proxy.example.com:3128`

To use one for every SSH connection, set **Default Proxy** under Preferences → Connections. Write `none` on a connection that shouldn't use it. Proxies that need a user name and password aren't supported yet.

## When a connection drops

The tab stays open and says why. Press **Enter** in it to connect again.

To have Hostdeck do that for you, set **Reconnect When Dropped** to Yes. It tries again after five seconds.

If quiet connections keep dropping, a firewall is probably closing them. Hostdeck sends a small signal every 30 seconds to prevent that. Lower the number in **Keepalive Seconds**, or set a [keep-alive text](Automation#keep-a-quiet-session-open).

## Run a program instead of a shell

Type it in **Command**, such as `htop` or `tmux attach`.

## Use your keys or open windows from the server

Both of these are under **Forwarding (SSH)**, and both are off by default:

- **Forward Agent** lets you log in from this server to another with the keys on your computer. It needs an SSH agent running here.
- **Forward X11** opens graphical programs from the server on your screen. The server needs `xauth` installed.

> [!WARNING]
> Switch these on only for servers you trust. While you're connected, an administrator there can use your keys or see your screen.
