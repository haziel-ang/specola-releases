# Changelog

The version is **0.8 beta**: every change adds 0.1 to the build. Numbering was redone with build 7.0; earlier entries carry their new number.

## 0.8 beta build 8.4

- **File explorer: devices that share folders**. The "Network" tree lists PCs, NAS units and printers that share folders right away, by their network name. A device that has answered is remembered even if its address changes.
- **File explorer: whole PC disks**. A PC's list also shows `C$`, `D$` and the like: they only open with that PC's administrator login, asked by Windows.
- **Network: names from the router**. Every "Refresh" re-reads device names from the FRITZ!Box, if its login is saved in Specola.
- **Network: provider marks**. The Internet node shows the TIM wordmark and the mark of 13 more providers; the rest keep their initials.

## 0.8 beta build 8.3

- **OSINT: Wayback Machine history**. New check for domains: first and last copy of the home page, months archived per year, recorded responses and a link to the last valid copy. Also available as a graph query.
- **OSINT: verified subdomains**. Names found in public certificates are checked against the PC's DNS and marked "resolves" or "no address". If the domain answers for any name, it says so and marks nothing.
- **OSINT: Maigret 0.6.8**. Username search moves to the new version (over 31,000 sites).
- **OSINT: confidence levels**. Every profile found shows whether the evidence is strong, medium or weak, in order, also in the graph. The level says how much the check proves the page exists, not that it is the right person.

## 0.8 beta build 8.2

- **Router panel**. Specola now opens the router window asynchronously to prevent the app from freezing on a blank page during loading.

## 0.8 beta build 8.1

- **Router panel**. The router window now opens in front, centred and focused: before, it appeared behind the bar and could not be seen.

## 0.8 beta build 8.0

- **Router panel**. On the network map, the router node has a button that opens the modem's admin panel in a separate Specola window, without leaving the app. The model is recognised from its name and the right address is used; the window is isolated and can only visit that local address. Models other than FRITZ!Box still need checking against real modems.
- **FRITZ!Box: connected devices**. For a FRITZ!Box there is "FRITZ!Box devices": a list of every device on the network with address, status and a mark for fixed IPs. The login is saved in the Windows Credential Manager and never leaves the computer; "Forget login" erases it. The "Access for applications" option must be on in the FRITZ!Box.

## 0.8 beta build 7.9

- **Terminal from the bar**. A new button next to Apps and Utilities opens a terminal, with a choice between PowerShell on this PC and an SSH server. The network panel also has a Terminal button, with the device's address already filled in.
- **Network: public IP**. The public IP address of the connection now shows under the Internet node on the map.
- **Memory**. One click on the RAM tile frees memory right away; the list of the heaviest programs moves to the right-click.
- **File explorer**. Right-clicking a folder or drive in the tree opens a menu with glyphs and labels, like the file menu.
- **Utilities: tidier windows**. Esc always closes the topmost window of the Utilities panel. Closing a graph that is still searching, or the mail reader while it reads an archive, asks first; switching panels interrupts nothing. The bar no longer closes by mistake when two windows are open together.

## 0.8 beta build 7.8

- **Utilities: tidier graph and mail reader**. When you close the Utilities panel while the investigation graph or the mail reader is open, they stay alive but hidden: they no longer capture the Esc key in other panels and no longer animate. If they are still working, a dot on the Utilities button says so. When you reopen the panel they are as you left them.
- **Bar icon without stray pixels**. When the bar closes, the round icon is fully redrawn, so no leftover pixels remain around the button.

## 0.8 beta build 7.7

- **Network: Internet provider**. The Internet node on the map shows the provider supplying the connection (e.g. TIM or Vodafone) with a brand glyph, plus the AS number and public IP in the tooltip. To find out, the app asks an external service (ipinfo.io) for its own public IP; nothing else is sent.
- **Network: device details**. When a device declares them over UPnP, its details show model number, description and firmware.
- **Network: refresh**. The Refresh button shows a wait animation during the scan.

## 0.8 beta build 7.6

- **Network: more complete device list**. Phones and other Wi-Fi devices that did not answer name requests are now also looked up with a direct ARP request, so they show up even when idle.

## 0.8 beta build 7.5

