## Folders

<img src="https://raw.githubusercontent.com/wiki/revtex/hostdeck/images/folder-menu.png" align="right" width="250" alt="A folder's right-click menu">

Press **+** and choose **New Folder…**. To put a connection in it, right-click the connection, choose **Edit…** and set **Folder**. Folders can go inside other folders.

To add something straight into a folder, right-click it and choose **New Connection Here…** or **New Folder Here…**.

<br clear="all">

<img src="https://raw.githubusercontent.com/wiki/revtex/hostdeck/images/edit-folder.png" align="right" width="360" alt="The folder window, with the same address and login rows as a connection">

### Let folders do the repeating

A folder can hold settings for everything inside it. If ten servers share a user name and a key, set them once on the folder:

1. Right-click the folder and choose **Edit Folder…**.
2. Fill in what the servers have in common, such as **User**, **Private Key File** or **Jump Hosts**.
3. Leave those rows empty in the connections.

Change the folder later and all ten follow. If one server is different, fill in that row on the connection. Its own setting wins.

<br clear="all">

## Find a server quickly

- **Search**: press Ctrl+Shift+F and type part of a name, address, folder or tag. With several words, all of them have to match.
- **Command palette**: press Ctrl+Shift+P, type a few letters and press Enter to open the match. It finds menu items, macros, clusters and templates too.
- **Favourites**: right-click a connection and choose **Add to Favourites**. It also shows at the top of the sidebar.
- **Recently Used**: the last eight connections you opened.

<p align="center"><img src="https://raw.githubusercontent.com/wiki/revtex/hostdeck/images/palette.png" width="680" alt="The command palette listing three servers that match the word web"></p>

## Tags

Tags are extra words to search by. In a connection's window, type them in **Tags** with commas between them, such as `france, backup`.

## The right-click menu

<img src="https://raw.githubusercontent.com/wiki/revtex/hostdeck/images/connection-menu.png" align="right" width="230" alt="A connection's right-click menu">

- **Duplicate** makes a copy next to the original, handy for a server that's nearly the same.
- **Save as Template** keeps its settings as a starting point for new connections.
- **Forget Saved Passwords** removes its password, and its key's passphrase, from the keyring or vault.
- **Delete…** asks first. Tabs you have open stay open.

With the keyboard, select a row and press Shift+F10 or the Menu key.

<br clear="all">

## Templates

If you often add the same kind of server, set one up the way you like it, right-click it and choose **Save as Template**. Next time, press **+** and choose **New from Template**.

**Manage Templates…**, in the same menu, changes and deletes them.
