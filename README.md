# PlugExtDet

**Check, understand, manage and install the plugins of Total Commander – safely, with a backup before every change.**

PlugExtDet (*Plugin Extension Detector*) reads the plugin sections of your `wincmd.ini`, asks every plugin which file types it actually handles, and shows where the two disagree. It also explains why Lister picks a plugin – or doesn't –, shows where content plugin fields are used, and previews what each content plugin delivers for a file. Plugin entries are changed with a preview, a backup and a verified write.

A standalone 64‑bit exe (plus a small 32‑bit helper). No installation, no registry, no runtime to install. Freeware.

**New in 2.31.0:** new tab *Links* – internal associations, button bars, user commands and shortcut keys: where each entry leads and which ones are dead; the first three can be changed and deleted, the first two also sorted, with a backup and while TC stays open; “With plugins only” shows the entries that call a plugin; “as in Windows” names the program set in Windows. *Check packer* – a checklist for TC's context menu: choose the packers you want, see what is already there, remove entries, sort them and preview the menu; plugins that recognize a file but do not open it have their own group; CAB, RAR, GZ and TAR are expected to be opened by TC itself. Findings – dead internal associations are reported, Enter jumps to the *Links* tab. The tabs can be dragged to another place.

**2.30.1** (not released separately, included in 2.31.0): “Show in editor” – an own command that starts and ends with a quotation mark (e.g. for Notepad++) also works after restarting PlugExtDet; commands already damaged by this are repaired at start (thanks to nemo9-9); *Check packer* – signed setup programs with a ZIP inside are recognized, TC itself is then expected with Ctrl+PgDn.

**2.30.0:** Preview tab, new view *Check packer* (`/packer %P%N`) – which packer plugins recognize one file by content, how many files they list, and which one is expected with Ctrl+PgDn according to tests; right-click: register the plugin for the extension, move it before the others, or add all packers that opened the file to TC's context menu; Packer tab – rows “context menu” and “tested” on the right, the search finds them too; TC › Settings files also shows the file with `[Associations]`; 32-bit files that are already known are no longer opened again for the ANSI check; after changes made in PlugExtDet itself, the message about an INI changed outside no longer appears by mistake.

**2.29.1:** Inventory tab – a new field “Reading time (all plugins)” to the right of the change log records date, number of plugins and duration each time all plugins have been queried (first start, Shift+F5), newest on top; progress panel – in a narrow window the names of the steps are no longer cut off on the left.

**2.29.0:** progress of the plugin query – a panel rolls down over the lists and shows bar, percent, time left and the plugins being asked, for all tabs together; Esc or a click hides it, the query goes on and the status bar counts. Faster: up to four plugins are asked at the same time, each still in its own process; a plugin that reports an error is asked again on its own.

**2.28.0:** install dialog redesigned – compact, in system colours, sized to its content; findings: filter by sort, “Show only this sort” / “findings for this plugin”, Ins marks all selected findings as checked, “updated” findings expire with the highlight days; button bars: Lister calls with a plugin name (/S=L:P…) are checked, with a suggestion for typing errors; packer plugins: capabilities are compared with the functions the DLL exports; packer lines without a number are read; findings: keyboard shortcuts open TC’s Misc. page, a rule in [ListerModes] that points to the wrong plugin can be removed; plugin list: typing letters jumps to the plugin name, F2 also works while filtered; TC menu: in the order of TC’s configuration tree, new “Custom tooltips…” and “Settings files” (every settings file PED reads, opens in the editor), help for the ZIP and 7-Zip packer; Help › Keyboard shortcuts; duplicate settings file: both dates shown, “Compare both (TC)”; “Open in TC” opens the plugin folder.

**2.27.0:** internal clean-up of the source code – no visible changes.