- **Clipped bottom edge**. The bar and panels now scale down when space is limited to keep the details below IP and RAM and the version number visible.

## 0.8 beta build 7.4

- **Dual monitors**. Fixed the bar’s position when opening it from the right edge on displays with different scaling settings. Panels resize to fit when a display is connected or disconnected.

## 0.8 beta build 7.3

- **Servers over SSH (SFTP)** in the file explorer: the “Server” button saves your servers (name, address, port, user, key) and opens them in one of the two panels. Copy both ways with F5 or by dragging; nothing is overwritten and dates are kept.
- **Sign in** with Tailscale SSH, a key (also passphrase-protected) or a password. Passwords and passphrases are never saved.
- **Server fingerprint**: confirmed on the first connection; if it changes, Specola does not connect.
- In this first version you can only browse and copy on the server: no opening, renaming or deleting.
- **SSH terminal** inside Specola: “Terminal” on a saved server opens its shell, with colours, tabs, copy and paste. Same sign-in and fingerprint as for files.
- Sessions stay open when you close the file explorer, for as long as Specola is running.
- **Snippets**: a small store for the commands and texts you use often, with search; the most used come first. Copy them from the file explorer, insert or run them in the terminal. It starts with common commands for a Linux server and two for Windows, to edit or remove.
- The store can live in a file inside a folder you choose (a NAS, a synced folder), so all your PCs share the same list. If the folder is unreachable, the last copy stays readable.

## 0.8 beta build 7.0

- **New numbering**: Specola is at version **0.8 beta**, and every change adds 0.1 to the build. 5.11 corresponds to build 6.9, this is 7.0. Earlier versions will offer this as “5.1.2”: it is a one-time step.

## 0.8 beta build 6.9

- **Two panels, Norton Commander style**, in the file explorer: two lists side by side, F2 to F8 keys (rename, view, open, copy, move, new folder, delete), folder comparison and swap.
- **Drag and drop** several files and folders onto a folder, the other panel, the path or a drive, also from Windows Explorer into Specola: on release you choose "Copy" or "Move".
- **Built-in viewer**: images, video, audio, PDF, text and Markdown open inside Specola with a double click or Enter, and can be browsed with the arrows. Shift+double click, or "Open with app", hands them to Windows.
- **Network drives**: mapped NAS shares and other mounted drives appear in the Disks section and in the file explorer.
- **Shift selection** also on checkboxes and with Shift+arrows.
- **Photos**: cleaning can keep the colour profile, and shot data (exposure, aperture, ISO, focal length, lens) is shown.

## 0.8 beta build 6.8

- **More accurate network scanner**: on busy networks the port check is no longer silently cut short (if time runs out, it says so), and each open port shows what its service says about itself (for example the SSH or web server version).
- **Check ports** on a device: the first 1024 ports plus common ones, never trying to log in. Only for your own network.
- The map scan queries the services of devices on whatever network the PC is connected to, public Wi-Fi included.
- **Icons and recognition**: new icons for projector and voice assistant; plugs, bulbs, cameras and the like are recognised from name, model and maker.
- Open ports also appear in the network report.
- **File explorer**: each file type has its own icon (PDF, image, archive, program, document, spreadsheet and more).
- **Disks**: an icon next to each disk bar opens the file explorer on that disk.
- **Fixed**: turning off "Reserve space at the top" brings the bar and its icon back to the top of the screen and restores the previous settings.

## 0.8 beta build 6.7

- **Photo metadata** in the file explorer: GPS position, camera, date, software, author, copyright, profiles and manifests, with the "Metadata and AI" button on the preview.
- **AI hints**: Content Credentials (C2PA), IPTC labels, generator names and generation settings. Only the metadata is read, not the pixels.
- **Cleaning**: saves a copy without metadata, also for several photos at once; choose what to keep, write author and position, or clean without recompressing. The original is not touched.
- HEIC photos can only be partly examined and cannot be cleaned.

## 0.8 beta build 6.6

