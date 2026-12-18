# Specola

**A Windows utility that stays within reach and shows the state of your PC at a glance** (memory, disks, network, IP address), with disk tools, a file explorer, a network map, maintenance utilities and more.

The name comes from the Latin *specula*, the watchtower: from there you keep an eye on everything around you.

Current version: **0.8 beta build 7.6**. [Changelog](CHANGELOG.md) · [Italiano](README.it.md) · [Changelog in italiano](CHANGELOG.it.md)

This repository distributes the Specola executables and serves its automatic updates. The source code is not published here.

## Download

| File | Use it if |
| --- | --- |
| [Specola-setup.exe](https://github.com/haziel-ang/specola-releases/releases/latest/download/Specola-setup.exe) | **Recommended.** Installs into Program Files and asks for administrator confirmation. |
| [Specola.exe](https://github.com/haziel-ang/specola-releases/releases/latest/download/Specola.exe) | Portable. Keep it in a writable folder: it updates itself in place. |

All versions: [releases](https://github.com/haziel-ang/specola-releases/releases). Every release note carries the SHA-256 of the installer.

**Requirements:** 64-bit Windows 10 or 11 with WebView2 (already present on Windows 11 and on up-to-date Windows 10).

**The executables are not code-signed.** Windows SmartScreen may show an "unknown publisher" warning. Download only from the links above.

## Contents

- [The bar](#the-bar)
- [App panel](#app-panel)
- [Network map](#network-map)
- [DNS switching](#dns-switching)
- [Disk panel](#disk-panel)
- [File explorer](#file-explorer)
- [Utilities panel](#utilities-panel)
- [OSINT](#osint)
- [Mail reader](#mail-reader-mbox)
- [Reports](#reports)
- [Settings and window behaviour](#settings-and-window-behaviour)
- [Automatic updates](#automatic-updates)
- [Privacy and network connections](#privacy-and-network-connections)
- [Security](#security)
- [Known limits](#known-limits)

## The bar

A strip at the top (or bottom) of the screen, always on top, refreshed about every 2 seconds.

| Section | What it shows |
| --- | --- |
| IP address | The PC's address, Wi-Fi name and signal (or adapter), device type icon; next to it the DNS pill |
| RAM | Percentage and amount in use, with a warning when high or critical |
| Disks | Every physical disk with its partitions to scale: letter, file system, size, used and unallocated space |
| Network | Download and upload speed with a wave chart of the last minutes |
| Status | Live or sample data, version and update button |

Clicking the RAM section **frees memory**: it trims the working set of open programs without closing them and reports how much was recovered. The menu also lists the 5 programs using the most memory. The effect is often temporary, because Windows takes memory back when it needs it.

## App panel

Shortcuts to the applications you use most. Copy a shortcut in Windows Explorer and paste it into the panel, or drag it in. A tile shows the application's icon; click to start it, right-click to open, show in Explorer, move or remove.

## Network map

Click the IP address.

- Draws this PC, the router, the Internet and every device found on the local network, with animated traffic along the links.
- **Recognises devices**: maker from the MAC address (table built into the program), name and model from mDNS/Bonjour, SSDP/UPnP, NetBIOS and reverse DNS, type from model, services, ports and web page. Each node says how its type was worked out; a guess is marked as such.
- **Name and categorise** any device (30 categories, each with its own icon). Devices never confirmed are marked **NEW**.
- **Open ports and services**: the map lists the open ports it finds and what each service says about itself (for example the SSH or web server version). **Check ports** on a device tries the first 1024 ports and common ones. It never tries to log in.
- **List view**: every device ever seen, with search, "online only", "Forget" and "Clear".
- **Listening ports**: which program listens on which port and which connections it has; ports reachable from the network are highlighted.
- **Tailscale**: shows the devices of your tailnet, who is online and the exit node.
- **Explore files** on a NAS or PC (see below) and a network report.

## DNS switching

The DNS pill changes the DNS servers of **this PC** (IPv4 and IPv6), with a Windows confirmation each time: automatic, Google, Cloudflare, Quad9, OpenDNS; family-safe services (Cloudflare for Families, OpenDNS FamilyShield, AdGuard Family, CleanBrowsing); custom addresses; and back to what you had before. It is not parental control: an administrator, a browser with its own encrypted DNS or a VPN can get around it.

## Disk panel

Click the Disks section.

- Large partition map with a legend, and a table with drive, label, file system, type, size, used and free.
- **Space map** of a partition: a treemap where area is proportional to size; click a folder to enter it.
- **Partition actions** as buttons, each explained; an impossible action stays visible and says why: open, grow and shrink (NTFS), rename, change letter, read-only error check, format or change file system (NTFS, exFAT, FAT32; erases everything), delete, Windows Disk Management.
- **Create a partition** in unallocated space (GPT disks).
- **RAW image** of an offline or read-only disk to another disk, with read-back, SHA-256 and a report. It is not a substitute for a hardware write blocker.

Operations that change a disk ask for administrator authorisation, and formatting asks you to type the drive letter. The system drive cannot be formatted or re-lettered. **Back up first**, and try destructive actions on a USB stick before using them on anything that matters.

## File explorer

Opens from the folder icon next to each disk on the bar, from the Disk panel, and on NAS devices and PCs from the network map.

**Browse and preview**

- Folder tree with Libraries, drives and network; clickable path; filter by name and extension, also in subfolders; sort by name, date, size or type; hidden files on request.
- Built-in preview of images, PDF, video, audio and text, with a resizable preview pane. Which video and audio formats play depends on WebView2.
- **Built-in viewer**: double click or Enter opens images, video, audio, PDF, text and Markdown inside Specola; arrows move to the next file. Shift+double click hands the file to Windows. Office documents and other formats open with their usual program.
- **Two panels**, Norton Commander style, with F2 to F8 keys and folder comparison.
- **Servers over SSH (SFTP)**: connect to your own server and copy files both ways between the two panels. The server fingerprint is confirmed the first time; passwords are never saved. The same servers open a tabbed **SSH terminal**.
- **Snippets**: the commands and texts you use often, to copy or send to the terminal. Stored as plain text on your PC, or in a file in a folder you choose, to share them between PCs.
- Mapped network drives (NAS) and other mounted drives are listed next to the physical disks.
- Cloud-only files are downloaded only if you ask.

**Act on files**

- New folder, rename, copy, move, delete, from the buttons, the right-click menu or the keyboard (F2, Del, Ctrl+C/X/V, Ctrl+Shift+N). Ctrl and Shift select several files.
- **Drag and drop** files and folders onto folders, drives or the other panel, also from Windows Explorer into Specola, then choose Copy or Move. Dragging out of Specola is not supported.
- **Batch rename** with preview: find and replace, prefix and suffix, numbering, new extension.
- Delete goes to the Recycle Bin. Permanent deletion happens only after a Windows confirmation.
- **Nothing is overwritten**: copies and extractions get " (2)". Links and junctions are not followed. Windows, program folders, drive roots and Specola's own data are protected.

**Archives**

- Look inside and extract zip, 7z, rar, tar, tar.gz/bz2/xz, gz, bz2 and xz; password-protected archives ask for the password.
- Compress to zip, 7z or tar.gz. RAR can be extracted only, never created.

**Photo metadata and AI hints** (JPEG, PNG, WebP)

- Shows GPS position, camera, date, software, author, copyright and other embedded data, with a technical view.
- Looks for signs of AI origin: C2PA Content Credentials, IPTC DigitalSourceType, generator names, generation settings. **Only metadata is read, not pixels**: no signal does not prove a photo is real, and metadata can be forged.
- **Clean** one or many photos into new copies; choose what to keep, write your name and position, or clean without recompressing. The original is never modified.
- HEIC is only partly examined and cannot be cleaned.

**Safety lock for suspicious files**

Windows decides how to open a file from its **name**, so Specola checks both the name and the first bytes of the content.

- **Locked by default** (crossed-eye icon): programs, scripts and shortcuts, web pages, documents with macros, double extensions such as `invoice.pdf.exe`, names that hide the extension with spaces or invisible and text-reversing characters, programs disguised under another extension, SVG files containing scripts.
- **Unlock** one file at a time with the eye button; the unlock lasts until the explorer is closed.
- The extension is always visible, and the detected content is shown next to it. A harmless mismatch (a JPEG named `.png`) only warns.
- Names are checked in the list; the content is read when you select or open a file.
- Copying and extracting keep the Windows "downloaded from the Internet" mark.

This is **not an antivirus**: a file that passes these checks can still be harmful.

**Network shares:** choose a device in the map and "Explore files" to list its shared folders. Passwords are typed only into the Windows credential window; Specola has no password field for them and does not store them.

## Utilities panel

Maintenance tools in pages grouped as Analysis, Protection, Optimise, Maintenance and Software. Run one entry or several; Specola asks for confirmation, shows the output live on a step timeline, and creates a **restore point** before the first change (can be turned off). Windows asks for administrator authorisation once per session.

| Page | Contents |
| --- | --- |
| Diagnostics | Health report, spec sheet, product keys, battery, network diagnosis, DISM, SFC, disk check, export diagnostics; full maintenance and PC analysis |
| Technical tools | Find locked file, restart into UEFI, sleep and wake, failed upgrades, recovery and encryption, crashes, Wi-Fi history, disk reliability, boot diagnosis, Driver Verifier guidance |
| Security | Block unwanted apps, post-infection check, Defender quick, full and offline scans, Microsoft Safety Scanner, AdwCleaner |
| Hardening and privacy | Read-only audit, advertising ID, tailored experiences, telemetry level, cloud clipboard, network isolation, restore originals |
| Backup | Restore point, drivers, personal data and bookmarks, Wi-Fi networks and product key |
| Cleanup | Temporary files and caches, Windows Update cache, browser caches (never passwords, cookies or history), component store, event logs |
| Debloat | Telemetry, ads and suggested apps, Bing in the Start menu, OneDrive, removal of preinstalled and Xbox apps |
| Programs | Installed programs, search and uninstall |
| Startup | Enable or disable what starts with Windows |
| Performance | Optimise drives, free RAM, background apps and Game DVR, power plan, visual effects, hibernation |
| Repair | WMI, clock, icons, network, Windows Update, system apps, Windows Search, indexing, printers |
| Drivers | Analysis, official drivers through Windows Update, install from a folder |
| Install apps | SumatraPDF, 7-Zip, VLC, Visual C++ runtimes, Firefox, Chrome, LibreOffice, Notepad++, RustDesk, PowerShell 7, update all |
| Restore | Undo the reversible changes made by Specola |

Reversible settings save the original state first. In Safe Mode the entries that cannot work there are disabled. **Panels save themselves** when you switch page and can be reopened later from "Saved".

## OSINT

Queries on public sources, run only when you ask and without administrator rights.

- Domain registration (RDAP/WHOIS), DNS, mail protection (SPF, DMARC, MTA-STS, DNSSEC), owner of IP addresses, TLS certificate, website headers and `security.txt`, subdomains from public certificates.
- Username search with Maigret, downloaded on first use and checked against a fixed hash.
- **Lists** of domains, IPs or usernames, typed or imported from CSV/TXT.
- **Investigation graph**: entities and links, shared points between targets, further queries with a click, undo, search, filters.
- **Findings**: 21 passive checks with severity, references and an explanation of how to fix them. They point at things to verify; they do not prove a breach.
- Searches are kept in a local archive that you can reread, resume or delete.

Use these tools only for lawful purposes and in compliance with data protection rules.

## Mail reader (MBOX)

Opens MBOX archives (such as Google Takeout) **without modifying them**: search by words, phrases and sender, filter by Gmail label and date range, read messages and attachments, export the list to CSV, save a message as `.eml`, print or save as PDF. Messages are cleaned and shown in an isolated frame without scripts; remote images load only if you ask, and links open only after confirmation.

## Reports

Operations, OSINT searches, the graph and the network have a report that opens inside Specola, laid out on A4 pages, to **save as PDF** or print. Product keys never appear in full.

## Settings and window behaviour

- With the bar closed only a small round icon remains; hover to open it. Place it on any screen edge and choose its glyph or your own image.
- Auto-hide, reserve screen space, dock top or bottom, tray icon, start with Windows.
- Automatic, light or dark theme; glass effect; Italian or English.

## Automatic updates

At startup and every hour Specola checks the latest release of [specola-releases](https://github.com/haziel-ang/specola-releases). If there is a newer one, one click downloads it, verifies its SHA-256, installs it silently (Windows asks for confirmation) and reopens the app. If the hash does not match, nothing is installed.

## Privacy and network connections

Specola has **no telemetry and requires no account**. Your data stays on the PC. It does use the network in these cases:

| When | What is contacted |
| --- | --- |
| Update check (automatic) | GitHub |
| Network map | Devices on your own subnet: discovery requests and connections to their ports to read what each service announces, on whatever network the PC is connected to; reverse names are asked to your DNS server |
| OSINT, only when you run it | The public sources queried, which receive the domain, IP or username you typed (approximate IP location, off by default, uses ipwho.is) |
| Scanners, apps, drivers, Maigret, only when you ask | Their vendors, Windows Update or winget |
| Remote images in an email, only if you ask | The servers in that message |
| GPS map link, only if you click it | openstreetmap.org, which receives the coordinates of the photo |
| Servers over SSH, only when you connect | The server you typed; the files you choose to copy go to or come from it, and what you type in the terminal goes to it. Name, address, user and key path are kept on the PC; passwords and passphrases are not |
| DNS change | From then on your PC uses the DNS service you chose |

Some local databases are **not encrypted** and are readable by anyone using the same Windows account: the device table (`rete.db`), the OSINT archive (`archivio.db`, which can contain third-party data) and the mail search index. They live in `%LOCALAPPDATA%\Specula`, can be cleared from inside the app, and may remain after uninstalling.

## Security

- The interface runs without administrator rights. Privileged work is done by a helper that listens only on 127.0.0.1, requires a random token, accepts a closed list of operations and exits with the app; disk operations ask separately each time.
- Downloaded tools run only after their digital signature or hash is verified.
- Executables are not signed, and the downloaded update is verified before the administrator prompt, not after it: keep this in mind on a PC where other software may be hostile.

## Known limits

- Only this PC's traffic is visible; traffic between other devices cannot be observed from here.
- The network scan covers the PC's /24 subnet. Some devices do not answer; phones with random MAC addresses change identity.
- The Wi-Fi name may be missing on recent Windows 11 without location permission.
- Analysing a large disk can take minutes; without administrator rights protected folders are skipped.
- Resizing works on NTFS only and needs contiguous free space.
- The file explorer cannot yet undo a batch rename, find duplicates or merge PDF files.

## Third-party components

See [THIRD-PARTY.md](THIRD-PARTY.md).
