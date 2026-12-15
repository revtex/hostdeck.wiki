Everything on this page is optional. Pick what saves you time.

## Working on many servers at once

### Type into several terminals

Open the terminals you want, split side by side in one tab. Then open the main menu and choose **Type into All Panes of This Tab**. What you type now goes to all of them, and the tab shows a keyboard. Choose it again to stop.

**Type into Every Terminal** does the same for every terminal you have open.

> [!CAUTION]
> Look at the keyboard mark before you type something like `reboot`.

### Save the group as a cluster

A cluster opens a set of servers together, in a grid, with typing already shared.

1. Open the main menu and choose **Clusters → Manage Clusters…**.
2. Press **Add a Cluster**, give it a name and tick its connections.
3. Open it from **Clusters** in the main menu, or with Ctrl+Shift+P.

<p align="center"><img src="https://raw.githubusercontent.com/wiki/revtex/hostdeck/images/cluster.png" width="720" alt="Three web servers in one tab, all showing the output of the same command"></p>

## Macros

A macro types something for you.

**Record one:** open the main menu, choose **Macros → Record a Macro**, type in a terminal, then choose **Stop Recording** and give it a name. Don't type passwords while recording, because they'd be saved in the macro.

**Play it:** choose it from **Macros**, or press Ctrl+Shift+P and type its name.

<img src="https://raw.githubusercontent.com/wiki/revtex/hostdeck/images/macros.png" align="right" width="380" alt="The Macros window with two saved macros">

**Change it:** choose **Macros → Manage Macros…**. Each line ends with Enter. Special keys are written with a caret:

| Write | For |
| --- | --- |
| `^C` | Ctrl+C |
| `^[` | Escape |
| `^^` | a caret |

If a slow device misses some of it, raise the pause after each Enter.

**Run it when you connect:** choose it in the connection's **Macro Once Connected** row.

<br clear="all">

## Answer questions automatically

Expect rules wait for some text to appear and type a reply. For example, to enter enable mode on a switch:

1. Edit the connection and scroll down to **Expect Rules**.
2. Switch on **Own Rules**, then press **Add Rule**.
3. In **Output to match**, type `>\s*$`. In **Reply**, type `enable`.
4. Add a second rule: match `Password:`, reply `<HIDDEN:Enable password>`.

Rules fire once each, in order. Switch on **Repeat** for one that should answer every time. `<HIDDEN:…>` asks you when you connect, so the password isn't saved in the file.

## Variables

Use a variable when the same value appears in many places, or when you want to be asked.

| Write | You get |
| --- | --- |
| `<V:site>` | the value you gave `site` |
| `<ENV:HOME>` | a variable from your own computer's environment |
| `<ASK:Which customer?>` | a question when you connect |
| `<HIDDEN:Token>` | the same, with the answer hidden, and masked in logs |

They work in any text row of a connection or folder. Set values in **Variables**, one per line, such as `site = paris`. You can do that on a connection, on a folder, or for everything under Preferences → Automation. The closest one wins.

**Example:** give a folder the variable `site = paris`, and its connections the host `web.<V:site>.example.com`. Another office needs the same folder with that one line changed.

## Run a command before or after

A connection can run a command **on your own computer** first, for example to start a VPN. Fill in **Command Before Connecting**, such as `nmcli connection up office`. If the command fails, Hostdeck doesn't connect. **Command After Disconnecting** runs at the end.

The commands can use `$HOSTDECK_NAME`, `$HOSTDECK_HOST`, `$HOSTDECK_USER` and `$HOSTDECK_PORT`.

## Keep a quiet session open

Some servers and firewalls close a session when nothing happens for a while. Type `^@` in **Keep-alive Text**: it's a key that shells ignore, and Hostdeck presses it after 60 quiet seconds. You can change the time in the row below.

## From scripts and shortcuts

```sh
hostdeck connect web-01
hostdeck connect "Production/web-01" --macro "Check disk space"
```

This opens a saved connection, in the window you already have if Hostdeck is running. Put it in a desktop keyboard shortcut to have a server one key away.