- **The file explorer now acts on files**: buttons always in view and a right-click menu to open, create folders, rename, copy, move and delete. Click selects, double-click opens; check boxes, Ctrl and Shift select several files.
- **Batch rename** with preview: find and replace, text before or after, numbering, new extension.
- **Deletion goes to the Recycle Bin**; where there is none, permanent deletion happens only after a Windows confirmation. Nothing is ever overwritten.
- **Archives**: look inside zip, 7z, rar and tar without extracting, extract everything or only the chosen files, compress to zip, 7z or tar.gz. Protected archives ask for the password.
- **A handle** to widen or narrow the preview.
- **Safety lock with an eye icon**: programs, scripts, web pages, documents with macros and deceptive names (double extension, characters that reverse the text) start locked and are unlocked one at a time. Each file shows its real extension and the content read from its first bytes; a program disguised as a document is flagged. This is not an antivirus.
- The extension stays visible even in long names, and copies and extractions keep the Windows "downloaded from the Internet" mark.
- **Shared folders on NAS devices and PCs**: "Explore files" on the device chosen in the network map.
- RAR extraction uses Alexander Roshal's UnRAR code, which may be used to read RAR archives but not to re-create their compression.

## 0.8 beta build 6.5

- **File explorer inside Specola**: opens from "Open" in the Disk panel and from the files in the space map. In this version you browse and look, without changing anything.
- **Folder tree** with Libraries (Desktop, Documents, Downloads, Pictures, Videos) and drives.
- **Filters by name and extension**, also in subfolders, and sorting by name, date, size or type.
- **Built-in preview** of images, PDF, video, audio and text.
- From there a file opens in its program or is shown in Windows Explorer.

## 0.8 beta build 6.4

- **Operation timeline redesigned**: a ring at the top shows "Step 3 of 5" and the elapsed time.
- **You can see what is left**: the steps still to do appear at once, dashed.
- **Finished steps fold into one line** and reopen with a click; warnings and errors stay in view.
- **Every step shows how long it took**, and sub-steps sit inside their entry.

## 0.8 beta build 6.3

- **Long waits are shown in the middle**: a dial with the percentage, a radar, the files and GB read, the elapsed and remaining time.
- **Disk analysis**: the dial covers the panel; "Hide and continue" moves it into the map box and frees the controls. The percentage is an estimate.
- **Also for mail (MBOX), disk images and disk operations**; where the duration is unknown no percentage is shown.
- **Meanwhile**: rotating trivia and comets to catch with a click, with a record score.
- **Fixed**: during analysis the path of the folder being read stayed at the starting one.

## 0.8 beta build 6.2

- **The report opens inside Specola**, in place of the timeline, no longer in the browser. Laid out on A4 sheets, with the outcome highlighted, a summary in numbers and a footer with monogram, page number, date and time.
- **Save PDF and Print** directly from the report, in short or full form.
- **Reports for the network too** (connection, devices, reachable programs) and for the investigation graph (map of links and findings).
- **Buttons that change with what you are doing**, with "back" to return to the timeline, graph or map.
- **Disks and USB sticks**: actions are large, explained buttons under the map (grow, shrink, format, rename and more) instead of the three-dot menu; when an action is not possible, the button says why.

## 0.8 beta build 6.1

- **Icon with the bar closed**: a little smaller (32 px) and without the stray pixels around it seen the first time.
- **Network map and Disk panel** open at full height, like the Utilities panel; the file map fills the extra space.
- **Step timeline**: the flow along the box borders and the vertical line moves even when Windows animation effects are off; the box of the next step is no longer squashed.

## 0.8 beta build 6.0

- **Opening icon** of 36 px, straight on the side touching the screen edge (two sides in the corners) and round elsewhere, with the drawing better spaced from the outline.

## 0.8 beta build 5.9

- **Saved panels**: when you change menu in the Utilities panel the work on the right saves itself and the panel clears; "Save" and "Saved" keep the archive of each page, with date and time, to reopen or to rebuild the report from.
- **Timeline** with an animated, raised flow on every box border and along the vertical line.
- **OSINT graph**: profiles are solid discs with the site's logo, readable even with the whole graph on screen.
- **Full network map**: the scroll bar no longer squashes the information line.
- **Smaller round icon** with the bar closed (24 px).

## 0.8 beta build 5.8

