<p align="center"><img src="https://raw.githubusercontent.com/wiki/revtex/hostdeck/images/terminals.png" width="760" alt="One tab split into three terminals"></p>

## Tabs and splits

Every connection opens in its own tab. Press Ctrl+Shift+T for a terminal on your own computer.

To see several terminals side by side, split the tab:

- **Ctrl+Alt+R** splits to the right
- **Ctrl+Alt+D** splits downwards
- **Ctrl+Shift+W** closes the pane you're in, and the tab with the last one

A new pane opens the same connection again. Drag the line between panes to resize them. To move a tab into a window of its own, drag it out of the tab bar.

## Copy and paste

Select text and press **Ctrl+Shift+C** to copy. Press **Ctrl+Shift+V** to paste. Plain Ctrl+C goes to the program in the terminal, as usual.

If you'd like text copied as soon as you select it, switch on **Copy on Select** in Preferences.

## Find text

Press **Ctrl+Shift+G** and type. **Enter** goes to the next match further up, **Shift+Enter** comes back down, and **Escape** closes the bar. Capital letters only matter if you type one.

<p align="center"><img src="https://raw.githubusercontent.com/wiki/revtex/hostdeck/images/find.png" width="680" alt="The find bar open over a terminal, with a match for the word error"></p>

Find only sees what's still in the scrollback. To keep more, raise **Scrollback Lines** in Preferences.

## Open links

Hold **Ctrl** and click a web address to open it in your browser.

## Colour the words that matter

Hostdeck can colour words in the output as it arrives, so an error stands out in a long log.

<img src="https://raw.githubusercontent.com/wiki/revtex/hostdeck/images/highlighting.png" align="right" width="400" alt="Three highlighting rules: error in red, ok in green, not found in yellow">

1. Open **Preferences → Automation** and find **Highlighting**.
2. Press **Add Rule**, type the text to look for, and pick a colour.
3. Press **Apply**. Connections use it the next time they connect.

`error|failed` matches either word. The text is a [regular expression](https://docs.rs/regex/latest/regex/#syntax), so `\bok\b` matches "ok" but not "token". **Any Case** ignores capitals.

<br clear="all">

## Keep a log

To save everything a session prints to a file, edit the connection or its folder and set **Save the Session to a Log File** to Yes.

Each session gets its own text file in `~/.local/share/hostdeck/logs`. You can pick another folder under **Preferences → Automation**. Passwords Hostdeck knows are masked, but anything else on screen ends up in the log.

## Change how it looks

<img src="https://raw.githubusercontent.com/wiki/revtex/hostdeck/images/preferences.png" align="right" width="400" alt="The General page of Preferences, with style, font and scrollback">

Open **Preferences** (Ctrl+,). Under **General** you can choose light, dark or the same as your desktop, and set the terminal's font.

<br clear="all">
