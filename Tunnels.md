A tunnel carries a port through an SSH connection. It's how you reach something only the server can see, such as a database or an internal web page. It does what `ssh -L`, `-R` and `-D` do, but you set it up once and switch it on when you need it.

Open **Tunnels** from the main menu.

<p align="center"><img src="https://raw.githubusercontent.com/wiki/revtex/hostdeck/images/tunnels.png" width="520" alt="Two saved tunnels, each with a switch"></p>

## Example: reach a database on a server

Say PostgreSQL runs on `db-01`, and only accepts connections from that server itself.

<img src="https://raw.githubusercontent.com/wiki/revtex/hostdeck/images/new-tunnel.png" align="right" width="390" alt="The New Tunnel window">

1. Save `db-01` as an SSH connection, if you haven't yet.
2. Open **Tunnels** and press **+**.
3. Set **Over the Connection** to `db-01`.
4. Leave **Kind** on **Local port to remote host**.
5. Type `5432` in **Listen On**. This is the port on your computer.
6. Type `localhost:5432` in **Leads To**. This is where the server should send it, so `localhost` means `db-01` itself.
7. Press **Save**, then switch the tunnel on.

Now point your database program at `localhost`, port `5432`, on your own computer.

<br clear="all">

## Which kind do I need?

| I want to… | Kind | Listen On | Leads To |
| --- | --- | --- | --- |
| reach a service the server can see | Local port to remote host | a free port here | where the service is, seen from the server |
| let the server reach something on my computer | Remote port to local host | a free port on the server | where it is, seen from your computer |
| browse the web as if I were on the server | SOCKS proxy | a free port here, such as `1080` | (not needed) |

For a SOCKS proxy, set your browser's SOCKS5 proxy to `localhost` and the port you chose.

## Good to know

- Each tunnel has its own connection, so it keeps running when you close your terminals. It stops when you switch it off or quit Hostdeck.
- If one stops by itself, the list says why.
- Only your own computer can use a local tunnel. To let others on your network use it, type `0.0.0.0:5432` in **Listen On**. Think first about who could connect.
- Ports below 1024 need root, so choose a higher one.