- **Utilities tabs in groups**: the 16 pages in 5 groups (Analysis including Mail, Protection, Optimise, Maintenance, Software) on two rows that are always horizontal; the group's pages are icons, the open one a raised orange pill with its name.
- **Restart notice** in orange: a "Requires a restart" label on entries, a line in the confirmation and a box at the end of the job when an action asks to restart the PC.
- **Site logos** on the profiles found in the OSINT graph (107 sites, from Simple Icons, CC0), in the project's colour.
- **Wi-Fi name** without the number Windows adds to network profiles it re-creates ("Home 3" becomes "Home").

## 0.8 beta build 5.7

- **Mail reader**: progress while reading an archive uses the same animated step timeline as the other tools.

## 0.8 beta build 5.6

- **A fuller mail reader**: search requires all words (in any order), accepts quoted phrases and `from:name` to search senders only; sort by date, "from / to" range; **Export list (CSV)** of all messages found, ready for Excel, and **Save as .eml** for a single message.
- **Look**: avatars with initials and a colour per sender, labels and attachments coloured by type, rows that appear in sequence. With "Reduce motion" everything stays still.
- The reader's index changes format: archives already read with build 5.4 are read once more (about 2 seconds per 400 MB).

## 0.8 beta build 5.5

- **Safe Mode**: if Windows started in Safe Mode, the entries that depend on Defender, Windows Update, Store, Windows Installer or network time (and the whole "Install apps" tab) are disabled with a "Not in Safe Mode" label instead of failing. Without networking, Safety Scanner, AdwCleaner and DISM, which must download, are disabled too.

## 0.8 beta build 5.4

- **Mail reader (MBOX)**, "Mail" tab of the Utilities panel: opens an MBOX archive (Google Takeout and similar) without changing it. Pages of 200, search across subject, senders, recipients, text, attachments and labels, filter by Gmail label, attachments to read (images, PDF, text, HTML) or save, print or save as PDF.
- Messages in an isolated frame, without scripts, with content rules and cleaned HTML; embedded images are shown, remote ones only with "Show remote images"; links ask for confirmation before opening in the browser.
- The last archive reopens at once if the file has not changed; "Forget archive" deletes the index (the MBOX file is not touched). A 400 MB archive with 5000 messages is read in about 2 seconds.

## 0.8 beta build 5.3

- **Explorable OSINT graph**: a glyph per entity type and animated flow on links; click for detail and path from the target, Ctrl+click for the connections between several entities; dragging an entity moves those that depend on it; search with a result list (Ctrl+F).
- **Dig deeper** with one click (all valid queries, in a row, with "Stop"), **Undo** (Ctrl+Z, up to 30 steps) and **Remove from graph** (Del), with "Put back".
- **Lists**: domains, IPs or usernames pasted, typed or imported from CSV/TXT, in one job and one graph; targets can be switched off and on.
- **Usernames as entities**: name variants, domains with the same name, profiles on sites.
- **Findings on entities**: 21 checks on mail (SPF, DMARC, MTA-STS, DNSSEC), DNS (CAA, aliases to names that do not exist), certificate, website (HSTS, CSP, headers, declared version, security.txt) and registration. A severity-coloured badge on nodes, with clickable references (CWE, RFC, OWASP, known CVEs on NVD) and an explanation in Italian and English. New "Website" query.

## 0.8 beta build 5.2

- **Full-height Utilities panel**: it opens to the bottom of the screen, and the work column (right) is wider than the list.
- **A handle between the two columns** (mouse or arrow keys; double-click restores; the width is remembered) and a **maximise/restore button**.

## 0.8 beta build 5.1

- **OSINT investigation graph**, Maltego style: a "Graph" button on every archived job and "Graph of all investigations". A name, address or certificate shared by two searches is a single node, with an orange border.
- Double-click or right-click a node to run new queries on public sources. Search, type filters, three layouts.
- Everything stays on the PC, and is deleted together with the job. Drawn with Cytoscape.js (MIT), included in the program.
- The certificate check no longer connects to private addresses.

## 0.8 beta build 5.0

- **Step timeline** in the Utilities panel, for OSINT searches and all entries: a box per step, a border that turns on the current step, a lit track, a header with state and counts, and a notice if nothing arrives for 12 seconds. With "Reduce motion" everything stays still.

## 0.8 beta build 4.9

