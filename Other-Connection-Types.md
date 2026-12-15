To add any of these, press **+**, choose **New Connection…** and set **Protocol**. They all sit in the same list as your SSH servers.

## Mosh

Mosh is like SSH for bad connections. It keeps working when your Wi-Fi drops or you change networks.

It needs the `mosh` package on your computer **and** on the server. Fill in the connection as you would for SSH. The server's firewall must let UDP ports 60000 to 61000 through. Mosh doesn't work with jump hosts or proxies.

## Serial

For switches, routers and boards you reach with a console cable.

1. Plug in the cable.
2. Press the button beside **Host** to see the ports found, and pick yours. It's often `/dev/ttyUSB0`.
3. Set the **Speed** to what the device expects. Network gear is often 9600; Hostdeck uses 115200 if you leave it empty.

Leave **Line Format** (8N1) and **Flow Control** alone unless the device's manual says otherwise.

**"You may not use this device"** means your user isn't allowed to use serial ports. Add yourself to the right group, then log out and back in:

```sh
sudo usermod -aG dialout $USER   # Debian, Ubuntu, Fedora
sudo usermod -aG uucp $USER      # Arch
```

## Docker

Opens a terminal inside a running container. You need `docker` on your computer, and permission to use it. Type the container's name or id in **Container**.

Hostdeck starts `bash` if the container has it, otherwise `sh`. To run something else, type it in **Command**.

## Kubernetes

Opens a terminal inside a pod. You need `kubectl`, set up so that `kubectl get pods` works in a terminal. Type the pod's name in **Pod**. If you need them, fill in the **Namespace**, **Context** and **Container in the Pod**.

## Telnet

For old equipment that has nothing better. Telnet sends everything unencrypted, your password included, so use SSH if the device offers it.

## FTP

An FTP connection opens in the [Files](Files) page and has no terminal. Hostdeck encrypts it with TLS unless you choose otherwise under **Encryption**:

- **Explicit TLS** is the usual choice, and the one you get if you change nothing.
- **Implicit TLS** is for servers that need it, often on port 990.
- **None** sends your password unencrypted.

The server's certificate has to be one your computer trusts.

## Local shell

A terminal on your own computer. Give it a **Command** to make a shortcut for a program you run often, and a **Start Folder** to open it in the right place.
