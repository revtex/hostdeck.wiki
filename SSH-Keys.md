An SSH key lets you log in without a password. It comes in two parts: a **private key** that stays on your computer, and a **public key** that you put on servers.

Open **SSH Keys** from the main menu to see and manage yours.

<p align="center"><img src="https://raw.githubusercontent.com/wiki/revtex/hostdeck/images/keys.png" width="720" alt="The SSH Keys window, showing one key and the connections that use it"></p>

## Make a key

1. Press **Generate…**.
2. Leave **Type** on Ed25519, unless your server is too old for it. Then choose RSA.
3. Type a passphrase, twice. It protects the key if someone copies the file. You can leave it empty, but Hostdeck will remind you about it.
4. Press **Generate**.

The key is saved in `~/.ssh`. An existing key is never replaced.

## Put it on a server

You need a saved SSH connection to the server that already works, for example with a password.

1. Choose the key in the list.
2. Press **Copy to Server…** and pick the connection.
3. Type your password, if Hostdeck asks for it.

That was the last time you need it. If the key isn't one of the default names (`id_ed25519`, `id_ecdsa` or `id_rsa`), also edit the connection and choose it under **Private Key File**.

Some servers only take keys through a web page, such as GitHub or your hosting provider. Use **Copy Public Key** in the key's menu and paste it there.

## Check your keys

**Needs Attention** shows keys worth a look:

| What it says | What to do |
| --- | --- |
| No passphrase | Press **Set Passphrase…**. The key stays the same, so servers need no change. |
| RSA is too short to be safe, or OpenSSH no longer accepts DSA keys | Make a new key, copy it to the servers listed under **Used By**, then change those connections to use it. |
| Key file not found | Choose the right file. All its connections are changed for you. |

**Unused** lists keys that no saved connection uses. Other programs may still need them, so check before you delete one.

**Used By** on a key's page shows every connection that logs in with it, including those that get it from a folder or a credential profile.

## PuTTY keys

Hostdeck can use `.ppk` files as they are: choose one as a connection's **Private Key File**.

To turn one into a normal OpenSSH key, press **Import…** and pick it. The new key goes in `~/.ssh` and keeps the same passphrase.

## Change or delete a key

The **⋮** menu on a key's page has:

- **Change Passphrase…** to set, change or remove it
- **Show in Files** to open its folder
- **Move to Trash…** which first tells you which connections use the key

## Security keys (YubiKey and similar)

Keys stored on a FIDO security key work if they're loaded in your SSH agent. Hostdeck can't use them directly yet.