- **Device recognition** in the network map: maker from the MAC address (table built into the program), names and models from mDNS/Bonjour, UPnP and NetBIOS, type from services, model, ports and web page. The node says how the type was worked out.
- **Table** button in the network panel: every device seen, with search, "online only", "Forget" and "Clear". A sleeping device gets back its name and type from last time.
- Everything stays on the PC: no address, name or MAC goes to external services. Names you give always win.

## 0.8 beta build 4.8

- Network map: devices **never confirmed** are orange with "NEW"; recognise them with the pencil or "Confirm all".
- **VPN** in the map: for Tailscale, a box with the network's devices, names and IPs, who is online and the exit node.
- **Listening** button (ear): open ports and connections of every program, with search; orange for those reachable from the network.
- The "Administrator active" notice is orange.
- Status column redesigned: the version sits in a pill that, when clicked, checks for and installs the update. Automatic check every hour.

## 0.8 beta build 4.7

- **One style** for the bar, network map and App, Disk and Utilities panels: midnight-blue glass in the dark theme, ice blue in the light one.
- Fixed the App, Disk and Utilities panels looking opaque with the bar at the bottom.

## 0.8 beta build 4.6

- Every operation shows **that it is working** and, at the end, **that it has finished**, with the **Open report** button. OSINT searches now have their report too.
- **Archive of OSINT jobs** in a database on the PC: reread a search, rebuild its report, **resume** an interrupted one, delete one entry or all.
- **DNS** has its own column in the main panel, larger and showing the family filter.
- The **Wi-Fi** network name appears even when Windows does not give it (location off).

## 0.8 beta build 4.5

- The **DNS** entry of the main panel is a clickable pill: Google, Cloudflare, Quad9, OpenDNS, four **family-safe** DNS services, custom DNS, back to automatic and to the previous ones. It changes this PC's DNS (IPv4 and IPv6), with the Windows confirmation.
- Network map: **name and category** for every device (pencil or double-click), 28 categories with their glyph, saved by MAC address.

## 0.8 beta build 4.4

- New **OSINT** tab: domain registration (RDAP and WHOIS), DNS, mail protection, owner of IP addresses, TLS certificate, website headers, subdomains from public certificates.
- Username search with **Maigret 0.6.7**, downloaded on first use and verified.
- Nothing starts on its own, no administrator privileges, results kept out of the client report.

## 0.8 beta build 4.3

- Disk panel: **create and delete partitions** on GPT disks, with protections for Windows, special partitions and those in use.
- Disk panel: **RAW image** of a disk (offline or read-only) with SHA-256 verification and report.

## 0.8 beta build 4.2

- Fixed automatic update: nothing happened after the message. Earlier versions must be updated once by hand, with the installer.
- **Full maintenance** and **PC analysis** (Diagnostics tab): the first runs the recommended entries and removal of known bloatware with a single confirmation and a restore point; the second collects health, spec sheet and drivers without changes.
- **Find locked file**: which programs keep a file open. Closes nothing.
- **Restart into UEFI firmware**.

## 0.8 beta build 4.1

- **Report** button: technical page and client summary of the operations done since the program was opened. Product keys never appear in full.
- **Export diagnostics**: zip on the Desktop with system data, recent Windows errors and logs, with or without minidumps.

## 0.8 beta build 4.0

- **Programs** tab: installed desktop programs, search and uninstall of the chosen ones, each with its own uninstaller and a restore point first.
- **Startup** tab: programs that start with Windows, to disable and re-enable as in Task Manager.

## 0.8 beta build 3.9

- Automatic restore point before the first change (settings, repairs, drivers, installs, app removal). It can be turned off with the check box; there is also an entry to create one by hand.
- Disk panel: format, resize, letter and label no longer go through a temporary script run as administrator.
- Unwanted apps and Defender offline scan no longer report an error when Defender answers the request.

## 0.8 beta build 3.8

- Removed the old PowerShell maintenance scripts, which no entry used any more: the executable does not contain them and can no longer run them.

## 0.8 beta build 3.7

- The whole Utilities panel is built into the program: the last 43 entries no longer use PowerShell scripts.
- These entries also ask for administrator authorisation only once per session.
- Downloaded scanners and winget run only if the digital signature is the vendor's.

## 0.8 beta build 3.6

- Performance and Restore without scripts (13 entries). Reversible entries show whether they are applied and are restored from the same row.
- Built-in operations that run as administrator look for Windows programs in System32, not next to Specola.

