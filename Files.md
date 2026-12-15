Open an SSH connection, then press **Files** at the bottom of the sidebar. You see the files on that server, with no second login.

<p align="center"><img src="https://raw.githubusercontent.com/wiki/revtex/hostdeck/images/files.png" width="720" alt="The Files page showing a server's web folder beside its terminal"></p>

The page follows the tab you're on, and each tab remembers its folder. The name at the top always tells you which server you're looking at.

> [!NOTE]
> In version 0.1.0 the page changes only when you click in a terminal. Check the name at the top before you delete or change anything.

## Move around

Click a folder to open it. The arrow goes up one folder, and the house goes to your home folder. You can also type a path and press Enter.

The target button makes the page follow the terminal: when you `cd`, the page goes there too. If it doesn't move, the server's shell isn't telling Hostdeck where it is. Adding this to `~/.bashrc` on the server usually fixes it:

```sh
PROMPT_COMMAND='printf "\e]7;file://%s%s\a" "$HOSTNAME" "$PWD"'
```

## Copy files

- **To the server**: drop files on the list, or press the upload button at the top.
- **To your computer**: open the file's **⋮** menu and choose **Download…**.

<img src="https://raw.githubusercontent.com/wiki/revtex/hostdeck/images/file-menu.png" align="right" width="330" alt="A file's menu with Open, Download, Rename and Delete">

Progress shows under the list, where you can also cancel.

Whole folders can't be copied yet. Pack them into one file first, for example `tar -czf site.tar.gz site`, and copy that.

## Edit a file on the server

Click the file. It opens in the program you normally use for that kind of file. **Each time you save, Hostdeck puts the new version on the server** and tells you it has.

Keep Hostdeck and the connection open while you edit. If a save can't reach the server, Hostdeck says so.

<br clear="all">

## Rename, delete and make folders

Rename and Delete are in each file's **⋮** menu. The button for a new folder is at the top.

Deleting is permanent: there's no trash on a server. Deleting a folder deletes everything in it. Hostdeck asks first.

## Files that need root

You have the same rights here as the user you logged in with. To change a file that belongs to root, copy it to your home folder, edit it there, and move it back with `sudo` in the terminal.

## FTP

An [FTP connection](Other-Connection-Types#ftp) opens in this page too. It has no tab, so it stays here until you go to an SSH tab. Open it again from the sidebar to get back to it.