**2.26.0:** findings check the keyboard shortcuts ([Shortcuts], [ShortcutsWin]) – em_ commands against usercmd.ini, cm_ commands against TOTALCMD.INC; right-click on a finding in any button bar › "In TC: Change button bar…" opens that bar in TC's button bar editor; button bars and the menu file open in the editor only as a view copy (TC numbers the entries); Settings › Colors – the 12 colors of Light and Dark can be changed; File › PlugExtDet folder only opens the folder; the ANSI check of 32-bit plugins is remembered in PlugExtDet.cache.

**2.25.0:** findings: own areas for user commands and the menu file, column “Fix” can be hidden, paths as written in the file; Alt+underlined letter opens a tab; Ctrl+Shift+F hides plugins without a search match; filter and overview also in the context menu (Shift+F10); own commands: PATH read fresh, environment variables anywhere in the command, clear message if a program is not in the PATH; status bar paths selectable; File › Open settings file; variables %PLUGEXTDET_PATH% and %PLUGEXTDET_INI%.

**2.24.0:** findings are collected in the background from start – the window stays usable, progress in the status bar; own commands: submenus with `\` in the name, up to 50 commands, `|` stays in the command; Alt+Tab returns to the last field; Alt+letter opens the menu from every field; color Standard follows the Windows dark mode, selection readable as in Explorer; Ukrainian help by beb.

**2.23.0:** font size adjustable (Settings › View); the finding “paths not uniform” names the entries and jumps to the first; installing warns if the existing plugin sits in a folder of the wrong type; plugins with a fixed load error are no longer asked again on every F5, and the query cache survives updates.

**2.22.0:** drag the Lister order with the mouse; move a plugin from a wrong folder to the matching one (right-click on the orange path, with preview); select several findings to copy them or open them as a text file.

**2.21.1:** button bar check without false alarms for URLs/protocols and `OPENLANGUAGEFILE .MNU`; reads the Parameters field; default bar next to wincmd.ini (thanks petermad).

**2.21.0:** Settings › Button bars – switch the button bar check off, or untick single bars in a tree; right-click on a button bar finding › "Do not check bar …". Findings in sub-bars show where the bar is opened from.

**2.20.0:** much faster with many plugins – query results are kept in `PlugExtDet.cache`, so start and F5 only ask plugins whose file has changed (Shift+F5 asks all again); a second try on time-out; findings filters, tab switches and the inventory need far fewer file accesses.

**2.19.0:** em_ commands from the language/menu INI, TC language detection with own names and WCMD_CZ, faster findings, keyboard improvements (search ring, letter jump on tabs).

**2.18.2:** placeholder %t for own commands (e.g. search a missing file with Everything), right-click in the lower field, fixes.

**2.18.1:** Czech help (PlugExtDet_cze.chm) – opens when PED runs in Czech.

**2.18.0:** clearer finding texts (Problem / Solution), filter findings by area as well as by kind, open TC's button bar dialog from a button bar finding.

**2.17.1:** finer button bar check (along the TC help), right-click the Findings tab to filter by kind.

**2.17.0:** findings also check the button bars and usercmd.ini – missing programs, bars, icons, start folders, em_ commands and file system plugins.

**2.16.0:** install from ZIP archives packed with LZMA (method 14); light theme with a cream white background.

**2.15.0:** clearer keyboard focus; Settings › Own commands; finding “settings file twice”; settings files of plugin families are found.

**2.14.0:** own menu TC (TC configuration pages and TC help); context menu Open › with own commands; findings without an entry show the place in the editor; Tab/F6 keyboard order; redirects with %COMMANDER_INI% also when not started from TC.

**2.13.0:** TC settings (Plugins, Custom columns, Thumbnails, Packer, 7-Zip); Ctrl+Z discards changes; Tab/Shift+Tab cycle; the splitter above the lower field follows the mouse exactly.

**2.12.0:** finding “fields of a missing plugin” – right-click › In TC: Custom columns… opens the dialog in the running TC.

**2.11.0:** Ctrl+Tab / Ctrl+Shift+Tab switches between the tabs.

**2.10.0:** hide the basic columns Version, Check and Path (right-click on the column headers) and rearrange columns by dragging their headers; # and Plugin stay in front.

**2.9.0:** path column shortened visibly (folder and file name stay), extra column “Folder”, %COMMANDER_PATH% in the spelling your INI uses, File › PlugExtDet folder, window position kept.

**2.8.0:** type a plugin’s position (F2 or double-click the number), install several files in one window with progress, clearer selection, “Overview” window.

**2.7.0:** Help › Total Commander help – opens the matching page of TC’s own help (in TC’s language) and the detect string syntax in the WLX SDK. Help checked against TC’s sources, with original quotes.

**2.6.0:** right-click on a tab › Report – ranked lists by number of extensions, grouped by extensions, [MULTIMEDIA], [FORCE], condition, [*].

**2.5.0:** install dialog: “move the installation file to the recycle bin afterwards” (remembered). Fix: Enter in a batch install dialog could install at once.

**2.4.0:** batch uninstall – select several plugins, Ctrl+U: one window with a list (folder to the recycle bin per plugin), one TC restart. French help up to date.

**2.3.0:** batch install – “Add to list” in the install dialog, several plugins with one TC restart (Ctrl+S or “Install all”); Ctrl+I and `/install %P%S` take several files at once.

**2.2.0:** the detect-string editor (F4) knows exclusions – `!` + Tab gives `!(EXT="` with the extension list, Tab inside `!( … )` offers more extensions or `)`, and an unfinished end is shown in grey instead of red.

**2.1.1:** bug fix – if Total Commander closes too slowly when saving, PlugExtDet now writes nothing and asks you to wait a moment (before, several TCs could be left behind). Uninstall checks every file of the plugin folder first and names a file that is in use.

**2.1.0:** packer extensions can be **added, removed and renamed** in the F4 window – like in the old TC Plugins Manager, but with preview and backup. An extension that another packer has is moved after asking (also right-click › Add extension, key Ins). Right-click › **Plugin settings…** (Alt+E) opens the settings window of packer and file system plugins (like TC does), **Settings file in editor** opens a plugin's own settings file or its section in contplug.ini & co. Search: if nothing is found in the current tab, it shows the hits in the other plugin tabs (F3 goes there) and forgives typos (fuzzy search). New settings tab *Confirmations*. Install window in dark mode: cleaner option buttons and check boxes.

**2.0.2:** preview shows floating values with text in full (EXIF GPS: "427m" instead of "4"), separate Unicode plugin files (.uwlx/.uwdx/.uwcx/.uwfx) handled like TC 32 does: the file TC 32 loads is asked, no false "missing", a note, and a finding for 32-bit files TC 32 refuses (only Unicode functions) with "Copy as .uw?x" (also offered when installing); column *Unicode* shows *yes | .uwdx* / *yes | ¬ANSI*. Right-click › **Show in editor (line N)** opens the INI at the entry – Windows Notepad or your own command; ready lines for AkelPad, Notepad++, EmEditor, UltraEdit, VS Code and more on the help page *Editors*. **File › Unify paths** writes plugin paths in the TC folder as `%COMMANDER_PATH%`.

**2.0.1:** updates keep your own settings files, plugin files still in use are replaced safely (never a half update), ZIPs like Imagine 2.8 unpack, finding "updated" and a light green row after a plugin file changed, a tab **Disabled** (also shows what the old TC Plugins Manager disabled), extra column *State* (▶ loaded, ◷ idle, Ⅱ disabled), detect strings compacted when they would be too long, Ctrl+U = uninstall, French translation and French help (thanks nsp), fixes from the forum (F4 with spaces, Synta, language switch, preview redraw).

**2.0:** install and uninstall plugins (also from ZIP, RAR and 7z), *Check Lister* – which Lister plugin shows a file and why, gaps in `[ListerModes]` found and closed, detect strings longer than TC reads (~2 KB) caught, 32‑bit plugins queried, yellow search highlight, key bar, a completely new help.

```
 Lister │ Content │ Packer │ File system │ Inventory │ Findings │ Links │ Preview
────────┴─────────┴────────┴─────────────┴───────────┴──────────┴───────┴─────────
 #  Plugin        Check   Path                      │ Extension  Status
 0  ImageViewer    ±      %COMMANDER_PATH%\wlx\…    │ ☑ PDF      active
 1  MarkdownView   =      %COMMANDER_PATH%\wlx\…    │ ☑ DJVU     active, not from plugin
 2  OldViewer      ×      %COMMANDER_PATH%\wlx\…    │ ☐ EPUB     new in plugin
```

---

## Why

Over the years a TC configuration collects small inconsistencies nobody notices:

- a plugin update adds new formats, but your INI still has the old detect string,
- extensions were added by hand and later forgotten,
- a `.wlx` landed in the `wcx` folder,
- a detect string like `ext=JPG` (no quotes) makes TC report *Plugin detect string error*,
- the same plugin is registered twice, or a removed plugin left its section behind,
- a plugin near the top matches every file, so the specialists behind it never get their turn,
- a column view still shows fields of a plugin you removed long ago (`<?>`).

PlugExtDet makes these visible – and fixable – in a few seconds.

## Features

### Compare
- **All four plugin types** – Lister, Content, Packer and File system, each in its own tab
- **Asks the plugins themselves** – detect strings via `ListGetDetectString` / `ContentGetDetectString`, packer capabilities via `GetPackerCaps`, file system plugins via their exports
- **Safe querying** – every plugin is loaded in a separate, short-lived process; a crashing or hanging plugin never takes PlugExtDet or TC down
- **Understands TC's syntax** – `MULTIMEDIA`, `FORCE`, wildcards, `FIND()`, negations with `!` and `!=`
- **RedirectSection aware** – works with configurations split into several INI files

### Understand how Lister chooses
- **TC's own order** – `NoMediaFileTypes`, `NoPluginFileTypes`, view mode by file type (`[ListerModes]`), plugin order and TC's own viewers are taken into account
- **Status per extension** – active, *blocked* by TC, or *passed over* (rule in TC, or a type TC shows itself, which needs `MULTIMEDIA`)
- **Catch-all plugins** – plugins that match (almost) every file are shown in blue; extra column *Reach*

### Find
- **Findings tab** – errors, differences and notes in one list, written in plain language: what is going on, what you notice in TC, and what you can do; Enter jumps to the entry
- **Mark as checked** (Ins) – intended oddities stay out of the way until something changes
- **Gap in `[ListerModes]`** – TC stops reading view modes at the first empty entry; PlugExtDet finds it and closes the gap
- **Detect string too long** – TC reads only about 2 KB of a detect string; longer ones are reported and never written
- **Folder check** – plugins in a folder that doesn't match their type are shown in orange; right-click › *Move to matching folder…* moves the folder and changes all paths when saving (can be switched off)
- **Leftovers** – sections in plugin INIs (e.g. `pkplugin.ini`) without a matching plugin
- **Not installed** – plugin files in the plugins folder that are in no INI
- **Fields of missing plugins** – column views, tooltips or thumbnails that use a plugin which is not installed

### Links
**Why a Links tab?** A plugin only helps if something calls it. Internal associations, buttons, user commands and shortcut keys can do that, so PlugExtDet shows where they lead and which ones are dead.

- **Four views** – internal associations (`[Associations]`), button bars, user commands (`usercmd.ini` and the menu file), shortcut keys; dead entries are red
- **Problems only** / **With plugins only** – the second one keeps the entries that call a plugin and names it, also through `em_` commands and column views
- **Change, delete, sort** – F4, Del, Ctrl+↑/↓; every change is written at once, with a backup, and read back; TC stays open. Shortcut keys are view only, new entries are created in TC
- **Preview of the context menu** – shows your own entries for a file type before you look in TC
- **as in Windows: …** – names the program Windows starts for the file type; PlugExtDet only reads this and never changes associations of Windows

### Used in (content plugins)
- Where TC uses a content plugin's fields: column views, tooltips, thumbnails, searches, rename templates
- Shown as symbols with a count in the extra column *Used in*, spelled out in the tooltip, the detail field and the plugin info – so you know what would be missing before you remove a plugin

### Install and uninstall
- **Install** from a folder, `pluginst.inf`, a plugin file or the downloaded **ZIP, RAR or 7z** (Ctrl+I, or a TC button with `/install %P%S`)
- Archives are unpacked with **TC's own DLLs** (LIBDEFLATE64, UNRAR64, TC7Z64) in a separate process; paths with `..`, links, encrypted entries and archive bombs are refused
- The dialog shows files (32/64 bit), target (editable), extensions and a **check**: who comes first, which extensions another plugin already has; updates keep your own detect string on request and **never overwrite your own settings files** (`.ini`, `.xml`, `.cfg`, `.json`, `.db` – box "Keep my settings")
- Files still loaded by TC are renamed and replaced; if anything fails, everything is put back
- **Uninstall** removes the entries and, if the folder belongs to the plugin alone, moves it to the recycle bin – or just **disable** it
- Works without a running TC: the TC folder is remembered

### Preview
- **Preview tab** – pick a file and see what every content plugin delivers: field, value, readable type and where it is used
- **Sidebar** with all content plugins and how many fields have a value; the plugin that knows most about the file opens on the right, tick more as you like – remembered per extension for the session
- **tc (pseudo)** – TC's own basic fields (size, dates, attributes, version, comment …), read by PlugExtDet from Windows, with the real field reference `[=tc.…]`
- Matching plugins are asked in the background, each in its own short-lived process with a time limit; others on request; nothing is ever written
- Units on request, ready field reference `[=plugin.field]` to copy
- Call it from a TC button: `PlugExtDet.exe /preview %P%N` – a running PlugExtDet receives the file
- **Check Lister** (`/lister %P%N`) – all Lister plugins for one file in TC's order: what TC decides first (view mode, own viewer, blocks), *matches with F3*, *only with key 4*, *does not match* – each with its reason, the detect string part by part, and the **key 4 cycle**; right-click: *Always use … for .EXT* or *Move before the other candidates*
- **Check packer** (`/packer %P%N`) – hands one file (e.g. a setup EXE) to every packer plugin: *recognizes and opens the file*, *recognizes the file, but does not open it*, *no detection by content*, *does not recognize the file*, with the number of files listed; the plugin expected with Ctrl+PgDn according to tests (TC 64‑bit) is marked; right-click: *Register … for .EXT*, *Move before the others*, *Packers in TC's context menu for .EXT* – a checklist to add, remove, sort and preview the entries. Nothing is unpacked, the file is only read

### Fix
- **Checkboxes** – switch single extensions on or off
- **Plugin-friendly editing** – extensions are cut out of or added to their bracket, the rest of the string stays exactly as written; works with several brackets like `FORCE & (…) | MULTIMEDIA & (…)`; exclusion lists `MULTIMEDIA & !(…)` can be maintained the same way
- **Take the plugin's detect string** with one click, or edit any entry as text (F4) and delete it (Del) – the TC way
- **Packer extensions** – add, remove and rename them in the F4 window, like the old TC Plugins Manager; capabilities as check boxes
- **Edit with help** – a syntax line checks the detect string while you type, Tab completes keywords and extensions, and PlugExtDet asks before you apply a faulty string
- **Change the order** of Lister and Content plugins – select several, move them together, gather scattered ones into a block (Ctrl+↑/↓, Ctrl+Home/End); Lister also by dragging with the mouse. For Lister the order decides which plugin TC asks first; for Content it only sets the order in TC's selection menus
- **Deactivate** a plugin without touching its files – the entry is kept and can be activated again at its old place
- **Remembers** extensions you added yourself and later unchecked, so they can be switched back on

### Save – carefully
1. Preview of every change, old and new side by side
2. Backup of each file before it is touched
3. TC is closed via its window (no process killing), the file is written – PlugExtDet remembers which TC was running (32 or 64 bit)
4. The result is read back and verified
5. Every change is logged, and exactly the TC that PlugExtDet closed is started again – none if TC wasn't running
6. *File › Restore last backup* undoes it

### Keep track
- **Inventory** – records which plugins were present at first start, which came later, which were removed and when versions changed
- New plugins are highlighted for a configurable number of days
- Plugin info (Alt+Enter): version, architecture, build time, capabilities from the exports
- Extra columns (right-click the column headers): description, company, bits, build date, capabilities, size …
- *File › Clean up* moves old backups and logs to the recycle bin
- If the INI is changed outside PlugExtDet (by hand or by TC), it offers to read it again

### Comfort
- Colors: Standard (Windows, light or dark mode), Light, Dark (eggshell text) – dark title bar on Windows 10/11, high contrast respected; Light and Dark adjustable in Settings › Colors (stored in PlugExtDet.ini [ColorsLight]/[ColorsDark] as decimal values like TC)
- Help as CHM with *I want to …* tasks, a reference for every key and menu, background and terms A–Z (F1 opens the page of the current tab, Shift+F1 the symbols)
- **Find** (Ctrl+F) highlights every match in yellow, like Explorer
- **Key bar** at the bottom like in TC
- **Tabs in your order** – drag them, or Ctrl+←/→ with the focus on the tabs
- English and German built in; Russian, Ukrainian, Czech, Danish and French included as language files; any language can be added. Help in English, German, Czech, French and Ukrainian – PlugExtDet opens the help in the chosen language if it exists
- Language follows TC automatically and can be switched without restart
- Resizable panes, sortable columns, own commands (up to 50, submenus with `\` in the name) in the context menu
- Long paths are shortened in the middle; the tooltip shows the full path

## Requirements

- Windows 7 or later, 64-bit
- Total Commander (portable installations are supported)

## Getting started

1. Unpack the zip into any folder, keep the files together
2. Start `PlugExtDet.exe` – it finds TC's `wincmd.ini` by itself (or *File › Open wincmd.ini…*)
3. Look at the **Findings** tab first – it's the quickest overview
4. Optional: TC buttons with `/preview %P%N`, `/lister %P%N`, `/packer %P%N` or `/install %P%S` for the file under the cursor

Plugin entries are only written when you press **Ctrl+S** and confirm the preview. Changes in the *Links* tab and in the packer checklist are written at once, always with a backup.

## Keys

| Key | Action |
|---|---|
| F1 / Shift+F1 | Help / Legend |
| F4 | Edit entry |
| Del | Delete entry (or uncheck extension) |
| F4, Del, Ctrl+↑ / Ctrl+↓ (Links tab) | Change, delete, move the entry – written at once, with a backup |
| Ctrl+← / Ctrl+→ (focus on the tabs) | Move the tab |
| Ins | Mark finding as checked; Packer tab: add extension |
| Ctrl+↑ / Ctrl+↓ | Move selected plugins up / down (Lister, Content) |
| Ctrl+Home / Ctrl+End | Move selected plugins to top / bottom |
| Enter / Backspace | Jump to entry / back to findings |
| Alt+Enter | Plugin info |
| Alt+E | Plugin settings (packer, file system) or settings file in editor |
| Tab (in F4) | Complete keyword or extension |
| Ctrl+I | Install plugin |
| Ctrl+U | Uninstall or disable plugin |
| Ctrl+F, F3 | Find, next match |
| Ctrl+Shift+F | Filter: show only plugins matching the search |
| Alt+underlined letter | Open tab |
| Shift+F10 on a tab or list | Context menu (filter, overview) |
| Ctrl+S | Save changes |
| Ctrl+E | Settings |
| F5 | Reload (plugins are only asked again if their file has changed) |
| Shift+F5 | Reload and ask all plugins again |
| Esc (during the query) | Hide the progress panel; the query goes on |

## Files

| File | Purpose |
|---|---|
| `PlugExtDet.exe` | the program |
| `PlugExtDet32.exe` | helper that asks 32-bit-only plugins (started by PlugExtDet.exe only) |
| `Language\*.lng` | translations (UTF-16); `eng_example.lng` is the template for a new language |
| `PlugExtDet_eng.chm`, `PlugExtDet_deu.chm`, `PlugExtDet_cze.chm`, `PlugExtDet_fra.chm`, `PlugExtDet_ukr.chm` | help |
| `PlugExtDet.ini` | settings, remembered and deactivated entries, plugins skipped in the preview; created on first start |
| `PlugExtDet.inventory.ini`, `PlugExtDet.log` | inventory and change log |
| `PlugExtDet.cache` | stored query results (may be deleted at any time) |
| `Backups\` | backups made before every save |

If the program folder is write-protected, the data files go to `%APPDATA%\PlugExtDet`.

## Translations

Every language is its own file in the folder `Language`. Shipped are `rus.lng`, `ukr.lng`, `cze.lng`, `dan.lng` and `fra.lng`; the language is chosen in the settings. An update overwrites these files – back up a language file you have changed yourself beforehand.

`eng_example.lng` holds all texts in English, as a template for a new language. PlugExtDet never reads a file with "example" in its name; `*_example.lng` files from older versions can be deleted.

The language is the section name in the first line, e.g. `[ukr]` – the same code as TC's language file (`WCMD_UKR.LNG` → `ukr`); the file name does not matter. With *auto*, PlugExtDet follows TC's language.

**New language:**
1. Copy `eng_example.lng`, e.g. as `pol.lng`, and change the first line to `[pol]`
2. Translate the text right of `=`, keep placeholders like `{n}`, `\t`, `\n` and `&`
3. Set `lang_name=Polski (Polish)` for the language selection
4. Save as UTF-16 LE

Lines starting with `;` are not translated yet – translate them and remove the `;`. Contributions are welcome in the TC forum or via issues or pull requests.

## Good to know

- 32-bit-only plugins are queried through the small helper `PlugExtDet32.exe` (same source, built as 32-bit). Without it they are listed but not compared or previewed. Note: a 64-bit TC still cannot load them.
- TC's own fields (`tc.*`) are read by PlugExtDet itself as *tc (pseudo)* – almost exactly like TC; file system plugin fields (`<fs>`) only exist inside TC
- Some plugins start on purpose only inside TC (e.g. AudioInfo); they work normally there and are shown neutrally (grey dot), not as an error
- Windows shows CHM help from network drives only as a table of contents – copy the help locally
- Unsigned tools are occasionally flagged by machine-learning virus scanners; such reports are submitted to the vendor as false positives

## Thanks

PlugExtDet grew up in the Total Commander forum. A big thank you to everyone who asked, tested and suggested – especially **AntonyD** (the reason for the whole program; tooltips and search), **BEB** (preview, collapsed groups, sidebar, many tests, Ukrainian translation), **petermad** (detect-string and MULTIMEDIA tests, Danish translation), **macleod** (Czech translation), **nsp** (French translation and help) and **TychoBarfy** (the idea for "Used in").

And a big thank you to **Christian Ghisler** for Total Commander – without it none of this would be possible.

## Support

PlugExtDet is free. If you would like to support the work: [ko-fi.com/native2904](https://ko-fi.com/native2904) – thank you!

## License

Freeware – see `LICENSE.txt`.