## 0.8 beta build 3.5

- Utilities panel: removed the "Native" labels.

## 0.8 beta build 3.4

- The installed version now goes to Program Files (`C:\Program Files\Specola`): program files can only be changed with administrator rights. The old per-user copy is removed by the installer; data, backups and settings stay where they are. The portable version does not change.

## 0.8 beta build 3.3

- The portable version now updates itself: it downloads the new `Specola.exe`, checks its hash, replaces its own file and reopens. Users of portable build 3.1 or build 3.2 must download build 3.3 by hand once.

## 0.8 beta build 3.2

- Utilities panel with the same visual language as the bar; continuous operation timeline; larger check boxes; round icon no longer jagged.

## 0.8 beta build 3.1

- More reliable automatic update: after the silent install Specola reopens the newest installed copy and logs the steps in `update.log`.
- The autostart entry is realigned at every launch to the running copy.

## 0.8 beta build 3.0

- Administrator authorisation only once per session: a helper with elevated rights listens only on 127.0.0.1, answers only to Specola with a random secret token, runs only a closed list of built-in operations and closes when Specola ends. A Revoke button is shown at the top.

## 0.8 beta build 2.9

- Utilities panel redesigned: tabs with glyphs, contextual icons and an operation timeline instead of a terminal log.
- The program is called Specola in all texts.

## 0.8 beta build 2.8

- Native Diagnostics and Security: DISM, SFC, NTFS online check, battery health report, Defender quick and full scans.

## 0.8 beta build 2.7

- Round handle of 48 real pixels; removed the square edge line Windows 11 drew around it.

## 0.8 beta build 2.6

- The program is called Specola (title, menu, `Specola-setup.exe`, `Specola.exe`, public repository). The data folder `%LOCALAPPDATA%\Specula` keeps its name so backups and settings are not lost.

## 0.8 beta build 2.5

- Automatic update: at startup and then periodically Specola checks the latest public release; the menu offers "Update to ...". The installer is downloaded, its SHA-256 checked (no match, no install), run silently and the app reopens.

## 0.8 beta build 2.4

- New program, installer and shortcut icon with the two-colour S monogram.

## 0.8 beta build 2.3

- Native full Hardening: read-only audit, explicit network isolation, "restore all originals".
- Native full Cleanup: temporary files and caches, Windows Update cache, browser caches (cache only, never passwords, cookies or history), WinSxS and event logs.

## 0.8 beta build 2.2

- Windows app removal rewritten with the WinRT APIs: no more PowerShell.
- Native Debloat (telemetry, ads and suggested apps, Bing search in Start, uninstall OneDrive), with the original state saved before every change.

## 0.8 beta build 2.1

- Network map: with many devices the status line no longer covers the labels of the last row.

## 0.8 beta build 2.0

- Collapsed icon: no more square around the circle.

## 0.8 beta build 1.9

- Debloat: native app selector with search, bloatware and game flags, and removal for all users.

## 0.8 beta build 1.8

- Native Hardening (advertising ID, tailored experiences, telemetry, cloud clipboard) with backup and restore.

## 0.8 beta build 1.7

- Round handle with a choice of position on any screen edge; partitions shown immediately at startup; new network backbone map; new **App panel** and **Utilities panel**.

## 0.8 beta build 1.6

- Clearer handle; Wi-Fi name, signal and DNS servers; disks drawn with their partitions to scale; disk panel with partition map, table, file treemap and actions per partition.

## 0.8 beta build 1.5

- Frosted-glass panel with stronger raised edges.

## 0.8 beta build 1.4

- New icon: the S monogram.

## 0.8 beta build 1.3

- Better device recognition in the network map; separate glyphs for smartphones and tablets.

## 0.8 beta build 1.2

- The program is renamed (from "Barra di sistema").

## 0.8 beta build 1.1

- Handle when the bar is closed, glass effect, automatic/light/dark theme, Italian or English, device details in the network map, automatic releases.

## 0.8 beta build 1.0

- First native version (Tauri, Rust and WebView2).
- RAM, disks, network traffic wave, IP address.
- Click RAM to free memory; click IP for the network map with animated data flows.
- Reserved space at the top, auto-hide at the edge, tray icon, start with Windows.
